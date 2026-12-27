# Intracranial and behavioral data from "Asymmetric coding of reward prediction errors in human insula and dorsomedial prefrontal cortex"

The original source files (upstream source files) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about upstream source files describe earlier versions.

NEMAR BIDS derivative release of the preprocessed SEEG subset from Zenodo record 10.5281/zenodo.10023443. The record is openly released under CC-BY-4.0 ("Creative Commons Attribution 4.0 International").


## Citation and contact

Colin Hoy, David R. Quiroga-Martinez, Eduardo Sandoval, David King-Stephens, Kenneth D. Laxer, Peter Weber, Jack J. Lin, Robert T. Knight. "Intracranial and behavioral data from Asymmetric coding of reward prediction errors in human insula and dorsomedial prefrontal cortex". https://zenodo.org/records/10023443. This deposit is the preprocessed SEEG subset converted to BIDS.

## Source and licence
- Zenodo: Hoy C, Quiroga-Martinez DR et al. (authors as listed on the record), "Intracranial and behavioral data from 'Asymmetric coding of reward prediction errors in human insula and dorsomedial prefrontal cortex'" (2023),
  doi:10.5281/zenodo.10023443. Licence stated by the record: "Creative Commons Attribution 4.0 International" (CC-BY-4.0).
- Paper: Nature Communications 2023, doi:10.1038/s41467-023-44248-1.

## THESE ARE THE AUTHORS' PREPROCESSED RECORDINGS
Each run is the release `02_preproc` FieldTrip data of one patient: the whole task recording after the authors' preprocessing,
bipolar re-referenced. It is continuous, except for CP24, IR87, IR94: there the authors concatenated two
task runs (release `bhv.run_len`), so the run is discontinuous at the `run_boundary` event (`RecordingType` = discontinuous).

## Contents
- 10 subjects (`sub-CP24`, `sub-IR57`, `sub-IR66`, `sub-IR67`, `sub-IR68`, `sub-IR74`, `sub-IR84`, `sub-IR85`, `sub-IR87`, `sub-IR94`), 0 sessions, 5.6525 h of recording in total, sampling rates as released
  (data.fsample; 500 or 1000 Hz).
- The 10 BrainVision SEEG recordings have channel counts 60, 108, 84, 114, 65, 73, 112, 86, 80, and 66 respectively in the subject order above. The recordings are 500 Hz or 1000 Hz and total 5.6525 h.
- Values: float32 BrainVision = float32 cast of the release float64 values (max relative difference 5.96e-08); the exact values
  are in `the upstream Zenodo archive (10.5281/zenodo.10023443)/<SBJ>/02_preproc/`. The release states no unit (`n/a`); value magnitudes differ between
  patients (code/conversion_report.json lists value_absmax per patient), so do not assume one unit for all.
- `events.tsv`: per trial `trial_onset`, `response` and `feedback` rows at the release sample indices `bhv.trl_onset`,
  `bhv.rsp_onset`, `bhv.fb_onset` (1-based samples of the preprocessed recording; onset = (sample - 1) / fs), with the release
  per-trial fields (trial number, block, condition (release `cond`), hit, score, RT, tolerance, feedback, sound, ITI, run, time).
- Channels: release bipolar labels; channels.tsv `description` gives the release elec ROI / gROI / atlas label / hemisphere /
  tissue. MNI positions of the bipolar channels as released (elec.chanpos, FieldTrip coordsys 'mni', mm) are in
  `the upstream MNI electrode release/` contains the files named `sub-<ID>_electrodes_mni_release.tsv` (not in electrodes.tsv, whose x, y, z are n/a).
- `the upstream Zenodo archive (10.5281/zenodo.10023443)/<SBJ>/02_preproc/<SBJ>_preproc_data_float64.npy`: each of the 10 retained `.npy` files contains the EXACT release float64 values of `data.trial1` (samples x channels, column order in the matching `<SBJ>_preproc_channels.tsv`), checked identical to the release. Completed binary privacy review across all 10 hydrated `.npy` files (11,020,806,832 bytes; 1,377,600,694 elements): raw NumPy v1.0 header inspection and `allow_pickle=False` loading verified pure IEEE-754 little-endian `float64` (`<f8`) 2-D numeric arrays with zero object, string, pickle, or trailing-byte payloads, zero NaN/Inf values, and bit-exact `float32` equivalence against the corresponding BrainVision `.eeg` recordings.
- NOT included: the release MAT files themselves. Their FieldTrip `cfg` fields (02_preproc, 04_proc) contain the original raw
  file names, which encode recording dates and times, and the authors' file-system paths; recording dates must not be stored in
  this copy. Also not included: 04_proc (authors' high-frequency activity = a feature, not a time series), the FreeSurfer
  colin27 template, the figure archive and the figure source-data spreadsheet. Behaviour (03_events bhv) is fully in events.tsv
  and the electrode table (05_recon elec) in channels.tsv / `the upstream MNI electrode release/`; get the original files from
  the Zenodo record.

## Review notes (Julien Gadonneix report, Oct 2026)

- Units are `n/a`. The release's `elec` files state V for all participants, but CP24, IR57, IR66, IR68 and IR74 hold values about
  1e6 larger than the other participants (i.e. on a µV-like scale), so one stated unit cannot hold for all files. Values are kept as
  released; check the scale per participant before pooling.

## Ethics

Institutional Review Boards of the University of California, Berkeley, University of California, Irvine, and California Institute of Technology; written informed consent (doi:10.1038/s41467-023-44248-1).

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Institutional Review Boards of the University of California, Berkeley, University of California, Irvine, and California Institute of Technology; written informed consent (doi:10.1038/s41467-023-44248-1).

## At a glance

- 10 participant(s); task(s): targettime (conversion is converted from upstream recordings).

## Directory layout

```text
README.md, CHANGES, LICENSE, dataset_description.json
participants.tsv, participants.json, .bidsignore
code/                         conversion script, helper, reports, and documentation
derivatives/neuralreport/     neural report derivative and report metadata
the upstream MNI electrode release/
                              sub-<ID>_electrodes_mni_release.tsv files
the upstream Zenodo archive (10.5281/zenodo.10023443)/<ID>/02_preproc/
                              retained float64 .npy arrays and source channel tables
sub-<ID>/ieeg/                one BrainVision SEEG recording and BIDS sidecars per subject
```
