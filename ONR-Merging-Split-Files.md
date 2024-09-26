# Overview

Before we can start to clean the EEG files, we need to identify any files that are broken down into two or more parts. These files will then be merged together to create a new comprehensive file. These files will be from the `0_EEG_WITH_RENAMED_MARKERS` directory. The idea is to merge them now before we start the EEG cleaning process. The code to do this is broken down into four parts:

- Part 1: Setting the input and save directories
- Part 2: Loading in all the file names from the `WITH_RENAMED_MARKERS` directory
- Part 3: Identify files that have '_2'
- Part 4: Merge these files and save them in the `TWO_OR_MORE_MERGES` directory


## Part 1: Set the input and save directories

```
% Set the directory pathway
input_filepath = 'M:\\EEG_XDFs_Copy_2\\0_EEG_DATA_WITH_RENAMED_MARKERS\\';

% Set the directory to save the merged files
save_pathway = 'M:\EEG_XDFs_Copy_2\0_EEG_DATA_WITH_TWO_OR_MORE_MERGES';
```

## Part 2: Load all file names from RENAMED_MARKERS directory

```
% Load in the files in that directory
files = dir(input_filepath);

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
eegFiles = AllFileNames(eegIndx);
```


## Part 3: Identify which recordings have a '_2'

- As of right now, this code only works with recordings that have '_2'. This code will not work with any files that have '_3'.

```
% Identify which IDs have a '_2'
Second_Recordings = eegFiles(contains(eegFiles, '_2'));

% Extract the ID and day
Second_Recording_ID = extractBetween(Second_Recordings, 1, 8);

% Extra ID two
Need_Merging_Recordings = eegFiles(contains(eegFiles, Second_Recording_ID));
```


## Part 4: Merge and save files

- Will save all merged files in the `TWO_OR_MORE_MERGES` directory. These files will be labeled as '_MERGED.set'

```
% Create a for loop to merge these files (only works with _2)
for ii = 1:length(Need_Merging_Recordings)/2


    % Load the first EEG part
    EEG1 = pop_loadset('filename',Need_Merging_Recordings{2*ii-1}, ...
        'filepath',input_filepath);

    % Load the second EEG part
    EEG2 = pop_loadset('filename',Need_Merging_Recordings{2*ii}, ...
        'filepath',input_filepath);
    
    % Merge them together
    EEG = pop_mergeset(EEG1, EEG2);

    % Saving the EEG data
    Current_FileName = EEG.filename(1:end-4);
    Save_FileName = [Current_FileName '_MERGED.set' ]
    EEG = pop_saveset(EEG, 'filename',Save_FileName,'filepath',save_pathway);

end
```
