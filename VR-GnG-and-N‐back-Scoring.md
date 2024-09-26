# Overview

The function of this R script is to clean and score GnG and N-back data into respective CSV files for analysis. The script is broken down into the following 7 parts.

- Part 1: Load in GnG and N-back data
- Part 2: Cleaning GnG data
- Part 3: Cleaning Nback data
- Part 4: Scoring the GnG
- Part 5: Scoring Nback GnG
- Part 6: Saving the scored data locally
- Part 7: Saving the scored data on the server

There is also a *Quality Control* section where visual data inspection confirms the code from these chunks are functioning as intended.


## Part 1: Load in the data

- Loads GnG and Nback data

```
# Set working directory
setwd("C:/Users/lledesma.TIMES/Documents/ONR/GnG_and_Nback_behavioral_data_preprocessing/Processed Data")

# Load in the data
GnG.original <- read.csv("GnG.day.type.added.csv")
Nback.original <- read.csv("Nback.day.type.added.csv")
```

## Part 2: General data cleaning (GnG)

- Removes Day 0's and incorrectly saved Visitor Log date files
- Keeps rows from the 5 GnG conditions/blocks
- Introduces a `Trial.Type` variable

```
# Remove Day 0 from our dataset or problematic day types (not noted in the visitor log)
GnG.removed.days <-  GnG.original %>%
  filter(!(Day.Type %in% c("Day 0", "Date not saved in the Visitor Log")))


# Keep only the 5 conditions of interest
GnG.5.conditions <- GnG.removed.days %>%
  filter(BlockName %in% c("Colors and Shape",
                          "Colors and Shape with fixed ISI",
                          "Colors  Shape  and Arrow",
                          "Color  Shape and Reverse Arrow",
                          "Saber Color Matching"))

# Add a Trial.Type variable
go.trials <- c("G1", "G5", "G8", "G12")
GnG.trial.type <- GnG.5.conditions %>%
  mutate(Trial.Type = ifelse(ItemID %in% go.trials, "Go", "No-Go"))
```

## Part 3: General data cleaning (N-back)

- Removes Day 0's and incorrectly saved Visitor Log date files
- Keeps rows from the 5 GnG conditions/blocks
- Introduces a `Trial.Type` variable

```
# Remove Day 0 from our dataset or problematic day types (not noted in the visitor log)
Nback.removed.days <- Nback.original %>%
  filter(!(Day.Type %in% c("Day 0", "Date not saved in the Visitor Log")))

# Keep only the 4 conditions of interest
Nback.4.conditions <- Nback.removed.days %>%
  filter(BlockName %in% c("2-Back AR w ND",
                          "2-Back AR w D",
                          "2-Back AR w ND",
                          "2-Back RAR w D"))

# Add a Trial.Type variable
all.Nback.sessions <- list()

# Create a 'file.name' for file extraction
Nback.file.names <- Nback.4.conditions %>% select(UserID, Day.Type) %>% group_by(UserID, Day.Type) %>% unique()

# Run the loop 
for(ii in 1:nrow(Nback.file.names)) {
  
  # Extract the ID in the list
  current.ID <- Nback.file.names$UserID[ii]
  
  # Extract the  Day Type in the list
  current.Day.Type <- Nback.file.names$Day.Type[ii]
  
  # Use ID and Day Type to subset one CSV file from the Nback
  current.Nback <- Nback.4.conditions %>%
    filter(UserID == current.ID & Day.Type == current.Day.Type)
  
  # Split the Figure variable to obtain the sequence of shown stimuli and save that as a separate data frame
  split.Figure.df <- str_split(current.Nback$Figure, pattern = "_") %>%
    do.call(rbind,.) %>%
    data.frame() %>%
    select(-X3)
  
  # Give them names associated with what is being measure
  names(split.Figure.df) <- c("Shape", "Sequence")
  
  # Introduce them into the main Nback dataframe
  current.Nback2 <- cbind(current.Nback, split.Figure.df)
  
  # Add the second variable that duplicates ItemID and shifts it down two rows
  current.Nback2$ItemID2 <- c("-", "-", current.Nback2$ItemID[1:(length(current.Nback2$ItemID)-2)])
  
  # Use the second variable to identify target trials by marking matching rows as 'Target
  current.Nback2 <- current.Nback2 %>%
    mutate(Trial.Type = case_when(
      
      ItemID == ItemID2 & Sequence %in% c(2:19) ~ "Target",
      ItemID != ItemID2 & Sequence %in% c(2:19) ~ "Non-Target",
      TRUE ~ "First/Second Trial"
      
    )) %>%
    select(UserID, BlockID, ItemID, ItemID2, Trial.Type, everything())
  
  # Save this manipulation into the list
  all.Nback.sessions[[ii]] <- current.Nback2
}

# Save the list with the transformation back as a dataframe
Nback.trial.type <- all.Nback.sessions%>%
  do.call(rbind,.) %>%
  data.frame()
```

