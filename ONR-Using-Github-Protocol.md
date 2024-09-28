# Overview

To explain the process of using Git and GitHub to organize the scripts related to cleaning and analyzing ONR data.

## Jargon to learn

1. ***Git***
2. ***repository***
3. ***GitHub***
4. ***cloning***
5. ***GitHub Desktop***
6. **commit***
7. ***push***
8. ***pull***


## What is Git?

***Git*** is a version control system that keeps track of changes to all text files (these include .CSV and .R files) locally within a specific folder. This folder, once git is present, is then called a ***repository***. The track changes remain in Git, which also allows the coder to go back to an earlier version of their scripts if needed. Additionally, these changes can be shared with others, which opens the door for collaborations. All of this will make more sense in the upcoming sections. 

## What is GitHub?

***GitHub** is a website (the cloud) where repositories can be uploaded to. They have the same functions as a local repository, except they can be shared with others, which makes script managing and modifying a lot easier than sending scripts around through email. 

## Step 1: Installing Git

- [Github's Guide to Installing Git](https://github.com/git-guides/install-git)
- There are also YouTube videos that can help with this for your respective machine (Windows, Mac, etc.)
- Also, Git will automatically be installed if you install Github Desktop in the next step


## Step 2 (Optional but highly recommended): Installing a Graphical Interface for Git

This step is optional because a lot of the next steps can be done through coding in the command line. For those who are not so familiar with that process (including me), we can download a graphical interface which helps us manage our repository. We will be installing [Github Desktop](https://desktop.github.com/download/), but there are other interfaces that work just as good. 


## Step 3: Cloning the ONR-MBAP GitHub Repository

Cloning means we are downloading the scripts or folders that are within a GitHub Repository to a local computer. In our case, we are interested in downloading the ONR_MBAP GitHub Repository, that contains all of the scripts that have been created to manage the data for the project into our (your) local computer. Notice that this repository **DOES NOT AND SHOULD NOT CONTAIN ANY DATA**. 

1. Open Github Desktop and then click on File > Clone repository...
2. Go to the [ONR_MBAP GitHub](https://github.com/GENES-IS-UH/ONR_MBAP) and click on the green button '<> code'. Then copy and paste the URL under HTTPS.
3. Go back to Github Desktop and click on URL tab. Paste in the URL you copied from the directions above and delete the .git part. You are likely to experience an error when typing in the URL. To resolve this, click on the 'Choose..' button and click on a couple of random folders then back to 'Documents'. Press 'Select Folder' while inside of 'Documents'. This will create the 'ONR_MBAP' local repository, which will contain all of the scripts from the ONR_MBAP GitHub repository. Finally, click 'clone'.

<img width="400" alt="Screenshot 2024-09-26 at 3 06 40 PM" src="https://github.com/user-attachments/assets/4992129f-d1a7-412e-8361-877b9429c106">


## Step 4: View the Cloned Repository

Now that the ONR_MAP GitHub repository has been successfully cloned, you will be able to view it in the 'ONR_MBAP' folder (now called a repository) that is located within the Documents folder of your local device. Notice how it is identical to the information on the GitHub website.  

---
*ONR_MBAP GitHub Repository Cloned Locally (Sep 26, 2024)*

<img width="465" alt="Screenshot 2024-09-26 at 3 33 40 PM" src="https://github.com/user-attachments/assets/a802217e-3213-4d65-a409-05cf9ae93a93">

---
*ONR_MBAP GitHub Repository on GitHub (Sep 26,2024)*

<img width="450" alt="Screenshot 2024-09-26 at 3 47 34 PM" src="https://github.com/user-attachments/assets/d757214c-406f-44b1-934a-68a8dc0e6462">

---


# Getting Started

Below is an example of how push and pull works. You don't need to recreate this example, this is just to get you familiar with the content. 

## Getting Started (Commit)

You can now start to make changes to your local repository with the intent of uploading it (pushing it) to GitHub. Let's start by creating an R script named 'DeleteMe.R'

<img width="700" alt="Screenshot 2024-09-26 at 3 52 26 PM" src="https://github.com/user-attachments/assets/5d8d862b-dccf-497a-b332-8f3b6d3b9ba4">

After doing this, Git will instantly be aware to the change inside the repository (we created the 'DeleteMe.R' file). You can view this change in GitHub Desktop. Noticed that it shows the 'DeleteMe.R' file on the left hand side and whatever code is inside of it in the middle of the interface. We can then click the button 'Commit to Main', which will approve the changes to Git. We can also write a header before we commit to briefly describe what changed in the repository. This can be very helpful in the long-run (more information on this below). 

<img width="350" alt="Screenshot 2024-09-26 at 3 56 05 PM" src="https://github.com/user-attachments/assets/3a1f7aae-b68e-4d93-8f7c-2b3530003e1e">

## Getting Started (Push)

The button 'Push origin' should now appear on the interface. This is the button that takes your changes and moves them to GitHub. As or right now, all we did was make changes in our repository and saved these changes when we pressed 'Commit to Main' in GitHub Desktop. Now, after pressing 'Push origin', these locally committed changes will be available in the ONR_MBAP GitHub Repository. 

<img width="650" alt="Screenshot 2024-09-26 at 3 57 36 PM" src="https://github.com/user-attachments/assets/b8e9a812-99d7-416d-9571-4fe8476bd328">

Now if we go back to [ONR_MAP GitHub](https://github.com/GENES-IS-UH/ONR_MBAP), you can see that the 'DeleteMe.R' file is present! Pretty cool!

<img width="900" alt="Screenshot 2024-09-26 at 3 59 50 PM" src="https://github.com/user-attachments/assets/e81d11db-acfe-43dc-bc17-f18b4564e6ff">

Additionally the opposite is true. If we go back to the local repository and delete the 'DeleteMe.R' script, commit the changes in GitHub Desktop (saves changes locally to Git), and then push it to the GitHub Repository (now available to everyone), then that script will no longer be present in GitHub. 

These examples here show the power of push, which means to upload changes to the GitHub repository so others can access them. 


## Getting Started (Pull)

Now the reverse is also true. Colleagues may be working on their own scripts and pushing them into the GitHub repository for you to use. When they do this (which they should), the GitHub repository changes and becomes different from the repository on your local machine. In order to have your repository be up to date again, we need to pull in (copy in) these changes. You will be aware of when changes have been made because GitHub Desktop will show the 'pull origin' button. Also make sure to click the 'fetch origin' button on the top! It will also let you know how many changes were made. Click on the 'pull origin' button frequently to be aware of what others have done (this can prevent members from doing the same task by mistake).


<img width="650" alt="Screenshot 2024-09-26 at 4 36 06 PM" src="https://github.com/user-attachments/assets/f8626a1a-9726-471a-ac90-1acb17b34aa5">

After this is complete, you will notice your local repository now resembles that of the GitHub repository again. 


## Getting Started (Version Control)

I am not sure yet how this works. But if someone was to hypothetically delete everything in their local repository and then push it to GitHub (effectively deleting everything on GitHub for everyone) then a previous version before the blunder can be retrieved! This is because, every time you push your changes to GitHub, a new version of your changes is available to everyone, but the states of the scripts before the push are still saved. Thus, every push that has ever been done can be accessed across time. This leads to the next topic which is the importance of making meaningful names to your commits!

## Getting Started (Naming your Commits)

Let's back track a bit, if you go to [ONR-MBAP](https://github.com/GENES-IS-UH/ONR_MBAP), you will see a button on the right labeled 'Commits' (it is right below the green code button). There you will see all of the pushes that have ever been done, their date, and who was the coder that made them. Here are some examples of pushes. Notice that it also shows the description of the committed changes. Having descriptions in your commits (again this is done on GitHub Desktop), helps you and your colleagues understand what the function of the pushes were. Additionally, we are not using the term *master* to refer to scripts, instead use the word *main*.

<img width="1266" alt="Screenshot 2024-09-28 at 12 41 34 PM" src="https://github.com/user-attachments/assets/3604c61c-9ffa-4934-893f-b13806c20f8c">



# Conclusion

Git and GitHub are very powerful tools that can allow several people to work on scripts for ONR_MBAP in an efficient way. Having a basic understanding of how this system works is vital for the management, preprocessing, and analysis of the data. 
