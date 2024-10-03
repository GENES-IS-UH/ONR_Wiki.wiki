# Overview

To explain the concept of symbolic links and how they are necessary to work on the ONR-MPAB scripts.

## Jargon to learn

1. ***absolute pathways***
2. ***working directory***
3. ***relative pathways***
4. ***symbolic links***



## What are pathways? (Absolute)

Before we can discuss ***symbolic links***, we need to understand how pathways work. Pathways essentially tell your computer where files/folders are located within it. This stuff could be data, like where a specific data file is located, or it could be scripts, or other stuff. 

Without specifying the location of where a specific file is, your computer will not be able to do anything. There are two types of pathways we need to familiarize ourselves with, one is ***absolute pathways*** and the other is ***relative pathways*** (more on this later). Absolute pathways start from the **root** of the system. An example of this would be `C:\Users\John\Documents\file.txt`, here it starts at the top most directory, then goes to 'Users', followed by 'John', and ending in 'Documents'. Therefore, absolute paths require the full pathway- starting basically at the top most directory (root), the folder that contains them all! 


## What is a working directory? (ONR-MBAP)

A working directory (or the directory you are currently in) is the location that your computer is looking inside of in some software. For this demonstration I will be using R. Inside of R there is a blue gear on the right side that can take me to where my working directory currently is (this can be anywhere in my computer).

<img width="430" alt="Screenshot 2024-10-02 at 10 46 16 PM" src="https://github.com/user-attachments/assets/912c710e-09d1-4543-81b3-dfb67969c150">

After clicking it, it took me to the pathway `/Users/leandroledesma/Documents/Statistics and R/ANOVA`. This because the last time I was using R on my local computer, I was writing code to help me understand ANOVAs. Anyway, I don't want to be here, in this folder with simulated data made to practice ANOVAs, when I want to clean or analyze ONR data. Instead I want to tell my computer to look somewhere else, in this case that means setting a new working directory, which will be the 'ONR_MBAP' repository. I can do this using code:

```
setwd("/Users/leandroledesma/Documents/Github/ONR_MBAP")

``` 

or I can do it manually by clicking on three dots that are to the right of the blue gear, going to the folder that I want my working directory to be in- again it must be 'ONR_MBAP' and then clicking on the blue gear again to 'Set As Working Directory'. Notice that both approaches involve using an **absolute path**. Sometimes it will use a shortcut by starting at the home directory (this looks like `~`), but it is all essentially the same, these are absolute paths. A working directory must be set with an absolute path, and once set it must not be changed while working on ONR related scripts.


## What are pathways? (Relative)

Relative pathways take the opposite approach of absolute paths by starting where your working directory is set. In the example above, my working directory was set to `/Users/leandroledesma/Documents/Github/ONR_MBAP`. Now let's say in my working directory there is a folder called 'Scoring', which contains the great majority of my R scripts that clean/score ONR data. To access this folder in R, I could use absolute paths like as mentioned above `/Users/leandroledesma/Documents/Github/ONR_MBAP/Scoring/` or I could use a relative path! Since the relative path starts at my working directory, all I need to do is write `Scoring/`, and this will let me access my other R scripts within the 'Scoring' folder. 

Relative paths also work going up directories. Let's say there is an important folder named 'Demographics', and this folder is located inside the 'Documents' folder (It is a good thing that 'Demographics' is NOT inside the 'ONR_MAP' repository, because data located within it is not allowed). I could use absolute pathways to reach it `/Users/leandroledesma/Documents/Demographics` or I could use relative paths `../../Demographics` to reach the same location. The `..` means go up a folder from where my working directory is. Since I am currently in 'ONR_MBAP', which is inside of the folder 'Github', which is inside the folder 'Documents', I need to go up by two `..` to be back inside of 'Documents'. Once there, I can go inside the folder 'Demographics' using the `/`. Both of these pathways are doing the same thing.  

When it comes to working on scripts for ONR data, we will use relative paths within Main scripts (R scripts that call on other R scripts). That way, we can run multiple R scripts that are saved in different pathways within 'ONR_MBAP' by using relative pathways instead of absolute pathways. We will see why using absolute paths in our code can lead to problems in the next section.

## The pathway problem!

Now that we understand absolute and relative pathways, we need to remind ourselves what the goal of using GitHub is. We are all creating scripts that are being shared to GitHub so colleagues can download them and use them. However, we can see that this runs into a major problem- everyone is writing in different pathways to run their own scripts!!

