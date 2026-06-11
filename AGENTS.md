# AGENTS.md

## Cursor Cloud specific instructions

This repo is primarily a documentation/planning repo (the Microsoft Power Apps "Seedling Monitoring Tool" lives entirely in external Microsoft 365 services and cannot be run locally — see `docs/`). The only locally runnable code is the two Jupyter notebooks at the repo root.

### Python / Jupyter environment

- Dependencies are installed into a virtualenv at `.venv` (gitignored). The startup update script creates it and installs `jupyter`, `numpy`, and `matplotlib` (`requirements.txt`).
- `python3-venv` is a system package required to create the venv; it is already baked into the VM snapshot, so the update script does not (and should not) install it.
- Always activate the venv before running anything: `source .venv/bin/activate`.

### Running / testing the notebooks

- Run the app (Jupyter server): `jupyter notebook --no-browser --ip=127.0.0.1 --port=8888`
- Execute a notebook headlessly: `jupyter nbconvert --to notebook --execute --output /tmp/out.ipynb "Osoti12exercises.ipynb"`
- There is no lint or automated test suite; "testing" means executing notebook cells.

### Known gotchas (pre-existing, not environment issues)

- `Osoti12exercises.ipynb`: one cell calls an undefined function (`equal_xo_count`) and raises `NameError`. This is a content bug in the learning material. Use `--allow-errors` with `nbconvert` to run the whole notebook regardless.
- `Osoti Osoti programming with python.ipynb`: several cells load external Software Carpentry data files (`inflammation-*.csv`) that are NOT in this repo, and one cell references an absolute Windows path (`C:\Users\HP\...`). Those cells will fail unless the data is downloaded into the working directory. The numpy/matplotlib code itself is correct.
