# Overview

Running independent component analysis (ICA) is one of the longest processes in the whole EEG cleaning pipeline. It use to take ~10 minutes for EEG files that contained all 5 conditions in the recording. Now for the Color and Shape condition alone it takes less than 2 minutes. Running ICA is the only function of this script and does not include the component rejection that comes right after ICA.


## Part 1: Loading input and save pathways

- Just like the script before, you **must** indicate which GnG Condition you want to run ICA on (it can only be one of them). 
- This code will take that respond and save it in directories with that name, however, you have to manually create them first for it to work. 

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab


% 1. Specify Condition
GnG_Condition = 'Color and Shape';

% 2. Set the folder path to record the names of all the files there
input_filepath = 'M:\EEG_XDFs_Copy_2\1_Preprocessed EEG data - needs ICA'; % replace with the path to your folder

% 3. Set the folder path where the excel files with interpolation data are
% saved so they can be imported
Excelfiles_folder = 'M:\EEG_XDFs_Copy_2\CSVs_Interpolation number';

% 4. Set the folder path that you want the EEG data saved in
save_pathway = 'M:\EEG_XDFs_Copy_2\2_Preprocessed EEG data - needs IC Label and eye component rejection';
```


## Part 2: Extracting file names and changing save directories by GnG Condition


```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
input_filepath = [input_filepath '\' GnG_Condition];
Excelfiles_folder = [Excelfiles_folder '\' GnG_Condition];
save_pathway = [save_pathway '\' GnG_Condition];


% Extract all .set files from the input pathway
eegFiles = dir(input_filepath);

% Extract .set files
eegFiles = {eegFiles(contains({eegFiles.name}, ".set")).name};

```

## Part 3: Remove redundant and problematic files

```
% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed= dir(save_pathway);

% Extract .set files
Already_Processed = {Already_Processed(contains({Already_Processed.name}, ".set")).name};

% Keep eegFiles that have not been processed yet
eegFiles = eegFiles(~ismember(eegFiles, Already_Processed));


% Problematic EEG files
filesToRemove = {'example 1', 
                 'example 2'};

% Remove problematic EEG files
eegFiles = eegFiles(~ismember(eegFiles, filesToRemove));
```




## Part 4: Run ICA using respective 'PCA' number and saving .set file

- The 'PCA' number can only be calculated if we know what the number of interpolated channels are and the number of re-referenced electrodes. 

```
for ii = 1:length(eegFiles)

    Current_eegFile = eegFiles{ii}; 
    
    %Import data - change the name of the ID
    EEG = pop_loadset('filename',Current_eegFile, ...
        'filepath', input_filepath);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');
    
    % Load in excel file of interest
    Excel_fileName = [Current_eegFile(1:end-3), 'set'];
    Load_Excel_file = [Excelfiles_folder '\' Excel_fileName '.csv'];

    Excel_variables = xlsread(Load_Excel_file);
    Starting_Channels = Excel_variables(2);
    Interpolation_Num = Excel_variables(3);
    
    PCA_number = Starting_Channels - Interpolation_Num - 2 % The minus two represents re-referencing to TP9 and TP10
    
    % Resample the data to 250 to make ICA faster
    EEG = pop_resample( EEG, 250);
    [ALLEEG, EEG, CURRENTSET] = eeg_store( ALLEEG, EEG, 0 );

    % Run ICA
    EEG = pop_runica(EEG, 'icatype', 'runica', 'extended',1,'pca',PCA_number,'interrupt','on');
    
    % Saving the EEG data with ICA ran
    Save_FileName = strrep(Current_eegFile, '.set', '');
    EEG = pop_saveset(EEG, 'filename',Save_FileName,'filepath',save_pathway);

end
```