Examples: Let's say we have three colleagues working on ONR scripts named Billy, Jeanna and Leo. Billy is working on a script to clean ASVAB data, Jeanna is finalizing a script to score the CFIT, and poor Leo is trying to figure out how to open `.xdf` files using code. Each of their scripts contains one line of code that tells R where to find the data they are interested in tackling. That one line of code for each respective script can be seen here:

- Script1: `C:/Users/Billy/Documents/ASVAB.xlsx/`
- Script2: `C:/Users/Jeanna/Documents/All_Projects/ONR/CFIT.xlsx/`
- Script3: `//files.times.uh.edu/labs/Grigorenko_ONR-MPAB/XDF/001_Day1_GnG.xdf`

Now just looking at these lines of codes, we can already see where there are going to be problems. First, this is true for me and it is probably true for you too (unless your name is Billy of Jeanna), that if you go to 'Users' on your local computer, that you will not see the folder 'Billy' or 'Jeanna'. Not only that, you will also not see any of the folders that are within 'Billy' or 'Jenna'. That's because these folders only exist inside the computers of the people who created the scripts. This makes sense, they had to tell their computers where to find the data that they were interested in working on. 

We now might be highly tempted to download their scripts and then change them so that they work with the folders that exist in our local computers. However, this is not the correct way to go about it. For starters, if we change the pathway of let's say Script1 from `C:/Users/Billy/Documents/ASVAB.xlsx/` to `C:/Users/Leo/Documents/ASVAB.xlsx/` so then it can work on Leo's computer, well we just broke that script for Bill, who literally created it (not nice!). Leo would either have to remember to change it back once he was done using it or Bill would have to change it back himself, which is tedious. Now imagine if all coders each created 30 scripts, all with different pathways- we can see quickly how unfeasible it is to manually change the pathways of each others scripts to get them to run.   


## The solution (Symbolic Links)

Symbolic Links are a great solution that get around this pathway problem. Essentially, symbolic links function as "folders" (in quotation marks for a reason) that can be saved within a working directory that allow the user to teleport to a different pathway outside of their working directory. Does that make sense? It is a proxy for an absolute pathway that is designated to be outside of the 'ONR_MBAP' directory that will contain data. 

Let's look at the example with Script2 created by Jeanna that cleans or scores CFIT data. Jeanna is running the R script from her 'ONR_MBAP' repository, and within that script there is an absolute pathway (`C:/Users/Jeanna/Documents/All_Projects/ONR/CFIT.xlsx/`) that tells her computer where the CFIT data is located. Now this works perfect for Jeanna, but it makes it very difficult for her to share the code with others for the issues mentioned in the previous section. What could be done instead is for Jeanna to create a symbolic link, which will essentially create a "ONR" folder inside of her repository that will teleport her directly to `C:/Users/Jeanna/Documents/All_Projects/ONR/CFIT.xlsx/`


## Symbolic Link Example

Here is an example of how symbolic links work. The following demonstration was done on a Macbook Pro since I do not have the admin rights to create them on a TIMES computer (boo!). Fortunately I do have admin rights on my own personal Macbook, but it would have been nice to show this using Windows since that is what our TIMES computers are using (the concept tho is still the same nonetheless). 

Let's first take a look inside the 'ONR_MBAP' repository saved on my local computer. Notice the path location to where my scripts are saved. This pathway is: `/Users/leandroledesma/Documents/Github/ONR_MBAP`.

<img width="650" alt="Screenshot 2024-10-02 at 7 52 35 PM" src="https://github.com/user-attachments/assets/5009c2d7-9104-46a6-ab58-436499240ccd">

Now let's look inside the folder where the data I need to access is located. The pathway for this data is:  `/Users/leandroledesma/Documents/Data`

<img width="650" alt="Screenshot 2024-10-02 at 7 55 14 PM" src="https://github.com/user-attachments/assets/f4d4076f-1cee-4cc3-b8de-754c9cc383a3">

Again, we will **NOT** save any data inside of our local repository **AND** I unfortunately cannot change the working directory directly to `/Users/leandroledesma/Documents/Data` or else the script will not work for anyone else. Thus, I created a symbolic link to get around this. Here is an easy way to go about creating one using Terminal on Mac (for Windows this will be done using the Command Prompt).

First, I obtained the absolute pathway to where my local repository is and the absolute pathway to where my data is located. I saved both of these pathways inside of a text file just to help me stay organized. Next, I used the following code to create a symbolic link `ln -s /path/to/data/file /path/to/localRepository`. This code is basically saying, I want you to create a shortcut of this folder that contains my data inside the folder that keeps all of my scripts.

