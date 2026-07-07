# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
This is a small Git-practice / learning repository (named "Coursera"). It is **not** a deployable application: there is no web server, database, build system, or package manager. The tree contains only:
- `README.md` — placeholder text.
- `example.py` — a trivial script.
- `example1.py` — an (effectively empty) script.

### Runtime / environment
- The only runtime needed is **Python 3** (Python 3.12 is preinstalled at `/usr/bin/python3`). There are no third-party dependencies and no lockfile/manifest (`requirements.txt`, `pyproject.toml`, etc.), so nothing needs to be installed.
- There are no services to start, no ports, and no lint/build/test tooling configured. "Running the app" simply means executing a script, e.g. `python3 example1.py`.

### Non-obvious gotchas
- `example.py` currently contains **unresolved git merge-conflict markers** (`<<<<<<<` / `=======` / `>>>>>>>`), so `python3 example.py` raises a `SyntaxError`. This is a leftover code-state issue, not an environment problem; do not treat it as a broken environment.
- The system Python is PEP 668 "externally managed", so if a `requirements.txt` is ever added, install into a virtualenv (or use `pip install --break-system-packages`) rather than installing globally.
