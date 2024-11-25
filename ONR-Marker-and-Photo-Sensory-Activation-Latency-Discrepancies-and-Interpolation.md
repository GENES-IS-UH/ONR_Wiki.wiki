# Overview

Now that the markers have been embedded into the EEG data, we need to make sure that they are placed correctly on top of the data. This is where using the information from the photosensory comes into place. We can use when the activation of the photosensor occurs to move the markers to that location. Thus, all markers will shift to the time when the stimulus is presented. Again, the photosensor only activates when a stimulus is presented or when the subject focuses on an object (eye-tracking). 

The **first** part of this page explains what is going on manually. This gives an overview of the photo sensor and marker latency data and the logic for shifting the markers over `001_Day1_GnG.xdf`.

The **second** part will be investigating the median latency difference between initial photo sensor activation and stimulus latency for more than a hundred recordings. The main finding is that there is little variability between recordings, thus we can interpolate the marker shift in files that do not have photo sensor data. 

The **third** part will create an excel sheet that will be used to shift the markers over in the next script. 



# Understanding what is going on manually

## Part 1: The variables behind Marker (Events) information 

- Markers are called Events in EEGLAB.
- You can obtain the name and the frequency of all markers/events in EEGLAB by using the `pop_squeezevents(EEG)` function (Only works if you have ERPLAB downloaded). 
- You can access information about these events by clicking on EEG in the workspace, then the blue number in the event row. The output table will look similar to what is below. 

| EEG.event|
|--------|
|<img width="845" alt="Screenshot 2024-11-25 at 9 17 05 AM" src="https://github.com/user-attachments/assets/038407f4-bb3c-429e-9d5d-f7bff25faa6c">|

- The 'number' variable indicates the sequence/order of events in the data.
- The 'type' variable indicates the stimulus type.
- The 'latency' variable tells us at what second the marker appeared *times* the sampling rate (500)
- The 'init_time' variable tells us at what second the marker appeared
- This information was taken from `001_Day1_GnG.set` from the 'BadMarkerNames_01' directory. 

## Part 2: The Photo Sensor 

- A Photo Sensor is used for all EEG recordings and its data is saved in 'AUX_3'
- This information in MATLAB is specifically saved as row 35 of the data Matrix (unless a tester placed it in the wrong Aux location).
- Visually, photoSensory activity looks like larger plateau spike that occur periodically in the data (Plots below had breathing and heart data removed, and noisy channels interpolated). 

| 001_Day1_GnG  | 020_Day2_Nback| 030_Day1_GnG|
| ------------- | ------------- |------------- |
|<img width="400" alt="Screenshot 2024-11-25 at 9 30 58 AM" src="https://github.com/user-attachments/assets/6eb8780e-9017-427b-826c-7c47a57bb48c"> | <img width="400" alt="Screenshot 2024-11-25 at 9 01 24 AM" src="https://github.com/user-attachments/assets/4a48e5a3-d25e-430c-879a-387151aec1f2"> | <img width="400" alt="Screenshot 2024-11-25 at 9 07 13 AM" src="https://github.com/user-attachments/assets/55b06b96-f626-490f-b6f7-b5f42e543263">|

- Notice that in some cases the markers are near Photo Sensor activation and in other cases they are not!

- If we were to graph the distribution of normalized photo sensor values, we would have a **bimodal** distribution. The large frequency on the left side of the graph (70% > x) indicates when the photo sensor was not active and the smaller but still present peak at the right side of the plot indicates photo sensor activation (10% > x). If the photo sensor did not receiving any activation, then its distribution of normalized values would look normally distributed, with no bin being greater than 20%. We can use these metric to 
    - Identify when photo sensor activation occurred
    - Identify which files have poor/no photo sensor activation


