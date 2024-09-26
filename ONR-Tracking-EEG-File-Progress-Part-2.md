This is code is part of the same script as in Part 1 : [ONR Tracking EEG File Progress Part 1](https://github.com/Private-Projects237/ONR/wiki/ONR-Tracking-EEG-File-Progress-Part-1), however it is present at the second half of the R code. It basically restarts the code with the file names that are ready to be preprocessed instead of the file names from the starting point `EEG_DATA_PILOT`. The reasoning for this is that files get renamed in the scripts leading up to this one. Specifically, it is for files that were merged together. A new `_MERGED.set` file is created and the original parts of the recordings get 'discarded'. 


The goal of this script it to explain the process of files for the following steps:
- Preprocessing (filtering, re-referencing, channel interpolation, etc.)
- ICA
- Eye and muscle component removal


Additionally the output also gives information about
- number of channels interpolated and components removed
- number of correct Go and No-Go trials
- number of surviving Go and No-Go trials
- If the recording survived segmentation rejection (at least 30 Go trials and at least 20 No-Go trials)


## Part 1: Loading in Pilot file names