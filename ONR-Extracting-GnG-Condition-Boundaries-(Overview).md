# Overview

Before we can start cleaning the EEG data we need to save the EEG recordings for each GnG condition separately. We do this mainly for a few reasons.

1) Can drastically reduce the time it takes to do preprocessing if we are interested in 1 or 2 conditions instead of all 5.
2) Will give us better independent component analysis since there will inherently be less noise in the data (especially removing the data between conditions)
3) Will produce better interpolation results!

From these three the latter is the most important. Imagine you have a GnG recording where an electrode temporarily becomes noisy. Since this only occurs for a small percentage of the data that channel will be left as is. However, it is only after extracting the segments for a particular condition do we realize that the noisy channel is present for 80% of it, causing that percentage of data to be deleted during segmentation rejection. For these reasons it is best to extract data recordings for each GnG recording and clean them separately. 

The code in this script will be loading each GnG recording from the Pilot and identifying the boundaries for each GnG condition. These boundaries will represent the latency (in seconds) of when Condition 'x' starts and stops. These boundaries will be saved into an excel file that can be used by the next script to save GnG data by condition during the first cleaning process. 

This page will first start with an overview of how this code works followed by the code itself.


# Obtaining boundary information

## Part 1: Creating a condition variable

To begin we need to identify the location and duration in the recording for each condition. We know that each subject will have 5 GnG conditions which include 1) Color and Shapes; 2) Color and Shapes fixed ISI; 3) Color and Shapes Arrows; 4) Color and Shapes Reverse Arrow; 5 Color Saber Matching. These conditions are represented randomly and each will consist of 210 trials (168 Go and 42 No-Go). We can create a variable called `GnG_Condition` that contains the values 1, 2, 3, 4, and 5, each appearing when the stimulus (Go and No-Go) for one of the conditions is present in the data. 

```
% Extract all the marker names and save them into an object
    All_Markers = {};
    
    for ii = 1:length(EEG.event)
        All_Markers{ii} = EEG.event(ii).type;
        
    end
    
    % Create a double vector filled with zeros.
    GnG_Condition = zeros(1, length(All_Markers));
    
    % Mark columns by the condition type 
    for ii = 1:length(All_Markers)
        if contains(All_Markers{ii}, 'Colors_and_Shape_Go_trial') || contains(All_Markers{ii}, 'Colors_and_Shape_No_Go_trial')
            GnG_Condition(ii) = 1;
        
        elseif contains(All_Markers{ii}, 'Colors_and_Shape_fixed_ISI_Go_trial') || contains(All_Markers{ii}, 'Colors_and_Shape_fixed_ISI_No_Go_trial')
            GnG_Condition(ii) = 2;
        
        elseif contains(All_Markers{ii}, 'Colors_Shape_Arrow_Go_trial') || contains(All_Markers{ii}, 'Colors_Shape_Arrow_No_Go_trial')
            GnG_Condition(ii) = 3;
    
        elseif contains(All_Markers{ii}, 'Colors_Shape_Reverse_Arrow_Go_trial') || contains(All_Markers{ii}, 'Colors_Shape_Reverse_Arrow_No_Go_trial')
            GnG_Condition(ii) = 4;
        
        elseif contains(All_Markers{ii}, 'Saber_Color_Matching_Go_trial') || contains(All_Markers{ii}, 'Saber_Color_Matching_No_Go_trial')
            GnG_Condition(ii) = 5;
    
        end
    end
```


## Part 2: Obtaining the boundaries using the `find()` function

With the variable we created above, we can now use the `find()` function to obtain the column number for when each GnG condition begins and ends. As or right now these column numbers will be used to index trial numbers in the next part. Additionally +1/-1 were added to give a little more wiggle room to the duration of these EEG condition recordings. Again these values will be used as trial numbers so if we use an integer greater than +1, then this will cause the next part to extract trial numbers that do not exist in the data.

