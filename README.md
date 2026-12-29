[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000657-blue)](https://doi.org/10.82901/nemar.nm000657)

# Functional Near-Infrared Spectroscopy Reveals Delayed Hemodynamic Changes in the Primary Motor Cortex During Fine Motor Tasks and Decreased Interhemispheric Connectivity in Parkinson's Disease Patients


[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1117%2F1.nph.11.2.025004-blue)](https://doi.org/10.1117/1.nph.11.2.025004)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) data from 20 patients with Parkinson’s disease and 20 age- and sex-matched healthy subjects without movement disorders. There are 3 folders, each corresponding to a different task: a 10-second finger-tapping task, a 2-minute walking task, and a 6-minute resting-state.


## Citation and contact

Guevara, Edgar, Rivas-Ruvalcaba, Francisco Javier, Kolosovas-Machuca, Eleazar Samuel, Ramírez-Elías, Miguel G., Díaz de Leon Zapata, Ramón, Ramirez-GarciaLuna, Jose Luis, Ildefonso Rodriguez-Leyva. "Functional Near-Infrared Spectroscopy Reveals Delayed Hemodynamic Changes in the Primary Motor Cortex During Fine Motor Tasks and Decreased Interhemispheric Connectivity in Parkinson's Disease Patients". https://zenodo.org/doi/10.5281/zenodo.11391054. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Repository: zenodo (zenodo:11391054)
- Dataset DOI: https://doi.org/10.5281/zenodo.11391054
- URL: https://zenodo.org/doi/10.5281/zenodo.11391054
- Creators (repository metadata): Guevara, Edgar; Rivas-Ruvalcaba, Francisco Javier; Kolosovas-Machuca, Eleazar Samuel; Ramírez-Elías, Miguel G.; Díaz de Leon Zapata, Ramón; Ramirez-GarciaLuna, Jose Luis; Ildefonso Rodriguez-Leyva
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1117/1.nph.11.2.025004 (Parkinson’s disease patients show delayed hemodynamic changes in primary motor cortex in fine motor tasks and decreased resting-state interhemispheric functional connectivity: a functional near-infrared spectroscopy study) [repository metadata (DOI in repository text)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: reviewed and approved by the Institutional Review Board (registration number 77-21).


## At a glance

- 40 participant(s); 120 SNIRF recording(s); task(s): fingertapping, restingstate, walking; device (sidecar): Artinis Brite MKII; sampling 25 Hz (103 recordings), 50 Hz (12 recordings), and 75 Hz (5 recordings) (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- Recordings converted: 120 of 120 selected (snirf files in the release); subjects: 40; total duration: 12.683 h.
- fNIRS recording files found by the census, by format: {'snirf': 92, 'added_from_listing': 28}. Only the snirf files were converted.
- 28 snirf files missing from the census inventory (same name and size as another file but different content) were found in the archive listing and converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'cfg': 3, 'xlsx': 2}. They stay available from the source repository.
- Not converted: three Homer3 processing-stream .cfg files (one per task folder), group_data.xlsx (per-subject table and channel long/short list) and group_stats.xlsx (group-level results). The 13 auxiliary channels (aux1-aux13) are kept inside each SNIRF file.
- Tasks (BIDS task labels): fingertapping, restingstate, walking.
- Wavelengths (census, nm): 757; 843.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 5280}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 40 converted subjects. Columns group come from the source participants.tsv or the recording file headers (40 subjects).
- group (PD/Control) is taken from the source folder layout; control subjects are relabelled p001-p020.
- The release file group_data.xlsx (not converted) holds a per-subject table (age, sex, dominant hand, height, weight, clinical scales) and a per-channel long/short-separation list.
- Census value, population: clinical: parkinson (source: metadata text).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate and MeasurementTime set to the fixed placeholders `1985-01-01` and `00:00:00` in all 120 files (neither the recording date nor the time of day is kept), and tags outside a technical allow-list (units, manufacturer, model, software version) dropped.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 120 of 120 converted files open with mne.io.read_raw_snirf (MNE-Python).

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 896 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 819 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Condition labels found by the census: L; R; W; F; S; C.

## Known gaps

- Sampling rate differs between files (25, 50 or 75 Hz), also between the tasks of one subject; each file keeps its own time vector.

## Source data, code and quality checks

- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 10 outlier recordings.

## Paper and verification

- Paper: Edgar Guevara (first author) (2024). Parkinson’s disease patients show delayed hemodynamic changes in primary motor cortex in fine motor tasks and decreased resting-state interhemispheric functional connectivity: a functional near-infrared spectroscopy study. Neurophotonics. https://doi.org/10.1117/1.nph.11.2.025004
- Association with this dataset: confirmed (data statement: data in Zenodo record 7966830 (ref. 69, same title as the deposit's Zenodo record 11391054, a later version) / deposit ReferencesAndLinks https://doi.org/10.5281/zenodo.11391054 and https://doi.org/10.1117/1.nph.11.2.025004; N: 20 PD patients and 20 matched controls / deposit 40 sub-* folders (group PD 20, Control 20), 120 snirf; task: finger tapping, 2-min walk, 6-min resting state / deposit TaskName fingertapping, walking, restingstate (40 each); device: Artinis Brite MKII, 757/843 nm, 25 Hz, 10 sources x 8 detectors, 20 long + 2 short channels / deposit atlas Artinis Brite; SamplingFrequency 25 (103 files), 50 (12), 75 (5); 10 sources, 8 detectors, 22 pairs; 757/843; authors: Edgar Guevara (first author), San Luis Potosi / deposit Authors: Guevara; Rivas-Ruvalcaba; Kolosovas-Machuca; Ramírez-Elías; Díaz de Leon Zapata; Ramirez-GarciaLuna; Rodriguez-Leyva).
- Agrees (6): device.wavelengths_nm (757, 843); device.sampling_rate_hz (25); placement.n_sources (10); placement.n_detectors (8); placement.digitized (yes); participants.n (40).
- Filled in from the paper (3): Manufacturer = Artinis in *_nirs.json (120 files) (doi:10.1117/1.nph.11.2.025004, page 3, paragraph 15); ManufacturersModelName = Brite MKII in *_nirs.json (120 files) (doi:10.1117/1.nph.11.2.025004, page 3, paragraph 15); EthicsApprovals = reviewed and approved by the Institutional Review Board (registration number 77-21) in dataset_description.json (doi:10.1117/1.nph.11.2.025004, page 3, paragraph 14).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (11): placement.sd_distance_mm (30); placement.holder (black neoprene head cap (54-60 cm sizes)); placement.regions (bilateral motor cortex, primary motor cortex); placement.digitizer (Polhemus Patriot); device.short_separation (yes); device.n_short (2); device.short_distance_mm (15); participants.age_mean (PD: 69.9; controls: 65.6); participants.age_sd (PD: 10.1; controls: 9.9); participants.age_unit (years); participants.population (patients: Parkinson's disease, adults (age- and sex-matched healthy controls)).
- Disagrees (1): placement.n_channels: deposit 22, paper 20. The data were kept; see Known issues.
- Ethics (paper): "reviewed and approved by the Institutional Review Board (registration number 77-21)" (doi:10.1117/1.nph.11.2.025004, page 3, paragraph 14); consent: "Before testing, all participants provided signed informed consent.".

## Known issues

- Paper/report check, placement.n_channels: the paper states 20 (doi:10.1117/1.nph.11.2.025004, page 3, paragraph 15); the deposited data show 22 (match note: 20 long (10 per hemisphere) + 2 short). The data were kept as released (raw data are the reference).
- Source-detector distances (OmniNIRS deposit check, 2026-11-12): the optode positions in the SNIRF files are the flat 2-D probe layout of the source files (see Optode positions); with their LengthUnit (mm) they give a source-detector distance of 3 mm in all 120 recordings. A modified Beer-Lambert conversion that takes the distance from these positions scales HbO/HbR by the ratio of the true to the stored distance (about 10 for optodes 30 mm apart): with the stored distances (MNE-Python 1.13: optical_density, then beer_lambert_law with ppf 6; 0.01 Hz high-pass) the median per-channel HbO SD is 234 µM in those recordings. Use the source-detector distance of the release or paper instead. Positions, units and signals are kept as released.

## Channel status

36 channel rows are marked `bad` in `*_channels.tsv`, because they carry no usable signal for at least half of the recording. The signals are unchanged.

- Constant value: `S3_D2` and `S6_D5` at both wavelengths and `S4_D4` and `S8_D5` at 757 nm in the three recordings of `sub-p007`; `S7_D5` at both wavelengths in the three recordings of `sub-p009`.
- Saturated: `S7_D5` and `S10_D8` at both wavelengths in the finger-tapping and resting-state recordings of `sub-p013`. In the walking recording they are normal.
- Almost no light and no heartbeat: `S9_D8` at 757 nm (resting state, walking) and `S4_D4` at 843 nm (finger tapping, walking) of `sub-p007`. In the third recording each shows a weak heartbeat and stays `good`, but is just as dark.

252 more channel rows in 48 recordings repeat the previous value in more than half of the samples, because the light is recorded in coarse steps. They stay `good`.

## Overlap, identical recordings and missing values (checked 2026-11-28)

40 of the 120 recordings (the finger-tapping and resting-state recordings of all 20 control participants) are identical to recordings in another dataset of the same study that is not public. `code/shared_recordings.tsv` lists the 40 recordings. Do not pool the two datasets as independent data.

Each recording contains 44 channels.

Single-letter task/condition labels (`L`, `R`, `W`, `F`, `S`, `C`) follow the upstream Zenodo release naming convention.
