Welcome to the ONR wiki!


## GitHub Protocol

- ONR Using GitHub protocol: [ONR Using Github Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Using-Github-Protocol)
- ONR Using Symbolic Links protocol [ONR Using Symbolic Links](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Using-Symbolic-Links)
- ONR Using MobaXterm protocol [ONR using MobaXterm protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-using-MobaXterm-protocol)
- ONR Using Parallel processing advantages [ONR Using Parallel Processing Advantages](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Using-Parallel-Processing-Advantages)

## Neuroimaging Pilot Protocols:
- ONR Hair Measuring protocol: [ONR Hair Measuring Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Hair-Measuring-Protocol)
- ONR Empatica protocol: [ONR Empatica Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Empatica-Protocol)
- ONR Oura Ring protocol: [ONR Oura Ring Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Oura-Ring-Protocol)
- ONR BrainCap protocol: [ONR BrainCap Recording Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-BrainCap-Recording-Protocol)
- ONR NIRx protocol: [ONR NIRx Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-NIRx-Protocol)
- ONR Dry-EEG recording protocol: [ONR Dry‐EEG Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Dry%E2%80%90EEG-Protocol)
- ONR Wet-EEG recording protocol: [ONR Wet‐EEG Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Wet%E2%80%90EEG-Protocol)
- ONR Renaming EEG File: [ONR Renaming EEG File](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Renaming-EEG-File)
- ONR Potential EEG Software Problems and their Solutions: [ONR EEG Software Problems + Solutions](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-EEG-Software-Problems---Solutions)

### MISC Protocols:

- FitBit Protocol: [ONR Fitbit Protocol](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Fitbit-Protocol)


# Main Script

---

<img width="1200" alt="Screenshot 2024-10-03 at 1 08 37 PM" src="https://github.com/user-attachments/assets/47b6e3b4-5c79-49e8-a026-90160c021495">


---

- Behavioral data is being saved in 7 different locations, four of which are shown above and be the focus of this pipeline (paper data, genetic/hormonal data, and RedCap data are not mentioned). 

- 4 data locations (raw):
    - Demographic related information is saved on SharePoint and TEAMS in spreadsheets. 
    - Survey data is saved on Qualtrics (cloud).
    - VR Behavioral data is saved locally on ONR Desktop computers as CSV files.
    - EEG and other time series data are saved locally on ONR Desktop computers as XDF files.

- The extraction of data is ***nearly*** automatic. 
    - Demographic information gets transferred to a OneDrive which then is accessible by scripts (However it does not work properly for SharePoint IDs so must be done manually, aka red line).
    - Qualtrics data can be downloaded directly using an API token
    - VR Behavioral data gets copied over to the sever, which makes it accessible to scripts
    - EEG and other time series data are also copied over to the server, which makes them accessible to scripts. 
- Main Main Script: [ONR Main Script](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Main-Script)
    - Creates the comprehensive descriptives (Section 1)
    - Scores some behavioral data (Section 2)
    - Scores the VR Data (Section 3)
    - Copies and pastes .XDF files to separate directory for preprocessing (Section 4)


### Main Script (Section 1): Comprehensive Descriptives

Information from these raw excel files creates the comprehensive descriptives.

1. SharePoint IDs
2. Qualified Screener
3. Qualified SONA Screener
4. Visitor Log
5. Qualtrics Military Experience

The two scripts below take these data to create the comprehensive descriptives. These two R scripts are called in the Main R Script. 

- **Part 1**: [ONR Extracting Demographics and Calculating Completion Status](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Extracting-Demographics-and-Calculating-Completion-Status)
- **Part 2**: [ONR Identifying ROTC Pilot Sample](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Identifying-ROTC-Pilot-Sample)

**OUTCOME (These data are not accurate to listed IDs to keep confidentiality)**