<img width="650" alt="Screenshot 2024-10-02 at 8 10 05 PM" src="https://github.com/user-attachments/assets/ba15a04d-246e-4afd-8999-a9bba8e42405">

Finally, I copied and pasted the code into Terminal and pressed enter. Below is a snippet of what it looked like for my computer. 

---
<img width="574" alt="Screenshot 2024-10-02 at 8 10 50 PM" src="https://github.com/user-attachments/assets/17c0464a-a341-4029-969b-477dd3293bd5">

---
And now we can see that the folder "Data" is now inside my local repository. How cool is that!? If I click inside of it, it instantly transports me to where the file 'SharePointIDs.xlsx' is located, which is what I really care about. Again, it teleports me to where the data is located, it did NOT save data in the local repository. Also notice that the icon for "Data" is a bit different. It looks like a folder icon, but it has a black arrow in the bottom left corner- this shows that it's a symbolic link.

<img width="650" alt="Screenshot 2024-10-02 at 8 07 03 PM" src="https://github.com/user-attachments/assets/7c3b9856-433e-4638-8b9d-8f0e3c984af0">

Now that this works! I can show you how powerful this little change is. I know it was a lot of reading to get to this point- but really all of this reading was just to run that one line of code above in the Terminal and to understand why it is important.

Below is an R script that essentially shows the incorrect and correct way to read in 'SharePointIDS.xlsx' on my local computer. On the top part is how I would be tempted to do it if I did not care about sharing. At the bottom I have the correct way, a code line that utilizes the symbolic link to open the file. 

<img width="444" alt="Screenshot 2024-10-02 at 8 20 27 PM" src="https://github.com/user-attachments/assets/a643cb9d-29d3-4bce-9239-074e815d3b05">

## I Now Understand Symbolic Links, What's Next?

Every person working on ONR related scripts will need to create three symbolic links and each one will have to be named the same. The symbolic link names are **SharePoint1**, **SharePoint2** and **TimesServer**. Each symbolic link will teleport the user to a different directory that contains all the data needed to run the scripts.

SharePoint1 will point to a directory that contains the SharePointIDs, SharePoint2 will point to a directory that contains the demographic information from screeners, and TimesServer will contain the rest of the data that is automatically saved on the TIMES server (Ex: EEG, Qualtrics, VR, etc.). 

Every script created will have to go to at least one of those directories mentioned that contain data. Examples of what your code might look after you get the symbolic links set on your computer. Also, make sure your working directory is set to your 'ONR_MBAP' or this will not work.


- Ex1: `read_excel("TimesServer/Data/Raw/Qualtrics/CFIT_Raw.xlsx")`
- Ex2: `read.csv("TimesServer/Data/Raw/VR_CSVs/UH-ONR2/020/2023_26_01_12_50_35.csv")` 
- Ex3: `read_excel("SharePoint1/PilotIDs.csv")` 
- Ex4: `read_excel("SharePoint2/Study Screening.xlsx",sheet = "Qualified")` 

<img width="847" alt="Screenshot 2024-10-03 at 12 40 16 AM" src="https://github.com/user-attachments/assets/ecdee947-248c-4b08-b843-0b7c241bc71d">

## Recap of Everything Mentioned

The goal for people working on scripts for ONR data is to share their code with each other and not the processed data. I should be able to download someone's code to score some type of data (ex: heart rate data) and it work on my computer after I set my working directory to 'ONR_MBAP'. The biggest obstacle that prevents this is the inclusion of absolute pathways within scripts- these pathways work for one individual but no one else. To get around this, we can all use symbolic links of the same name that point to the location of data within our local computers or the TIMES server. Thus, when trying to read an excel file created by Jeanna, instead of the script containing the code `read_excel("C:/Users/Jeanna/Documents/All_Projects/ONR/PilotIDs.xlsx")` it will contain the name of the symbolic link within the repository that transports the user to the location of the data `read_excel("SharePoint1/PilotIDs.xlsx")`. 

Additionally, since we will be running Main scripts, which are R scripts that ask other R scripts to run (Ex: R script that cleans CFIT, another that cleans ASVAB, one that adds Pilot status to demographics, etc.), we will use relative pathways to find those scripts that are nested in folders within 'ONR_MBAP' and not use absolute pathways to call them. 
