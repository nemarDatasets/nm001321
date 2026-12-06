[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001321-blue)](https://doi.org/10.82901/nemar.nm001321)

# EEG dataset for the paper "Inharmonicity enhances brain signals of attentional capture and auditory stream segregation"

## Dataset overview

Raw continuous 33-channel BrainVision recordings (`DatasetType: "raw"`, `30` scalp/mastoid EEG + `2` EOG + `1` ECG channels, native 16-bit integer `.vhdr/.vmrk/.eeg`) from all `37` recruited human participants (`38` recordings) performing a passive auditory roving oddball paradigm (`task-rovingoddball`) with harmonic, constant-jitter inharmonic, and changing-jitter inharmonic complex tones while watching a silent movie at the Center for Functionally Integrative Neuroscience, Aarhus University:

- Upstream Zenodo release: Krzysztof Basiński, https://doi.org/10.5281/zenodo.17086849 (`CC-BY-4.0`)
- Companion article: Basiński, Celma-Miralles, Quiroga-Martinez, & Vuust (2025), *Communications Biology* 8:1584, https://doi.org/10.1038/s42003-025-08999-5

Total duration across all 38 BrainVision recordings is `25.03 hours` (`25.028128 h`) measured directly from the headers.

## Task label and `XYZ` stimulus trigger key

- `task-rovingoddball`: Passive roving oddball sequences of harmonic (`Y=1`), constant-jitter inharmonic (`Y=2`), and changing-jitter inharmonic (`Y=3`) complex tones (`sub-0020` has two split recording files `run-01` and `run-02`).
- Stimulus markers `S XYZ` in `*_events.tsv` and root `events.json` follow the three-digit upstream code `XYZ`: `X` = deviance (`0` standard, `1` deviant F0 change), `Y` = condition (`1` harmonic, `2` inharmonic, `3` changing), and `Z` = fundamental frequency index (`F0 = 50 * Z Hz`).

## Participant count and omitted derived file (`sourcedata/README`)

All 37 recruited EEG participants in Basiński et al. (2025) and Zenodo 17086849 are present as sub-0001..sub-0037 (38 recordings total because sub-0020 has run-01 and run-02; the paper excluded 2 of the 37 from final group ERP statistics due to audio equipment failure and >60% autoreject epoch rejection, yielding N=35 analyzed). Companion file `all.p` (`228.8 MB` Python pickle of averaged MNE `Evoked` objects) and macOS `.DS_Store` / `._*` resource-fork files are omitted.

## Acquisition and channel configuration

Signals were recorded in BrainVision Recorder (`V. 1.24.0001`, `50 Hz` Denmark mains, `10 s` hardware time constant = `0.016 Hz` high-pass, `SoftwareFilters: "n/a"`; `sub-0001` pilot recorded at `5000.0 Hz` with `1000.0 Hz` hardware low-pass, and `sub-0002`..`sub-0037` recorded at `1000.0 Hz` where `high_cutoff` is set to `'n/a'` in `*_channels.tsv` because the amplifier's `1000 Hz` analog bound exceeds `500 Hz` Nyquist). Channels comprise `30` EEG (`Fp1..O3` including mastoids `M1`/`M2` in `sub-0001` and `MastL`/`MastR` in `sub-0002`..`sub-0037`), `2` EOG (`CanEye`, `LowEye`), and `1` ECG (`Heart`). All `.eeg` binaries are preserved bit-for-bit, with `New Segment` calendar timestamps removed from `.vmrk`.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.17086849`).
- Ethics approval (from Basiński et al., 2025, https://doi.org/10.1038/s42003-025-08999-5, Methods -> Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "All participants received monetary compensation for their participation and signed an informed consent form. The study was approved by the department's Institutional Review Board at Aarhus University (reference number DNC-IRB-2022-009) and followed the Declaration of Helsinki."
