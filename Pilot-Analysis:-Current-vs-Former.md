# Overview




## Manual steps needed

1) Visit the previous scripts

## Part 1: General data cleaning

- Load in the Pilot Sample IDs and do some data cleaning
- Use the Visitor Log information to obtain how many testing days have been completed

```
# Save the data
setwd("~/ONR/ROTC_Military_IDs")

# Load in Pilot IDs
Pilot.sample <- read.csv("Pilot.sample.csv")

# Cleaning physical related questions
Pilot.sample <- Pilot.sample %>%
  rename(mild.exercise.hours.week = Phys..Free2_1,
         vigorous.exercise.hours.week = Phys..Free4_1)

# Transforming them into numeric
Pilot.sample$mild.exercise.hours.week <- as.numeric(Pilot.sample$mild.exercise.hours.week)
Pilot.sample$vigorous.exercise.hours.week <- as.numeric(Pilot.sample$vigorous.exercise.hours.week)

# Set working directory for Visitor Log
setwd("~/ONR/Visitor_log")

# Load in the Visitor Log
Vis.Log <- read_excel(list.files(pattern = "Visi"))

# Select Variables of Interest and rename them
Vis.Log <- Vis.Log %>%
  select(ID, 
         Day0 =`Day 0 Date`, 
         Day1 = `Day 1 Date`, 
         Day2 = `Day 2 Date`, 
         Day3 = `Day 3 Date`)

# Clean the dates (optional)
clean_dates_fun <- function(date) {
  
  cleaned.date <- substr(date, start = 1, stop = 10)
  
  return(cleaned.date)
}

Vis.Log <- Vis.Log %>%
  mutate(Day0 = clean_dates_fun(Day0),
         Day1 = clean_dates_fun(Day1),
         Day2 = clean_dates_fun(Day2),
         Day3 = clean_dates_fun(Day3))

# Calculate dates completed
Vis.Log$Completed.Days <- rowSums(!is.na(Vis.Log)) - 1

# Keep Only the ID and the number of days completed
Vis.Log.to.join <- Vis.Log %>%
  select(ID, Completed.Days) %>%
  mutate(ID = as.numeric(ID))

# Drop any rows that have NA for IDs
Vis.Log.to.join <- drop_na(Vis.Log.to.join, ID)

# Add another variable that is gives a complete status or not
Vis.Log.to.join <- Vis.Log.to.join %>%
  mutate(Complete = ifelse(Completed.Days == 4, "Complete", "Partial Data"))

# Join the Pilot data and the completed days together
Pilot.sample <- Pilot.sample %>%
  left_join(Vis.Log.to.join, by = "ID")
```
 
## Part 2:  Adding demographic data to the pilot sample

The process for obtaining demographic data is extensive and present here: [Extracting Demographics](https://github.com/Private-Projects237/ONR/wiki/Extracting-Demographics)

```
# Set the working directory for demographic data
setwd("~/ONR/Demographics")

# Load in demographic information
demo <- read.csv("demographics.csv")

# Add demographics to the Pilot sample
Pilot.sample <- Pilot.sample %>%
  mutate(ID = as.numeric(ID)) %>%
  left_join(demo, by = "ID")
```

## Part 3: Report descriptive statics between current and former ROTC (Complete Only)

```
# Nesting former and current ROTC/Military
Pilot.sample.nested <- Pilot.sample %>%
  filter(Complete == "Complete") %>%
  group_by(Current) %>%
  nest()

# Obtaining the following group differences
Pilot.sample.nested2 <- Pilot.sample.nested %>%
  mutate(count = map(data,nrow),
         mean.age = map(.x = data,.f = ~mean(.x$Age)),
         mild.exercise.hours.week.mean = map(.x = data,.f = ~mean(.x$mild.exercise.hours.week)),
         vigorous.exercise.hours.week.mean = map(.x = data,.f = ~mean(.x$vigorous.exercise.hours.week)))

#### For the report
Pilot.sample.nested2 %>%
  unnest(c(count, mean.age, mild.exercise.hours.week.mean, vigorous.exercise.hours.week.mean))

nrow(Pilot.sample)
table(Pilot.sample$Sex, Pilot.sample$Current)
table(Pilot.sample$Group, Pilot.sample$Current)
```

## Part 4: Load in VR Behavioral data and merge them to the Completed Pilot IDs


```
# Set the working directory
setwd("~/ONR/GnG_and_Nback_behavioral_data_preprocessing/Processed Data")

# Load in GnG and Nback behavioral data
GnG.performance <- read.csv("GnG.trial.type.csv")
GnG.RT <- read.csv("GnG.reaction.time.csv")
Nback.performance <- read.csv("Nback.trial.type.csv")
Nback.RT <- read.csv("Nback.reaction.time.csv")

# Only for completed days
Pilot.sample.completed <- Pilot.sample %>%
  filter(Complete == "Complete")

# Merge each (respectively with the Pilot IDs
Pilot.GnG.performance <- Pilot.sample.completed %>%
  left_join(select(GnG.performance,ID = UserID), by = "ID")

Pilot.GnG.RT <- Pilot.sample.completed %>%
  left_join(select(GnG.RT,ID = UserID), by = "ID")

Pilot.Nback.performance <- Pilot.sample.completed %>%
  left_join(select(Nback.performance,ID = UserID), by = "ID")

Pilot.Nback.RT <- Pilot.sample.completed %>%
  left_join(select(Nback.RT,ID = UserID), by = "ID")
```

## Part 5: Group differences


```


```