```
 % Use the first and last column of a condition to create boundaries
    % The abbreviations are the following:
    % CS = Color and Shape
    % CSFI = Color and Shape fixed ISI
    % CSA = Color and Shape Arrows
    % CSRA = Color and Shape Reverse Arrows
    % SCM = Saber Color Matching

    Beginning_CS = find(GnG_Condition == 1, 1, 'first') - 1;
    Ending_CS = find(GnG_Condition == 1, 1, 'last') + 1;
    
    Beginning_CSFI = find(GnG_Condition == 2, 1, 'first') - 1;
    Ending_CSFI = find(GnG_Condition == 2, 1, 'last') + 1;
    
    Beginning_CSA = find(GnG_Condition == 3, 1, 'first') - 1;
    Ending_CSA = find(GnG_Condition == 3, 1, 'last') + 1;
    
    Beginning_CSRA = find(GnG_Condition == 4, 1, 'first') - 1;
    Ending_CSRA = find(GnG_Condition == 4, 1, 'last') + 1;
    
    Beginning_SCM = find(GnG_Condition == 5, 1, 'first') - 1;
    Ending_SCM = find(GnG_Condition == 5, 1, 'last') + 1;
```

## Part 3: Converting these boundaries (trials) to latency

The column numbers we obtained from above can now be used to extract latency values from row numbers one above and one below the duration of each GnG condition. This means that we will be obtaining the latency of the response marker before condition 'x' begins and the latency for the response marker that is present at the end of the condition. 


Below is an example of what that would look like. In this case we see the start of the Color and Shape Reverse Arrow condition. What we are saving is not the latency of when the first stimulus trial for that condition starts, but instead the response marker that comes before it. 

<img width="938" alt="Screen Shot 2024-06-27 at 10 43 23 AM" src="https://github.com/Private-Projects237/ONR/assets/81386436/3c7c9cc6-7f0b-431a-9477-f9c33bc4b1a3">

After we obtain these latency values we convert them into seconds by dividing by the sampling rate. Lastly, just to create a little more wiggle room we add the value 10 for each ending value of a condition. This is to make sure the response marker at the end of the condition is present. 

```
 % Use these column numbers to obtain the latencies we want and then
    % convert them to seconds by dividing by the sampling rate. 

    Beginning_CS_sec = EEG.event(Beginning_CS).latency / (EEG.srate);
    Ending_CS_sec = EEG.event(Ending_CS).latency / (EEG.srate) + 10;
    
    Beginning_CSFI_sec = EEG.event(Beginning_CSFI).latency / (EEG.srate);
    Ending_CSFI_sec = EEG.event(Ending_CSFI).latency / (EEG.srate) + 10;
    
    Beginning_CSA_sec = EEG.event(Beginning_CSA).latency / (EEG.srate);
    Ending_CSA_sec = EEG.event(Ending_CSA).latency / (EEG.srate) + 10;
    
    Beginning_CSRA_sec = EEG.event(Beginning_CSRA).latency / (EEG.srate);
    Ending_CSRA_sec = EEG.event(Ending_CSRA).latency / (EEG.srate) + 10;
    
    Beginning_SCM_sec = EEG.event(Beginning_SCM).latency / (EEG.srate);
    Ending_SCM_sec = EEG.event(Ending_SCM).latency / (EEG.srate) + 10;
```

## Part 4: Saving this information into a table

We can now save this information as a table which will be extremely useful in the next script that will save each GnG recording by their conditions separately. It will use the `EEG = pop_select(EEG, 'time', [Beginning_SCM_sec Ending_SCM_sec]);` function, where we will indicate the range of data we want to keep. 

<img width="675" alt="Screen Shot 2024-06-27 at 10 50 56 AM" src="https://github.com/Private-Projects237/ONR/assets/81386436/7213a7fb-b22b-4744-b271-ecd3b19c8108">


