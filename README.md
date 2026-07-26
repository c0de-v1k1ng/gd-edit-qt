# gd-edit-qt

Grim Dawn save editor with a desktop GUI (Python + PySide6/Qt6).

This is a greenfield rewrite. The original Clojure [gd-edit](https://github.com/c0de-v1k1ng/gd-edit) CLI remains the format and behavior reference.

## Status

Early scaffolding. See the [design spec](docs/superpowers/specs/2026-07-26-python-qt-gui-design.md).

## Development

Always use a project-local virtualenv:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

App entrypoint and packaging will land in Phase 1 of the implementation plan.

## License

TBD (likely match upstream gd-edit / EPL unless noted otherwise).
