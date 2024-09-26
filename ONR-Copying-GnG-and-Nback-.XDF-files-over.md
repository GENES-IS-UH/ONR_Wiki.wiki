## Overview

We need to copy EEG files for three reasons:

1) TIMES recommended it so we accidentally do not override any raw EEG data,
2) The following processing steps introduces folders into the directory, which will dirty the directory that the raw files are stored in.
3) Combines all .xdf files from VR Room1 and VR Room 2

The code can be broken down into the following four parts:

- Part 1: Obtaining all the .xdf files and their pathways from VR Room 1 and VR Room 2
- Part 2: Combining these file names and pathways into one dataset
- Part 3: Removing files from this dataset that have been processed through MoBi
- Part 4: Copy and paste over .xdf files that need to be processed through MoBi

## Part 1: Obtain all .xdf files and their pathways from VR Room 1 and VR Room 2

```
# Load in packages
library(tidyverse)

# Input Pathway(s) of interest that want to be copied
Pathway1 = 'M:/EEG_XDFs/EEG_DATA'
Pathway2 = 'M:/EEG_XDFs/EEG_DATA2'

# Input Pathways(s) that you want to copies to be saved in
Save_Pathway = 'M:/EEG_XDFs_Copy/EEG_DATA'


# Obtaining all the file names in the pathways
setwd(Pathway1)
Pathway1_Files <- list.files()

setwd(Pathway2)
Pathway2_Files <- list.files()

# Remove files from pathway 2 that are present in pathway 1
Pathway2_Files <- setdiff(Pathway2_Files, Pathway1_Files)


# Create to data frames containing the file names and pathways to the data
Pathway1.df <- data.frame(File_Names = Pathway1_Files,
                          Input_Pathways = Pathway1,
                          Save_Pathway = Save_Pathway) 

Pathway2.df <- data.frame(File_Names = Pathway2_Files,
                          Input_Pathways = Pathway2,
                          Save_Pathway = Save_Pathway) 
```

## Part 2: Combine these file names and pathway into one dataset

```
# Combine them together
EEG_Files_Pathways_df <- rbind(Pathway1.df, Pathway2.df)
```

## Part 3: Remove file names from this dataset if they have been processed through MoBi

```
#Remove names of files that have already been copied over to save time since
setwd("M:/EEG_XDFs_Copy/EEG_DATA")
Already_Copied_Files <- list.files()


# Delete rows where file_name matches values in Already_Copied_Files
EEG_files_to_copy <- EEG_Files_Pathways_df[!(EEG_Files_Pathways_df$File_Names %in% Already_Copied_Files), ]


# Save files that have GnG or Nback in the name
EEG_files_to_copy <- EEG_files_to_copy[grepl(pattern = "GnG|Nback",
                                                  EEG_files_to_copy$File_Names),]

```

## Part 4: Copying and pasting the remaining .xdf files to a copy directory

```
# Copy all of these files over
source_folder <- EEG_files_to_copy$Input_Pathways
destination_folder <- EEG_files_to_copy$Save_Pathway
file_name <- EEG_files_to_copy$File_Names

# for loop to copy over all of the files from the original source to the copy one we made
for(ii in 1:length(file_name)) {
  
  # Set the source and destination file arguments
  source_file <- file.path(source_folder[ii],file_name[ii])
  destination_file <- file.path(destination_folder[ii],file_name[ii])
  
  # Incorporate them into the file.copy function
  file.copy(source_file,destination_file)

}

```