```
     % Create an OutPut table with this information
    Current_File = repmat({Current_eegFile},1, 5);
    
    Input_Pathway = repmat({Current_input_patway},1, 5);

    
    Conditions = vertcat({'Color and Shape'}, ...
                         {'Color and Shape fixed ISI'},...
                         {'Color and Shape Arrows'},...
                         {'Color and Shape Reverse Arrows'},...
                         {'Saber Color Matching'});
    
    
    
    Beginning_Boundaries = vertcat(Beginning_CS_sec, ...
                                   Beginning_CSFI_sec, ...
                                   Beginning_CSA_sec, ...
                                   Beginning_CSRA_sec, ...
                                   Beginning_SCM_sec);

    Ending_Boundaries = vertcat(Ending_CS_sec, ...
                                Ending_CSFI_sec,...
                                Ending_CSA_sec,...
                                Ending_CSRA_sec, ...
                                Ending_SCM_sec);


    % Combine all of this information into an output table
    OutPut_Table{end+1} = table( ...
        Current_File', ...
        Input_Pathway',...
        Conditions,...
        Beginning_Boundaries,...
        Ending_Boundaries, ...
        'VariableNames', { ...
        'File_Names',...
        'Input_Pathway',...
        'GnG Conditions',...
        'Beginning Boundary (s)',...
        'Ending Boundary (s)'})
```

## Part 5: Combining all of the tables for each file into one


```
% Initialize combined table with the first table
combinedTable = OutPut_Table{1};

% Vertically concatenate each subsequent table
for i = 2:length(OutPut_Table)
    combinedTable = vertcat(combinedTable, OutPut_Table{i});
end

```

# The full code used