ID | DOB | Age | Sex | Race | Ethnicity | Completed.Days | Complete | Pilot
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | 5/16/1994 | 14 | Male | Black | Not Hispanic or Latino | 3 | Partial | -
2 | 7/21/2012 | 13.7 | Male | White | Not Hispanic or Latino | 4 | Completed | Yes
3 | 6/17/2021 | 25 | Female | White | Not Hispanic or Latino | 4 | Completed | -
4 | 12/30/1955 | 22.1 | Female | Asian | Not Hispanic or Latino | 4 | Completed | Yes
5 | 1/16/1994 | 20.6 | Male | White | Not Hispanic or Latino | 3 | Partial | -
6 | 2/9/2004 | 25.3 | Male | Black | Not Hispanic or Latino | 4 | Completed | Yes
7 | 5/3/1992 | 17.8 | Female | White | Not Hispanic or Latino | 4 | Completed | Yes


### Main Script (Section 2): Behavioral Scoring

- Scoring the CFIT: [CFIT Scoring](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/CFIT-Scoring)
- Scoring the ASVAB: [ASVAB Scoring](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ASVAB-Scoring)

### Main Script (Section 3): VR GnG and Nback Scoring

The CSV files containing performance for the GnG and Nback for all subjects for 3 testing days (not including Day 0) are save on the server. However, they are missing a variable which indicates what testing day that recording is for. The first script introduces this variable into each CSV file. The second uses this information to score accuracy and reaction time. 

- Assigning testing visits to VR tasks: [VR GNG and N-back day labeling](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/VR-GNG-and-N%E2%80%90back-day-labeling)
- Scoring performance for the GnG and Nback: [GnG and N-back scoring](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/VR-GnG-and-N%E2%80%90back-Scoring)


# XDF/EEG Preprocessing Pipeline (Part 1)

This section will describe some of the processing that needs to occur to the EEG data and other streams before data can be cleaned. We will start by explaining the location of the data, their structure, and modifications that are needed before cleaning can begin. Additionally, we will showcase an exclusion criteria embedded into the code, to prevent processing files that do not need to be processed. 

### Step 1: Reading the XDF files

- XDF files for the GnG and Nback contain information for the following 6 streams:
    - EEG recording (actiCHamp)
    - Marker information (for the EEG and eye tracking)
    - Left joystick movement
    - Right joystick movement
    - Eye tracking
    - VR headset movement

Each of these files need to be read in and saved respectively. Additionally, we can use the opportunity to merge EEG and marker streams together.

## Part 1: Saving Streams and Adding Markers to EEG data
---

<img width="929" alt="Screenshot 2024-11-24 at 7 31 51 PM" src="https://github.com/user-attachments/assets/90de9348-5dc2-455c-940c-6e0515aea19e">

---

