# Overview

We need to rename the markers in the GnG data to something more intelligible. If we use the function `pop_squeezevents(EEG)` we would get a list returned of the frequency of each unique marker in the data. As a reminder this function only works if ERPLAB is installed. Below is a fraction of what the markers look like. Additionally there are many markers that are not related to the stimulus at all. Therefore the function of this script is to remove unnecessary markers and rename the ones that we need to something meaningful. 

<img width="464" alt="Screen Shot 2024-06-23 at 3 34 04 PM" src="https://github.com/Private-Projects237/ONR/assets/81386436/711a96ee-f0cf-4a86-b1a7-acae131a3f70">


The code is broken down into three parts:

- Part 1: Setting up working and saving directories
- Part 2: Removing files that have already been renamed
- Part 3: Renaming the markers and saving the EEG data

Additionally there is a **Quality Control** section at the end of the page. 

## Part 1: Setting up the working and saving directories

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab

% 1. Set the folder path to record the names of all the files there
folder = 'M:\EEG_XDFs_Copy_2\0_EEG_DATA_WITH_MARKERS'; % replace with the path to your folder

% 2. Set the folder path that you want the EEG data saved in
save_pathway = 'M:\EEG_XDFs_Copy_2\0_EEG_DATA_WITH_RENAMED_MARKERS';

% 3. Set a save directory for the CSV with marker information
save_pathway_csv = 'M:\EEG_XDFs_Copy_2\CSVs_Marker Information'
```

## Part 2: Removing files whose markers have already been renamed

```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
% % % % % % Part 1: Reading in all the files in specified folder % % % % %
files = dir(folder);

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


% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed_Files = dir(save_pathway);

% Create a for loop that keeps only real files present from the folder
All_Processed_Files = {};
for i = 1:length(Already_Processed_Files)
    if Already_Processed_Files(i).isdir == 0 % check if the file is not a directory
        All_Processed_Files{end+1} = Already_Processed_Files(i).name;
    end
end


% Removes the already processed files from the vector that will be input into the for loop 
for i = 1:length(eegFiles)
    for j = 1:length(All_Processed_Files)
        if strcmp(eegFiles{i}, All_Processed_Files{j})
            eegFiles{i} = [];
            break
        end
    end
end


% Remove empty cells from the vector
eegFiles = eegFiles(~cellfun('isempty',eegFiles));

% Problematic EEG files
filesToRemove = {'027_Day3_GnG.set', 
                 '045_Day1_GnG.set',
                 '054_Day3_GnG.set',
                 '089_Day2_GnG.set'};


% Removes the remove files from the rsEEG files vector
for i = 1:length(eegFiles)
    for j = 1:length(filesToRemove)
        if strcmp(eegFiles{i}, filesToRemove{j})
            eegFiles{i} = [];
            break
        end
    end
end

% Remove empty cells from rsEEG files vector
eegFiles = eegFiles(~cellfun('isempty',eegFiles));
```

## Part 3: Renaming the Markers and saving the data


```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
% % % Part 2: Preprocessing all EEG files in the specified directoy % % %

