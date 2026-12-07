[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001196-blue)](https://doi.org/10.82901/nemar.nm001196)

# MPD-DF: Multimodal Phenotyping Dataset of Driving Fatigue -- The Raw Dataset and Questionnaire Information

## What this dataset is

This dataset is a BIDS conversion of the raw recordings of the Multimodal Phenotyping Dataset of Driving Fatigue (MPD-DF). Fifty participants each performed one standardized 2-hour simulated driving task while two devices recorded at the same time: a 32-channel EEG amplifier (LiveAmp, Brain Products) and a polysomnography (PSG) system (Grael 4K PSG, Compumedics Neuroscan) that recorded one ECG channel, two EOG channels and thoracic respiratory effort. A physician annotated each participant's fatigue level from the EEG in 30-second segments, and these annotations are provided as events. The upstream record describes the data as follows (abstract of version 2 of the record, verbatim):

> Driving fatigue analysis using multimodal physiological signals has gained significant attention in human factor engineering. We established a publicly available Multimodal Phenotyping Dataset of Driving Fatigue (MPD-DF) from 50 participants using a standardized 2-hour driving simulation. This meticulously curated dataset incorporated multidimensional subjective and objective metrics for fatigue assessment, including multimodal physiological recordings (32-channel electroencephalogram, single-lead electrocardiogram, dual-channel electrooculogram, and thoracic respiratory effort signals). The supplementary metadata encompassed fatigue-associated questionnaire assessment results along with fatigue level annotations by an expert physician. The validity of the dataset was rigorously verified through multiple dimensions: (1) efficacy of fatigue induction, (2) statistical analysis of questionnaire results, (3) evaluation of signal quality, and (4) correlation between physiological signals and fatigue levels. This systematically validated dataset supports fatigue-related algorithm development, cross-dataset model validation, and investigation of fatigue mechanisms, thereby providing essential resources for transportation safety research.

## Source and version

- Upstream record: "MPD-DF: Multimodal Phenotyping Dataset of Driving Fatigue -- The Raw Dataset and Questionnaire Information", Figshare article 28455737, version 2, DOI 10.6084/m9.figshare.28455737.v2, https://figshare.com/articles/dataset/MPD-DF_Multimodal_Phenotyping_Dataset_of_Driving_Fatigue_--_The_Raw_Dataset_and_Questionnaire_Information/28455737/2. The authors listed in dataset_description.json are the creators of that record.
- This deposit converts version 2 of the record only. The upstream record's version number, DOI and URL are the same in dataset_description.json (SourceDatasets), in this README and in CHANGES.
- Associated publication: Li J. et al., "Multimodal Phenotyping Dataset of Driving Fatigue", Scientific Data 13, 289 (2026), https://doi.org/10.1038/s41597-026-06634-4. The paper also describes a separate preprocessed version of the data (MATLAB files); that version is not part of this record and not part of this deposit.

## What is in the tree

- 50 participants, sub-01 to sub-50. The number equals the 50 participants of the record and of the paper, which reports 35 females and 15 males; participants.tsv lists 35 females and 15 males. The participant number is the sequence number in the upstream file names (MPDDF_raw_NN_*).
- 100 EDF recordings in the eeg/ folders: two per participant, 50 with the entity acq-eeg and 50 with acq-psg, each with a channels.tsv and a JSON sidecar. Every recording also has an events.tsv with the physician annotation (1144 rows in the acq-eeg files and 1144 rows in the acq-psg files).
- There are no session or run entities. The upstream record has one recording per device and participant, and the two devices recorded the same drive.

## Label key

- task-simulateddriving: the paper's "standardized 2-hour simulated driving task" (TaskName SimulatedDriving; the description is in each sidecar). The upstream file names contain no task name, only the dataset acronym "MPDDF", which is not used as a label.
- acq-eeg: the upstream file MPDDF_raw_NN_EEG.edf (upstream folder EEG): 32 EEG channels at 500 Hz recorded with the LiveAmp.
- acq-psg: the upstream file MPDDF_raw_NN_PSG.edf (upstream folder PSG): two EOG channels at 256 Hz, one ECG channel at 1024 Hz and one respiratory-effort channel at 32 Hz recorded with the Grael 4K PSG. It is not a second run: it is the second device recording the same drive at the same time. The paper states that both acquisition programs ran on the same computer, so the timestamps of the two devices come from one clock.

## Recording time

The two files of a participant cover the same drive, so adding their durations counts that time twice. The summed duration of all 100 files is 208.10 h (103.58 h of EEG files and 104.52 h of PSG files). The distinct recorded time, counting for each participant the time spanned by the two devices together, is 104.64 h. Both figures were computed from the start times and durations in the upstream EDF headers; for all 100 files the number of data records in the header agrees with the file size. EEG recordings last 5376 to 8117 seconds and PSG recordings 7202 to 8851 seconds. The paper states that the experiment of participant 42 ended early because of equipment issues; the EEG recording of sub-42 lasts 5376 s, while its PSG recording started 1181 s before the EEG and lasts 8851 s.

## Events

Each acq-eeg recording has an events.tsv built from the participant's upstream annotation file (MPDDF_raw_NN_Annotation.txt), which holds one line per label with a clock time, a 30-second segment number and the physician's label. The files hold 1144 label lines in total: 477 Wakefulness (label 0), 499 Fatigue1 (label 1), 133 Fatigue2 (label 2), 23 Fatigue3 (label 3), 1 Fatigue4 (label 4), 9 Severe Artifacts and 2 Signal Abnormality. The label names and descriptions in task-simulateddriving_events.json are those of the paper; the paper lists labels 3 and 4 together as characteristic of non-rapid eye movement sleep stage 1 or 2 without saying which label is which stage, and the JSON says so. The column value holds the label exactly as it is written in the upstream file, and segment_index holds the upstream segment number. The onset is the clock time of the line minus the start clock time of the EEG EDF header in the upstream record, in seconds; the duration is the time to the next line, and for the last line the time to the end of the EEG recording, which is how the paper's usage notes and the upstream DataAlign.py treat the last annotation. The first label starts 0 or 1 s after the EEG start. The annotations belong to the acq-eeg recordings because the paper says the annotation start aligns with the EEG start. The acq-psg events.tsv files carry the same labels on the PSG time axis: the onset is the acq-eeg onset minus StartOffsetFromEEGRecordingSeconds (a field of the acq-psg sidecar, the PSG start clock time minus the EEG start clock time in whole seconds, between -1181 and 21 s), cut to the extent of the PSG recording, so that a label starting before the PSG start begins at 0, a label ending after the PSG end ends there and a label wholly outside the PSG recording is dropped. This relies on the paper's statement that the clocks of the two devices are the same. The EDF files themselves contain no event markers.

## Channels, units and filters

- EEG: 32 channels named by their 10-10 positions, type EEG, unit uV. The physical-dimension field of the EEG headers holds a micro sign in a Chinese multi-byte encoding. The header has no filter entries and the paper reports no acquisition filter for the LiveAmp, so SoftwareFilters and HardwareFilters are n/a. The paper's 0.3-35 Hz band-pass and 49-51 Hz notch filter are described as steps its authors applied in EEGLAB for the annotation and figures; the record's raw EEG files carry no filter entry. The mains frequency is given as 50 Hz, the value in the PSG filter fields.
- PSG: E1-M2 and E2-M2 are typed EOG (the header transducer field says EOG; the paper calls them the EOG of the left and right eyes), unit mV; ECG is typed ECG, unit mV; Thor is typed RESP (thoracic belt respiratory effort), unit V. Units and sampling rates are those of the header. The EDF prefiltering field of each PSG channel holds the filters of the acquisition system, which are copied to the sidecars and to the low_cutoff, high_cutoff and notch columns of channels.tsv: E1-M2 and E2-M2 0.3 Hz high-pass, 35 Hz low-pass, 50 Hz notch; ECG 0.3 Hz high-pass, 70 Hz low-pass, 50 Hz notch; Thor 0.1 Hz high-pass, 15 Hz low-pass, 50 Hz notch. The sidecar value SamplingFrequency of the PSG file (1024) is the highest of its channels; channels.tsv lists the rate of each channel.
- The paper's Fig. 4 labels a reference and a ground electrode on the forehead but does not say which device they belong to, so EEGReference and EEGGround are n/a.
- No channel is marked bad. Every channel of all 100 recordings was checked for a constant signal (all data records of the PSG files, every seventh data record of the EEG files) and none was found; the lowest number of distinct sample values in any channel was 291.

## What was converted and what the conversion changed

The 100 EDF files are the upstream raw EDF files. The sample data are copied unchanged: no filtering, resampling, re-referencing or channel removal was done, the EEG is stored at its acquisition rate of 500 Hz, and the only filters present are the PSG acquisition filters listed above. In every file only the identification fields of the EDF header were changed: the patient and recording fields were replaced by placeholders, the recording start date was set to 01.01.85 and the start time to 00.00.00. The acquisition date and clock time of the sessions are therefore not in the files; the sidecar value StartOffsetFromEEGRecordingSeconds and the event onsets were computed from the upstream header clock times before they were blanked. The files are named for BIDS; the sidecars, channels.tsv, events and participants files are new.

## Participants file

participants.tsv lists sex, age, height, weight, body mass index, sleep chronotype from the Morningness-Eveningness Questionnaire and sleep quality from the Pittsburgh Sleep Quality Index for each participant. The values were copied from the upstream file "Questionnaire information.xlsx", whose first column is, as the paper states, the participant sequence number. Ages range from 23 to 59 years.

## What was left out

The record has 151 files: 100 EDF recordings, 50 annotation text files and 1 questionnaire workbook. All EDF files are deposited. The annotation text files and the workbook are not deposited as files because they are not recordings; their content is in the events files and in participants.tsv. Face video was recorded but, according to the paper, was not released.

## Ethics

This study was approved by the Fudan University Ethics Committee (approval number: FE23156I).

This sentence is quoted from the Ethics statement in the Methods section of the associated publication (https://doi.org/10.1038/s41597-026-06634-4); it is also the value of EthicsApprovals in dataset_description.json.

## Licence

The licence is CC-BY-4.0. The Figshare record API leaves its licence field empty; the licence is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.28455737.v2 (Creative Commons Attribution 4.0 International), and the paper states that all datasets are released under CC BY 4.0.

## Citation

Jiayi Li, Cong Fu, Jinbu Tang, Ligang Zhou, Hao Chen, Wei Zhou, Chen Chen, Jingchun Luo. "MPD-DF: Multimodal Phenotyping Dataset of Driving Fatigue -- The Raw Dataset and Questionnaire Information". figshare, version 2. https://doi.org/10.6084/m9.figshare.28455737.v2. Please also cite the associated publication, https://doi.org/10.1038/s41597-026-06634-4.
