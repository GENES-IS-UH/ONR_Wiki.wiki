# Overview

There are three main goals for this script. The first is to read in all streams within an XDF file. The second is to save this information into a folder. The last step is to save an EEG file that contains the markers embedded within. These functions are all from the MoBILab plugin in EEGLAB.

### Reading in Streams

`data_SourceXDF` = This function reads in .xdf files. Needs to know the location/name of the .xdf file and you must specify a location for the folder that it will automatically create. This folder will contain all the stream information and the EEG with the markers that we need.

```
% Load the streams
AllStreams_list = dataSourceXDF(File_Name, MoBI_Folder);
```

| actiCHamp Stream  | Marker Stream | VR Head Stream |
| ------------- | ------------- |------------ |
| <img width="462" alt="Screenshot 2024-11-27 at 4 12 10 AM" src="https://github.com/user-attachments/assets/b0159f41-c528-4c79-994d-13442d36e90e">|  <img width="462" alt="Screenshot 2024-11-27 at 4 12 17 AM" src="https://github.com/user-attachments/assets/dedd06ce-0fd5-4965-8b8a-1b9ef4b7e817"> |  <img width="462" alt="Screenshot 2024-11-27 at 4 12 22 AM" src="https://github.com/user-attachments/assets/6f7c6070-157e-4570-a38b-cfee9f5e604b">|


| Right Hand Strea  | Left Hand Stream | Eye-Tracking Stream |
| ------------- | ------------- |------------ |
|  <img width="462" alt="Screenshot 2024-11-27 at 4 12 26 AM" src="https://github.com/user-attachments/assets/ffd12eb5-351b-4586-9bf7-e9eab2da91d9">| <img width="462" alt="Screenshot 2024-11-27 at 4 12 30 AM" src="https://github.com/user-attachments/assets/6604b300-a3dd-4a0c-8dc1-fecaee8ebf0e"> | <img width="462" alt="Screenshot 2024-11-27 at 4 12 37 AM" src="https://github.com/user-attachments/assets/c3f7cbae-2419-4956-9436-38911b9aac0c">|

| Successful Ouput  | 
| ------------- | 
| <img width="399" alt="Screenshot 2024-11-27 at 4 12 45 AM" src="https://github.com/user-attachments/assets/8d261765-5772-42e8-8d2d-4e6bf30c5af2">| 

### Merging EEG and Markers

`export2eeglab` = is the function that mergers the EEG and the markers. Both need to be specified in the parameters for this to work,

```
% Save the EEG without Aux and Markers into MoBi Folder
AllStreams_list.export2eeglab(actiStreamNum, markerStreamNum);
```

| Export Table  | 
| ------------- | 
| <img width="399" alt="Screenshot 2024-11-27 at 4 12 45 AM" src="https://github.com/user-attachments/assets/8d261765-5772-42e8-8d2d-4e6bf30c5af2">| 
