# Overview

The following R script is to identify subjects from our general sample that have ROTC and or Military experience to be used in our pilot analysis. The code is broke down into 4 parts.

- Part 1: General data cleaning (Day 0)
- Part 2: Extracting and sub-grouping ROTC and/or Military sample
- Part 3: Identifying current vs former
- Part 4: Creating and saving the Comprehensive Descriptives


## Part 1: General data cleaning

The `root folder` is not shown but available in the original script.

```
# Load in Packages
library(tidyverse)
library(readxl)

# Load in the Questions
Data <- read_excel("Raw/ONRQuestionnaires_Raw.xlsx")

# Extract the descriptive names of the data
Data.Questions <- Data[1,] %>%
  select(ID, `ROTC Exp1`:`ROTC Exp7`, ME1:ME9, FEE1:FEE5)

# Convert ID into numeric
Data$ID <- as.numeric(Data$ID)

# Drop NA's in the ID column
Data <- drop_na(Data, ID)

# Select variables of interest
Military.Exercise.data <- Data %>%
  select(ID, `ROTC Exp1`:`ROTC Exp7`, ME1:ME9, FEE1:FEE5)
```

## Part 2: Extracting and sub-grouping ROTC and/or Military sample

A variable was created that identifies if a subject has any military experience based on self-report. From the groups that do, they will be extracted and then sun-grouped into the following

1) ROTC Only
2) Military Only
3) ROTC and Military Only

```
# Create a variable indicating military or ROTC experience
Military.Exercise.data <- Military.Exercise.data %>%
  mutate(ROTC.Military.status = case_when(
    `ROTC Exp1` == "Yes" ~ "Yes",
    ME1 == "Yes" ~ "Yes",
    TRUE ~ "No"
  ))

# Save our pilot sample
Pilot.sample <- Military.Exercise.data %>%
  filter(ROTC.Military.status == "Yes")

# Quality check
sum(is.na(Pilot.sample$`ROTC Exp1`))
sum(is.na(Pilot.sample$ME1))

# Create the three groups
Pilot.sample <- Pilot.sample %>%
  mutate(Group = case_when(
    `ROTC Exp1` == "Yes" & ME1 == "No" ~ "ROTC Only",
    `ROTC Exp1` == "No" & ME1 == "Yes" ~ "Military Only",
    `ROTC Exp1` == "Yes" & ME1 == "Yes" ~ "ROTC & Military",
    TRUE ~ "Error"
  )
)
```

## Part 3: Identifying current vs former

- Current: Currently in ROTC or commissioned out of ROTC or are currently in the military
- Former: Currently no longer in ROTC and/or are a veteran 

```
# Obtain all possible responses to staying in the program or former
unique(Pilot.sample$`ROTC Exp3`)
unique(Pilot.sample$ME3)

# Create a former vs current
Pilot.sample <- Pilot.sample %>%
  mutate(Current = case_when(
    `ROTC Exp3` == "Yes" | `ROTC Exp3` == "No, I commissioned out of the program" | ME3 == "Yes" ~ "Current",
    `ROTC Exp3` == "No, I am no longer in the program" | ME3 == "No (I am Veteran)" ~ "Former",
    TRUE ~ "Error"
  )
 )

```


## Part 4: Creating and saving the Comprehensive Descriptives

```
# Transform the data to save it for the Comprehensive Descriptives
Pilot.sample2 <- select(Pilot.sample, ID, Pilot = ROTC.Military.status)
Pilot.sample2 <- mutate(Pilot.sample2, ID = as.numeric(ID))

# Load in demographic information
demographics <- read_excel("Processed/demographics.xlsx")

# Join the datasets
Comprehensive.Descriptives <- demographics %>%
  full_join(Pilot.sample2, by = "ID")

# Add values for non-pilot subjects
Comprehensive.Descriptives <- Comprehensive.Descriptives %>%
  mutate(Pilot = ifelse(is.na(Pilot), "-", Pilot))

# Create a save pathway for Notes
save.pathway <- paste(Root.Folder,"/Processed/Comprehensive.Descriptives.xlsx", sep="")

# Save the Notes as a CSV
write.xlsx(x = Comprehensive.Descriptives, save.pathway)
```


# Quality Control


## Only have Military/ROTC subjects in this sample

```
unique(Pilot.sample$Group)
unique(Pilot.sample$ROTC.Military.status)
```

## Did not miss any Military/ROTC subjects from the general sample

```
# Save our pilot sample
Not.Pilot.sample <- Military.Exercise.data %>%
  filter(ROTC.Military.status == "No")

view(Not.Pilot.sample)
```