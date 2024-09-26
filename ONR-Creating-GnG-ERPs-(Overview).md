# Overview

For a step by step guide on how to do this using another project as a template, click here: [KBB Developing MMN ERPs](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-Developing-MMN-ERPs)

The function of this page is to explain the details that go into creating ERPs from cleaned EEG data. This page is broken into 10 parts and will include some of the code from the final script that automates this.

- Part 1: Moving correct Go and No-Go response marker latencies
- Part 2: Identifying the frequency and types of markers
- Part 3: Creating an Event List
- Part 4: Creating Assigned Bins
- Part 5: Extracting Epochs
- Part 6: Segmentation Rejection
- Part 7: Assessing how many segments survived
- Part 8: Computing the ERP averages
- Part 9: Extracting the ERP data as a text file
- Part 10: Saving Segment Information


## Part 1: Moving correct Go and No-Go response marker latencies

This was an unforeseen circumstance that was discovered around Part 4 in this script. Before explaining let's recall how the GnG and the scoring of trials work in terms of markers. A correct Go trial will require the subject to hit a shape quickly, thus the latency for this marker will be pretty short. On the other hand, the correct marker for the No-Go trials will have a much longer latency. This is because the subject needs to refrain from hitting the shape for an extended period of time. Once that time is completed then the trial will be finished, and the correct response marker will appear ~1.75 seconds after the stimulus presentation marker. 

If we were to extract epochs without taking this into account (Part 5), the correct markers for No-Go trials will be clipped out, thus there will be no correct No-Go trials included in the analysis. Either that or both correct and incorrect trials will be included, both of which we do not want. To get around this problem, we can create code to decrease the latency for both correct Go trials and No-Go trials. However, we do not want to decrease it too much that the response marker comes before the stimulus marker. Thus, the best solution is to make the response marker latency identical to that of the stimulus but then add .25 seconds to it. Therefore, all correct response markers will now be .25 seconds after the stimulus presentation (Go and No-Go trials from the Color and Shape Condition).

The code below **ONLY** fixes this issue for the 'Color and Shape' GnG condition. This is the condition with the very simple version of the GnG. This is because this for loop requires the string name of the markers before changing them to numeric values. If you change the markers to numeric values then this code will not work at all (the numeric markers WILL move over and can be visually inspected, however, for some reason they will still not be capture in the extracting epoch portion). 

```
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

```

Visual inspection of the markers shows that the code worked as intended. The code above will actually show their string marker names when plotting, but this is confusing to investigate. Here we have plotted the markers around Part 3 in the script after they have been changed to numeric values. Again, these markers were shifted before they were renamed to numeric values in Part 2.  

