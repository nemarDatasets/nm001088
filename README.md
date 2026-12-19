[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001088-blue)](https://doi.org/10.82901/nemar.nm001088)

# Open data: The early but not the late neural correlate of auditory awareness reflects lateralized experiences

## What this dataset is

BIDS (`derivative`, upstream-downsampled from 1024 Hz to 256.0 Hz) EEG dataset: Open data: The early but not the late neural correlate of auditory awareness reflects lateralized experiences. This deposit contains 28 participant(s); 28 EEG recording(s); task(s): LRClick. Source record: https://su.figshare.com/articles/dataset/Open_data_The_early_but_not_the_late_neural_correlate_of_auditory_awareness_reflects_lateralized_experiences/13067018/1.
﻿References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

## Citation and contact

Wiens, Stefan, Eklund, Rasmus, Gerdfeldter, Billy. "Open data: The early but not the late neural correlate of auditory awareness reflects lateralized experiences". https://su.figshare.com/articles/dataset/Open_data_The_early_but_not_the_late_neural_correlate_of_auditory_awareness_reflects_lateralized_experiences/13067018/1.

## Conversion

Converted from the authors' Figshare release `AAN_LRclick_bids_EEG.zip` (`10.17045/sthlmuni.13067018.v1`, v1). Per the Figshare metadata (`AAN_LRclick_README_figshare.txt`) and Eklund, Gerdfeldter, & Wiens (2021, *Neuropsychologia* 158:107910), the original EEG recordings were acquired with a **BioSemi ActiveTwo** system at **1024 Hz**, and the authors downsampled the continuous recordings to **256 Hz** and exported them to BrainVision (`.eeg`/`.vhdr`/`.vmrk`) format in `AAN_LRclick_bids_EEG.zip` (referred to in Figshare as *"the downsampled data in bids format"*). Accordingly, `DatasetType` is set to `derivative`, `*_eeg.json` sidecars record `Manufacturer="BioSemi"`, `ManufacturersModelName="ActiveTwo"`, and `SamplingFrequency=256.0` Hz, and `GeneratedBy` documents this inherited upstream 1024 Hz -> 256 Hz downsampling and BIDS conversion (no additional ICA, epoching, or 1–30 Hz bandpass from `preprocess.py` has been applied to these continuous BrainVision files).

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics exemption, quoted exactly from section 2.1 (Participants) of Eklund et al. (2021), doi:10.1016/j.neuropsychologia.2021.107910: "Ethical review and approval were not required for the study on human participants in accordance with local law and institutional requirements." The same quotation is recorded in dataset_description.json.

## At a glance

- 28 participant(s); 28 EEG recording(s); task(s): LRClick; device (sidecar): BioSemi ActiveTwo (acquired at 1024 Hz, upstream-downsampled to 256.0 Hz).

## Converted scope and source version

This copy contains the 28 continuous BrainVision EEG recordings from the version-1 archive `AAN_LRclick_bids_EEG.zip`, with BIDS sidecars and a separate automated summary in `derivatives/neuralreport/`. The source README states that 28 volunteers were recorded; the paper excluded two from its analyses, while this deposit retains all 28 shared recordings. The task label `LRClick` is retained from the upstream BIDS filenames and denotes the left/right auditory-click task.

The seven-file Figshare release contains one converted EEG archive and six omitted files: `AAN_LRclick_supplementary.pdf` (supplementary document), `AAN_LRclick_README_figshare.txt` (source documentation, cited rather than mirrored), `AAN_LRclick_experiment_scripts.zip` (experiment scripts), `AAN_LRclick_behavior_log.zip` (separate behavioral logs), `AAN_LRclick_EEG_scripts.zip` (analysis scripts), and `AAN_LRclick_results.zip` (analysis results). These ancillary files are outside this continuous-EEG conversion and remain at the pinned source. The original EEG ZIP container is also omitted; its 28 BrainVision recordings and BIDS metadata are included in extracted form. The upstream EEG has already been downsampled from 1024 Hz to 256 Hz; it is therefore described as a derivative. The original release remains available at https://doi.org/10.17045/sthlmuni.13067018.v1 under CC BY 4.0.

## Channel calibration

Each BrainVision header declares 66 channels with 0.1 µV resolution. The deposited channel tables use µV to match those source header units; the inherited table label V was corrected without rescaling or changing recording samples. The 65 EEG channels include 64 scalp channels and the nose channel (used as reference in the paper’s later analyses); the remaining channel is EOG.
