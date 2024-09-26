# Overview

The goal of this script is to create an excel sheet with the following information:
- ONR IDs
- Demographics (Age, Sex, Ethnicity)
- Completion Status
- Indian Status

The function of this code is to load and bind the four following excel sheets.

- Screener Qualified
- Screener SONA Qualified
- SharePoint IDs
- Visitor Log

Each are needed to produce a data frame that contains the age of subjects when they did their 'Day 0' and their sex. 

The code is broken down into the following chucks to make it easier to interpret.

- Part 1: General data cleaning of the qualified screener
- Part 2: General data cleaning of the SONA qualified screener
- Part 3: Binding the two screeners together
- Part 4: Loading in the SharePoint IDs
- Part 5: Merging the "SharePoint IDs with the binded screeners
- Part 6: Calculating study completion and cleaning Day 0 dates (Visitor Log)
- Part 7: Creating the variable age from visit day 0
- Part 8: Saving demographic data

There is also a **Quality Control** section where visual data inspection confirms the code from these chunks are functioning as intended.


## Part 1: General data cleaning for the Qualified Screener

- Load the Qualified Screener
- Rename the variables
- Select variables of interest
- Modify the email to be all lower case and remove any extra spaces

The `root folder` is not shown but available in the original script. 

```
# Load in Packages
library(tidyverse)
library(readxl)
library(lubridate)

# Load in the data for the Qualified Screener
headers <- read_excel("Raw/Qualified_Screener.xlsx", col_names = T)
Qualified_Screener <- read_excel("Raw/Qualified_Screener.xlsx", skip = 1, col_names = T)

# Rename using the names from headers
names(Qualified_Screener) <- names(headers)

# Obtain name, Email and Sex
Qualified_Screener <- Qualified_Screener %>%
  select(first.name = Q95,
         last.name = Q96,
         Email = Q94,
         Sex,
         Race = RE1,
         Ethnicity = RE2,
         Caregiver.Country = Q104)

# Mutate the email so all emails are lower case
Qualified_Screener$Email <- tolower(Qualified_Screener$Email)

# Just in case, make sure there are no spaces in the emails
Qualified_Screener$Email <- gsub("\\s+", "", Qualified_Screener$Email)

# Create an Indian vs nonIndian group
Qualified_Screener$Indian.Status <- ifelse(Qualified_Screener$Caregiver.Country == "India", "Indian", "not-Indian")

```

## Part 2: General data cleaning for the SONA Qualified Screener

- Load the SONA Qualified Screener
- Rename the variables
- Select variables of interest
- Modify the email to be all lower case and remove any extra spaces

```
# Load in the SONA Qualified data
headers2 <- read_excel("Raw/SONA_Screener.xlsx", col_names = T)
Sona_Screener <- read_excel("Raw/SONA_Screener.xlsx", skip = 1, col_names = T)

# Rename using the names from headers2
names(Sona_Screener) <- names(headers2)

# Obtain name, Email and Sex
Sona_Screener <- Sona_Screener %>%
  select(first.name = Q95,
         last.name = Q96,
         Email = Q94,
         Sex,
         Race = RE1,
         Ethnicity = RE2,
         Caregiver.Country = Q104)

# Mutate the email so all emails are lower case
Sona_Screener$Email <- tolower(Sona_Screener$Email)

# Just in case, make sure there are no spaces in the emails
Sona_Screener$Email <- gsub("\\s+", "", Sona_Screener$Email)

# Create an Indian vs nonIndian group
Sona_Screener$Indian.Status <- ifelse(Sona_Screener$Caregiver.Country == "India", "Indian", "not-Indian")
```

## Part 3: Bind the Qualified and SONA (kinda)

- Save the emails in SONA that are not present in Qualified Screener
- Bind these two datasets into a Final Screener

```
# Save Sona Screeners whose emails are not present in Qualified
SONA_Emails_Not_In_Qualified_Screener <- Sona_Screener %>%
  filter(!(Email %in% Qualified_Screener$Email))


# Bind these Screener information together
Final.Screener <- rbind(Qualified_Screener,
                        SONA_Emails_Not_In_Qualified_Screener)
```

## Part 4: Load in the general study IDs

These IDs are called PilotIDs in the SharePoint but that is a misnomer. These are the current IDs from the general study.

- Load the general study data
- Rename the variables
- Select variables of interest
- Modify the email to be all lower case and remove any extra spaces

