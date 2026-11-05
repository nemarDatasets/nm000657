# Review packet: zenodo_11391054

- cid: zenodo:11391054 | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 10.04 | census participants 20
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/zenodo_11391054/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/e51079b965/scripts/fnirs_bids (commit e51079b965)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/e51079b965/scripts/fnirs_bids/configs/zenodo_11391054.json

## Gate report
```json
{
 "id": "zenodo_11391054",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 2880,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 2512,
   "warning:JSON_KEY_RECOMMENDED": 361,
   "warning:EVENTS_TSV_MISSING": 7
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 120,
  "ok": 120,
  "data_exact": 120,
  "n_times_ok": 120,
  "time_equal": 120,
  "mne_ok": 120
 },
 "events": {
  "expected": 896,
  "tsv": 896,
  "src_stim_rows": 1715,
  "duplicate_rows": 819,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 560,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 560,
 "bytes": 800079359,
 "subjects": 40,
 "hours": 12.683,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 92, 'duplicates_by_fingerprint': 0, 'added_from_listing': 28, 'listing_copies': 0}; selected 120; ok 120; fail 0; subjects 40 (census measured unknown); hours 12.683; subject rules {'auto:folder': 120}
- errors: 0
- first and last recordings (of 120):
  - {"bids": "sub-p001/nirs/sub-p001_task-fingertapping_nirs.snirf", "n_times_src": 32821, "n_times_out": 32821, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 38, "events_tsv": 19, "events_from": "snirf_stim", "fs": 50.0, "duration_s": 656.42, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-p002/nirs/sub-p002_task-fingertapping_nirs.snirf", "n_times_src": 16301, "n_times_out": 16301, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 40, "events_tsv": 20, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 652.04, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-p003/nirs/sub-p003_task-fingertapping_nirs.snirf", "n_times_src": 59953, "n_times_out": 59953, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 40, "events_tsv": 20, "events_from": "snirf_stim", "fs": 75.0002, "duration_s": 799.371, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-PD19/nirs/sub-PD19_task-walking_nirs.snirf", "n_times_src": 4539, "n_times_out": 4539, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 1, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 181.56, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-PD20/nirs/sub-PD20_task-walking_nirs.snirf", "n_times_src": 3365, "n_times_out": 3365, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 2, "events_tsv": 1, "events_from": "snirf_stim", "fs": 25.0, "duration_s": 134.6, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
- aggregates over recordings: {'data_exact': 120, 'time_equal': 120, 'mne_ok': 120, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 120, 'events_from_snirf_stim': 120}

## Tree (top level + first subject; tree total 560 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-PD01
- sub-PD02
- sub-PD03
- sub-PD04
- sub-PD05
- sub-PD06
- sub-PD07
- sub-PD08
- sub-PD09
- sub-PD10
- sub-PD11
- sub-PD12
- sub-PD13
- sub-PD14
- sub-PD15
- sub-PD16
- sub-PD17
- sub-PD18
- sub-PD19
- sub-PD20

## dataset_description.json
```
{
  "Name": "Functional Near-Infrared Spectroscopy Reveals Delayed Hemodynamic Changes in the Primary Motor Cortex During Fine Motor Tasks and Decreased Interhemispheric Connectivity in Parkinson's Disease Patient",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Guevara, Edgar",
    "Rivas-Ruvalcaba, Francisco Javier",
    "Kolosovas-Machuca, Eleazar Samuel",
    "Ramírez-Elías, Miguel G.",
    "Díaz de Leon Zapata, Ramón",
    "Ramirez-GarciaLuna, Jose Luis",
    "Ildefonso Rodriguez-Leyva"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5281/zenodo.11391054",
    "https://zenodo.org/doi/10.5281/zenodo.11391054",
    "https://doi.org/10.1117/1.nph.11.2.025004"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "e51079b965",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5281/zenodo.11391054",
      "URL": "https://zenodo.org/doi/10.5281/zenodo.11391054"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1117/1.nph.11.2.025004)."
}