The full scripts for this section are available here: [ONR-MBAP AddingMarkersToEEG](https://github.com/GENES-IS-UH/ONR_MBAP/tree/main/Preprocessing/AddingMarkersToEEG)
- ***Disclaimer:*** Do not run part 2 if part 1 is not yet completed. This may result in partial exported marker files!
- MATLAB Script: Loading and saving streams through MoBILab: [ONR Loading and Saving Streams (MoBILab)](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Loading-and-Saving-Streams-(MoBILab)) 
- MATLAB Script: Exporting Text Files
- MATLAB Script: Introducing Markers into EEG data: [ONR Introducing Markers into EEG data](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Introducing-Markers-into-EEG-data)


## Part 2: Synchronizing and Renaming Markers

---


<img width="1000" alt="Screenshot 2024-10-03 at 2 56 17 PM" src="https://github.com/user-attachments/assets/1b7d3da4-bfbf-4c71-8a87-773adb9d5084">



---



- MATLAB Script: Understanding marker and photo sensory activation latency discrepancies and interpolation: [ONR Marker and Photo Sensory Activation Latency Discrepancies and Interpolation](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Marker-and-Photo-Sensory-Activation-Latency-Discrepancies-and-Interpolation)
- MATLAB Script: Shifting the markers to the initial photo sensor activations: [ONR Shifting Markers to Photo Sensor Activation](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Shifting-Markers-to-Photo-Sensor-Activation)
- MATLAB Script: Renaming markers and tracking their frequency GnG: [ONR Renaming GnG Markers](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Renaming-Markers)
- MATLAB Script: Renaming markers and tracking their frequency Nback: [ONR Renaming Nback Markers]()

## Part 2: Cleaning the EEG data (Pilot Only)

<img width="1164" alt="Screen Shot 2024-06-27 at 10 08 00 AM" src="https://github.com/Private-Projects237/ONR/assets/81386436/d2363d14-7b65-42e4-8bd2-3e55126be1b9">



- R Script: Prioritizing Pilot IDs and handling mergers: [ONR Prioritizing Pilot and Mergers](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Prioritizing-Pilot-and-Mergers)
- MATLAB Script: Extracting the data within GnG condition boundary: [ONR Extracting GnG Condition Boundaries (Overview)](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Extracting-GnG-Condition-Boundaries-(Overview))
- MATLAB Script: Cleaning the EEG data for ICA: [ONR Cleaning EEG Pipeline for ICA](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Cleaning-EEG-Pipeline-for-ICA)
- MATLAB Script: Running Independence Component Analysis (ICA): [ONR Running ICA](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Running-ICA)
- MATLAB Script: Removing eye component artifacts: [ONR Eye Component Artifact Rejection](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Eye-and-Muscle-Component-Artifact-Rejection)


## Part 3: Understanding the Preprocessed EEG Data Structure

- We can think of this wikipage as a data dictionary to the data structure of the preprocessed (denoised) EEG data: [Overview of the Preprocessed GnG Single Trial ERP Data](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/Overview-of-the-Preprocessed-GnG-Single-Trial-ERP-Data)



# OUTDATED
## Part 3: Calculating the ERPs (Pilot Only)

![Creating the ERPs](https://github.com/Private-Projects237/ONR/assets/81386436/8d27f803-7e68-4855-a337-a63f220d2813)

- MATLAB Script: An overview of creating ERPs for GnG EEG data using ERPLAB: [ONR Creating GnG ERPs (Overview)](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Creating-GnG-ERPs-(Overview))
- MATLAB Script: Creating the ERPs for GnG EEG Color and Shape Condition: [ONR Creating ERPs for Color and Shape Condition](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Creating-ERPs-for-Color-and-Shape-Condition)

## Part 4: Main Organization Sheet

From above we can see that there are several steps that need to be taken before we get the final output we want, which is the ERP text files. Files can be lost along the way for several reasons, here are some examples.

1) There is no raw data for that file (Partial data from withdrawing or tester error)
2) Did not have marker information saved
3) Error with marker renaming code
4) Did not survive the EEG cleaning process

Thus, we need a system that keeps track of EEG file and identify how far they made it down the preprocessing pipeline. To do this we can use a main script in R that extract the file names from different directories that indicate just this. We will also have to take into account files that were merged since they will become dropped right before EEG cleaning but will be transformed into a new `_MERGED.set` file. 

- R script: Tracking the progress of files from raw data to files that are ready for EEG cleaning: [ONR Tracking EEG File Progress Part 1](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Tracking-EEG-File-Progress-Part-1)
- R script: Tracking the progress of files that need to be cleaned all the way to ERPs creation: [ONR Tracking EEG File Progress Part 2](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Tracking-EEG-File-Progress-Part-2)


## ONR Neuroimaging Analysis Plan
- [Neuroimaging Pilot EEG Analysis Plan](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/Neuroimaging-Pilot-EEG-Analysis-Plan)
- [Preprocessing pipeline to clean the wet-EEG data](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/Preprocessing-pipeline-to-clean-the-wet%E2%80%90EEG-data)




## Tests

- Testing Preprocessing .xdf files using small files [xdf preprocessing tests](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/xdf-preprocessing-tests)