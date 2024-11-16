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
- You can open Matlab by typing in 'matlab' on the command line

## Testing Parallel Processing in MATLAB

We will be testing parallel processing in MATLAB. From my understanding, in the long run cleaning EEG files, which can take hours to do one at a time, can be more efficient to clean if the scripts are ran in parallel instead of sequential.

*Sequential Processing*

```
for
end
```

*Parallel Processing*

```
parfor
end
```

|   Script Task    | Files Num  | Sequential (time elapse) | Parallel (time elapse) |
| ------- | ----- | ----- | ----- |
|  Cleaning Script with ICA |   3 GnG Color and Shape |  33.37 min  |   |


