# Overview 

This script creates an excel file that contains all of the Pilot EEG data that is ready for preprocessing. Additionally, files that have been merged are also in this list while the recording parts are discarded. Thus, this is a cleaned version of files that need to be preprocessed. Additionally the excel file contains the pathways to where these files are located to make the cleaning process easier. Lastly, there is a count variable that indicates how many GnG EEG files are present for each Pilot ID.

This script is broken down into five parts:

- Part 1: Loading in the Pilot IDs
- Part 2: Loading in the renamed and merged .set file names
- Part 3: Creating a dataset with these files + merged and removes the parts
- Part 4: Identifying which of these GnG EEG file names are from the Pilot
- Part 5: Saving the Pilot EEG files


## Part 1: Loading in Pilot IDs


```
library(tidyverse)
library(openxlsx)

# Set the working directory
setwd("C:/Users/lledesma.TIMES/Documents/ONR/ROTC_Military_IDs")

# Load in the Pilot Sample
Pilot <- read.csv("Pilot.sample.csv")

# Extract the Pilot IDs
Pilot.IDs <- Pilot$ID

# Create a function to add zeroes
adding_zeroes <- function(x) {

  if(nchar(x) == 1) {
    
    return(paste("00",x,sep =""))
  
  } else if(nchar(x) == 2) {
      
    return(paste("0",x,sep=""))
  
  } else {
    
    return(paste(x))
  }
    
}

Pilot.IDs <- sapply(Pilot.IDs, adding_zeroes)
```


## Part 2: Load in renamed files and renamed merged files


```
# Set working directory
setwd("M:/EEG_XDFs_Copy_2/0_EEG_DATA_WITH_RENAMED_MARKERS")

# Save this as a data frame with the directory
Renamed.Markes.files <- list.files(pattern = ".set")

Renamed.Markers.df <- data.frame(file_names = Renamed.Markes.files,
                                 pathway = getwd())

# Set working directory
setwd("M:/EEG_XDFs_Copy_2/0_EEG_DATA_WITH_TWO_OR_MORE_MERGES")

Merged.files <- list.files(pattern = ".set")

Merged.files.df <- data.frame(file_names = Merged.files,
                              pathway = getwd())
```


## Part 3: Create a dataset with the merged files while excluding its parts

```
# Delete file names from renamed markers if they had to be merged
Merged.files.partial <- substr(Merged.files, 1,8)
Merged.files.partial <- paste(Merged.files.partial, collapse = "|")

Renamed.Markers.df2 <- Renamed.Markers.df[!grepl(pattern = Merged.files.partial, x = Renamed.Markers.df$file_names),]


# Merge this dataset with the Merged files
Final.Data <- rbind(Merged.files.df, Renamed.Markers.df2)
```


## Part 4: Identify which of these files are Pilot

```
# Identify if they are Pilot or not
Pilot.IDs.collapsed <- paste(Pilot.IDs, collapse ="|")

# Create a Final data frame
Final.Data <- Final.Data %>%
  mutate(Pilot = ifelse(grepl(pattern = Pilot.IDs.collapsed,
                              x = file_names), 
                        "Yes",
                        "No"))

# Extract the ID for each file
Final.Data <- Final.Data %>%
  mutate(ID = as.numeric(sub("_(.*)", "", file_names))) %>%
  arrange(ID)


# Create a variable that indicates the number of recordings present for each ID
Final.Data <- Final.Data %>%
  left_join(count(Final.Data, ID), by = "ID")


# Filter out to only include Pilot IDs
Final.Data.Pilot <- Final.Data %>%
  filter(Pilot == "Yes")
```


## Part 5: Save the Pilot GnG EEG file names


```
# Save this data
setwd("M:/EEG_XDFs_Copy_2")

write_xlsx(x = Final.Data.Pilot, "Pilot EEG GnG Ready for Preprocessing.xlsx")
```