```
% Set the working directory
cd('M:\EEG_XDFs_Copy_2')

% Specify the filename
filename = 'Pilot EEG GnG Ready for Preprocessing.xlsx';

% Read the data from the Excel file
data = readtable(filename, 'Sheet', 1);

% Create an empty vector to store table data
OutPut_Table= {};



for ii = 1:length(data.file_names)

    Current_eegFile = data.file_names{ii}; 
    Current_input_patway = data.pathway{ii};
    
    %Import data - change the name of the ID
    EEG = pop_loadset('filename',Current_eegFile, ...
        'filepath', Current_input_patway);
    [ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 0,'setname','ID#_Imported','gui','off');

    % Extract all the marker names and save them into an object
    All_Markers = {};
    
    for ii = 1:length(EEG.event)
        All_Markers{ii} = EEG.event(ii).type;
        
    end
    
    % Create a double vector filled with zeros.
    GnG_Condition = zeros(1, length(All_Markers));
    
    % Mark columns by the condition type 
    for ii = 1:length(All_Markers)
        if contains(All_Markers{ii}, 'Colors_and_Shape_Go_trial') || contains(All_Markers{ii}, 'Colors_and_Shape_No_Go_trial')
            GnG_Condition(ii) = 1;
        
        elseif contains(All_Markers{ii}, 'Colors_and_Shape_fixed_ISI_Go_trial') || contains(All_Markers{ii}, 'Colors_and_Shape_fixed_ISI_No_Go_trial')
            GnG_Condition(ii) = 2;
        
        elseif contains(All_Markers{ii}, 'Colors_Shape_Arrow_Go_trial') || contains(All_Markers{ii}, 'Colors_Shape_Arrow_No_Go_trial')
            GnG_Condition(ii) = 3;
    
        elseif contains(All_Markers{ii}, 'Colors_Shape_Reverse_Arrow_Go_trial') || contains(All_Markers{ii}, 'Colors_Shape_Reverse_Arrow_No_Go_trial')
            GnG_Condition(ii) = 4;
        
        elseif contains(All_Markers{ii}, 'Saber_Color_Matching_Go_trial') || contains(All_Markers{ii}, 'Saber_Color_Matching_No_Go_trial')
            GnG_Condition(ii) = 5;
    
        end
    end
    
    
    % Use the first and last column of a condition to create boundaries
    % The abbreviations are the following:
    % CS = Color and Shape
    % CSFI = Color and Shape fixed ISI
    % CSA = Color and Shape Arrows
    % CSRA = Color and Shape Reverse Arrows
    % SCM = Saber Color Matching

    Beginning_CS = find(GnG_Condition == 1, 1, 'first') - 1;
    Ending_CS = find(GnG_Condition == 1, 1, 'last') + 1;
    
    Beginning_CSFI = find(GnG_Condition == 2, 1, 'first') - 1;
    Ending_CSFI = find(GnG_Condition == 2, 1, 'last') + 1;
    
    Beginning_CSA = find(GnG_Condition == 3, 1, 'first') - 1;
    Ending_CSA = find(GnG_Condition == 3, 1, 'last') + 1;
    
    Beginning_CSRA = find(GnG_Condition == 4, 1, 'first') - 1;
    Ending_CSRA = find(GnG_Condition == 4, 1, 'last') + 1;
    
    Beginning_SCM = find(GnG_Condition == 5, 1, 'first') - 1;
    Ending_SCM = find(GnG_Condition == 5, 1, 'last') + 1;

    % Use these column numbers to obtain the latencies we want and then
    % convert them to seconds by dividing by the sampling rate. 

    Beginning_CS_sec = EEG.event(Beginning_CS).latency / (EEG.srate);
    Ending_CS_sec = EEG.event(Ending_CS).latency / (EEG.srate) + 10;
    
    Beginning_CSFI_sec = EEG.event(Beginning_CSFI).latency / (EEG.srate);
    Ending_CSFI_sec = EEG.event(Ending_CSFI).latency / (EEG.srate) + 10;
    
    Beginning_CSA_sec = EEG.event(Beginning_CSA).latency / (EEG.srate);
    Ending_CSA_sec = EEG.event(Ending_CSA).latency / (EEG.srate) + 10;
    
    Beginning_CSRA_sec = EEG.event(Beginning_CSRA).latency / (EEG.srate);
    Ending_CSRA_sec = EEG.event(Ending_CSRA).latency / (EEG.srate) + 10;
    
    Beginning_SCM_sec = EEG.event(Beginning_SCM).latency / (EEG.srate);
    Ending_SCM_sec = EEG.event(Ending_SCM).latency / (EEG.srate) + 10;

    % Create an OutPut table with this information
    Current_File = repmat({Current_eegFile},1, 5);
    
    Input_Pathway = repmat({Current_input_patway},1, 5);

    
    Conditions = vertcat({'Color and Shape'}, ...
                         {'Color and Shape fixed ISI'},...
                         {'Color and Shape Arrows'},...
                         {'Color and Shape Reverse Arrows'},...
                         {'Saber Color Matching'});
    
    
    
    Beginning_Boundaries = vertcat(Beginning_CS_sec, ...
                                   Beginning_CSFI_sec, ...
                                   Beginning_CSA_sec, ...
                                   Beginning_CSRA_sec, ...
                                   Beginning_SCM_sec);

    Ending_Boundaries = vertcat(Ending_CS_sec, ...
                                Ending_CSFI_sec,...
                                Ending_CSA_sec,...
                                Ending_CSRA_sec, ...
                                Ending_SCM_sec);


    % Combine all of this information into an output table
    OutPut_Table{end+1} = table( ...
        Current_File', ...
        Input_Pathway',...
        Conditions,...
        Beginning_Boundaries,...
        Ending_Boundaries, ...
        'VariableNames', { ...
        'File_Names',...
        'Input_Pathway',...
        'GnG Conditions',...
        'Beginning Boundary (s)',...
        'Ending Boundary (s)'})


end 


% Initialize combined table with the first table
combinedTable = OutPut_Table{1};

% Vertically concatenate each subsequent table
for i = 2:length(OutPut_Table)
    combinedTable = vertcat(combinedTable, OutPut_Table{i});
end


% Save the combine table
cd('M:\EEG_XDFs_Copy_2')

% Save the file
writetable(combinedTable, 'Pilot GnG Condition Boundaries.xlsx');
```