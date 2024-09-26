# Overview

The function of this R script is to load in all CSV files that represent GnG or Nback data and add a testing day label. There are 10 parts to this script.

- Part 1: Extracting pathways to where GnG and Nback data is saved
- Part 2: Extracting all CSV names from computer 1
- Part 3: Extracting all CSV names from computer 2
- Part 4: Merging the CSV names from computer 1 and computer 2 into one dataset
- Part 5: Reading in all CSVs and mapping them into a main dataframe (all.data)
- Part 6: Extracting variables from each tibble (task type, testing date, computer number)
- Part 7: Introducing testing dates/day labels from the Visitor Log into the main dataset
- Part 8: Adding the testing day into the original CSVs
- Part 9: Splitting the data by task (GnG or Nback)
- Part 10: Saving the files

There is also a **Quality Control** section where visual data inspection confirms the code from these chunks are functioning as intended.


## Part 1: Extracting pathways to where GnG and Nback data is saved

Each GnG and Nback CSV file is saved in a subject's ID folder in one of two computers. The code below is obtaining the pathways for each subject's CSV data in both computers. `root folder` not shown below but available in the original script.

```
# Load in packages
library(tidyverse)
library(readxl)

# Create an empty character vector to store ID numbers
ID.numbers <- character(999)

# Use sprintf to format the values with leading zeros so it creates a vector with zeroes in front of each number smaller than 100
for (i in 1:999) {
  ID.numbers[i] <- sprintf("%03d", i)
}


# let's get the names of all the files in the folder for ONR Computer 1
file.names.UH_ONR <- list.files(paste(Root.Folder,"/UH-ONR",sep=""))

# let's get the names of all the files in the folder for ONR Computer 2
file.names.UH_ONR2 <- list.files(paste(Root.Folder,"/UH-ONR2",sep=""))

# Obtain the intersected IDs from both computers
intersect.IDs.UH_ONR <- intersect(file.names.UH_ONR,ID.numbers)
intersect.IDs.UH_ONR2 <- intersect(file.names.UH_ONR2,ID.numbers)
```

## Part 2: Extract all CSV file names for computer 1

The code below creates a dataframe with the name of each CSV file for each person in computer 1. 

```
cat("Extracting all CSV file names from Computer 1\n")

CSVs.UH_ONR <- list()

for(ii in 1:length(pathway.UH_ONR)) {
  #ii = 1
  # Changes the working directory to each pathway
  setwd(pathway.UH_ONR[[ii]])
  
  # Obtain the CSVs for the folder
  CSVs.current <- list.files()
  
  # Create a vector for the current ID and computer number (Repeat it by the number of CSVs present)
  current.ID <- rep(intersect.IDs.UH_ONR[ii], length(CSVs.current))
  current.pathway <- rep(pathway.UH_ONR[ii], length(CSVs.current))
  current.computer <- rep("Computer 1", length(CSVs.current))
  
  # Create a data frame including the ID, the pathway, CSV, and the computer number
  UH_ONR.df <- data.frame(ID = current.ID,
                          Pathway = current.pathway,
                          CSVs = CSVs.current,
                          Computer = current.computer) 
  
  # Extracts all the names of the CSVs located in that pathway + it's pathway
  CSVs.UH_ONR[[ii]] <- UH_ONR.df
}

CSVs.UH_ONR <- CSVs.UH_ONR %>%
  do.call(rbind,.) %>%
  data.frame()
```

## Part 3: Extract all CSV file names for computer 2


```
cat("Extracting all CSV file names from Computer 2\n")

CSVs.UH_ONR2 <- list()

for(ii in 1:length(pathway.UH_ONR2)) {
  #ii = 1
  # Changes the working directory to each pathway
  setwd(pathway.UH_ONR2[[ii]])
  
  # Obtain the CSVs for the folder
  CSVs.current <- list.files()
  
  # Create a vector for the current ID and computer number (Repeat it by the number of CSVs present)
  current.ID <- rep(intersect.IDs.UH_ONR2[ii], length(CSVs.current))
  current.pathway <- rep(pathway.UH_ONR2[ii], length(CSVs.current))
  current.computer <- rep("Computer 2", length(CSVs.current))
  
  # Create a data frame including the ID, the pathway, CSV, and the computer number
  UH_ONR.df <- data.frame(ID = current.ID,
                          Pathway = current.pathway,
                          CSVs = CSVs.current,
                          Computer = current.computer) 
  
  # Extracts all the names of the CSVs located in that pathway + it's pathway
  CSVs.UH_ONR2[[ii]] <- UH_ONR.df
}

CSVs.UH_ONR2 <- CSVs.UH_ONR2 %>%
  do.call(rbind,.) %>%
  data.frame()
```


