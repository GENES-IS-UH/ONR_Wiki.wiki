# Overview

To clean and score CFIT data. There are 46 items from 4 subtests (series n = 12; classification n = 14; matrices n = 12; conditions n = 8). 

## Part 1: General data cleaning

- We are loading in the CFIT and keep the variables of interest (The ones that relate to response on one of the 4 subtests).

```
# Load in packages
library(tidyverse)
library(readxl)

# Load in CFIT data
CFIT_Raw <- read_excel("Raw/CFIT_Raw.xlsx")

# Remove unwanted rows
CFIT_Raw$ID <- as.numeric(CFIT_Raw$ID)
CFIT <- drop_na(CFIT_Raw, ID)


# Select Vars of Interest
Front <- select(CFIT, ID)

Items <- CFIT %>% select(T1Q1_1:T1Q12_1,
                         T2Q1_1:T2Q14_1,
                         T3Q1_1:T3Q12_1,
                         T4Q1_1:T4Q8_1)

# Create a new dataset
CFIT2 <- cbind(Front, Items)
```

## Part 2: Descriptives of the data

- Number of NA's per person (failed to respond to) and the total of items.

```
# Count the number of NAs and Items in the data
CFIT2$NA.Num <- rowSums(is.na(Items))
CFIT2$Total.Items <- length(Items)

```

## Part 3: Scoring the CFIT

- An answer key is loaded and the responses are compared to it. Every cell in a responds that matches the answer key gets 1 point (0 if it does not). These 1's and 0's are summed to calculate the correct number of total responses per person. 

```
# Load in the answer key
CFIT.Answer.Key <- read_excel("Answer Keys/CFIT Raw Score Key.xlsx")

# Create a function that takes the sum of correct responses
Scoring.fun <- function(vector) {
  
  scores <- sum(vector == CFIT.Answer.Key$Correct_Answers, na.rm= T)
  return(scores)
}

# Score Performance
CFIT2$Performance <- apply(Items, 1, Scoring.fun)
```

## Part 4: Saving the data

```
# Create a save pathway
save.pathway <- paste(Root.Folder,"/Processed/CFIT.xlsx", sep="")

# Save the scored data
write.xlsx(x= CFIT2, file = save.pathway)
```