for ii = 1:length(eegFiles)

    Current_eegFile = eegFiles{ii} %MUST BE SQUIGGLY LINE FOR SEGMENTATION TO WORK!!!!
    Pathway = [folder '\'];
    
    fullpath = strcat(Pathway,Current_eegFile);
    
    % Load in EXISTING EEG files
    EEG = pop_loadset('filename',Current_eegFile,'filepath',Pathway);

    % Save all markers into a variable
    % Wrote extra code to confirm this is the case
    All_marker_names = cell(size(EEG.event));
    
    for i = 1:numel(EEG.event)
        All_marker_names{i} = EEG.event(i).type;
    end


    % % % % % % % PART 1: OBTAINING STIMULI PRESENTING MARKERS % % % % % %
    % Extract only the markers that start with S
    % Define substrings to check for
    stimuli_markers = {'S0', 'S1', 'S2', 'S3', 'S4', 'S5', 'S6', 'S7', 'S8', 'S9'};

    % Initialize a cell array to store values containing the specified substrings
    extracted_stimuli_markers = {};

    % Check each string for the specified substrings
    for i = 1:numel(All_marker_names)
        for j = 1:numel(stimuli_markers)
            if contains(All_marker_names{i}, stimuli_markers{j})
                % If the string contains the substring, add it to the selectedValues
                extracted_stimuli_markers = [extracted_stimuli_markers, All_marker_names{i}];
                break; % Break out of the inner loop once a match is found
            end
        end
    end

    % % % % % % % PART 2: OBTAINING BLOCK AND ITEM IDS % % % % % % % %
    % Initialize matrix to store strings, block IDs, and item IDs
    infoMatrix = cell(numel(extracted_stimuli_markers), 3);
    
    % Define regular expressions for extracting block ID and item ID
    pattern = 'G(\d+)G(\d+)';
    
    % Extract original string, block ID, and item ID from each string
    for i = 1:numel(extracted_stimuli_markers)
        % Store the original string
        infoMatrix{i, 1} = extracted_stimuli_markers{i};
        
        % Extract block ID and item ID
        match = regexp(extracted_stimuli_markers{i}, pattern, 'tokens');
        if ~isempty(match)
            infoMatrix{i, 2} = str2double(match{1}{1}); % Block ID
            infoMatrix{i, 3} = str2double(match{1}{2}); % Item ID
        end
    end
    
    
    % % % % % % % PART 3: ASSIGNING GO and NO-GO TRIALS % % % % % % % %
    % Extract the third column that has information on item ids
    % Use this to identify Go trials and No-Go trials
    column3 = cell2mat(infoMatrix(:, 3));
    
    % Initialize a new column for trial type
    trialType = cell(size(column3));
    
    % Assign trial types based on conditions
    goTrials = [1, 5, 8, 12];
    noGoTrials = [2, 3, 4, 6, 7, 9, 10, 11];
    
    % Determine trial types
    for i = 1:length(column3)
        if ismember(column3(i), goTrials)
            trialType{i} = 'Go trial';
        elseif ismember(column3(i), noGoTrials)
            trialType{i} = 'No-Go trial';
        else
            trialType{i} = 'Unknown trial type';  % Handle other cases if needed
        end
    end
    
    % Add the new column to the original cell array
    yourCellArray = [infoMatrix, trialType];
    

    % % % % % % % PART 4: KEEPING APPROPRIATE BLOCK IDS % % % % % % % %
    % We only care about 5 conditions, thus we need to index for those and
    % save them before epoching the data. 

    % Extract values from column 2
    column2 = cell2mat(yourCellArray(:, 2));
    
    % Define the values to keep in column 2
    validValues = [1, 2, 3, 4, 5];
    
    % Use logical indexing to filter rows based on column 2 values
    filteredCellArray = yourCellArray(ismember(column2, validValues), :);


    % % % % % % % PART 5: RENAMING STIMULI EVENT MARKERS IN EEGLAB % % % % % % % %
    % now that we know which event markers are the most meaningful for our
    % analysis, we need to rename them in EEGLAB for easier extractions
    % when wanting to epoch the data. 
    
    % % % % % % STIMULI EVENT MARKERS

    % Extract values from column 2 and column 4
    column2 = cell2mat(filteredCellArray(:, 2));
    column4 = filteredCellArray(:, 4);
    
    % Initialize a new column
    newMarkers = cell(size(column2));
    
    % Define mappings based on values in column 2 and column 4
    for i = 1:length(column2)
        % Map values based on column 2
        switch column2(i)
            case 1
                newMarkers{i} = 'Colors_and_Shape';
            case 2
                newMarkers{i} = 'Colors_and_Shape_fixed_ISI';
            case 3
                newMarkers{i} = 'Colors_Shape_Arrow';
            case 4
                newMarkers{i} = 'Colors_Shape_Reverse_Arrow';
            case 5
                newMarkers{i} = 'Saber_Color_Matching';
            otherwise
                newMarkers{i} = 'Unknown';
        end
        
        % Append _Go_trial or _No_Go_trial based on column 4
        if strcmp(column4{i}, 'Go trial')
            newMarkers{i} = [newMarkers{i}, '_Go_trial'];
        elseif strcmp(column4{i}, 'No-Go trial')
            newMarkers{i} = [newMarkers{i}, '_No_Go_trial'];
        end
    end
    
    % Add the new column to the original cell array
    newMarkersCellArray = [filteredCellArray, newMarkers];
    
    % Loop through EEG.event.type and find matches in yourCellArray
    for i =  1:numel(EEG.event)
        % Find the index where the values match in column 1 of yourCellArray
        index = find(strcmp(newMarkersCellArray(:, 1), EEG.event(i).type));
        
        % Check if there is a match
        if ~isempty(index)
            % Assign the corresponding value from column 5
            EEG.event(i).type = newMarkersCellArray{index, 5};
        else
            % If no match, use the original value from EEG.event.type
            EEG.event(i).type = EEG.event(i).type;
        end
    end

    % % % % % % % PART 6: RENAMING RESPONSE EVENT MARKERS IN EEGLAB % % % % % % % %
    % This will require extracting response makers that we did not do in
    % earlier steps, in addition, all we will do is rename them into 
    % 'correct' or 'incorrect' values. 
    
    % % % % % % RESPONSE EVENT MARKERS
    response_markers = {'R0','R1'};
    
    % Initialize a cell array to store values containing the specified substrings
    extracted_response_markers = {};

    % Check each string for the specified substrings
    for i = 1:numel(All_marker_names)
        for j = 1:numel(response_markers)
            if contains(All_marker_names{i}, response_markers{j})
                % If the string contains the substring, add it to the selectedValues
                extracted_response_markers = [extracted_response_markers, All_marker_names{i}];
                break; % Break out of the inner loop once a match is found
            end
        end
    end

    % Extract the first two letters from column 1
    firstTwoLetters = cellfun(@(x) x(1:2), extracted_response_markers, 'UniformOutput', false);

    % Initialize a new column
    Response_correct_label = cell(size(firstTwoLetters));
    
    % Define mappings based on values in firstTwoLetters
    for i = 1:length(firstTwoLetters)
        % Map values based on firstTwoLetters
        switch firstTwoLetters{i}
            case 'R0'
                Response_correct_label{i} = 'Incorrect_Response';
            case 'R1'
                Response_correct_label{i} = 'Correct_Response';
        end
    end

    
    responseMarkerMatrix = cell(numel(extracted_response_markers), 2);
    
    % Extract original string, block ID, and item ID from each string
    for i = 1:numel(extracted_response_markers)
        
        % Store the original string
        responseMarkerMatrix{i, 1} = extracted_response_markers{i};
        responseMarkerMatrix{i, 2} = Response_correct_label{i};
    end

    % Loop through EEG.event.type and find matches in yourCellArray
    for i =  1:numel(EEG.event)
        % Find the index where the values match in column 1 of yourCellArray
        index = find(strcmp(responseMarkerMatrix(:, 1), EEG.event(i).type));
        
        % Check if there is a match
        if ~isempty(index)
            % Assign the corresponding value from column 5
            EEG.event(i).type = responseMarkerMatrix{index,2};
        else
            % If no match, use the original value from EEG.event.type
            EEG.event(i).type = EEG.event(i).type;
        end
    end

    conditionsAndTrials = {'Colors_and_Shape_Go_trial',
                           'Colors_and_Shape_fixed_ISI_Go_trial',
                           'Colors_Shape_Arrow_Go_trial',
                           'Colors_Shape_Reverse_Arrow_Go_trial',
                           'Saber_Color_Matching_Go_trial',
                           'Colors_and_Shape_No_Go_trial',
                           'Colors_and_Shape_fixed_ISI_No_Go_trial',
                           'Colors_Shape_Arrow_No_Go_trial',
                           'Colors_Shape_Reverse_Arrow_No_Go_trial',
                           'Saber_Color_Matching_No_Go_trial'};
    
    responseMarkers = {'Incorrect_Response',
                       'Correct_Response'};
    
    % Using curly braces for cell arrays
    eventTypesToKeep = vertcat(conditionsAndTrials, responseMarkers);

    % Find the indices of events with the specified types
    indicesToKeep = ismember({EEG.event.type}, eventTypesToKeep);
    
    % Keep only the events with the specified types
    EEG.event = EEG.event(indicesToKeep);

    % Extract all markers 
      All_marker_names = cell(size(EEG.event));
    
    for i = 1:numel(EEG.event)
        All_marker_names{i} = EEG.event(i).type;
    end

    % Quality control check one - what is the count of trial types we have
    % and responses?
    % Counting occurrences of each unique string
    uniqueStrings = unique(All_marker_names);
    counts = countcats(categorical(All_marker_names));

    file_name = repelem({Current_eegFile}, length(uniqueStrings));

    % Combining into a table
    resultTable = table(file_name', uniqueStrings', counts', ...
        'VariableNames', {'EEG_File','UniqueStrings', 'Counts'});

    % Displaying the result table
    disp(resultTable);

    % Set the save directory to save the fil
    cd(save_pathway_csv)

    % Set the name to save the file
    Current_eegName = Current_eegFile(1:end-4);
    csvFilename = [Current_eegName '_Markers_cleaned1.csv'];

    % Save the file
    writetable(resultTable, csvFilename);

    % % % PART 7: SAVE THE EEG DATA % % % %
    % We finally made it to the end game
    Save_FileName = Current_eegFile
    EEG = pop_saveset(EEG, 'filename',Save_FileName,'filepath',save_pathway);
    
end

```

# Quality Control

After an EEG files has their markers renamed we should see it when using the `pop_squeezevents(EEG)` function. Below is the aftermath of the code. Notice these are the only markers left in the data. There are 5 GnG conditions each having 168 'Go' trials and 42 'No-Go' trials. In total there are 1,050 (5 * (168 + 42)) trials. There are more correct/incorrect response markers (1150) because they also include responses for the practice trials. 


<img width="521" alt="Screen Shot 2024-06-23 at 3 43 13 PM" src="https://github.com/Private-Projects237/ONR/assets/81386436/356ecb0c-6fcb-4cd2-bd5e-7f24f9227e2f">



We can also inspect the data visually by plotting the channels. Below we can see the remaining markers. This looks different to the page that inspects the movement of markers to the photosensor: [ONR Marker and Photo Sensory Activation Latency Discrepancies and Interpolation](https://github.com/Private-Projects237/ONR/wiki/ONR-Marker-and-Photo-Sensory-Activation-Latency-Discrepancies-and-Interpolation). Notice that each marker has been renamed to something legible and each stimulus marker is followed by a correct or incorrect response marker. 



<img width="939" alt="Screen Shot 2024-06-23 at 3 45 07 PM" src="https://github.com/Private-Projects237/ONR/assets/81386436/e191c29f-2970-4d03-b242-9bf74f6b485b">
