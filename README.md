[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001642-blue)](https://doi.org/10.82901/nemar.nm001642)

# EEG Dataset for RSVP and P300 Speller Brain-Computer Interfaces

Raw EEG from the single-participant Figshare item, covering RSVP, P300 speller calibration and testing, and eyes-open/eyes-closed rest.

This item contains one MATLAB file, s04.mat; all 13 continuous signal arrays were converted to 32-channel BrainVision recordings at the deposited and acquisition rate of 512 Hz. The full study reports 55 participants, while this pinned item contains one person only; the other 54 participants are outside this item and are not included. The MATLAB container, questionnaire/keyboard response fields, letter-response text, and electrode-position arrays are not redistributed.

Labels follow the deposited structure: task-rsvp is RSVP, task-p300speller is the speller, acq-calibration corresponds to train and acq-test to test. task-eyesopen and task-eyesclosed are the two rest conditions. Run numbers follow source cell order within each condition. Source target markers are included as events; the authors’ analysis code defines code 1 as target and code 2 as nontarget. Event durations are zero because the marker vectors encode sample onsets. Source letter-sequence markers are omitted.

The source analysis code plots the unscaled arrays in microvolts; conversion preserves that scale in float32 BrainVision. No filtering, re-referencing, epoching or resampling was applied here. The paper describes CAR and filtering as analysis steps, not additional conversion steps. The acquisition reference is unspecified in the metadata.

Associated paper: https://doi.org/10.1038/s41597-022-01509-w. Units and event code provenance: https://github.com/Kyungho-Won/EEG-dataset-for-RSVP-P300-speller.

Source: https://doi.org/10.6084/m9.figshare.17701079.v1. License: CC0-1.0.

Ethics approval quoted from the associated paper: “The Institutional Review Board at Gwangju Institute of Science and Technology approved this experiment(20171106-HR-31–01–02).”
