# Handoff: continue gd-edit-qt

Read this first, then the design spec. Do **not** re-brainstorm product decisions unless the user asks to change them.

## Repo & context

- **This project:** `/home/c4ph4lor/gd-edit-qt` → https://github.com/c0de-v1k1ng/gd-edit-qt
- **Clojure reference (format oracle):** `/home/c4ph4lor/gd-edit` — especially:
  - `src/gd_edit/io/gdc.clj` (character save R/W + encryption)
  - `src/gd_edit/io/arz.clj`, `src/gd_edit/io/arc.clj`
  - `src/gd_edit/inventory.clj`, `src/gd_edit/commands/item.clj`
  - `src/gd_edit/game_dirs.clj`
- **Design (approved):** `docs/superpowers/specs/2026-07-26-python-qt-gui-design.md`

## Decisions already made

| Topic | Choice |
|-------|--------|
| Stack | Python 3.11+ core (no Qt) + PySide6 GUI |
| Audience | Personal + friends; easy Windows install later |
| Scope | Near-parity with Clojure CLI over phases |
| Inventory UX | Hybrid: visual bag/stash grids + item inspector |
| Rewrite | Full rewrite; Clojure is reference only |
| Dev tooling | Always use project-local `.venv` |

## What’s already done

- GitHub repo created and scaffold pushed to `master`
- Files present: `README.md`, `pyproject.toml`, `.gitignore`, `src/gd_edit_qt/__init__.py`, design spec under `docs/superpowers/specs/`
- **Not done:** implementation plan, venv setup, any real IO/UI code

## What to do next (in order)

1. **Write Phase 1 implementation plan** using the Superpowers `writing-plans` skill.
   - Save to: `docs/superpowers/plans/2026-07-26-phase1-foundation.md` (or today’s date if different)
   - Scope = design **Phase 1 only** (foundation): venv/project layout, paths, `.gdc` R/W round-trip, ARZ lookup, ARC/TEX → icon, Qt shell open/save/backup
   - Later phases (hybrid inventory, CLI parity, polish) get **separate plans** after Phase 1 works
   - Plan must be bite-sized TDD tasks with real code/commands (no TBD placeholders)
   - Reference Clojure line-level behavior for encryption and block layout; do not invent a new `.gdc` format

2. **Offer execution choice** after the plan is saved (subagent-driven vs inline), per `writing-plans`.

3. **Implement Phase 1** only after the user picks an execution mode (or explicitly says “just implement”).

## Phase 1 acceptance (from design)

- Develop inside `.venv` (`python -m venv .venv`, `pip install -e ".[dev]"`)
- Core library has **zero** Qt imports
- Load/save character `.gdc` with backup-on-first-write; prefer round-trip tests against fixtures from `/home/c4ph4lor/gd-edit/test-resources` (copy or reference as needed)
- Resolve game/save dirs (Linux + Windows paths)
- Read ARZ for record lookup; extract/decode TEX icons from `Items.arc` enough to show an icon in the shell
- Minimal PySide6 shell: set dirs, open character, save/reload, show basic character identity + one icon smoke

## Constraints

- Never write into game ARZ/ARC files (read-only)
- Atomic save: temp file then replace; default `.bak` before first successful overwrite per session
- Do not delete or “replace” the Clojure repo
- Prefer small focused modules under `src/gd_edit_qt/` (e.g. `io/gdc.py`, `io/arz.py`, `io/arc.py`, `paths.py`, `app.py`)
- User is on Linux (CachyOS); Windows packaging is later (Phase 2 rough / Phase 5 polish)

## Skills to use

- `writing-plans` before coding Phase 1
- `executing-plans` or `subagent-driven-development` only after plan + user choice
- `test-driven-development` / `verification-before-completion` during implementation

## Quick start for the new agent

```bash
cd /home/c4ph4lor/gd-edit-qt
git status
cat docs/superpowers/specs/2026-07-26-python-qt-gui-design.md
# Then: write Phase 1 plan → docs/superpowers/plans/
```