### Part 4: Scoring the GnG

- Creates a data set with the proportion of correct trials for every subject for each condition (5), trial type (2), and testing day (3). A subject that completed all testing days should have 30 rows attributed to them.

- Creates a dataset with mean reaction time for correct trials only. 

```
# Every subject should have 30 rows: 2 (trial types) x 5 (BlockName) x 3 (Days) = 30
GnG.grouped.Trial.Type <- GnG.trial.type %>%
  group_by(UserID, BlockName, Trial.Type, Day.Type) %>%
  mutate(trial.mean.correct = round(mean(Correct),2),
         mean.score = round(mean(ItemScore)),
         trial.num = length(Correct)) %>%
  ungroup() %>%
  select(UserID, BlockName, Trial.Type, Day.Type, mean.score, trial.mean.correct, trial.num) %>%
  unique()

# Create another data frame that reduced dimensions but only for correct reaction times of Go-Trials
GnG.grouped.Reaction.Time <- GnG.trial.type %>%
  group_by(UserID,Trial.Type, Correct, BlockName, Day.Type) %>%
  summarize(mean.RT = mean(TimeToImpact))
```

## Part 5: Scoring the N-back

- Creates a data set with the proportion of correct trials for every subject for each condition (4), trial type (2), and testing day (3). A subject that completed all testing days should have 24 rows attributed to them.

- Creates a dataset with mean reaction time for correct trials only. 

_ Creates another data set similar to the first except it scores based on reaction. This dataset operationalizes performance by hitting the object while ignoring if it was in the direction of the arrows or not. 

```
# Create a data frame with N-back performance based on performance for the correct variable
Nback.grouped.Trial.Type <- Nback.trial.type %>%
  group_by(UserID, BlockName, Trial.Type, Day.Type) %>%
  summarize(trial.mean.correct = round(mean(Correct),2),
            mean.score = round(mean(ItemScore)),
            trial.num = length(Correct))

# Create another data frame that reduced dimensions but only for correct reaction times of Nback
Nback.grouped.Reaction.Time <- Nback.trial.type %>%
  group_by(UserID,Trial.Type, Correct, BlockName, Day.Type) %>%
  summarize(mean.RT = mean(TimeToImpact))

### Additionally- we are going to save this data frame to the Nback as a reaction to a target trial being correct
# This means that it ignores trials being wrong by not hitting with the arrows.
Nback.grouped.Reaction.Target <- Nback.trial.type %>%
  group_by(UserID, BlockName, Trial.Type, Day.Type) %>%
  mutate(target.mean.reacted = round(mean(Reacted),2),
         trial.num = length(Reacted)) %>%
  ungroup() %>%
  select(UserID, BlockName, Trial.Type, Day.Type, target.mean.reacted, trial.num) %>%
  unique()
```

## Part 6: Save the data locally


```
# Set the save directory
setwd("C:/Users/lledesma.TIMES/Documents/ONR/GnG_and_Nback_behavioral_data_preprocessing/Processed Data")

# Save the data
write_csv(x = GnG.grouped.Trial.Type,
          file = "GnG.trial.type.csv")

write_csv(x = GnG.grouped.Reaction.Time,
          file = "GnG.reaction.time.csv")

write_csv(x = Nback.grouped.Trial.Type,
          file = "Nback.trial.type.csv")

write_csv(x = Nback.grouped.Reaction.Time,
          file = "Nback.reaction.time.csv")

write_csv(x = Nback.grouped.Reaction.Target,
          file = "Nback.target.reacted.csv")
```


## Part 7: Save the data on the server


```
# Set another save directory
setwd("M:/Qualtrics_Data/Processed data/VR Performance")

# Save the data
write_csv(x = GnG.grouped.Trial.Type,
          file = "GnG.trial.type.csv")

write_csv(x = GnG.grouped.Reaction.Time,
          file = "GnG.reaction.time.csv")

write_csv(x = Nback.grouped.Trial.Type,
          file = "Nback.trial.type.csv")

write_csv(x = Nback.grouped.Reaction.Time,
          file = "Nback.reaction.time.csv")

write_csv(x = Nback.grouped.Reaction.Target,
          file = "Nback.target.reacted.csv")
```


# Quality Control

We will be running tests on the data frames that are used before scoring since if something is wrong here then all following datasets will have mistakes. 

## Proportion of Go/No-Go and Target/Non-Target trials

- GnG has 80% Go trials and 20% No-Go trials
- Nback has 70% Distractor, 10% First 2 trials, and 20% Target trials

```
prop.table(table(GnG.trial.type$Trial.Type))
prop.table(table(Nback.trial.type$Trial.Type))
```

## Only Day's 1-3

```
unique(GnG.trial.type$Day.Type)
unique(Nback.trial.type$Day.Type)

```

## Only saved conditions of interest

- GnG has 5 conditions
- Nback has 4 conditions

```
unique(GnG.trial.type$BlockName)
unique(Nback.trial.type$BlockName)
```



