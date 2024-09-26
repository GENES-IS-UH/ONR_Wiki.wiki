# Overview

The goal of this page is to explain the functions of the master script that preprocesses a good chunk of the ONR data.

The code is broken down into multiple pieces

## Downloading data from SharePoint and TEAMS

- Data from the SharePoint and the TEAMS Screener datasets were added as a shortcut to OneDrive. This is possible through the University of Houston's integrative system with these different websites/applications. Having data saved on OneDrive makes it possible to map it onto a personal computer, thus allow scripts from R to reach it. 

- After being read in the datasets are saved locally for later preprocessing. 

```
# Set working directory to OneDrive
setwd("C:/Users/lledesma.TIMES/OneDrive - University Of Houston")

# Load the data we need
General_IDs <- read.csv("Pilot_IDs.csv")
Qualified_Screener <- read_excel("General - UH ONR Scheduling/Study Screening.xlsx")
Visitor_Log <- read_excel("Documents - UH-ONR/ONRTestingVisitLog.xlsx")

# Save these data pathways
save.pathway.IDs <- paste(Root.Folder,"/",
                           "Raw", "/",
                           "PilotIDs.csv", sep ="")

save.pathway.QS <- paste(Root.Folder,"/",
                           "Raw", "/",
                           "StudyScreening.xlsx", sep ="")

save.pathway.VS <- paste(Root.Folder,"/",
                           "Raw", "/",
                           "VisitLog.xlsx", sep ="")

# Save them locally
write_csv(x= General_IDs, file = save.pathway.IDs)
write.xlsx(x= Qualified_Screener, file = save.pathway.QS)
write.xlsx(x= Visitor_Log, file = save.pathway.VS)
```


## Downloading data from Qualtrics

- We can download data from Qualtrics using an API Token. This can be obtained by logging in to [Qualtrics](https://uhtimes.gov1.qualtrics.com/login?path=%2FControlPanel%2F%3FLoginAction%3DHomepage&product=home-page-settings) and going into account settings. Once the token has been set, we can login into Qualtrics through R and fetch data from the surveys that are stored there. Each survey has a code assigned to it, introducing this code into the script let's Qualtrics know which data to download, and the addition of arguments lets us specify if we want the data in text or numeric (we will be downloading both). 

- Only part of the code is available here since the full release will grant anyone with R on their computer the ability to download ONR data. 

- These raw data (CFIT and Remaining Surveys) are then saved locally

```
# Enter API info
qualtrics_api_credentials(api_key = API.Token, 
                          base_url = URL) # Datacenter ID + ".qualtrics.com/"

#Set Time Zone
Sys.setenv(TZ = "UTC")

#Download the Qualtrics Data
CFIT <- fetch_survey(surveyID = CFIT.code, convert = FALSE, label = FALSE) # convert and label FALSE downloads the data as numeric, delete for choice
ONRQuestionnaires <- fetch_survey(surveyID = ONRQuestionnaires.code)

# Save these data in their Raw Format
save.pathway.CFIT <- paste(Root.Folder,"/",
                     "Raw", "/",
                     "CFIT_Raw.xlsx", sep ="")

save.pathway.ONRQ <- paste(Root.Folder,"/",
                          "Raw", "/",
                          "ONRQuestionnaires_Raw.xlsx", sep ="")


# Save each data in its raw form
write.xlsx(x= CFIT, file = save.pathway.CFIT)
write.xlsx(x= ONRQuestionnaires, file = save.pathway.ONRQ)
``` 