```
# Load the data
General_IDs <- tibble(read_csv("Raw/PilotIDs.csv"))

# Select variables of interest
General_IDs <- General_IDs %>%
  select(ID = ParticipantID,
         Participant.Name = `Participant Name`,
         Email,
         DOB = Birthdate) %>%
  arrange(ID) %>%
  mutate(ID = as.numeric(ID))

# Mutate the email string so they are all lower case
General_IDs$Email <- tolower(General_IDs$Email)

# Just in case, make sure there are no spaces in the emails
General_IDs$Email <- gsub("\\s+", "", General_IDs$Email)

# Change DOB into a date variable
General_IDs$DOB <- mdy(General_IDs$DOB)
```

## Part 5: Join the general study IDs with the screener information

Join the datasets into one final dataset with both IDs and demographic information. We want to drop an NAs from the IDs column.

```
# Join this to the Qualified Screener
General_IDs.joined <- General_IDs %>%
  left_join(Final.Screener, by = "Email")

# Drop any NA's for ID
General_IDs.joined <- drop_na(General_IDs.joined,ID)
```

## Part 6: Calculating study completion and cleaning Day 0 dates (Visitor Log)

- Load in the Visitor Log
- Calculate completion by NA's present in study dates
- Clean Day 0 date

```
# Load in the Visitor Log
Vis.Log <- read_excel("Raw/VisitLog.xlsx")

# Calculate completion status
Vis.Log.Days <- select(Vis.Log, ID, `Day 0 Date`, `Day 1 Date`, `Day 2 Date`, `Day 3 Date` )

# Drop rows that are missing data for ID
Vis.Log.Days <- drop_na(Vis.Log.Days, ID)

# Count the number of columns per row that are NOT missing
Vis.Log.Days$Completed.Days <- rowSums(!is.na(Vis.Log.Days)) - 1
Vis.Log.Days <- mutate(Vis.Log.Days, Complete = ifelse(Completed.Days == 4,
                                                       "Completed",
                                                       "Partial"))
Vis.Log.Days2 <- select(Vis.Log.Days, ID, Completed.Days, Complete)

# Join this information back into Vis.Log
Vis.Log <- Vis.Log %>%
  left_join(Vis.Log.Days2, by = "ID")


# Select the variables of interest
Vis.Log <- Vis.Log %>%
  select(ID, Day0 = `Day 0 Date`, Completed.Days, Complete)

# Some data cleaning
Vis.Log$ID <- as.numeric(Vis.Log$ID)
Vis.Log$Day0 <- substr(x = Vis.Log$Day0, start = 1, stop = 10)
Vis.Log$Day0 <- ymd(Vis.Log$Day0)

# Drop any NA's from ID
Vis.Log <- drop_na(Vis.Log, ID)
```

## Part 7: Use the Visitor Log Day 0 to create age

```
# Join the datasets
General_IDs.Vis.Log.joined <- General_IDs.joined %>%
  left_join(Vis.Log, by = "ID")

# Calculate Age
General_IDs.Vis.Log.joined <- General_IDs.Vis.Log.joined %>%
  mutate(Age.Weeks = difftime(Day0, DOB, units = "weeks"),
         Age = round(as.numeric(Age.Weeks)/52,1))
```


## Part 8: Saving the demographics data

After confirming that the codes from **Quality Control** showed no issues, identifiable information was removed and the Sex, DOB, and Age for each ID was saved.

```
# Remove Identifiable Information
demographics <- General_IDs.Vis.Log.joined %>%
  select(ID, DOB, Age, Sex, Race, Ethnicity, Completed.Days, Complete, Indian.Status)

# Create a save pathway for Notes
save.pathway <- paste(Root.Folder,"/Processed/demographics.xlsx", sep="")

# Save the Notes as a CSV
write.xlsx(x = demographics, save.pathway)
```

# Quality Control

## First names matched correctly

Visual inspection of the first names from the screeners and from the general study are the same. This shows that the merger between the two datasets was successful
```
General_IDs.Vis.Log.joined %>%
  select(ID, Participant.Name, first.name, last.name) %>%
  view()
```

## Missing Sex or DOB

The code below would return any IDs that have missing Sex or DOB, which would indicate that the merger between datasets was unsuccessful. The code did not turn anything back- so all of these two data were accounted for. 

```
General_IDs.Vis.Log.joined %>%
  filter(!complete.cases(DOB,Sex))
```

## Duplicate IDs

This code would return any IDs that were duplicates in the dataset- there were none. 

```
General_IDs.joined$ID[duplicated(General_IDs.joined$ID)]
```