```
## participants.tsv
```
participant_id	group
sub-PD01	PD
sub-PD02	PD
sub-PD03	PD
sub-PD04	PD
sub-PD05	PD
sub-PD06	PD
sub-PD07	PD
sub-PD08	PD
sub-PD09	PD
sub-PD10	PD
sub-PD11	PD
sub-PD12	PD
sub-PD13	PD
sub-PD14	PD
sub-PD15	PD
sub-PD16	PD
sub-PD17	PD
sub-PD18	PD
sub-PD19	PD
sub-PD20	PD
sub-p001	Control
sub-p002	Control
sub-p003	Control
sub-p004	Control
sub-p005	Control
sub-p006	Control
sub-p007	Control
sub-p008	Control
sub-p009	Control
sub-p010	Control
sub-p011	Control
sub-p012	Control
sub-p013	Control
sub-p014	Control
sub-p015	Control
sub-p016	Control
sub-p017	Control
sub-p018	Control
sub-p019	Control
sub-p020	Control

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "group": {
    "Description": "Group as given in the source"
  }
}

```
## README
```
# Functional Near-Infrared Spectroscopy Reveals Delayed Hemodynamic Changes in the Primary Motor Cortex During Fine Motor Tasks and Decreased Interhemispheric Connectivity in Parkinson's Disease Patient

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) data from 20 patients with Parkinson’s disease and 20 age- and sex-matched healthy subjects without movement disorders. There are 3 folders, each corresponding to a different task: a 10-second finger-tapping task, a 2-minute [...]

## Source

- Repository: zenodo (zenodo:11391054)
- Dataset DOI: https://doi.org/10.5281/zenodo.11391054
- URL: https://zenodo.org/doi/10.5281/zenodo.11391054
- Creators (repository metadata): Guevara, Edgar; Rivas-Ruvalcaba, Francisco Javier; Kolosovas-Machuca, Eleazar Samuel; Ramírez-Elías, Miguel G.; Díaz de Leon Zapata, Ramón; Ramirez-GarciaLuna, Jose Luis; Ildefonso Rodriguez-Leyva
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1117/1.nph.11.2.025004 (Parkinson’s disease patients show delayed hemodynamic changes in primary motor cortex in fine motor tasks and decreased resting-state interhemispheric functional connectivity: a functional near-infrared spectroscopy study) [repository metadata (DOI in repository text)]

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

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 120 of 120 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 896 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 819 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Condition labels found by the census: L; R; W; F; S; C.

## Known gaps

- Sampling rate differs between files (25, 50 or 75 Hz), also between the tasks of one subject; each file keeps its own time vector..


```
## sample sub-PD01/nirs/sub-PD01_task-fingertapping_nirs.json
```
{
  "TaskName": "fingertapping",
  "SamplingFrequency": 50.0,
  "NIRSChannelCount": 44,
  "NIRSSourceOptodeCount": 10,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 655.5,
  "RecordingType": "continuous"
}