| Good Photo Sensor Activation | Still  Good Photo Sensor Activation| No Photo Sensor Activation|
| ------------- | ------------- |------- |
| ![Screenshot 2024-11-25 at 3 38 13 PM](https://github.com/user-attachments/assets/8ac0b5be-6acb-4554-978e-7848976fe5db) |  ![Screenshot 2024-11-25 at 3 39 11 PM](https://github.com/user-attachments/assets/599409a1-7e0c-4563-bc17-46f8924a64d6)   | ![Screenshot 2024-11-25 at 3 40 05 PM](https://github.com/user-attachments/assets/00972045-c273-405f-87e9-d6594784d3d2) |





- Let's say we want to understand the photosensor data better. Since it is so larger, we can save a portion of it as an object and then manually view the values in that object. Let's say we are interested in the first 1,000 datapoints. We can use the following code `Photo_Sensor_Snip = EEG.data(35,1:1000);`
- We notice that for the most part, the first few hundred columns have values around 5,000. It is only at column number 324 where we see a shift and the number 5,000 skyrockets tremendously. This large spike in the value represents Photo Sensor activity.

![Photo Sensory Snip 1](https://github.com/Private-Projects237/ONR/assets/81386436/0639814a-4282-463f-a2cf-996aaaaeaad0)

While this makes sense and we might be tempted to write code where if the value is much greater than 5,000 we indicate that a Photo Sensor activation, we do not know if that will be the case for all recordings. Thus, we will need to standardize this somehow. Another solution will be to divide every single value by 5,000, but in reality we will do it by the **median** value of the recording. The advantage of using the median is that this will represent the most common value present in the data, which should represent baseline. This will transform every value where there is no photo sensor activation into 1, and a value much greater than 1 will be present when there is activation. 

- In code we have done just that `Photo_Sensor_Snip2 = EEG.data(35,1:1000)/median(EEG.data(35,1:1000));` and when reviewing the data we see that now when the photo sensor activates it quickly jumps from 1 to 3 and then shortly stays stable around 28. 

![Photo Sensory Snip 2](https://github.com/Private-Projects237/ONR/assets/81386436/305bfc4c-7a36-4fbe-b413-67e787e1c7ef)

- The last thing to identify is what the column numbers represent for the Photo Sensor data. These column numbers are not specific for the photo sensor, but for the whole data Matrix which includes everything. Therefore, this gives us a clue that these values are related to time in some way. The largest value for the column in this dataset is 1,671,022 and is obtained by using this function `size(EEG.data)`. 

- When we take the value 1,671,022 and divide it by 500 (sampling rate) and by 60, we get the value 55.7. Again, this is the expected length in minutes of the EEG recording. Therefore, the column numbers from the Photo Sensor data can be used to tell us when in time they took place. 
- This means the column number 324 is equal to 324 seconds * sampling rate. Therefore, if we divide it by the sampling rate of 500 we are left with 648 milliseconds. This was when the photo sensor was first activated in this GnG EEG file. 


## Part 3: Identifying all Photo Sensor Activation Latencies.

We need to identify not when the photo sensor is active throughout the recording but specifically the exact time (latency) of when it is first activated. Photo sensor data contains redundancy since they are not quick spikes- instead they are plateaus that continue after stimulus presentation. In the example above we would say that the spike occurs at column 324 or 325 yet it remains elevated for many more columns to come. To obtain the initial latency of photo sensor activation then we need to do the following:

1) Obtain the column numbers when the photo sensor is activated and save them as a vector.
2) Identify when the column numbers in this vector have a decent skip- this will indicate a break point
3) Extract the column numbers only for those break points- they represent the exact start of the photo sensor activation.

Below is an example in R of what this data frame will look like. (This was created using dummy data)

<img width="317" alt="Screen Shot 2024-06-21 at 8 46 55 PM" src="https://github.com/Private-Projects237/ONR/assets/81386436/d02336c9-b0e6-458e-9a7e-e58766bf4879">


## Part 4: Shifting Markers

Once we create a data frame that contains all initial photo sensor activation latencies, then we will need to extract every single stimulus marker and their latency `EEG1.event.latency`. EEG1 is an object that contains only stimulus markers (meaning response and focus markers are not present). Each marker latency would then be subtracted from the closest latency of initial photo sensor activation. The grand median latency difference is then how much each marker latency would be moved by. 


## Part 5: What does this look like visually?

- We should visually inspect if the logic from above is actually making a difference in the data. We can be certain that it is by comparing the markers before we make the shift

![Markers Before Correction](https://github.com/Private-Projects237/ONR/assets/81386436/fea5f153-066b-4097-ae9b-775c58eb53cc)

- To the markers after we make the shift.

![Markers After Correction](https://github.com/Private-Projects237/ONR/assets/81386436/e634e068-eb11-47ad-a747-a64e96ad092d)

- Notice that the green S markers were moved to exactly when the photo sensor is **initially** activated. 

# Is the median latency difference the same for every file?

The answer is **yes**, however let's see how we come to this conclusion.

Following the same logic above, we created code that goes into each EEG recording with photo sensor data and identifies the following:

1) Total number of photo sensor activations in the recording
2) The median latency difference for each recording.

