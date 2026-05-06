# Overview

The following wikipage will be giving an overview of the preprocessed GnG EEG data structure. These data are saved as .mat files, which can be easily accessible using MATLAB. The data are saved in a manner that is consistent with [FieldTrip data structures](https://www.fieldtriptoolbox.org/development/datastructure/), so that FieldTrip related functions can still be compatible with the data.

### Loading in the data
- Within MATLAB, use the `load()` function to load in the .mat files and save that information into an object. You can then call the object name in the Command Window to view details of the different variables (fields) that are present within the data structure. 

```
% Example code
eegPathway = 'E:\MadeUpPathway\ONR\EEG_data\Final_Data';
eegFile = '001_Day1_GnG_all_trials_preproc.mat'; 
eegFullFile = fullfile(eegPathway, eegFile); % Use fullfile() to generate the full name of the file
data = load(eegFullFile); % load in the file saved within the object 'data'
```

### Data Structure Variable Names

Every preprocessed EEG data structure should have the exact same variable names, commonly referred to as fields. Here is a description of what each field name represents and what kind of data can be found nested within it. 
- **fsample**: a value representing the sampling rate, or the number of data points recorded per second (scalar). For EEG data, it is common to have it as 1,000 or 500 Hz and sometimes after preprocessing it can get downsampled to 250 Hz if the analysis does not need that much data. We kept it as 500 Hz (the same as the initial recording sampling rate) and that should be consistent across all EEG files.
- **elec**: a data structure with several fields that give information about the electrodes in the EEG recording. Specifically, the most important information are the names of the channels and what positions they have on the head. While I don't know the specifics, it's not very important. What is important is that having this information within our data structure allows us to use fancy EEG preprocessing or analyses functions through FieldTrip (e.g., generating topography plots, ICA again if needed, etc.).
- **sampleinfo**: a matrix that is x rows long, same number as number of trials, and two columns wide. This tells you the sampling-number when a trial begins and ends, and each row is a different trial. There are several advantageous in having this information in sampling units rather than time. However, if we wanted to know at what time the event began and ended, we can take the sampling-number and divide it by the sampling rate (converting it to seconds) and then again by 60 (converting it into minutes). As an example, if a trial had the sampling values 1610923 and 1611623 for a trial, we would know that this trial began at 1610923/(500 *60) = 53.6974 minutes and ended at 1611623/(500 *60) = 53.7207 minutes. 
- **trialinfo**: This data frame has three variables, but the one that actually matters is `.eventvalue`, this tells us the condition, label, and information about the trial that would be of interest for us. Basically think of this as a name for the trial. For example, the strings might say 'Correct_Practice_Color_and_Shape_Go', which gives us information on whether the trial is correct or not, what condition the trial corresponds to (Practice_Color_and_Shape), and whether that was a go or no-go trial. Also, the information in this vector corresponds with the same order as the latency information in `.sampleinfo`. This makes it easy to merge information from different fields since row numbers all correspond to the same trials.
- **trial**: This field contains the actual EEG data for each trial. So it is basically a list of cell arrays, and when you index the information from a cell array you will be able to see a matrix of data that represents the electrical information for each channel (row) across time (columns). Every single cell array should have the same sized matrix of EEG data. 
- **time**: Similar to the `.trial` field, this is also a list of cell arrays that contain 'time' information. Now this time information is distinct from when in the recording the EEG data were collected. Instead, it basically tells us how the time information for that trial was centered. In other words, we would except to see values that are negative and values that are positive, with the value 0 representing the point in time when the stimulus for the trial was presented. The negative values correspond to EEG data that occurred before the stimulus was presented (to get a sense of baseline activity) and the EEG activity that occurs after stimulus presentation is what we would be most interested in (however there are analyses where the EEG activity before stimulus presentation have shown predictive power on performance). The order in the list of cell arrays for time information directly correspond to the order of EEG trial data in `.trial`. 
- **label**: A cell array that gives you information about the names of the EEG channels in the recording. If the recording had other channels (e.g., breathing belt, EKG), it would also be present in this vector. However, those channels were removed during the preprocessing stage since their presence would have been a nuisance to the EEG cleaning process. Additionally, the order in which the labels are presented correspond with the rows in the EEG data within `.trial`.  
- **cfg**: This is a configuration file. Essentially, when using FieldTrip functions, they keep a log of what transformations were made to the data plus some outputs. I have also generated several custom functions and created a variable within the field to log quality control for the EEG recording. 

| Viewing the Data Structure within the Command Window |
|------------------------------------------------------|
| <img width="243" height="213" alt="Screenshot 2026-05-05 at 7 45 03 PM" src="https://github.com/user-attachments/assets/32f835a0-35d8-44d3-b039-2bad47612ca7" /> | 


### Indexing Information

To see the information within each of the field, just write the name of the object followed by a dot ('.') and then the name of the field. Below are examples of exploring each field.

```
% Exploring each field
data.fsample
data.elec
data.sampleinfo
data.trialinfo
data.trial
data.time
data.label
data.cfg
```

You can also explore fields nested within this fields using the same indexing notation if the fields are structure or tables. A quick way to know the class of each field is by writing the '.' after the data object name and reading it in a scroll box that appears.

| Scroll Box with Data Structure Info |
|-------------------------------------|
| <img width="299" height="220" alt="Screenshot 2026-05-05 at 8 27 04 PM" src="https://github.com/user-attachments/assets/f2472253-32d9-4e23-a160-a3df340546f4" /> |

```
% Exploring fields within fields
data.elec.balance
data.cfg.toolbox
data.trialinfo.eventvalue
```

Different indexing schemes work for different types of data structures. For example, if you want to extract the matrix information nested within a cell in the trial field, you would want to use something like this.

```
% Extracting a EEG single trial 
 data.trial{1}
```

There are many other ways to extract data types, however this is the end of where I feel comfortable in explaining since I always forget how to index data within MATLAB and need to spend time reminding myself. However, AI can be a great help with this.

### Data Quality

I do want to spend time discussing about the data quality aspect within the `.cfg.preproc` file. This is something that is completely novel, in the sense that everything within this data structure is a byproduct of my custom code, so there are no online tutorials on it unlike the information I mentioned above, which is explained in FieldTrip guides [Intro FieldTrip Guide](https://www.fieldtriptoolbox.org/walkthrough/). Anyway, what manipulations were done to the data are available by using `cfg.preproc.history`. Additionally within each preprocessing step, information is contained within it that informs how that step essentially went. However, for easier access of the quality of the data, you can use `.cfg.preproc.summary`. It contains information on what the starting ERP markers were, how many trials and channels were removed, what those channels were, how many trials had electrodes interpolated within them, what different thresholds were used for specific preprocessing steps (e.g., linenoise was attenuated using 60 Hz filter), and basically a frequency count of surviving (preprocessed) ERP trials. 


### Single Recording ERP Analysis (Really More like Descriptives)

Below showcases the great advantage to saving the data in the FieldTrip format. With some minor data tweaks in the first few rows, we can use the function `ft_timelockanalysis()` to generate ERPs of interest for both correct Go and NoGo trials in the 'Color and Shape condition'. From there, we can use the `ft_multiplotER()` function to plot the ERP data. For more information on how to use these functions, along with other cool FieldTrip functions, please visit: [From raw data to ERP](https://www.fieldtriptoolbox.org/workshop/paris2019/handson_raw2erp/) and [Preprocessing of EEG data and computing ERPs](https://www.fieldtriptoolbox.org/tutorial/sensor/preprocessing_erp/). But be mindful these data are already clean so just skip down to the good part.  

```
% Convert marker strings to actual numbers (needed for follow-up functions)
cleaned = strrep(data.trialinfo.eventvalue, 'Correct_Color_and_Shape_Go', '10');
cleaned = strrep(cleaned, 'Correct_Color_and_Shape_NoGo', '11');
data.trialinfo.labelnum = str2double(cleaned); % new label name

% Average across trials for the markers of interest
cfg = [];
cfg.trials = ismember(data.trialinfo.labelnum, [10]);
correct_Go_avg = ft_timelockanalysis(cfg, data);

cfg.trials = ismember(data.trialinfo.labelnum, [11]);
correct_NoGo_avg = ft_timelockanalysis(cfg, data);

% Take the difference (we care for the .avg field)
cfg = [];
cfg.operation = 'x1-x2';          % or 'subtract'
cfg.parameter = 'avg';
Nogo_minus_Go_avg = ft_math(cfg, correct_NoGo_avg, correct_Go_avg);

% Plot the NoGo minus Go ERP across trials
cfg = [];
cfg.layout = 'standard_1005.elc';
cfg.interactive = 'yes';
cfg.showoutline = 'yes';
ft_multiplotER(cfg, correct_NoGo_avg, correct_Go_avg)
```

Below are plots showing the averaged ERP data for correct NoGo and Go trials in the Color and Shape condition only. Notice that in the figure to the right, that shows an averaged ERP across channels within central electrodes, that the No-Go trial produced a much more positive activity response between 300 and 600 ms compared to Go trials, which is consistent with a P300 effect for a GnG. In other words, these graphs essentially function as QC that the EEG data are reflecting what we should expect in this type of paradigm. 

| Full ERPs Across All Channels | ERPs Aggregated Within Central Channels |
|-------------------------------|-----------------------------------------|
| <img width="452" height="437" alt="Screenshot 2026-05-05 at 8 55 55 PM" src="https://github.com/user-attachments/assets/a41360b6-073d-4236-acd4-79bdb9660b9b" /> | <img width="781" height="521" alt="Screenshot 2026-05-05 at 8 56 19 PM" src="https://github.com/user-attachments/assets/085f1f79-7cf0-46f5-b2c8-9830cef60091" /> |



