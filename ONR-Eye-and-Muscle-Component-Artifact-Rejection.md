# Overview

Now that ICA is complete, we can use that information to identify artifact components and reject them. We are interested in removing components that contain eye information such as blinks or lateral eye movements and muscle components such as jaw clenching etc. We can remove these components with IC Label: [[Click here for more information on IC Label]](https://link.springer.com/epdf/10.1007/s10115-017-1053-1?author_access_token=kNNu-m483KCWGQA9RO4-zfe4RwlQNchNByi7wbcMAY54JRbc4kzIWGqBeYTUygk0zKuqpu8MhoYzY0wmctMQIgNyPwGdLjrWSXsITUusrW41ASk3ZIZyToC4NDaDU3iesSTgcFDgvbj2a6dUKKut9A==). The code to do this was created using ChatGPT. Visual inspection of one of the files shows that it works. 

Additionally the number of eye components are saved for each file in the `CSVs_Component rejected number` folder. This script is broken down into the following three parts:

- Part 1: Setting directories for loading and saving data
- Part 2: Removing file names that already had eye components rejected
- Part 3: Remove eye and muscle components and save the data

For visual inspection of components, please visit here: [IC Label tutorial](https://labeling.ucsd.edu/tutorial/overview)

## Part 1: Setting directories for loading and saving data

- You **must** chose a GnG Condition for this script to work, additionally the directory with that condition must be created before running the script. 

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab


% 1. Specify Condition
GnG_Condition = 'Color and Shape';

% 2. Set the folder path to record the names of all the files that need IC
% Label
input_filepath = 'M:\EEG_XDFs_Copy_2\2_Preprocessed EEG data - needs IC Label and eye component rejection'; % replace with the path to your folder

% 3. Set the folder path that you want the EEG data saved in
save_pathway = 'M:\EEG_XDFs_Copy_2\3_Preprocessed EEG data - ready for ERPLAB';

% 4. Set the folder path that you want the CSV reports to be saved
save_pathway_csv = 'M:\EEG_XDFs_Copy_2\CSVs_Component rejected number';

```

## Part 2: Extracting file names and changing save directories by GnG Condition

```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
input_filepath = [input_filepath '\' GnG_Condition];
save_pathway_csv = [save_pathway_csv '\' GnG_Condition];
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


## Part 4: Run IC Label, remove eye components and save the data


```
for ii = 1:length(eegFiles)
    
    Current_eegFile = eegFiles{ii}; 
    
    %Import data - change the name of the ID
    EEG = pop_loadset('filename',Current_eegFile, ...
        'filepath', input_filepath);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');
    
    % Load IC Label
    EEG = pop_iclabel(EEG, 'default');

    % Identify eye and muscle components
    eye_components = find(EEG.etc.ic_classification.ICLabel.classifications(:, 3) > 0.9);
    muscle_components = find(EEG.etc.ic_classification.ICLabel.classifications(:, 2) > 0.9);

    % Save this information in an object 
    RejectedEyeComponentNum = length(eye_components);
    RejectedMuscleComponentNum = length(muscle_components);

    % Combine eye and muscle component
    components_to_reject = unique([eye_components; muscle_components]);

    % Remove eye components 
    EEG = pop_subcomp(EEG, components_to_reject, 0);

    % Create an Ouput Table for Components Removed Num
    Output_Table = table( ...
        {Current_eegFile},...
        RejectedEyeComponentNum',...
        RejectedMuscleComponentNum', ...
        'VariableNames', { ...
        'EEG_File',...
        'Eye Comp Removed',...
        'Muscle Comp Removed'});

    % Set the save directory to save the fil
    cd(save_pathway_csv)

    % Save the file
    writetable(Output_Table, [Current_eegFile '.csv']);

    % Saving the EEG data
    Save_FileName = Current_eegFile
    EEG = pop_saveset(EEG, 'filename',Save_FileName, ...
        'filepath',save_pathway);

end
```

