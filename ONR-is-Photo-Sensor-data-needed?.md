This script loads in EEG data and using several if statement records potential errors that could be present with the markers.


## Part 1: General data loading

- Loads in all EEG data (.set) files that already have marker information embedded. 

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

## Part 2: Create empty lists

These empty lists will be collecting the following data from each file
- The EEG file name
- A description of an error if any
- The average latency difference between the photo sensor and the marker

```
% Create a list to save the EEG file names
EEG_files = []

% Create a list to save any errors
EEG_errors = []

% Create a list to save the average latency differences
Averange_latency_difference_sec = []
```

## Part 3: The complex if statements

There are essentially three if else statements in the code.
- The first checks to see if there are AUX channel present
- The next checks if there is photo sensor data activity present
- The last one still needs work. 

```
for ii = 1:length(EEGFiles)
    
    % Extract the current EEG file
    Current_File = EEGFiles{ii};
    EEG_files{ii} = EEGFiles{ii};

    % Load in the files
    EEG = pop_loadset('filename',Current_File,'filepath', ...
        'M:\EEG_XDFs_Copy\EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED\\');

    % Check for AUX data present 
    if length(EEG.chanlocs) >= 35

        % Save information from AUX 3 and divide each value by the median
        % value of the photosensor. 
        Photo_Sensor = EEG.data(35,:)/median(EEG.data(35,:));
        
        % Obtain the latency when the photosensor exceeds 4
        threshold = 4; % Define the threshold value
        
        % Find the column names (numbers) where the photosensor is activated
        Photo_Sensor_Activation_Col = find(Photo_Sensor > threshold);
        
        % Check to see if the length from above is equal to 0 or not
        if length(Photo_Sensor_Activation_Col) ~= 0

            % Let's get the average distance between the latency of all markers that
            % start with S and the photosensor activation latency
            % But first create a dummy EEG object to not override original data
            EEG1 = EEG;
            S_Events = startsWith({EEG1.event.type},'S');
            EEG1.event = EEG1.event(S_Events);
            
            S_latency = [EEG1.event.latency];
            
            Latency_difference = [];
            
            for i = 1:length(S_latency)
                Latency_difference(i) = min(abs(Photo_Sensor_Activation_Col - S_latency(i)));
            
            end
            
            % Save the average latency into a list
            Averange_latency_difference_sec(ii) = mean(Latency_difference)/500;
            
            % Save the error
            EEG_errors{ii} = 'Too early to tell';

        else

            % Output if there is no Photo Sensor
            EEG_errors{ii} = 'No PhotoSensor';
            Averange_latency_difference_sec(ii) = NaN;



        end
    

    else

        % Output if there are no AUX present
        EEG_errors{ii} = 'Missing AUX information';
        Averange_latency_difference_sec(ii) = NaN;
    
    
    end

end
```