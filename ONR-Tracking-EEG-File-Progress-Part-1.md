# Overview

As we see in the main home page there are many preprocessing steps that each GnG EEG file has to go through before making it to the final stage, which is the ERP creation/saved as a text file. We need to verify every GnG file at each preprocessing step to then manually determine if a file did not make it past a stage due to code error or poor data quality. We are only interested in Pilot IDs right now so files that are associated to subjects with background in ROTC or the military will not be included. Fortunately, code already made copies of only Pilot ID raw data and saved them in the `M:\EEG_XDFs_Copy\EEG_DATA_PILOT` directory, so the code for this script will only be following these files throughout the cleaning and ERPs creation process. 

## Part 1: Extract all file names from `EEG_DATA_PILOT`

```
library(tidyverse)

# Set working directory
setwd("M:/EEG_XDFs_Copy/EEG_DATA_PILOT")

# Load in the .xdf files
all.xdf.files <- list.files(pattern = ".xdf")

# Keep only the GnG files
GnG.xdf.files <- all.xdf.files[grepl("GnG", all.xdf.files, ignore.case = TRUE)]

# Convert into a dataframe
Pilot.File.Tracker <- data.frame(GnG.xdf.files = GnG.xdf.files)

# Create a variable that includes these file names without the extension
Pilot.File.Tracker$File.Names = gsub(".xdf", "",Pilot.File.Tracker$GnG.xdf.files)
```

## Part 2: Extract all the files that have a marker CSV created from MoBI Lab

```
# Obtain the file names from extracted markers directory
setwd("M:/EEG_XDFs_Copy/EEG_DATA_PILOT_CSV_Files")

# Obtain the names of all the text files
all.txt.files <- list.files(pattern = ".txt")

# Convert into a dataframe
GnG.txt.files <- data.frame(Marker.txt.files = all.txt.files)

# Create a variable that includes these file names without the extension
GnG.txt.files$File.Names = gsub(".txt", "",GnG.txt.files$Marker.txt.files)
```

## Part 3: Obtain the file names of GnG that had unsynchronized markers introduced

```
# Set working directory
setwd("M:/EEG_XDFs_Copy/EEG_DATA_WITH_MARKERS_UNSYNCHRONIZED")

# Obtain the names of all the text files
unsynchronized.markers.set <- list.files(pattern = ".set")

# Convert into a dataframe
unsynchronized.markers.set <- data.frame(Unsynchronized.markers = unsynchronized.markers.set)

# Create a variable that includes these file names without the extension
unsynchronized.markers.set$File.Names = gsub(".set", "",unsynchronized.markers.set$Unsynchronized.markers)
```


## Part 4: Extracting file names that had their markers synchronized to the photo sensor

```
# Set working directory
setwd("M:/EEG_XDFs_Copy_2/0_EEG_DATA_WITH_MARKERS")

# Obtain the names of all the text files
Synchronized.markers.set <- list.files(pattern = ".set")

# Convert into a dataframe
Synchronized.markers.set <- data.frame(Synchronized.markers = Synchronized.markers.set)

# Create a variable that includes these file names without the extension
Synchronized.markers.set$File.Names = gsub(".set", "",Synchronized.markers.set$Synchronized.markers)
```

## Part 5: List the files that had their markers renamed

```
# Set working directory
setwd("M:/EEG_XDFs_Copy_2/0_EEG_DATA_WITH_RENAMED_MARKERS")

# Obtain the names of all the text files
Renamed.markers.set <- list.files(pattern = ".set")

# Convert into a dataframe
Renamed.markers.set <- data.frame(Renamed.markers = Renamed.markers.set)

# Create a variable that includes these file names without the extension
Renamed.markers.set$File.Names = gsub(".set", "",Renamed.markers.set$Renamed.markers)
```

## Part 6: Create a data frame with information of files from all of these directories

```
# Left Join all of these datasets together
Pilot.File.Tracker.Part1 <- Pilot.File.Tracker %>%
  left_join(GnG.txt.files, by = "File.Names") %>%
  left_join(unsynchronized.markers.set, by = "File.Names") %>%
  left_join(Synchronized.markers.set, by = "File.Names") %>%
  left_join(Renamed.markers.set, by = "File.Names") %>%
  select(-File.Names) 
```

![File Tracker Part 1](https://github.com/Private-Projects237/ONR/assets/81386436/ddb95798-39f1-43ea-a570-7ba12cd45890)

- Above is an example of the output from this tracker code. Notice if the file name is present in a column, then that means it is present in that directory. If there is a blank in one of the cells then that indicates the file is not there. For example, `054_Day3_GnG.set` is not present in the renamed column. This is because this file had errors (not yet investigated) during the MATLAB script that renamed markers. Thus, this file did not make it past this stage. 