This information is saved in an excel file, which might become archived `0_EEG_DATA_WITH_MARKERS_REPORT_NEW`. When looking at the median differences across files, we noticed instantly that the great majority are very similar to each other. However, there were a few files that had median latency differences that were pretty far off the norm. Another excel file was created `0_EEG_DATA_WITH_MARKERS_VISUAL_INSPECTION` which is a copy of the previous excel file except a variable for visual inspection was introduced. More than 120 EEG files were manually investigated to see if the latencies did shift over as expected. The files that had good markers shifts had their median latency differences graphed in R.

- From this we can see that the great majority of files had a median differences of ~ 50 milliseconds. Additionally the range of this graphs is ~ 34 milliseconds. Overall this confirms that we can interpolate marker shift placement while knowing that it should not affect the data all that much.

<img width="638" alt="Screen Shot 2024-06-23 at 10 38 42 AM" src="https://github.com/Private-Projects237/ONR/assets/81386436/4eda3dc5-5733-40ce-972b-0a202423d5a0">


# Creating a master marker shifting excel sheet

Several scripts were written to give us the information that we have from above. These were the main take aways:

1) All median latency differences are between 40 and 74 milliseconds.
2) The grand median latency difference is about 52 milliseconds with a standard deviation of 6 milliseconds.
3) Any recording with less than 2,800 photo sensor activations is unreliable
4) If there is no photo sensor data or if the data is present but poor (< 2,800 activations) then we can interpolate them with the grand mean latency difference. 

Therefore we can create a MATLAB script that checks for no or poor quality photo sensor data and interpolate the latency difference between it and marker latencies using the grand median of 52 milliseconds. This information will all be contained in the excel file `0_EEG_DATA_WITH_MARKERS_MASTER_REPORT`,

<img width="1376" alt="Screen Shot 2024-06-23 at 11 42 53 AM" src="https://github.com/Private-Projects237/ONR/assets/81386436/9cd3291f-7655-42e2-bc86-72ab723fff2e">


# MATLAB Code to create the 0_EEG_DATA_WITH_MARKERS_MASTER_REPORT

## Part 1: Loading EEG file names with unsynchronized markers

```
% Get the names of the files that need to have their markers synchronized
Unsynchronized_Markers_files = dir('M:\EEG_XDFs_Copy\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\\');

% Create a for loop that keeps only real files present from the folder
AllFileNames = {};
for i = 1:length(Unsynchronized_Markers_files)
    if Unsynchronized_Markers_files(i).isdir == 0 % check if the file is not a directory
        AllFileNames{end+1} = Unsynchronized_Markers_files(i).name;
    end
end

%Use the endsWith function to find the location of where the .set files
EEGIndx = endsWith(AllFileNames, '.set');

%Use the location of the .eeg files to extract them and save only them
EEGFiles = AllFileNames(EEGIndx);


% Remove empty cells from rsEEG files vector
EEGFiles = EEGFiles(~cellfun('isempty',EEGFiles));
```

## Part 2: Creating empty lists


```
% Create a list to save the EEG file names
EEG_files = [];

% Create a list to save any errors
EEG_errors = [];

% Create a list to save the average latency differences
Median_latency_difference_sec = [];

% Create a list to save Interpolation status
Interpolation_Status = [];

% Create a list with the number of columns that represent photo sensor
% activation
Photo_Sensor_Activation_Duration_Sec = [];

% Create a list that contains the number of Photo Sensory Activations
Photo_Sensor_Activation_Count = [];

% Create a list that contains the average duration of a single photo sensor
% activation
Avg_Single_Photo_Sensor_Activation_Duration_Sec = [];
```

## Part 3: Identify photo sensor data quality

While this script looks intimidating based on the number of if statements and for being inside a massive for loop, it is not that bad. The script starts by loading an EEG file and then doing the following:

- 1) Checks if AUX information is present
- 2) Checks if the Photo Sensor is flatline 
- 3) Checks if there are too few photo sensor activations
- 4) Checks if the median latency difference is out of range



