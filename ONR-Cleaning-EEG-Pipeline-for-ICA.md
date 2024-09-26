# Overview

We will be loading in the `Pilot GnG Condition Boundaries.xlsx` created from [ONR Extracting GnG Condition Boundaries (Overview)](https://github.com/Private-Projects237/ONR/wiki/ONR-Extracting-GnG-Condition-Boundaries-(Overview)). This excel file contains all of the Pilot GnG file names that have markers and are ready for the preprocessing portion. Additionally it contains the merged file names, discarded files used to create them, and contains the boundary latencies for each GnG condition. 

The cleaning process will include the following simple steps:
- Saving the chosen GnG condition of interest
- Low pass filter 45 Hz
- High pass filter 1 Hz
- Keep the sampling rate at 500 Hz
- Re-reference to TP9 and TP10
- Interpolating noisy channels

The script is broken down into the following 4 parts:

- Part 1: Loading in the Pilot GnG EEG file names
- Part 2: Setting up the save pathways
- Part 3: Removing file names that have already been preprocessed
- Part 4: Preprocess and save the EEG data

This code is specific for ONE of the 5 GnG conditions. It must be chosen in Part 2 of the script. Additionally, this code will not work if the directories that save cleaned EEG data and interpolation channel data have not been created. For example, the folders `Color and Shape` have already been created for this code to work for that condition.


## Part 1: Load in `Pilot GnG Condition Boundaries.xlsx`

```
% Set the working directory
cd('M:\EEG_XDFs_Copy_2')

% Specify the filename
filename = 'Pilot GnG Condition Boundaries.xlsx';

% Read the data from the Excel file
data = readtable(filename, 'Sheet', 1);
```

## Part 2: Set the save pathways

- You **must** enter the name of a GnG condition for this to work. The names are available in the 'GnGConditions' variable in the data table. 

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab

% 1. Specify Condition
GnG_Condition = 'Color and Shape';

% 2. Set the folder path that you want the EEG data saved in
save_pathway = 'M:\EEG_XDFs_Copy_2\1_Preprocessed EEG data - needs ICA';

% 3. Set the folder path that you want the CSV reports to be saved
save_pathway_csv = 'M:\EEG_XDFs_Copy_2\CSVs_Interpolation number';

```


## Part 3: Remove file names that have already been preprocessed

- Additionally this modifies the save pathways based on the GnG_Condition chosen. 

```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
save_pathway = [save_pathway '\' GnG_Condition];
save_pathway_csv = [save_pathway_csv '\' GnG_Condition];

% Filter the table
data = data(strcmp(data.GnGConditions, GnG_Condition), :);

% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed= dir(save_pathway);

% Extract .set files
Already_Processed = {Already_Processed(contains({Already_Processed.name}, ".set")).name};

% Remove files that have already been preprocessed
data = data(~ismember(Already_Processed, data.File_Names),:);
```


## Part 4: Extracting filenames, their pathways, and boundaries for preprocessing

```
% Extract the EEG files we need to clean
eegFiles = data.File_Names;

% Extract their file pathway
input_patway = data.Input_Pathway;

% Extract the Beginning of the condition
Beginning_sec = data.BeginningBoundary_s_;

% Extract the Ending of the condition
Ending_sec = data.EndingBoundary_s_;
```


## Part 5: Preprocess the data and save it

```
for ii = 1:length(eegFiles)

    Current_eegFile = eegFiles{ii}; 
    Current_input_patway = input_patway{ii};
    Current_condition = data.GnGConditions{ii};

    %Import data - change the name of the ID
    EEG = pop_loadset('filename',Current_eegFile, ...
        'filepath', Current_input_patway);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');

    % KEEP THE GNG CONDITION OF INTEREST
    EEG = pop_select(EEG, 'time', [Beginning_sec(ii) Ending_sec(ii)]);

    %Add channels
    EEG=pop_chanedit(EEG, 'lookup','C:\\Users\\lledesma.TIMES\\Documents\\MATLAB\\eeglab2022.0\\plugins\\dipfit\\standard_BEM\\elec\\standard_1005.elc');
    [ALLEEG EEG] = eeg_store(ALLEEG, EEG, CURRENTSET);
    
    %Aux and Sample Counter removal
    EEG = pop_select( EEG, 'nochannel',{'AUX_1','AUX_2','AUX_3','SampleCounter'});
    
    %TRACKING: starting channel number and how long the EEG recording is
    StartingChannels = EEG.nbchan;
    
    %Filter the data 1 - 45 Hz
    EEG = pop_eegfiltnew(EEG, 'locutoff',1,'hicutoff',45);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 1,'setname','Filtered','gui','off');
    
    % Rereference to TP9 and TP10
    EEG = pop_reref( EEG, [10 21] );
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 3,'setname','Re-referenced','gui','off'); 

    %Checks for channels that need interpolation
    EEG1 = pop_clean_rawdata(EEG, 'FlatlineCriterion',5,'ChannelCriterion',0.8,'LineNoiseCriterion',4,'Highpass','off','BurstCriterion','off','WindowCriterion','off','BurstRejection','off','Distance','Euclidian');
    
    % The following if and else statement is IDs that have/do not have channels
    % that need interpolation. If they need interpolation they go into the if
    % statement. If not then they are directed to the code in the else.
    
    if length(fieldnames(EEG1.etc)) > 3
        
        %Returns the names of the channels that need to be interpolated
        Bad_Channels = find(EEG1.etc.clean_channel_mask == 0);
    
        %TRACKING: Number of channels that were interpolated
        Num_Interpolation = length(Bad_Channels);
    
        % Inteporlate the channels based on the object that we saved
        EEG = pop_interp(EEG, Bad_Channels', 'spherical');
    
    
    else
    
        %TRACKING: Number of channels that were NOT interpolated
        Num_Interpolation = 0;
    
    end
    
    
    % Save the data so it can be ready to use for ICA testing. Specifically
    % we need number of interpolated electrodes for 'PCA' argument. 
   
    DataLog = table( ...
        {Current_eegFile},...
        {Current_condition},...
        RowNum',...
        StartingChannels', ...
        Num_Interpolation', ...
        'VariableNames', { ...
        'EEG_File',...
        'RowNum',...
        'GnG_Condition',...
        'Starting Channels',...
        'Channels Interpolated Num'});

    
    % This sets the working directory where the CSV files will be saved
    cd(save_pathway_csv);
    
    % Save the file
    writetable(DataLog, [Current_eegFile '.csv']);
    
    % Saving the EEG data
    Save_FileName = Current_eegFile
    EEG = pop_saveset(EEG, 'filename',Save_FileName, ...
        'filepath',[save_pathway]);

end
```
