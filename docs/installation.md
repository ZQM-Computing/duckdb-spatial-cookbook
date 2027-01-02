# Installation and runtime prerequisites

## Supported local environment

- Python 3.12.
- DuckDB 1.5.6, pinned in `requirements.txt`.
- pytest only for runner regression tests.
- DuckDB CLI is optional for interactive SQL exploration; it is not required by the Python examples.

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python scripts/run_examples.py
python -m pip install pytest
python -m pytest -q tests/test_runner.py
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python scripts/run_examples.py
python -m pip install pytest
python -m pytest -q tests/test_runner.py
```

The runner uses a fresh in-memory database and checks expected spatial results, transforms, GeoParquet round-trips, and H3 counts. The H3 community extension is downloaded/loaded at runtime by the optional H3 pattern; that path requires network access and should be reviewed before use. Do not assume offline operation for extension-backed patterns.

The DuckDB CLI is optional and must be installed separately using the official [DuckDB installation guide](https://duckdb.org/docs/installation/).

**Status: pinned DuckDB runtime and Python test path documented; extension/network behavior depends on the selected pattern.**