## Part 4: Merging the CSV names from computer 1 and computer 2 into one dataset


```
cat("Removing redundant CSV files\n")

# Identify CSVs in Computer 2 that are not in Computer 1 (save non duplicate CSVs)
nonDuplicate.CSVs <- setdiff(CSVs.UH_ONR2$CSVs, CSVs.UH_ONR$CSVs)

# Overwrite the Computer 2 data frame with one containing only CSVs that are not in Computer 1
CSVs.UH_ONR2 <- CSVs.UH_ONR2 %>%
  filter(CSVs %in% nonDuplicate.CSVs)

# Merge the datasets from above
CSVs.merged.UH_ONR <- CSVs.UH_ONR %>%
  rbind(CSVs.UH_ONR2)

# Set a pause time for 1 second
Sys.sleep(1)
```

## Part 5: Reading in all CSVs and mapping them into a main dataframe (all.data)

To make the code computationally effective, we are essentially nesting in the code below. A dataframe called `all.data` gets created where the variable `tibbles` contains each original CSV data for all GnGs and N-backs for each subject. 

```
cat("Importing GnG and Nback CSV files into R\n")

# Read in the files
all.CSVs <- list()

for(ii in 1:nrow(CSVs.merged.UH_ONR)) {
  
  # Current file name and its pathway 
  current.csv <- paste(CSVs.merged.UH_ONR$Pathway[ii],  CSVs.merged.UH_ONR$CSVs[ii], sep="")
  
  # Read in and save the current CSV in a list
  read.csv <- read.csv(current.csv)
  
  # Mutate the csv to include which computer it came from
  read.csv$Computer <- rep(CSVs.merged.UH_ONR$Computer[ii], times = nrow(read.csv))
  
  # Save the mutated CSV
  all.CSVs[[ii]] <- read.csv
  
  # Name the list by the ID and CSV
  names(all.CSVs)[[ii]] <- paste(CSVs.merged.UH_ONR$ID[ii],CSVs.merged.UH_ONR$CSVs[ii])

  # Keeping track of progress
  if(ii %% 20 == 0)
    
    cat("Importing dataset ",ii," out of ",nrow(CSVs.merged.UH_ONR)," (",
        round(ii/nrow(CSVs.merged.UH_ONR),2)*100,"% done)","\n", sep="")
}


# Create a new data frame that will contain all CSV information
all.data <- data.frame(file.num = 1:length(all.CSVs))

# Use the map function to make a variable called tibble, where each row contains the full data from the VR CSV
all.data$tibbles <- map(all.CSVs, as_tibble)
```


## Part 6: Extracting variables from each tibble (task type, testing date, computer number)

We will now add variables to the main data frame `all.data` that give descriptions of the CSV data nested within the variable `tibbles`. We will be extracting the task type (GnG or Nback), the testing data, and the computer name. 

```
ID.list <- list()
testing.date <- list()
task.type <- list()
Computer.num <- list()

for(ii in 1:nrow(all.data)) {
  
  # Obtain the first tibble and save it into an object
  current.dataset <- all.data$tibbles[[ii]]
  
  # Extract the following information and save it to the all.data data frame
  ID.list[[ii]] <- unique(current.dataset$UserID)
  testing.date[[ii]] <- unique(substr(current.dataset$StartDate,1,10))
  Computer.num[[ii]] <- unique(current.dataset$Computer)
  
  
  if(gsub("[^a-zA-Z]", "", current.dataset$BlockID[1]) == "G") {
    task.type[ii] <- "Go/NoGo"
    
  } else if(gsub("[^a-zA-Z]", "", current.dataset$BlockID[1]) == "N") {
    task.type[ii] <- "N-back"
    
  }
  
}

# Add the lists back into the dataframe
all.data$ID <- unlist(ID.list)
all.data$Testing.Date <- unlist(testing.date)
all.data$Task.type <- unlist(task.type)
all.data$Computer.num <- unlist(Computer.num)
```


## Part 7: Introducing testing dates/day labels from the Visitor Log into the main dataset

We will use the information from the visitor log to label testing days for each subjecs. This information will added to the main dataset. `root folder` not shown below but available in the original script. 

