# Overview

This code is completely automatic. It will look for .xdf files that need markers included into the EEG data and then do so. It will only work on .xdf files that have their markers saves as .CSV files. Each EEG file that gets their markers embedded onto it will be saved in a separate folder. The code is broken down into three parts.

- Part 1: Extracting .xdf files that have marker data saved as a .CSV
- Part 2: Removing file names that already have markers embedded into their EEG
- Part 3: Introducing markers into EEG files that need them and save the data


## Part 1: Extracting .xdf files that have marker data saved as a .CSV

```
% Start the working directory in the EEGLAB folder to run EEGLAB
cd('C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0')
eeglab

% Input the names of the folder path for both the .xdf and .txt files
xdf_folderPath = 'M:\EEG_XDFs_Copy\EEG_DATA_PILOT';
txt_folderPath = 'M:\EEG_XDFs_Copy\EEG_DATA_PILOT_CSV_Files';

% Get a list of all files in the folders
xdf_File_Names = dir(fullfile(xdf_folderPath, '*'));
txt_File_Names = dir(fullfile(txt_folderPath, '*'));

% Remove all file names that folders instead of xdf/txt files
xdf_File_Names_identifyingFolders = [xdf_File_Names.isdir];
txt_File_Names_identifyingFolders = [txt_File_Names.isdir];

xdf_File_Names = xdf_File_Names(xdf_File_Names_identifyingFolders == 0,:);
txt_File_Names = txt_File_Names(txt_File_Names_identifyingFolders == 0,:);

% Keep only the xdf files that match the txt files
xdf_Files_noExtension = strrep({xdf_File_Names.name}, '.xdf', '');
txt_Files_noExtension = strrep({txt_File_Names.name}, '.txt', '');

commonNames_noExtension = intersect(xdf_Files_noExtension, txt_Files_noExtension);
```

## Part 2: Removing file names that already have markers embedded into their EEG

```
% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed_Files = dir('M:\EEG_XDFs_Copy\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\');

% Create a for loop that keeps only real files present from the folder
All_Processed_Files = {};
for i = 1:length(Already_Processed_Files)
    if Already_Processed_Files(i).isdir == 0 % check if the file is not a directory
        All_Processed_Files{end+1} = Already_Processed_Files(i).name;
    end
end

% Remove the extension of the already processed files
set_Files_noExtension = cellfun(@(x) strrep(x, '.set', ''), All_Processed_Files, 'UniformOutput', false);

% Removes the already processed files from the vector that will be input into the for loop 
for i = 1:length(commonNames_noExtension)
    for j = 1:length(set_Files_noExtension)
        if strcmp(commonNames_noExtension{i}, set_Files_noExtension{j})
            commonNames_noExtension{i} = [];
            break
        end
    end
end


% Remove empty cells from the vector
commonNames_noExtension = commonNames_noExtension(~cellfun('isempty',commonNames_noExtension));
```

## Part 3: Introduce markers into EEG files and save them

```
for i = 1:length(commonNames_noExtension) 

    % Load in the xdf documents that have txt files
    Current_File_xdf = [commonNames_noExtension{i} '.xdf'];
    Load_Current_File_xdf = [xdf_folderPath,'\',Current_File_xdf];
    EEG = pop_loadxdf(Load_Current_File_xdf , ...
    'streamtype', 'EEG', 'exclude_markerstreams', {});

    % Obtain the variable names of the CSV files associated with the xdf files
    Current_File_txt = [commonNames_noExtension{i} '.txt'];
    Load_Current_File_txt = [txt_folderPath,'\',Current_File_txt];
    
    % Open the CSV file in MATLAB
    CSV_data = readtable(Load_Current_File_txt);
    CSV_Variable_Names = CSV_data.Properties.VariableNames;
    
    % Load in the markers from the CSV files to the EEG (xdf) files
    EEG = pop_importevent( EEG, 'event',Load_Current_File_txt, ...
        'fields',CSV_Variable_Names, ...
        'skipline',1, ...
        'timeunit',0.002);
    
    % Save the EEG data with markers
    EEG_Markers_Save_Pathway = 'M:\EEG_XDFs_Copy\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\\';
    EEG_Marker_File = [commonNames_noExtension{i} '.set'];
    EEG = pop_saveset( EEG, 'filename',EEG_Marker_File,'filepath',EEG_Markers_Save_Pathway);

end
```