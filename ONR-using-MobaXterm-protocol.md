# Overview

This page is really more for Leo to keep track of information from MobaXterm to better learn how to use it. 

## Getting a feel for it

- MobaXterm is an application that was available with my TIMES Window computer. It was not an application that I needed to download.
- I think I started by clicking on 'sessions', which then prompted me to enter the name of the computer I was to access `lledesma@172.27.242.22`.
- I can back use the function `cd` to take me back to my root folder
- I can use the function `ls` to help me figure out what the folders are within my working directory. 
- I can use the function `pwd` to help me get the pathway of where I am currently located in.
- I have a symbolic link named `TimesServer` that is saved in the following pathway: `/home/lledesma@times.uh.edu/external`
- This symbolic link points me to `C:\Users\lledesma.TIMES\Documents\GitHub\ONR_MBAP`. Notice how the slashes differ whether its on Windows or on MobaXterm, this is because the latter uses linux terminology.

## The Current Plan

- I will be running some scripts on MobaXterm by essentially copying other the scripts manually, editing them a little bit, and then copying over those changes manually to the scripts on MATLAB. The idea is that the scripts will be modified to include an argument names 'Moba'. Is this argument is saved to yes then a different section of line code will be used to for the pathways that point to data.

- The code, however, MUST WORK AND BE FULLY FUNCTIONAL ON THE TIMES COMPUTER BEFORE SENDING IT TO MOBAXTERM. We will not do any debugging on the scripts that are copied over, they must be fully functional.

## Patient 0

- The first script that will be used in MobaXterm is a functional script that opens all XDF files in both rooms for both GnG and Nback data and reports some descriptives about the file and then save this information as an excel file to be viewed.

- We will create a copy an existing script that already does this and modify it to reduce some of its restrictions. 

## Running the code
- Go to the directory of where your script is saved in first!

```
matlab -nodisplay -nosplash -r "run('SmallEEG_Investigation_MobaXterm.m'); exit;" | tail -n +11

```
