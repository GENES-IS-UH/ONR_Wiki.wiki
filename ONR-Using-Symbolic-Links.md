# Overview

To explain the concept of symbolic links and how they are necessary to work on the ONR-MPAB scripts.

## Jargon to learn

1. ***absolute pathways***
2. ***working directory***
3. ***relative pathways***
4. ***symbolic links***



## What are pathways? (Absolute)

Before we can discuss ***symbolic links***, we need to understand how pathways work. Pathways essentially tell your computer where files/folders are located within it. This stuff could be data, like where is this specific data file located, or it could be scripts, or other stuff. 

Without specifying where the location of a specific file is, your computer will not be able to do anything. There are two types of pathways we need to familiarize ourselves with, one is ***absolute pathways*** and the other is ***relative pathways*** (more on this later). Absolute pathways start from the **root** of the system. An example of this would be `C:\Users\John\Documents\file.txt`, here it starts at the top most directory (folder), then goes to Users, followed by John, and ending in Documents. Therefore, absolute paths require the full pathway starting basically at the top most directory (root), the folder that contains them all! 


## What is a working directory? (ONR-MBAP)

A working directory (or the directory you are currently in) is the location that your computer is looking inside of in some software. Let's take R as an example, I will set a working directory using this code below. Notice to set my working directory, I needed to use an **absolute pathway**. This is basically telling R where I am currently located in. I am inside the folder Users, which contains the folder lledesma.Times, which contains the folder Documents, and which that contains ONR_MBAP. I am inside that ONR_MBAP folder!

```
setwd("C:/Users/lledesma.TIMES/Documents/ONR_MBAP")

```

Copying this exact code will not work for you! It only works for me because my computer has these folder names (ex: `lledesma.TIMES`), which only I have access to. I can also confirm that this is my working directory because if I use the code below, it opens up my File Explorer exactly to that location. 

```
browseURL(getwd())
```
 

<img width="297" alt="Screenshot 2024-10-01 at 2 39 54 PM" src="https://github.com/user-attachments/assets/5cf5a84c-8561-4170-b935-bf650a4b022e">

When it comes to working on scripts for ONR, your **working directory will always be ONR_MBAP**. This is because we will open/modify these scripts within 'ONR_MBAP' that will contain pathways to reach data. The scripts will reach that data, clean it, score it, analyze it (ect.) all from the `ONR_MBAP` directory. It keeps things nice and clean that way. We know where all the scripts are because they are all in the ONR_MBAP folder. We know where all the data is because the pathways inside of the scripts that were coded for tell us. 

 
## What are pathways? (Relative)

Relative pathways take the opposite approach of absolute paths by starting where your working directory is set. In the example above, my working directory is `C:/Users/lledesma.TIMES/Documents/ONR_MBAP` because I told my computer I wanted to be there. Now let's say in this 'ONR_MBAP' folder, there is another folder called 'Errors', which contains CSV files that give me reports about whether data cleaning was successful or not. To access this folder, I could use absolute paths like we are familiar with `C:/Users/lledesma.TIMES/Documents/ONR_MBAP/Errors` or I can use a relative path! Since the relative path start at my working directory, all I need to do is write `/Errors`, and this gets me to the same location. The same works in the opposite direction. Let's say there is an important folder named Demographics, and this folder is located under the 'Documents' folder. I could again use absolute pathways to reach it `C:/Users/lledesma.TIMES/Documents/Demographics` or I can use relative paths `../Demographics` to reach the same location. The `..` means go up a folder from where my working directory is (which is Documents), and once there go to the specified folder inside of it (Demographics). 

## The pathway problem!

Now that we understand pathways, we need to go back to what the goal of using GitHub is. We are all creating scripts that are being shared to GitHub so colleagues can download them and use them. However, we can see that this runs into a major problem- everyone has different pathways to run their own scripts!!

Examples: Below is one line of code from a complex scripts that cleans a specific type of data. However, the coders need to use different pathways to get to these data. 

- Script1: `C:/Users/Billy/Documents/SharePointIDs.xlsx/`
- Script2: `C:/Users/Jeanna/Documents/All_Projects/ONR/TEAMS_Screener.xlsx/`
- Script3: `//files.times.uh.edu/labs/Grigorenko_ONR-MPAB/XDF/001_Day1_GnG.xdf`

We can think of these as three scripts created by three colleagues. Each script has their own working directory which indicates where a data is located. That colleague then use the remaining lines of code in their script to clean that data for everyone else to use. The issue (as we can tell by looking at them) is that if colleague Billy downloads Script2 to his computer, it will not work because his computer will look for the folder 'Jeanna', which does not exist! This occurs for all of the colleagues downloading each other scripts. 

## The solution (Symbolic Links)

A solution you may be thinking right now is, why not just everyone modify their colleagues code when they download it so it works for their pathway? Ex: Billy changes the working directory of Script2 so that it works with his computers folders. Because that is dumb!! Imaging everyone doing that for everyone, that just messes up their code, cause now Jeanna has to go and change her code back if Billy forgets to change it back. What if everyone created 30 scripts, all of which have unique pathways that only work for their computers? Are we really gonna change them all one by one just to change them back? NOO!

***Symbolic Links***, however, can be the solution we need! Essentially, symbolic links are a shortcut to where the data is located. For example, in Billy's computer, the SharePointIDs are saved under his documents. What he can do is create a symbolic link (it is literally a file that functions as a shortcut to the location of the other file) 