![Decrease the latency of correct response for No Go trials](https://github.com/Private-Projects237/ONR/assets/81386436/5f142c55-b945-49c9-99b1-183a82839190)


## Part 2: Identifying the frequency and types of markers

For the GnG, there are 5 conditions made up of 'Go' and 'No-Go' trials. Additionally this number should remain consistent with 168 'Go' trials and 42 'No-Go' trials for each condition. Thus there are a total of 1,050 trials (168 + 42 = 210 * 5 = 1,050). Each trial can also be scored as correct or incorrect. The frequency of correct/incorrect markers will vary person to person based on performance but will add up to 1,150. There are 100 more response trials than total condition trials because they are from the practice sessions. We can use the `pop_squeezevents(EEG)` function to confirm this. Again, this function only works if ERPLAB is installed.


![Screen Shot 2024-06-25 at 9 16 14 AM](https://github.com/Private-Projects237/ONR/assets/81386436/b1fe8262-0876-4183-b594-fada9c0571fc)

## Part 3: Creating an Event List

We need to assign a numeric value to each of the marker names we have in the recordings. The marker names will be associated with the following numbers (Go trials are odd and NoGo are even):

1 = Colors and Shape Go trial

2 = Colors and Shape NoGo trial

3 = Colors and Shape fixed IS Go trial

4 = Colors and Shape fixed IS NoGo trial

5 = Colors Shape Arrow Go trial

6 = Colors Shape Arrow NoGo trial

7 = Colors and Shape Reverse Arrow Go trial

8 = Colors and Shape Reverse Arrow NoGo trial

9 = Saber Color Matching Go trial

10 = Saber Color Matching NoGo trial

21 = Correct trial

22 = Incorrect trial

The correct and incorrect trials were easy to establish since the original response markers indicate whether or not the trial was correct. 

```
% Create an event list - and modify marker string names to numeric
EEG  = pop_creabasiceventlist( EEG , 'AlphanumericCleaning', 'on', ...
    'BoundaryNumeric', { -99   1   2 3 4 5 6 7 8 9 10 21 22}, ...
    'BoundaryString', { 'boundary  ' ...
    'Colors_and_Shape_Go_trial  ' ...
    'Colors_and_Shape_No_Go_trial' ...
    'Colors_and_Shape_fixed_ISI_Go_trial' ...
    'Colors_and_Shape_fixed_ISI_No_Go_trial' ...
    'Colors_Shape_Arrow_Go_trial' ...
    'Colors_Shape_Arrow_No_Go_trial' ...
    'Colors_Shape_Reverse_Arrow_Go_trial' ...
    'Colors_Shape_Reverse_Arrow_No_Go_trial' ...
    'Saber_Color_Matching_Go_trial' ...
    'Saber_Color_Matching_No_Go_trial' ...
    'Correct_Response' ...
    'Incorrect_Response'}, 'Eventlist', ...
    'M:\EEG_XDFs_Copy_2\4_ERPLAB\Event List\001_Day1_GnG_EventList.txt' );
```

After running this code we can run the function `pop_squezevents(EEG)` again and notice that the markers have been renamed to their numeric values. Additionally the frequency of these markers has not changed, which means we did this part correctly. 

![Renamed Markers to Numeric Values](https://github.com/Private-Projects237/ONR/assets/81386436/4571a0fb-9439-4113-a4b1-aeb2590cd8bc)

Lastly, you can also plot the data and notice that the markers have been changed. Below is a segment for the Color and Shape condition 'Go' trial (1) and 'No-Go' trial (2). Notice both of these trials are correct since they are followed by the marker 21. This is example data from `001_Day1_GnG`. Also notice this was a screenshot captured before the marker latencies for the responses were decreased. We can see how far the correct response (21) is from the No-Go trials (2). This was the issue we meant in Part 1.  

![Renamed Markers to Numeric Values (Scroll)](https://github.com/Private-Projects237/ONR/assets/81386436/0ca996d3-fc6f-4645-ba05-b77bcc6f2e43)



## Part 4: Creating Assigned Bins

This part is important because it sets up which markers are going to be compared to each other. Additionally you can make these markers conditional on a second marker, for example, a response marker. Thus we can use these bins to compare 'Go' and 'No-Go' trials in their respective condition and distinguish between correct and incorrect trials. Bins only need to be created one time and then they are loaded into the code. Each bin is created using a text file that can be manipulated inside of MATLAB


### Creating Bins for Color and Shape

```
bin 1
Color and Shape Go trial (Correct)
.{1}{21}

bin 2
Color and Shape NoGo trial (Correct)
.{2}{21}
```

### Creating Bins for Color and Shape fixed ISI

```
bin 1
Color and Shape fixed ISI Go trial (Correct)
.{3}{21}

bin 2
Color and Shape fixed ISI NoGo trial (Correct)
.{4}{21}
```

### Creating Bins for Color and Shape Arrow

```
bin 1
Color and Shape Arrow Go trial (Correct)
.{5}{21}

bin 2
Color and Shape Arrow NoGo trial (Correct)
.{6}{21}
```


### Creating Bins for Color and Shape Reverse Arrow

```
bin 1
Color and Shape Reverse Arrow Go trial (Correct)
.{7}{21}

bin 2
Color and Shape Reverse Arrow NoGo trial (Correct)
.{8}{21}
```

### Creating Bins for Saber Color Matching Condition 

```
bin 1
Saber Color Matching Go trial (Correct)
.{9}{21}

bin 2
Saber Color Matching NoGo trial (Correct)
.{10}{21}
```

## Part 5: Extracting Epochs

This part is important because this is where we extract all of the Go and No-Go trials from the Color and Shape condition and throw out the rest (other condition trials). This was possible from the assigned bin created and chosen in the previous section. This bin (and so will any of the others) will produce 210 trials (168 Go trials and 42 No-Go trials). However, this number will **not** tell you if the trials were correct or not. We can, however, figure this out here using additional code. First let's run the code that extracts these epochs. Again, this section will **not work** if Part 3 was not taken care of prior. 

```
    % Extract the epochs -400 to 1000 ms
    EEG = pop_epochbin( EEG , [-400.0  1000.0],  'pre');

    % Keep track of the Starting number of trials
    EEG_Starting_Trials_Num = EEG.trials;
```

Next we can write code to tell us exactly how many trials from the recording were correct or not. ERPLAB (I don't think) directly offers this information so we have to get creative with the code. The code from above changes the names of the markers again, this time into:

Go trial: 1 = 'B1(boundary)'
No-Go trial: 2 = 'B2(boundary)'

This change can be visually inspected in EEG.event

![EEG Event Data Structure](https://github.com/Private-Projects237/ONR/assets/81386436/61a0eb56-7b1e-4b22-8db6-2acbfe453e11)

Knowing this we can extract the frequency of Go and No-Go trials that are followed by a correct marker. Then this information can be saved into an object which will then be included in an excel sheet that reports on the output of the ERP creating process. 

```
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
```

## Part 6: Segmentation Rejection

We did not do any kinda of segmentation rejection so far in the preprocessing cleaning pipeline. I would guess that typically this is done much earlier in the preprocessing pipeline, such as when EEG signals are being filtered and re-referenced: [ONR Cleaning EEG Pipeline for ICA](https://github.com/Private-Projects237/ONR/wiki/ONR-Cleaning-EEG-Pipeline-for-ICA). This is because you want to remove any bad segments BEFORE running ICA or else the ICA can come out bad. Due to shortness in time and only having interest in eye components, this was not done but it should not affect the data quality too much. A big reason for not doing this is because ERPLAB has its own function of identifying and removing bad segments, without it shifting over other segments. 

We decided that any segments that contains activity larger than 70 or smaller than -70 microVolts would be flagged and deleted. The code that flags for these segments is as follows:

```
 % Identify bad segments
    EEG  = pop_artextval( EEG , 'Channel',  1:30, 'Flag',  1, 'LowPass',  -1, 'Threshold', [-70 70], 'Twindow', [ -400 1000] );
```

We can run this code and check the outcome by plotting the data. Notice this segment with noisy data is flagged by the code.


![Flagged Noisy Segment](https://github.com/Private-Projects237/ONR/assets/81386436/0f60744b-d8db-40b1-aa78-9071bbf1c09d)


We can then remove these segments using this code. This code is not from ERPLAB.

```
% Remove identified bad segments
    EEG = pop_rejepoch(EEG, EEG.reject.rejmanual, 0);
```

## Part 7: Assessing how many segments survived

It is good practice to keep track of not only the segment of data that survived the segmentation rejection process but also the number of correct Go and No-Go trials that survived as well. We can do this by repeating the same code from Part 5. Typically we do not keep subjects missing more than 20% or their data, so the information extracted here can help us determine if the ERP data should be included in the analysis or not. 

```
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
```

## Part 8: Computing the ERP averages

This part is code from ERPLAB. Each segment that corresponds to Go trials and No-Go trials will now be averaged together to create one segment respectively. This segment is the ERP of the recording. With this average we can now compare to see if the brain electrical activity from correct Go trials differs from the correct No-Go trials. 

Code wise we are computing the average and then saving it as an `.erp` file. Once we have an .erp file we can export the numeric values as a .txt file.

```
% Compute averaged ERPs
    ERP = pop_averager( EEG , 'Criterion', 'all', 'DQ_custom_wins', 0, 'DQ_flag', 1, 'DQ_preavg_txt', 0, 'ExcludeBoundary', 'on', 'SEM',...
     'on' );
    
    % Save the ERPs
    ERP = pop_savemyerp(ERP, ...
            'erpname', Current_eegFile_part, ...
            'filename', [Current_eegFile_part '.erp'], ...
            'filepath', 'M:\EEG_XDFs_Copy_2\4_ERPLAB\ERPset', 'Warning', 'on');
        
    % Load the saved ERPs
    ERP = pop_loaderp( 'filename', [Current_eegFile_part '.erp'], ...
        'filepath', 'M:\EEG_XDFs_Copy_2\4_ERPLAB\ERPset\' );
```

## Part 9: Exporting the ERPs as a text file

This is essentially what we wanted from the very beginning. This code creates two text files, one that contains the power values for the Go trial between -400 and 1000 ms, and the other the same but for the No-Go. These text files can then be imported into R and then analyzed. 

```
 % Export the ERPs as a text file
    pop_export2text( ERP, ['M:\EEG_XDFs_Copy_2\5_GnG ERPs means\' Current_eegFile_part '.txt'], [ 1 2], 'electrodes', 'on', 'precision',  4, 'time', 'on',...
    'timeunit',  0.001, 'transpose', 'on' );
``` 


## Part 10: Saving Segment Information

Because we did segmentation rejection in the ERP creating process, we need to document what the outcome of the segment removal was. This will inform us later on if the recording should be included in the analysis or not based on whether less than 20 % of the data was removed. Additionally, there is other important information included such as the starting trial numbers. If these numbers are 210 then it can inform us that something went wrong in this pipeline. 

```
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
```