```
% Run the for loop
for ii = 1:length(EEGFiles)

    % Extract the current EEG file
    Current_File = EEGFiles{ii};
    EEG_files{ii} = EEGFiles{ii};

    % Load in the files
    EEG = pop_loadset('filename',Current_File,'filepath', ...
        'M:\EEG_XDFs_Copy\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\\');

    % Aux If statement
    if length(EEG.chanlocs) < 34

        % Output if there are no AUX present
        EEG_errors{ii} = 'Missing AUX information';
        Interpolation_Status{ii} = 'Yes'
        Median_latency_difference_sec(ii) = .052;

    else

        % Show all numbers without scientific notation
        format bank
        
        % Save information from AUX 3 and divide each value by the median
        % value of the photosensor. 
        Photo_Sensor = EEG.data(35,:)/median(EEG.data(35,:));
        
        % Obtain the latency when the photosensor exceeds 4
        threshold = 4; % Define the threshold value
        
        % Find the column names (numbers) where the photosensor is activated
        Photo_Sensor_Activation_Latency = find(Photo_Sensor > threshold);
   
        % Use the length to obtain the duration
        Photo_Sensor_Activation_Duration_Sec(ii) = length(Photo_Sensor_Activation_Latency)/500;

        if length(Photo_Sensor_Activation_Latency) == 0

            % Output if there is no Photo Sensor
            EEG_errors{ii} = 'No PhotoSensor';
            Interpolation_Status{ii} = 'Yes'
            Median_latency_difference_sec(ii) = .052;

        else 

            % Identify the latency when the photo sensor gets activated 
            Photo_Sensor_Starts_Latency = [];
        
            % If there is a mistmatch in column numbers from present to the previos
            % then note that as a Photo Sensor Stating Latency
            iii = 1;
        
            for i = 2:length(Photo_Sensor_Activation_Latency);
        
                if Photo_Sensor_Activation_Latency(i) ~= Photo_Sensor_Activation_Latency(i-1) + 1
        
                    Photo_Sensor_Starts_Latency(iii) = Photo_Sensor_Activation_Latency(i);
                    iii = iii + 1;
        
                end
            
            end

            % Use the length to obtain the photo sensor activation counts
            Photo_Sensor_Activation_Count(ii) = length(Photo_Sensor_Starts_Latency);

            % Calculate the average photo sensor activation duration
            Avg_Single_Photo_Sensor_Activation_Duration_Sec(ii) = Photo_Sensor_Activation_Duration_Sec(ii)/Photo_Sensor_Activation_Count(ii);

            % Check if photo sensor data is poor
            if Photo_Sensor_Activation_Count(ii) < 2800
            
                EEG_errors{ii} = 'Poor PhotoSensor Data';
                Interpolation_Status{ii} = 'Yes';
                Median_latency_difference_sec(ii) = .052;

            else 
                % Save EEG as EEG1 and extract the latency of stimulus markers.
                EEG1 = EEG;
                Stimuli_Events = startsWith({EEG1.event.type},'S');
                
                EEG1.event = EEG1.event(Stimuli_Events);
                All_Stimuli_Latency = [EEG1.event.latency];
                
                % Identify for each stimulus latency the latency of photo sensor
                % activation that is closets to it. 
            
                Latency_difference = []
                
                for i = 1:length(All_Stimuli_Latency)
            
                    % Subtract all Photo Sensor Start Latencies from the current Marker
                    % Presentation Latency
                    Latency_Differences = abs(Photo_Sensor_Starts_Latency - All_Stimuli_Latency(i));
            
                    % Find the index of the minimum difference
                    [~, minIndex] = min(Latency_Differences);
            
                    % Subtract the Stimulus Marker Presentation Latency FROM the
                    % closest Photo Sensor Activation Latency
                    Latency_difference(i) = Photo_Sensor_Starts_Latency(minIndex) - All_Stimuli_Latency(i);
                
                end
        
                % Note down the last two data for these lists
                EEG_errors{ii} = '-';
                Interpolation_Status{ii} = 'No';
                Median_latency_difference_sec(ii) = median(Latency_difference)/500
     

                % Checks to see if the median latency difference is in the
                % appropriate range
                if Median_latency_difference_sec(ii) < .040 || Median_latency_difference_sec(ii) > .074
                    
                    EEG_errors{ii} = 'Latency difference outside 40-74 ms';
                    Interpolation_Status{ii} = 'Yes';
                    Median_latency_difference_sec(ii) = 0.052;
                
                end

            end
        
        end

    end

end
```

## Part 4: Saving this information as an excel file


```
% Create a table
Output_Tablev2 = table(EEG_files', ...
    Photo_Sensor_Activation_Count', ...
    Photo_Sensor_Activation_Duration_Sec', ...
    Avg_Single_Photo_Sensor_Activation_Duration_Sec', ...
    EEG_errors', ...
    Interpolation_Status',...
    Median_latency_difference_sec', ...
    'VariableNames', {'EEG Files', ...
    'Photo Sensor Activation Num',...
    'Total PS Activation (Sec)',...
    'Avg Single PS Activation Duration (Sec)',...
    'Errors',...
    'Interpolation Status',...
    'Median Latency Difference (sec)', ...
    });



% Set the directory to save this info in
cd('M:\EEG_XDFs_Copy_2')

% Save the table as an Excel file
writetable(Output_Tablev2, '0_EEG_DATA_WITH_MARKERS_MASTER_REPORT.xlsx');
```

