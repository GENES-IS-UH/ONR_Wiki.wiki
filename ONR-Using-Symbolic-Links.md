# Overview

To explain the concept of symbolic links and how they are necessary to work on the ONR-MPAB scripts.

## Jargon to learn

- absolute pathways
- working directory
- relative pathways
- symbolic links



## What are pathways? (Absolute)

Before we can discuss ***symbolic links***, we need to understand how pathways work. Pathways essentially tell your computer where files/folders are located within it. This stuff could be data, like where is this specific data file located, or it could be scripts, or other stuff. 

Without specifying where the location of a specific file is, your computer will not be able to do anything. There are two types of pathways we need to familiarize ourselves with, one is ***absolute pathways*** and the other is ***relative pathways*** (more on this later). Absolute pathways start from the **root** of the system. An example of this would be `C:\Users\John\Documents\file.txt`, here it starts at the top most directory (folder), then goes to Users, followed by John, and ending in Documents. Therefore, absolute paths require the full pathway starting basically at the top most directory (root), the folder that contains them all! 


## What is a working directory?

A working directory (or the directory you are currently in) is the location that your computer is looking inside of in some software. Let's take R as an example, I will set a working directory using this code below. Notice to set my working directory, I needed to use an **absolute pathway**. This is basically telling R where I am currently located in. I am inside the folder Users, which contains the folder lledesma.Times, which contains the folder Documents, and which that contains ONR_MBAP. I am inside that ONR_MBAP folder!

```
setwd("C:/Users/lledesma.TIMES/Documents/ONR_MBAP")

```

Copying this exact code will not work for you! It only works for me because my computer has these folder names (ex: `lledesma.TIMES`), which only I have access to. I can also confirm that this is my working directory because if I use the code below, it opens up my File Explorer exactly to that location. 

```
browseURL(getwd())
```
 

<img width="297" alt="Screenshot 2024-10-01 at 2 39 54 PM" src="https://github.com/user-attachments/assets/5cf5a84c-8561-4170-b935-bf650a4b022e">


 
## What are pathways? (Relative)

Relative pathways take the opposite approach of absolute paths by starting where your working directory is set. In the example above, my working directory is `C:/Users/lledesma.TIMES/Documents/ONR_MBAP` because I told my computer I wanted to be there. Now let's say in this 'ONR_MBAP' folder, there is another folder called 'Errors', which contains CSV files that give me reports about whether data cleaning was successful of if there were problems. To access this folder, I could use absolute paths like we are familiar with `C:/Users/lledesma.TIMES/Documents/ONR_MBAP/Errors` or I can use a relative path! Since the relative path start at my working directory, all I need to do is write `/Errors`, and this gets me to the same location. The same works in the opposite direction. Let's say there is an important folder named Demographics, and this folder is located under the 'Documents' folder. I could again use absolute pathways to reach it `C:/Users/lledesma.TIMES/Documents/Demographics` or I can use relative paths `../Demographics`. The `..` means go up on folder from where my working directory is (which is Documents), and once there go to the specified folder inside of it (Demographics). 





