# gobo – Architecture Overview

A small TUI text editor that edits exactly one UTF-8 file per session.

## Tech Stack

| Layer | Crate | Purpose |
|---|---|---|
| Language | Rust 2024 edition | `Cargo.toml` → `[package] edition = "2024"` |
| CLI parsing | `clap` 4.5 (derive) | Parses single positional `path: PathBuf`; exposed as `gobo::cli::parse_args()` |
| Terminal I/O | `crossterm` 0.28 | Raw-mode events (`Key`, `Resize`), alternate screen, cursor control |
| TUI rendering | `ratatui` 0.29 | Layout → widgets (`Paragraph`, `Block`, `Clear`). Redrawn each loop tick |
| Text buffer | `ropey` 1.6 | All text is `Rope`. Every function works in **character indices** (never byte offsets) |
| Unicode helpers | `unicode-segmentation` 1.12, `unicode-width` 0.2 | Grapheme-aware visual column calculations |
| Clipboard I/O | `arboard` 3 | Cross-platform system clipboard (macOS/Linux); 1 MB hard cap in both directions |
| Temp-files (tests) | `tempfile` 3.20 | Integration tests use `tempdir()` for isolated file systems |

## Module Map

```
src/
├── main.rs          binary entry: parse args → open session → raw-mode event loop → paint
├── lib.rs           re-exports 4 public modules (app, cli, document, editor)

├── cli.rs           clap struct + parse_args() helper
├── document.rs      file I/O, access-mode detection, atomic save (tmp+rename), conflict snapshots
├── app.rs           EditingSession – top-level state machine, mode dispatch, atomic edit orchestration
└── editor/          pure editor sub-modules (stateless functions where possible)
    ├── mod.rs       re-exports Selection
    ├── buffer.rs    Rope mutations: insert / remove / delete / replace_range; line helpers
    ├── clipboard.rs Clipboard read/write (arboard), 1 MB size cap, text-only predicate
    ├── cursor.rs    CursorState + motion functions + viewport clamping + Selection type
    │              + MoveSelect* selection motions + grapheme_at_cursor
    ├── history.rs   Undo/Redo: History { undo, redo } + EditStep (Insert/Delete/Replace)
    │              + record/undo/redo
    ├── indent.rs    Pure indentation rules for Tab / Enter / smart Backspace (IndentActionPlan)
    ├── input.rs     KeyEvent → EditorCommand mapping (key bindings table; incl. Shift+arrows
    │              → MoveSelect* and Tab → Tab)
    ├── render.rs    EditingSession → RenderView; viewport slicing, column clipping, selection
    │              highlight spans
    ├── search.rs    SearchState: case-insensitive find_next() with wrap-around
    └── status.rs    StatusMessage → footer message, popup view construction (Unsaved,
                   SaveConflict, HelpDialog)
```

The `EditingSession` owns the following fields (all in-memory, session-bound, never persisted):

- `document: DocumentBuffer` – the text buffer with path, access mode, and disk snapshot
- `cursor: CursorState` – cursor position and preferred column
- `viewport: ViewportState` – scroll offset and terminal size
- `mode: SessionMode` – current state (Editing, SearchInput, ConfirmQuit, SaveConflictPrompt, Exiting)
- `search: Option<SearchState>` – persists across mode changes
- `status: Option<StatusMessage>` – footer message
- `pending_prompt: Option<PromptState>` – active prompt (UnsavedChanges, SaveConflict, HelpDialog)
- `terminal_size: TerminalSize` – cached terminal dimensions
- `history: History` – undo/redo stack (unbounded in production, reduced in tests)
- `selection: Option<Selection>` – active text selection (anchor + head char indices)
- `help_scroll_offset: usize` – vertical scroll for HelpDialog popup
- `help_preserved_state: Option<(SessionMode, Option<PromptState>)>` – restores underlying state when HelpDialog closes

Ctrl-Z dispatches `EditorCommand::Undo`, Ctrl-Y dispatches `EditorCommand::Redo`; both are wired
in `handle_editing_command` and silently ignored in search/prompt modes. Every
text mutation records one `EditStep` via `history.record`, which clears the redo
stack. This includes selection-aware replace/delete, clipboard paste/cut, and
indentation-aware Tab/Enter/Backspace edits routed through `apply_atomic_edit`.

For indentation behavior, `app.rs` asks `editor::indent` for an
`IndentActionPlan` and then applies it as one atomic rope edit. The current
rules are: Tab inserts spaces only so the cursor lands on the next even raw
character column, Enter inserts `\n` plus the current line's leading spaces, and
Backspace removes 1 or 2 spaces only when the prefix from line start to cursor
contains only spaces. When a selection exists, Tab/Enter/Backspace first
replace the selection and still record exactly one undo step.

