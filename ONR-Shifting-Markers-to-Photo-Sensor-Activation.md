# Overview

We will be using the excel sheet created from [ONR Marker and Photo Sensory Activation Latency Discrepancies and Interpolation](https://github.com/Private-Projects237/ONR/wiki/ONR-Marker-and-Photo-Sensory-Activation-Latency-Discrepancies-and-Interpolation) to shift the markers over for each EEG file. These files will then be saved in a separate directory that will be used for EEG cleaning.

This script is broken down into the following three parts:

- Part 1: Loading the Marker Master Report excel sheet
- Part 2: Removing EEG files whose markers have already been shifted
- Part 3: Shifting markers and saving the EEG data

## Part 1: Loading the Marker Master Report excel sheet

```
% Load in EEGLAB
cd('C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0')
eeglab

% Set the working directory
cd('M:\EEG_XDFs_Copy_2')

% Specify the filename
filename = '0_EEG_DATA_WITH_MARKERS_MASTER_REPORT.xlsx';

% Read the data from the Excel file
data = readtable(filename);
```


## Part 2: Remove EEG files whose markers have been shifted

```
% Already processed EEG files
cd('M:\EEG_XDFs_Copy_2\0_EEG_DATA_WITH_MARKERS')

files = dir();

% Create a for loop that keeps only real files present from the folder
AllFileNames = {};
for i = 1:length(files)
    if files(i).isdir == 0 % check if the file is not a directory
        AllFileNames{end+1} = files(i).name;
    end
end

%Use the startsWith function to find the location of where the .eeg files
eegIndx = endsWith(AllFileNames, '.set');

%Use the location of the .eeg files to extract them and save only them
Processed_eegFiles = AllFileNames(eegIndx);


% Deleting rows that have already been processed
rowsToDelete = ismember(data.EEGFiles, Processed_eegFiles);

% Delete the rows
data(rowsToDelete, :) = [];
```


## Part 3: Shift the markers over and save the EEG files


```
% Save the EEG files as an object
EEGFiles = data.EEGFiles;

% Save the median latency difference in seconds as an object
Median_latency_difference_sec = data.MedianLatencyDifference_sec_;


for ii = 1:length(EEGFiles)

    Current_File = EEGFiles{ii}

    % Load in the file
    EEG = pop_loadset('filename',Current_File, ...
        'filepath','M:\\EEG_XDFs_Copy\\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\\');
    
    % Convert the median latency sec into sec * sr
    Median_latency_difference = Median_latency_difference_sec(ii) * EEG.srate;
    
    numMarkers = length(EEG.event);
        
    % Iterate over each marker to change the latency
    for i = 1:numMarkers
        EEG.event(i).latency= EEG.event(i).latency + Median_latency_difference;
    end
    
    % Save the data
    File_Name = strrep(Current_File, '.set', '');
    EEG = pop_saveset( EEG, 'filename',File_Name,'filepath','M:\\EEG_XDFs_Copy_2\\0_EEG_DATA_WITH_MARKERS\\');
     
end
```
