# Overview
The goal of this wiki is to describe the wet resting state EEG (rsEEG) cleaning pipeline. Here we will keep track of the functions that were used to clean the data, the logic of their usage, the order of the pipeline and additional related information. We will also cite sources that inspired/justify the cleaning pipeline below. The cleaning script itself will be available directly on the ONR GitHub Repository to keep things organized. All coding will be done through MATLAB. The rsEEG cleaning pipeline will be identical for both eyes open and eyes closed wet rsEEG recordings. 

## Preprocessing Pipeline Summary
1. Import the raw EEG 
2. Butterworth Band pass filter 
3. Remove line noise
4. Reject bad channels
5. Apply robust detrending
6. Detect and interpolate temporally-local channel specific glitches
7. Robust rereferencing
8. Run ICA & removing artifact components (blinks and muscles)
9. Segment the data
10. Remove segments with excessive noise 
11. Save the clean EEG data
12. Generate a cleaning report


## Justification for the order above



## Overall goal of the cleaning pipeline



## Describing each step in detail

### Loading in the files
- The EEG files were recording through BrainVision Recorder, which creates three files for each separate recording (.eeg, .vmrk, .vhdr). We can use the `pop_loadbv()` function to read in the file into MATLAB through EEGLAB. This will create an EEG object that contains information about:
    - The number of channels
    - The length of the recording
    - A matrix of amplitude values for each channel and time point of the full recording (the EEG data)
    - The number and types of events (if any- does not apply for rsEEG)
    - Number of EEG segments
    - And much more

### Butterworth Pass Filter (1 - 80 Hz)
Here we see a threshold cut off EEG data with a frequency that is too high for us to care about. Information about frequencies higher than this threshold will be discarded. 





### Influential Resources
[Robust detrending, rereferencing, outlier detection, and inpainting for multichannel data](https://www.sciencedirect.com/science/article/pii/S1053811918300351) (2018; 183 citations)

    - 1. discard pathological channels for which there is no useful signal
    - 2. apply robust detrending to each channel
    - 3. detect and interpolate temporally-local channel specific glitches
    - 4. robust re-reference
    - 5. project out eye artifacts
    - 6. apply linear analysis techniques (ICA, CSP, etc.) to further isolate activity of interest

[Cleaning and processing resting-state EEG](https://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_cleaning/) (Not published)

    - 1. interpolate bad channels
    - 2. reject muscular and visual artifacts (either through ICA or manually)
    - 3. robust detrending
    - 4. robust rereferencing
    - 5. eye artifact removal with ICA
    - 6. remove 50 Hz line noise

[Demystifying signal processing techniques to extract resting-state EEG features for psychologists](https://journals.sagepub.com/doi/full/10.26599/BSA.2020.9050019) (2020; 52 citations)

    - 1. Re-referencing
    - 2. Filtering
    - 3. Extract data segments
    - 4. Removing bad segments and interpolating bad channels
    - 5. Removing EEG artifacts with independent component analysis (ICA) 

[Introducing RELAX (the Reduction of Electroencephalographic Artifacts): A fully automated preprocessing pipeline for cleaning EEG data - Part 1: Algorithm and Application to Oscillations](https://www.biorxiv.org/content/10.1101/2022.03.08.483548v1.full.pdf) (2022; 35 citations)

    - 1. Butterworth Filter
    - 2. Reject Bad Electrodes
    - 3. Reject Bad Time Periods
    - 4. Multiple Wiener Filtering (x3) to Clean Artifacts
    - 5. Wavelet Enhance Independent Component Analysis Applies to Artifact Component Detected by ICLabel
    - 6. Interpolate previously rejected electrodes, data segmented into epochs, reject epochs with max-min voltage values >60uV

