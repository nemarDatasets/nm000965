[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000965-blue)](https://doi.org/10.82901/nemar.nm000965)

# fNIRS Audio & Visual Speech. Broad vs Restricted Regions of Interest

This raw BIDS-NIRS dataset contains all eight fNIRS recordings from the auditory-only and visual-only speech experiment by Shader and colleagues. Each adult contributed one continuous recording in one session. The task label `AudioVisualBroadVsRestricted` follows the OSF release. Broad and restricted regions of interest refer to the paper’s analyses of the same recordings.

## Source

Robert Luke and Maureen Shader. [fNIRS Audio & Visual Speech. Broad vs Restricted Regions of Interest](https://osf.io/u23rb). Dataset DOI [10.17605/osf.io/u23rb](https://doi.org/10.17605/osf.io/u23rb). The source is [OSF file xwerv, version 1](https://osf.io/download/xwerv/?version=1). The OSF record and this copy use CC-BY-4.0. See `LICENSE`.

Please also cite Maureen J. Shader, Robert Luke, Nathalie Gouailhardou and Colette M. McKay (2021). The use of broad vs restricted regions of interest in functional near-infrared spectroscopy for measuring cortical activation to auditory-only and visual-only speech. *Hearing Research*, 406, 108256. https://doi.org/10.1016/j.heares.2021.108256

## Scope and privacy

Nothing is retained under `sourcedata/` in this revision. The original ZIP, its extracted copy, manifests and all eight scan tables with acquisition times are excluded. The OSF link above identifies the source archive. The conversion scripts in `code/conversion/` cannot be run as they are: the main converter script, `convert.py`, is not part of this release. They are kept for reference.

The eight SNIRF files retain the original samples, relative time vectors, probe geometry and stimulus groups. Repacking replaced the measurement date and clock time with fixed placeholders (`1985-01-01` and `00:00:00`) and set SubjectID to the BIDS label. Birth dates are excluded. The participant table reports age in years, sex and handedness. No filtering or resampling was applied during conversion.

## Acquisition

The authors used a continuous-wave NIRx NIRScout. The released files contain 16 sources and 23 detector positions. The paper describes 16 detectors plus eight short-channel detectors. The optode tables follow the 23 detector positions stored in each probe. The 44 standard and eight short source–detector pairs each yield two intensity channels at 760 and 850 nm, giving 104 channels per recording. The channel tables retain the source units of volts. Sampling at 3.90625 Hz gives 4.405 hours across 61,948 time points.

## Events

Each event table contains 18 auditory-only speech blocks (Audio, 1), 18 visual-only speech blocks (Video, 3) and 10 control blocks (Control, 2). The tables assign 12.5 seconds to each block, for 368 events across eight runs. The upstream conversion configuration reverses codes 2 and 3 relative to the released tables. This copy preserves the tables’ labels and values. Marker 15 remains in the SNIRF stimulus groups only.

## Ethics

Shader et al. (2021) report the following in the participant methods.

> This study was approved by and conducted in accordance with the ethical standards of the Royal Victorian Eye and Ear Hospital human ethics committee, and all participants provided their written informed consent prior to testing.

## Derivatives

`derivatives/fnirs-montage/` contains optode and channel positions in template space. `derivatives/neuralreport/report.html` contains the quality report.

## Acquisition Parameters

Sampling frequency: 3.91 Hz.

## File Organization

This dataset follows the BIDS-NIRS layout:

- `dataset_description.json`, `participants.tsv`, `participants.json`, `LICENSE`, `README`, `CHANGES`: dataset-level metadata and documentation.
- `code/`: conversion scripts for reference (incomplete, see above), processing scripts and quality checks.
- `sub-*/ses-01/nirs/`: SNIRF recordings (`*_nirs.snirf`) with corresponding `*_channels.tsv`, `*_events.tsv`, `*_nirs.json`, and optode files.
- `derivatives/neuralreport/`: automated QC report.
