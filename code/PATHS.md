# Configurable paths in `code/`

The converter resolves its input and scratch roots from environment variables. Set these before rerunning it in a different environment.

| file | line | path as written | what it is / what to use |
|---|---|---|---|
| `code/bids_helpers.py` | 6 | `NEMAR_SOURCE_ROOT` | Optional input root; defaults to the current working directory |
| `code/convert_seeg_rpe.py` | 18 | `NEMAR_SOURCE_ROOT` | Optional input root; defaults to the current working directory |
| `code/convert_seeg_rpe.py` | 19 | `NEMAR_WORK_ROOT` | Optional scratch root; set to a writable directory |
