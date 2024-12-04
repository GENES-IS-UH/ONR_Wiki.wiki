# Overview

This page is really more for Leo to keep track of information from MobaXterm to better learn how to use it. 

## Getting a feel for it

- MobaXterm is an application that was available with my TIMES Window computer. It was not an application that I needed to download.
- I think I started by clicking on 'sessions', which then prompted me to enter the name of the computer I was to access `lledesma@172.27.242.22`.
- This will allow me to login into RA, our lab's super computer (you will need to enter your TIMES password)
- I can back use the function `cd` to take me back to my root folder
- I can use the function `ls` to help me figure out what the folders are within my working directory. 
- I can use the function `pwd` to help me get the pathway of where I am currently located in.
- Peggy helped me get the ONR_MBAP Repository saved onto RA (Unsure how to recreate this)
- I created a symbolic link inside the ONR_MBAP Repository named `TimesServer` that points to the data on the server [Creating the Symlink](https://github.com/GENES-IS-UH/ONR_Wiki/wiki/ONR-Using-Symbolic-Links)
- You can open Matlab by typing in 'matlab' on the command line
- MATLAB scripts used on MobaXTerm will need their slashes to all be forward (`/`) and not backward (`\`)!


## Pulling

- Click on `ls` and `cd` and set your working directory to ONR_MBAP.
- Once there, write into the command window `git pull`

## Pushing

- This is a bit more complex
- Go into the directory where you made changes to a scripts (the folder where that script lies)
- Look at the current status of the changes `git status`
- Add those changes by either `git add <filename>` or `git add .`
- You will then need to commit your changes `git commit -m "Describe your changes here"`
- Lastly, you will need to push your changes so others can see them `git push`
- If you want to discard the changes then use `git checkout -- myfile.txt`

- If you have issues with committing your changes, you may need to do the following first and then recommit the changes and then push.

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

```

### MATLAB 2021b

```
% Location for this version of matlab
cd /opt/matlab/R2021b/bin

% to open it once inside the directory
./matlab
```