### Data Flow (Per Event Loop Tick)

1. `crossterm::event::poll()` → `Event::Key` or `Event::Resize`
2. `map_key_event(key)` → `Option<EditorCommand>` (or `Resize(TerminalSize)`)
3. `session.handle_command(command)` → mutates session state
4. `session.render_view()` → `RenderView` (body lines as `BodyLine { text, highlights }` with optional `HighlightSpan`s, footer line with filename + status message, optional popup/bottom-line)
5. `draw(terminal, &view)` → ratatui frame render (`Paragraph` for body, popup overlay via `Block`/`Clear`, styled footer) + cursor position

## State Machine (`SessionMode`)

Five variants: `Editing`, `SearchInput`, `ConfirmQuit`, `SaveConflictPrompt`, `Exiting`.

```
Editing ──Ctrl-Q(dirty)──► ConfirmQuit ──Save─────────► Exiting
  │                        │           │
  │                        │          Overwrite
  │                        ├───────────┘
  │                        └──Cancel──► Editing
  │
  Ctrl-F                 SearchInput ──Enter(match)──► Editing (cursor jumps)
      │                       │       │
      │                       ├───────┘ (no match → status msg, back to Editing)
      │                       └Cancel──► Editing (search state persists)
      │
  Ctrl-S + conflict    SaveConflictPrompt ──Reload/Overwrite/Cancel─→ Editing
```

**Key rule:** `handle_command()` first checks pending prompts, then dispatches by current `mode`.
Prompts always take priority; most commands in prompt/search modes are silently ignored.

The state is held as a tuple in `app.rs` with the following fields:

- `mode: SessionMode` (Editing | SearchInput | ConfirmQuit | SaveConflictPrompt | Exiting)
- `pending_prompt: Option<PromptState>` (UnsavedChanges | SaveConflict | HelpDialog)
- `search: Option<SearchState>` (persists across mode changes so `Ctrl-G` keeps working)
- `selection: Option<Selection>` (anchor + head char indices, cleared by plain moves/edits/undo/redo)

## Popup Precedence

When `pending_prompt` is `Some`, the render layer sets `bottom_line = None` –
the popup overlay (drawn as separate ratatui widget on top of a `Clear` rect)
takes full visual precedence.

Popup variant switches automatically: terminal < 44×8 → `Compact`, else `Full`.
The Help dialog is wider (52 cols) and supports scrolling when the terminal is
too small to show all 9 key-binding rows.

Popup types in `PromptState` enum: `UnsavedChanges { action, focus }`,
`SaveConflict { focus, resume_action }`, `HelpDialog`.

## Text Model Details

- All positions are **character indices** (`usize`), not byte offsets or grapheme offsets
- Visual columns = sum of `unicode_width` of all graphemes from line start
- Moving up/down preserves `preferred_column` (visual), re-resolved per target line
- `buffer::line_content()` strips trailing `\n` and `\r\n`; `Rope::to_string()` reassembles with newlines
- `buffer::line_of_char()` maps a cursor at `len_chars()` of a document ending in `\n` to the empty trailing line (ropey `char_to_line` returns the line *containing* a trailing `\n`; spec 008)
- Selection: `Selection { anchor: usize, head: usize }`. `range()` returns anchor..head+1 for forward selections (block-cursor inclusion of the char at the head) and anchor..head for backward selections. Empty when `anchor == head`.

## Document I/O

- **Atomic save:** write to `<path>.tmp` → `std::fs::rename()` into place. If the rename fails, the temp file is removed so repeated attempts don't leave orphans.
- **Conflict detection:** on `save()`, compare current disk snapshot (mtime + size + content hash via `DefaultHasher`) against last-saved snapshot
- **Read-only detection:** flags at open time may be unreliable on non-unix; current code checks `permissions().readonly()` only
- Missing file → opens empty buffer, created on first save
- Reload (`reload_from_disk()`) replaces the Rope wholesale and **discards the History** (the recorded `EditStep`s reference char indices and text of the *old* document)

## Key Design Patterns

- **Stateless functions where possible:** `buffer/` functions take `&mut Rope` + indices, return new index; no hidden state
- **Stateful structs only for compound concerns:** `EditingSession`, `SearchState`, `DiskSnapshot`, `CursorState`, `ViewportState`, `Selection`, `StatusMessage`, `TerminalSize`
- **Enum types for state:** `SessionMode`, `PromptState`, `PromptAction`, `UnsavedChoice`, `ConflictChoice`, `EditStep`, `AccessMode`, `CaseMode`, `SearchResultState`, `PromptAction`
- **Indent rules isolated from mutation:** `editor/indent.rs` computes pure `IndentActionPlan`s; `app.rs` performs the actual rope/history/session mutation
- **Render = pure projection:** `render_view()` derives `RenderView` from session snapshot – no side effects
- **Input mapping isolated in one place:** `editor/input.rs` is the single source of truth for key bindings
  (including Ctrl-H → Help dialog, Ctrl-Z → Undo, Ctrl-Y → Redo, Ctrl-C/X/V for clipboard, Shift+Arrows for selection, and a real `Tab` command for editing mode, all placed before the printable-char catch-all so the `!CONTROL` guard prevents aliasing to `InsertChar('z')` / `InsertChar('y')`)
