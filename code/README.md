# Conversion code

## Shipped helpers and provenance (close-out, 3 Nov 2026)

Conversion script: `code/convert_seeg_rpe.py`.

Third-party Python packages imported (not shipped): `h5py`, `mne`, `numpy`, `scipy`. Every other import resolves to the Python standard library or to a file in this `code/` folder.

The converter uses `NEMAR_SOURCE_ROOT` and `NEMAR_WORK_ROOT` when rerun; `PATHS.md` documents these configurable roots.