```
## sample sub-PD01/nirs/sub-PD01_task-fingertapping_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 757	NIRSCWAMPLITUDE	S1	D1	757.0	n/a	good
S3_D1 757	NIRSCWAMPLITUDE	S3	D1	757.0	n/a	good
S2_D1 757	NIRSCWAMPLITUDE	S2	D1	757.0	n/a	good
S1_D2 757	NIRSCWAMPLITUDE	S1	D2	757.0	n/a	good
S3_D2 757	NIRSCWAMPLITUDE	S3	D2	757.0	n/a	good
S4_D2 757	NIRSCWAMPLITUDE	S4	D2	757.0	n/a	good
S4_D3 757	NIRSCWAMPLITUDE	S4	D3	757.0	n/a	good
S5_D3 757	NIRSCWAMPLITUDE	S5	D3	757.0	n/a	good
S3_D4 757	NIRSCWAMPLITUDE	S3	D4	757.0	n/a	good
S4_D4 757	NIRSCWAMPLITUDE	S4	D4	757.0	n/a	good
S5_D4 757	NIRSCWAMPLITUDE	S5	D4	757.0	n/a	good
S8_D5 757	NIRSCWAMPLITUDE	S8	D5	757.0	n/a	good
S6_D5 757	NIRSCWAMPLITUDE	S6	D5	757.0	n/a	good
S7_D5 757	NIRSCWAMPLITUDE	S7	D5	757.0	n/a	good
S9_D6 757	NIRSCWAMPLITUDE	S9	D6	757.0	n/a	good
S8_D6 757	NIRSCWAMPLITUDE	S8	D6	757.0	n/a	good
S6_D6 757	NIRSCWAMPLITUDE	S6	D6	757.0	n/a	good
S10_D7 757	NIRSCWAMPLITUDE	S10	D7	757.0	n/a	good
S9_D7 757	NIRSCWAMPLITUDE	S9	D7	757.0	n/a	good
S8_D7 757	NIRSCWAMPLITUDE	S8	D7	757.0	n/a	good
S10_D8 757	NIRSCWAMPLITUDE	S10	D8	757.0	n/a	good
S9_D8 757	NIRSCWAMPLITUDE	S9	D8	757.0	n/a	good
S1_D1 843	NIRSCWAMPLITUDE	S1	D1	843.0	n/a	good
S3_D1 843	NIRSCWAMPLITUDE	S3	D1	843.0	n/a	good
S2_D1 843	NIRSCWAMPLITUDE	S2	D1	843.0	n/a	good
S1_D2 843	NIRSCWAMPLITUDE	S1	D2	843.0	n/a	good
S3_D2 843	NIRSCWAMPLITUDE	S3	D2	843.0	n/a	good
S4_D2 843	NIRSCWAMPLITUDE	S4	D2	843.0	n/a	good
S4_D3 843	NIRSCWAMPLITUDE	S4	D3	843.0	n/a	good
S5_D3 843	NIRSCWAMPLITUDE	S5	D3	843.0	n/a	good
S3_D4 843	NIRSCWAMPLITUDE	S3
```
## sample sub-PD01/nirs/sub-PD01_task-fingertapping_events.tsv
```
onset	duration	trial_type	value
39.54	10.0	L	1.0
71.96	10.0	R	1.0
104.28	10.0	R	1.0
135.3	10.0	L	1.0
165.52	10.0	R	1.0
199.92	10.0	L	1.0
232.22	10.0	R	1.0
263.62	10.0	R	1.0
295.96	10.0	R	1.0
326.14	10.0	L	1.0
361.44	10.0	R	1.0
396.74	10.0	L	1.0
429.1	10.0	R	1.0
461.2	10.0	L	1.0
491.0	10.0	L	1.0
522.4	10.0	R	1.0
555.48	10.0	L	1.0
589.78	10.0	R	1.0
622.38	10.0	L	1.0

```
## sample sub-PD01/nirs/sub-PD01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	0.0	3.0	n/a	n/a	n/a	n/a
S2	source	-0.9999	0.0	n/a	n/a	n/a	n/a
S3	source	3.0	0.0	n/a	n/a	n/a	n/a
S4	source	6.0	3.0	n/a	n/a	n/a	n/a
S5	source	9.0	0.0	n/a	n/a	n/a	n/a
S6	source	9.0	-3.0	n/a	n/a	n/a	n/a
S7	source	9.9999	-6.0	n/a	n/a	n/a	n/a
S8	source	6.0	-6.0	n/a	n/a	n/a	n/a
S9	source	3.0	-3.0	n/a	n/a	n/a	n/a
S10	source	0.0	-6.0	n/a	n/a	n/a	n/a
D1	detector	0.0	0.0	n/a	n/a	n/a	n/a
D2	detector	3.0	3.0	n/a	n/a	n/a	n/a
D3	detector	9.0	3.0	n/a	n/a	n/a	n/a
D4	detector	6.0	0.0	n/a	n/a	n/a	n/a
D5	detector	9.0	-6.0	n/a	n/a	n/a	n/a
D6	detector	6.0	-3.0	n/a	n/a	n/a	n/a
D7	detector	3.0	-6.0	n/a	n/a	n/a	n/a
D8	detector	0.0	-3.0	n/a	n/a	n/a	n/a

```
## sample sub-PD01/nirs/sub-PD01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
