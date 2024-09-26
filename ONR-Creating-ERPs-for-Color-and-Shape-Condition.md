# Overview

This script creates the ERPs for the Pilot sample. There are four saving pathways that are needed for this script to work. The first pathway saves and EventList, which functions to convert marker names into numeric values. The second pathway places the created .ERP files. These files are important because they are in a format where additionally functions can be run on. The third pathway is where the ERP information of the chosen averaged trials is saved as a text file. This information is what goes into R for data analysis and visualization. The last pathway is quality control for the ERP creating process. It has information over performance and the number of segments that were removed from being too noisy.


## Part 1: Setting directories for loading and saving data

```
% Load in EEGLAB
cd("C:\Users\lledesma.TIMES\Documents\MATLAB\eeglab2022.0")
eeglab



% 1. Specify Condition
GnG_Condition = 'Color and Shape';

% 1. Set the folder path to record the names of all the files there
input_filepath = 'M:\EEG_XDFs_Copy_2\3_Preprocessed EEG data - ready for ERPLAB'; % replace with the path to your folder

% 2. Set the folder path for the event list
Event_List = 'M:\EEG_XDFs_Copy_2\4_ERPLAB\Event List';

% 3. Set a pathway for ERP files
ERPs_saved_pathway = 'M:\EEG_XDFs_Copy_2\4_ERPLAB\ERPset';

% 4. Set a pathway for text files containing ERP data
ERPs_text_pathway = 'M:\EEG_XDFs_Copy_2\5_GnG ERPs means';

% 5. Set a pathway to save ERPs Outcomes
ERPs_outcome_pathway = 'M:\EEG_XDFs_Copy_2\CSV_ERPs Outcome';

```

## Part 2: Extracting file names and changing save directories by GnG Condition


```
% % % % % % REMAINING CODE IS AUTOMATIC % % % % % % % % 
% % % % % % Part 1: Reading in all the files in specified folder % % % % %
input_filepath = [input_filepath '\' GnG_Condition];
Event_List = [Event_List '\' GnG_Condition];
ERPs_saved_pathway = [ERPs_saved_pathway '\' GnG_Condition];
ERPs_text_pathway = [ERPs_text_pathway '\' GnG_Condition];
ERPs_outcome_pathway = [ERPs_outcome_pathway '\' GnG_Condition];


% Extract all .set files from the input pathway
eegFiles = dir(input_filepath);

% Extract .set files
eegFiles = {eegFiles(contains({eegFiles.name}, ".set")).name};
```

## Part 3: Remove redundant and problematic files

```
% Remove redundancies
% Only unprocessed files will be ran by the for loop below
Already_Processed= dir(ERPs_saved_pathway);

% Extract .set files
Already_Processed = {Already_Processed(contains({Already_Processed.name}, ".erp")).name};

% Convert the .erp files to .set files
Already_Processed = regexprep(Already_Processed, '.erp', '.set');

% Keep eegFiles that have not been processed yet
eegFiles = eegFiles(~ismember(eegFiles, Already_Processed));


% Problematic EEG files
filesToRemove = {'example 1', 
                 'example 2'};

% Remove problematic EEG files
eegFiles = eegFiles(~ismember(eegFiles, filesToRemove));
```

## Part 4: Creating the ERPs

