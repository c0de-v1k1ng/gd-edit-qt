# gd-edit GUI — Python + Qt6 Design

**Date:** 2026-07-26  
**Status:** Approved for planning  
**Decision:** Greenfield rewrite of the editor as a Python core + PySide6 (Qt6) desktop app. Existing Clojure `gd-edit` remains the format and behavior reference.

## Goals

- Audience: personal use plus friends; **easy Windows install** (portable `.exe` / folder zip). Linux remains a first-class dev and run target.
- Scope: **near-parity with the Clojure CLI**, not inventory-only.
- Inventory UX: **hybrid** — Grim Dawn–style bag/stash grids with icons and drag-drop for placement/moves, plus a detailed **item inspector** for deep edits.
- Development: always use a **Python virtual environment** (`venv`); document `python -m venv .venv` (or equivalent) and install deps into it. No system-wide package installs for this project.

## Non-goals (initial)

- Editing game install assets (ARZ/ARC are read-only).
- Multi-character editing in one window (v1: one character session; transfer stash may be a second document).
- Full automated UI test suite (smoke only).
- Replacing or deleting the Clojure project until Python parity is believable.

## Architecture

Two layers in one new Python project (sibling repo or new root; this Clojure tree stays as reference):

```
Desktop app (PySide6)
  character / skills / inventory / parity screens
        │
        │  plain Python API (no Qt types in core)
        ▼
Core library (no Qt)
  gdc · stash · arz · arc/tex · inventory · items · character ops · paths
```

- **Core** ports save/DB/texture/inventory logic from Clojure. Importable and testable without a display.
- **App** loads characters, binds models to widgets, calls core for mutations, writes on save.
- **Game install** supplies ARZ + `Items.arc` for names, stats, and icons.
- **Save directory** is what the user edits.
- CLI parity is implemented as **core operations first**, then wired to UI screens so inventory and “set level” share the same mutation path.

## Components

### Core

| Module | Responsibility |
|--------|----------------|
| `io.gdc` / `io.stash` | Character and transfer-stash read/write; Clojure as format oracle |
| `io.arz` | Game DB records (names, bitmap paths, item definitions) |
| `io.arc` | Extract TEX from `Items.arc`; decode to image bytes suitable for Qt; cache by path |
| `inventory` | Grid sizes, item slot dimensions, fit/overlap, move/swap between bags/stashes |
| `items` | Create/edit base item, affixes, relics (port of item commands) |
| `character` | Level, attributes, skills/respec, money, shrines, and other CLI parity operations |
| `paths` | Detect Grim Dawn install and save dirs on Windows and Linux |

### App (PySide6)

- **Shell** — character picker, game/save dir settings, Save / Reload, backup-on-write.
- **Inventory view** — bag/stash grids, multi-slot icons, drag-drop; selection opens inspector.
- **Item inspector** — base, prefix/suffix, relic, level/seed; DB search/browse.
- **Parity screens** — tabs/pages for stats, skills, quests/shrines, etc.
- **Shared** — dirty flag; v1 undo may be “reload from last save”; optional richer undo later.

### Delivery

- **Dev:** Python `venv` + editable install; run app from source on Linux (and Windows).
- **Friends:** Windows build via PyInstaller or Nuitka (one-folder or one-file zip).

## Data flow

1. **Startup** — resolve save dir + game dir → load ARZ index; bind `Items.arc` with **lazy** texture/icon loading.
2. **Open character** — read `.gdc` into an in-memory character document. UI holds a session reference; core mutates through session APIs.
3. **Inventory UI** — item → DB record → `bitmapName` (or related fields) → ARC TEX → cached image → paint using slot x/y and width/height. Drag-drop calls `inventory.move_item(...)`; refresh affected bags only.
4. **Inspector edits** — validate against DB/loot rules where ported → update item in document → refresh cell + inspector.
5. **Parity actions** — same session document; set dirty on shell.
6. **Save** — by default create `player.gdc.bak` before the first successful overwrite in a session (configurable off); atomic write (temp then replace); clear dirty. Never write into game ARCs.

Transfer stash may be opened as a second document when editing the shared stash.

## Error handling

- **Missing paths** — setup UI if game/save dir or `database.arz` / `Items.arc` missing.
- **Load failures** — corrupt/unsupported `.gdc`: message, keep previous or empty session; log to a file.
- **Partial DB** — unknown items show path/id + placeholder icon; DB-dependent edits disabled with a short reason.
- **Illegal inventory moves** — reject with no mutation; drag snaps back.
- **Save** — write temp beside target then replace; on failure leave original intact. Default backup before first successful overwrite per session (configurable off).
- **Texture decode failure** — placeholder icon; do not block bag rendering.
- **Game running** — best-effort warning if the save may be locked; user may force save.

## Testing & verification

- Round-trip golden `.gdc` / stash fixtures (reuse or export from Clojure `test-resources`): read → write → byte- or field-identical as appropriate.
- While porting: compare parse trees to Clojure (e.g. JSON export) for critical fields.
- Inventory unit tests (fit, overlap, multi-slot dims) without Qt.
- Texture smoke tests for a few known TEX entries; skip if game files absent in CI.
- UI: light smoke (open window, load fixture); no heavy automation in v1.
- Manual gate before friend builds: real character → move items → edit affix → save → confirm in Grim Dawn.
- Windows artifact via CI or a documented one-shot build script.

## Phased delivery

1. **Foundation** — venv-based project layout; paths; `.gdc` R/W round-trip; ARZ lookup; ARC/TEX → icon; shell with open/save/backup.
2. **Hybrid inventory** — visual bags/stashes, drag-drop, item inspector, transfer stash. First friend-usable build (may include a rough Windows package).
3. **CLI parity wave 1** — level, attributes, money, skills/respec, class-related fields already in `gd-edit`.
4. **CLI parity wave 2** — shrines/gates, quests, mods, batch/query-style tools, remaining commands as panels or dialogs.
5. **Polish** — harden Windows packaging (PyInstaller vs Nuitka chosen here), better item search/browse, empty/error states, optional undo.

## Tooling conventions

- Create and use a project-local **`.venv`** for all development and test commands.
- Pin dependencies (`requirements.txt` or `pyproject.toml`); include `PySide6` and test runner in the env.
- Document activate + run steps for Linux and Windows in the new project README.
- Keep core free of Qt imports so tests run headless inside the venv.

## Open decisions (resolved at planning time if needed)

- Exact new repo location (sibling `gd-edit-qt` vs other name).
- PyInstaller vs Nuitka for the first Windows friend build.
- Whether transfer stash is always loaded with the character or opened explicitly.

## References

- Clojure modules of note: `gd_edit.io.gdc`, `gd_edit.io.arz`, `gd_edit.io.arc`, `gd_edit.inventory`, `gd_edit.commands.item`, `gd_edit.game_dirs`.