```
# Load in the Visitor Log
VisitorLog.org <- read_excel("Raw/VisitLog.xlsx")

# Keep only the variables of interest
VisitorLog <- VisitorLog.org %>%
  select(ID, `Day 0 Date`, `Day 1 Date`, `Day 2 Date`, `Day 3 Date`)

# Convert visitor log into long
VisitorLog.Long <- VisitorLog %>%
  pivot_longer(-ID) %>%
  rename(Day.type = name,
         Date = value) %>%
  mutate(ID = as.numeric(ID),
         Day.type = substr(Day.type, 1, 5),
         Date = substr(Date,1,10))

# Convert all missing dates in the Visitor Log into "0"
VisitorLog.Long <- VisitorLog.Long %>%
  mutate(Date = ifelse(is.na(Date),"0",Date))

# Drop rows that have NAs for ID
VisitorLog.Long <- drop_na(VisitorLog.Long,ID)


# Create a for loop that adds the day type to the all.data data frame using the information from the Visitor Log
Day.type <- list()

for(ii in 1:nrow(all.data)) {
  
  # Extract the ID from the current row in all data
  current.ID <- all.data$ID[ii]
  current.Testing.Date <- all.data$Testing.Date[ii]
  
  # Use this ID to filter the rows of the Visitor Log that match with it
  filtered.VisitorLog <- VisitorLog.Long %>%
    filter(ID %in% current.ID)
  
  # If the Date from one of these rows matches the of the current all data row then copy over the Day type to all.data
  # If it does not then write that it is missing from the Visitor Log
  if(current.Testing.Date %in% filtered.VisitorLog$Date) {
    
    # Obtain the index (Boolean) to where this condition is true
    index <- filtered.VisitorLog$Date == current.Testing.Date
    
    # Save the correct day type
    Day.type[[ii]] <- filtered.VisitorLog$Day.type[index]
    
  } else {
    
    # Save that the date is missing from the Visitor Log 
    Day.type[[ii]] <- "Date not saved in the Visitor Log"
    
  }
  
}

# Add the Day.type list information into all.data
all.data$Day.type <- unlist(Day.type)
```


## Visualizing `all.data`


Below are the first 10 rows. We can see that the `tibbles` variable contains each CSV file and the other variables gives descriptives of the data such as the task type, the computer the data is located in, and the testing day. 


![Screen Shot 2024-06-02 at 5 38 09 PM](https://github.com/Private-Projects237/ONR/assets/81386436/05f80a42-5500-4e0b-9706-f662d4352d2e)


## Part 8: Adding the testing day into the original CSVs

This script will create a variable in each CSV called `Day.Type` that describes which testing day the data represents. The following responses are as follows
- Day 0
- Day 1
- Day 2
- Day 3

```
# Create a loop to add the Day type as a column into each tibble
for(ii in 1:nrow(all.data)) {
  
  # Obtain the tibble of the current row
  current.dataset <- all.data$tibbles[[ii]]
  
  # Add the Day type to this tibble, aka the original CSV file
  current.dataset$Day.Type <- rep(all.data$Day.type[ii], nrow(current.dataset))
  
  # Override the tibble in the all data data frame with the tibble that has a day type added
  all.data$tibbles[[ii]] <- current.dataset
}
```


## Part 9: Splitting the data by task (GnG or Nback)

The all.data dataset will now get split by task type.

```
# Save all the GnG data into a new object
all.GnG <- all.data %>%
  filter(Task.type == "Go/NoGo")

# Save all of the Nback data into a new object
all.Nback <- all.data %>%
  filter(Task.type == "N-back")

# Collapse both new objects into a single dataframe with all the tibbles (CSVs) stacked on top of each other
all.GnG.tibbles <- do.call(rbind, as.list(all.GnG$tibbles))
all.Nback.tibbles <- do.call(rbind, as.list(all.Nback$tibbles))
```


## Part 10: Saving the files

```
# Save the data as CSVs
write_csv(all.GnG.tibbles, "Processed/GnG.day.type.added.csv")
write_csv(all.Nback.tibbles, "Processed/Nback.day.type.added.csv")
```


# Quality Control

Quality control will come from the `all.data` dataset. The variable `tibbles` should be removed since it is no longer needed and the descriptor variables that remain will tell you all you need to know about the data for each subject. 

### Were all days labeled correctly?

```
all.data.no.tibbles <- select(all.data, - tibbles)
sum(is.na(all.data.no.tibbles$Day.type))
table(all.data.no.tibbles$Day.type)
```

### Who was not labeled correctly?

- a) Tester forgot to write in the date of testing
- b) Tester wrote the wrong date of testing
- c) The subject on day 0 finished data on two different dates (GnG/Nback practice on another date)
- d) The most up to date version of the Visitor Log was not downloaded

```
# Extract those not labeled correctly
all.data.no.tibbles %>%
  filter(Day.type == "Date not saved in the Visitor Log")
```