This script is very long but its components are broken down and explained in : [ONR Creating GnG ERPs (Overview)](https://github.com/Private-Projects237/ONR/wiki/ONR-Creating-GnG-ERPs-(Overview))

```
for ii = 1:length(eegFiles)

    Current_eegFile = eegFiles{ii}; 
    Current_eegFile_part = Current_eegFile(1:end-4);

    %Import data - change the name of the ID
    EEG = pop_loadset('filename',Current_eegFile, ...
        'filepath', input_filepath);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');

    % Make the Go and No-Go responses the same latency as the Stimulus but
    % then add a little latency after it
    numMarkers = length(EEG.event);
        
    % Iterate over each marker to change the latency
    for i = 1:(numMarkers-1)

        if strcmp(EEG.event(i).type, 'Colors_and_Shape_No_Go_trial') && strcmp(EEG.event(i+1).type, 'Correct_Response')
            EEG.event(i+1).latency= EEG.event(i).latency + (.25 * EEG.srate);
        end

        if strcmp(EEG.event(i).type, 'Colors_and_Shape_Go_trial') && strcmp(EEG.event(i+1).type, 'Correct_Response')
            EEG.event(i+1).latency= EEG.event(i).latency + (.25 * EEG.srate);
        end

    end

    % Create an object to save the event list 
    Event_List_Pathway = [Event_List '\' Current_eegFile_part '_EventList.txt'];

    % Create an event list - and modify marker string names to numeric
    EEG  = pop_creabasiceventlist( EEG , 'AlphanumericCleaning', 'on', ...
        'BoundaryNumeric', { -99   1   2 21 22}, ...
        'BoundaryString', { ...
        'boundary' ...
        'Colors_and_Shape_Go_trial  ' ...
        'Colors_and_Shape_No_Go_trial' ...
        'Correct_Response' ...
        'Incorrect_Response'}, 'Eventlist', ...
         Event_List_Pathway );

    %pop_squeezevents(EEG)

    % Load in the Color and Shape Bin
    EEG  = pop_binlister( EEG , 'BDF', ...
        'M:\EEG_XDFs_Copy_2\4_ERPLAB\Assigned Bins\1_Color_and_Shape_Bin.txt', ...
            'IndexEL',  1, 'SendEL2', 'EEG', 'Voutput', 'EEG' );

    % Extract the epochs -400 to 1000 ms
    EEG = pop_epochbin( EEG , [-400.0  1000.0],  'pre');

   
    % Keep track of the Starting number of trials
    EEG_Starting_Trials_Num = EEG.trials;

    % Obtain the number of correct Go Trials and correct No-Go trials
    EEG_Correct_Go_Trials = [];
    EEG_Correct_NoGo_Trials = [];

    for i = 1:(EEG_Starting_Trials_Num*2 -1)

    EEG.event(i).type;
    if strcmp(EEG.event(i).type, 'B1(boundary)') && strcmp(EEG.event(i+1).type, '21')
        EEG_Correct_Go_Trials(i) = 1;
    
    elseif strcmp(EEG.event(i).type, 'B2(boundary)') && strcmp(EEG.event(i+1).type, '21')
        EEG_Correct_NoGo_Trials(i) = 1;
    
    end

    end

    % Save these counts into an object
    EEG_Correct_Go_Trials = sum(EEG_Correct_Go_Trials);
    EEG_Correct_NoGo_Trials = sum(EEG_Correct_NoGo_Trials);
    Total_Correct_Trials = EEG_Correct_Go_Trials + EEG_Correct_NoGo_Trials;

    % Calculate the length of recording used for correct trials
    Starting_Correct_Trials_Length = (Total_Correct_Trials) * (EEG.xmax + abs(EEG.xmin));

    % Identify bad segments
    EEG  = pop_artextval( EEG , 'Channel',  1:30, 'Flag',  1, 'LowPass',  -1, 'Threshold', [-100 100], 'Twindow', [ -400 1000] );

    % Remove identified bad segments
    EEG = pop_rejepoch(EEG, EEG.reject.rejmanual, 0);

    % Re-obtain the number of correct Go Trials and correct No-Go trials
    EEG_Correct_Go_Trials2 = [];
    EEG_Correct_NoGo_Trials2 = [];

    for i = 1:(EEG.trials*2 -1)

    EEG.event(i).type;
    if strcmp(EEG.event(i).type, 'B1(boundary)') && strcmp(EEG.event(i+1).type, '21')
        EEG_Correct_Go_Trials2(i) = 1;
    
    elseif strcmp(EEG.event(i).type, 'B2(boundary)') && strcmp(EEG.event(i+1).type, '21')
        EEG_Correct_NoGo_Trials2(i) = 1;
    
    end

    end

    % Save these counts into an object
    EEG_Remaining_Correct_Go_Trials = sum(EEG_Correct_Go_Trials2);
    EEG_Remaining_Correct_NoGo_Trials = sum(EEG_Correct_NoGo_Trials2);
    Total_Remaining_Correct_Trials = EEG_Remaining_Correct_Go_Trials + EEG_Remaining_Correct_NoGo_Trials;

     % Calculate the length of recording used for correct trials
    Ending_Correct_Trials_Length = (Total_Remaining_Correct_Trials) * (EEG.xmax + abs(EEG.xmin));

    % Compute averaged ERPs
    ERP = pop_averager( EEG , 'Criterion', 'all', 'DQ_custom_wins', 0, 'DQ_flag', 1, 'DQ_preavg_txt', 0, 'ExcludeBoundary', 'on', 'SEM',...
     'on' );
    
    % Save the ERPs
    ERP = pop_savemyerp(ERP, ...
            'erpname', Current_eegFile_part, ...
            'filename', [Current_eegFile_part '.erp'], ...
            'filepath', ERPs_saved_pathway, 'Warning', 'on');
        
    % Load the saved ERPs
    ERP = pop_loaderp( 'filename', [Current_eegFile_part '.erp'], ...
        'filepath', ERPs_saved_pathway );

    % Export the ERPs as a text file
    pop_export2text( ERP, [ERPs_text_pathway '\' Current_eegFile_part '.txt'], [ 1 2], 'electrodes', 'on', 'precision',  4, 'time', 'on',...
    'timeunit',  0.001, 'transpose', 'on' );


    % Create an Ouput Table for ERPs
    ERPs_Output_Table = table( ...
        {Current_eegFile},...
        EEG_Starting_Trials_Num',...
        EEG_Correct_Go_Trials', ...
        EEG_Correct_NoGo_Trials', ...
        Total_Correct_Trials', ...
        Starting_Correct_Trials_Length', ...
        EEG_Remaining_Correct_Go_Trials', ...
        EEG_Remaining_Correct_NoGo_Trials', ...
        Total_Remaining_Correct_Trials', ...
        Ending_Correct_Trials_Length', ...
        'VariableNames', { ...
        'EEG_File',...
        'Starting Trial Num',...
        'Correct Go Trials',...
        'Correct No-Go Trials',...
        'Correct Total Trials',...
        'Correct Trials Recording (s)',...
        'Surviving Correct Go Trials',...
        'Surviving Correct No-Go Trials'...,
        'Total Remaning Correct Trials',...
        'Remaining Recording (s)'});

    % Set the save directory to save the fil
    cd(ERPs_outcome_pathway)

    % Save the file
    writetable(ERPs_Output_Table, [Current_eegFile_part '.erp_OUTCOME.csv']);


end
```