- **Render split across layers:** `editor/render.rs` produces a data struct (`RenderView` with `BodyLine`/`HighlightSpan`); actual widget rendering with layout constraints and `Modifier::REVERSED` highlight styling lives in `main.rs::paint()` – two separate concerns

## Commands (`EditorCommand`)

27 variants. Dispatched via match on `(KeyModifiers, KeyCode)`. Unmapped keys → `None` (ignored).

| Key | Command |
|---|---|
| Arrows | `MoveLeft/Right/Up/Down` |
| Shift+Arrows | `MoveSelectLeft/Right/Up/Down` |
| Ctrl-S | `Save` |
| Ctrl-Q | `Quit` |
| Ctrl-F | `Search` |
| Ctrl-G | `FindNext` |
| Ctrl-Z / Ctrl-Y | `Undo` / `Redo` |
| Ctrl-C / Ctrl-X / Ctrl-V | `Copy` / `Cut` / `Paste` |
| **Ctrl-H** | **`ShowHelp` (always available, opens help dialog as global overlay) ** |
| Enter | `Enter` (newline + auto-indent in editing mode; confirm in prompt/search) |
| Tab | `Tab` (insert spaces in editing mode; advance popup focus when a prompt is active) |
| Shift-Tab | `PreviousChoice` |
| Esc | `Cancel` |
| Backspace / Delete | `Backspace` / `Delete` |
| Printable (no Ctrl modifier) | `InsertChar(char)` |

Total: 27 variants in the `EditorCommand` enum.

### Command Dispatch Priority

1. **ShowHelp** — always handled first, regardless of current mode
2. **Pending prompt** — if `pending_prompt.is_some()`, dispatch to `handle_prompt_command()`
3. **Current mode** — `Editing` / `SearchInput` / state modes (`ConfirmQuit`, `SaveConflictPrompt`, etc.)

## Clipboard Semantics

- **Ctrl-C (Copy):** writes selection (or single grapheme at cursor when no selection) to OS clipboard. Buffer, cursor, and selection are **not** modified. Safe in read-only.
- **Ctrl-X (Cut):** writes selection to clipboard, then deletes it from the buffer in one atomic `EditStep::Replace`. Blocked in read-only.
- **Ctrl-V (Paste):** inserts OS clipboard text at cursor, or replaces active selection. One atomic `EditStep` per paste. Silent no-op when clipboard is empty/non-text. Warns and aborts when clipboard content exceeds 1 MB.

The 1 MB cap (`MAX_CLIPBOARD_BYTES = 1 << 20`) is enforced in both directions:
`write_text` rejects oversized writes up front, `read_text` returns the text
unconditionally and the caller checks `fits_size_limit` so it can show the
distinct "too large" warning rather than a silent no-op.

## Search State Persistence

- `SearchState` lives on `EditingSession.search` (behind `Option`). Fields: `query: String`,
  `case_mode: CaseMode`, `last_match_char_range: Option<(usize, usize)>`, `last_result: SearchResultState`.
- It is **not cleared** when leaving `SearchInput` mode – the query persists so `Ctrl-G` (`FindNext`) continues working from editing mode.
- Cancelling with `Esc` returns to editing but keeps the query intact.
- Confirming with `Enter` jumps cursor to first match and switches to editing mode, keeping search alive.
- Internally `find_next()` is O(n×m) – collects all matches into a `Vec<char>` before selection. Fine for
  single-file use case; not suitable for multi-MB documents.

## Help Dialog

Ctrl-H opens a scrollable keybinding reference as a global overlay. The
dialog is wider (52 cols) and supports scrolling when the terminal is too
small to show all 9 key-binding rows. When `size.height < 8` it falls back
to the `Compact` popup variant.

## Testing Convention

### Unit Tests (`tests/unit/`)

Test pure functions directly with constructed inputs; no `EditingSession` involved.

| File | What it covers | Key types imported |
|---|---|---|
| `buffer.rs` | Insert / remove / delete / replace / line helpers | `Rope`, buffer module funcs |
| `clipboard.rs` | Clipboard text filtering, size cap, conversion helpers | clipboard module funcs |
| `cursor.rs` | Motion (left/right/up/down), viewport clamp, visual column math | `CursorState`, `ViewportState` |
| `history.rs` | `EditStep` reverse/forward symmetry, clear-redo, OOM eviction, empty-stack no-ops | `History`, `EditStep`, `Rope` |
| `indent.rs` | Tab width, leading-space detection, Enter text, smart Backspace planning | `Rope`, indent module funcs |
| `render.rs` | View projection details and highlight slicing | render module types |
| `search.rs` | Case-insensitive match, edge cases (empty query, wrap-around, multi-byte) | `SearchState` |
| `help_dialog.rs` | Help dialog row layout and scroll clamping | render module types |

Total: 8 unit test files under `tests/unit/`.

### Integration Tests (`tests/integration/`)

Always drive real behavior through `EditingSession::open()` + `handle_command()`.
Each file groups tests by topic with a shared helper function at the top:

| File | Focus | Helper pattern |
|---|---|---|
| `clipboard_features.rs` | Copy/Cut/Paste flows, selection integration, read-only guards | seeded session helper + `CLIP_GUARD` mutex |
| `enter_newline.rs` | Enter key newline + auto-indent behavior at edge positions | `make_session()` + assertion helpers |
| `help_dialog.rs` | Help dialog interaction (scroll, close, mode gating) | seeded session helper |
| `open_and_save.rs` | File open/edit/save/create lifecycle | inline `tempdir()` per test |
| `readonly_and_conflict.rs` | Read-only guards + external-change conflict prompt | inline `tempdir()`, `#[cfg(unix)]` for chmod |
| `search_and_resize.rs` | Full search flow (type→confirm), resize while prompted | `dirty_session_with_size()` |
| `tab_auto_indent.rs` | Tab spaces, indentation-aware Enter/Backspace, prompt-mode Tab handling, atomic undo | `make_session()` |
| `text_selection.rs` | Selection growth/shrink, atomic replacement/deletion, interaction with edit commands | seeded session helper |
| `trailing_newline_insert.rs` | Cursor/edit behavior on documents ending with a trailing newline | inline session construction |
| `undo_redo.rs` | Full Undo/Redo, clear-redo-on-edit, session lifetime, mode gating, OOM, save | `session_with_seed()` / `session_with_capped_history()` |
| `unsaved_guards.rs` | Quit popup flow, clean vs dirty exit | `dirty_session()` helper |

Total: 11 integration test files under `tests/integration/`.

### How to Write Tests

1. **Unit:** import from `gobo::editor::*`, construct inputs manually, assert return values / mutated state
2. **Integration:** create temp dir → write seed file → `EditingSession::open()` → `handle_command()` sequence → assert session fields and/or disk content
3. **No mocking.** Real files on real temp dirs. No fakes for `Rope` or `crossterm`
4. **Standalone bins:** Each test file is a separate `[[test]]` target in `Cargo.toml`. Run with
   `cargo test --test unit_buffer` or `cargo test --test integration_search_and_resize`.
5. **No shared harness:** No `tests/mod.rs` or common fixture module – each integration file is self-contained
6. **Clipboard serialisation:** `clipboard_features.rs` grabs a `CLIP_GUARD` mutex for the entire test body
   (the OS clipboard is a process-global resource; parallel threads risk arboard "Busy" errors).

## Pre-commit Hook

`hooks/pre-commit` verifies that every `.rs` file under `tests/` is registered
as a `[[test]]` target in `Cargo.toml`. This prevents "silent failures" where
a new test file is added but never compiled or run because it was forgotten in
the manifest.

Activate once per clone:

```bash
git config core.hooksPath hooks
```

Files whose name contains `util` are exempt — they are intended as shared
helper modules without their own `#[test]` functions.

## Release Process

`scripts/release.sh` builds the macOS aarch64 binary, packages it as a
`tar.gz`, creates a GitHub release tag, and updates the Homebrew tap
(`goetz-markgraf/homebrew-tap`). The script is interactive: it checks for a
clean working tree and a version bump in `Cargo.toml` before proceeding.

## Spec-Driven Development

Feature specs live under `specs/<N>-<name>/`. Each spec contains:
`spec.md`, `plan.md`, `tasks.md`, `data-model.md`, contracts, and checklists.
The active spec path is referenced in `.pi/agent/AGENTS.md` via the SPECKIT comment.

Current specs:

```
001-shell-text-editor     007-text-selection        (active via SPECKIT)
002-fix-unsaved-popup      008-fix-trailing-newline-cursor
003-enter-newline-edit      009-clipboard-cut-copy-paste
004-visible-search-popup    010-tab-auto-indent
005-filename-in-footer      011-help-dialog
006-undo-redo
```
