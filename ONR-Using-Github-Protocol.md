# Overview

To explain the process of using Git and GitHub to organize the scripts related to cleaning and analyzing ONR data.

## Step 1: Installing Git

Git is a version control system that keeps track of changes to all text files (these include .CSV and .R files) within a specific folder. This folder, once git is present, is called a ***repository***. The track changes remain in Git, which also allows the coder to go back to an earlier version of their scripts if needed. Additionally, these changes can be shared with others, which opens the door for collaborations. All of this will make more sense in the upcoming sections. 

- [Github's Guide to Installing Git](https://github.com/git-guides/install-git)
- There are also YouTube videos that can help with this for your respective machine (Windows, Mac, etc.)


## Step 2 (Optional): Installing a Graphical Interface for Git

This step is optional because it can also be done through code using the command line. For those who are not so familiar with that process, we can download a graphical interface which helps us manage our repository. We will be installing [Github Desktop](https://desktop.github.com/download/), but there are interfaces that work just as good. 


## Step 3: Cloning the ONR-MBAP Github Repository

1. Open Github Desktop and then click on File > Clone repository...
2. Go to the [ONR_MAP GitHub](https://github.com/GENES-IS-UH/ONR_MBAP) and click on the green button '<> code'. Then copy and paste the URL under HTTPS.
3. Go back to Github Desktop and click on URL tab. Paste in the URL you copied from the directions above and delete the .git. You are likely to experience an error when typing in the URL. To resolve this, click on the 'Choose..' button and click on a couple of random folders then back to 'Documents'. Press 'Select Folder' while inside of 'Documents'. This will create the 'ONR_MBAP' local repository, which will contain all of the scripts from the ONR_MBAP GitHub repository. Finally, click 'clone'.


<img width="400" alt="Screenshot 2024-09-26 at 3 06 40 PM" src="https://github.com/user-attachments/assets/4992129f-d1a7-412e-8361-877b9429c106">


## Step 4: View the Cloned Repository

Now that the ONR_MAP GitHub repository has been successfully cloned, you will be able to view it in the 'ONR_MBAP' folder (now called a repository) you created in the Documents folder of your local device. Notice how it is identical to the information on the GitHub website.  

---
*ONR_MBAP GitHub Repository Cloned Locally (Sep 26, 2024)*

<img width="465" alt="Screenshot 2024-09-26 at 3 33 40 PM" src="https://github.com/user-attachments/assets/a802217e-3213-4d65-a409-05cf9ae93a93">

---
*ONR_MBAP GitHub Repository on GitHub (Sep 26,2024)*

<img width="450" alt="Screenshot 2024-09-26 at 3 47 34 PM" src="https://github.com/user-attachments/assets/d757214c-406f-44b1-934a-68a8dc0e6462">

---


# Getting started

You can now start to make changes to the local repository, which can then be shared with others that have access to it on GitHub. Let's start by creating an R script named 'DeleteMe.R'

<img width="700" alt="Screenshot 2024-09-26 at 3 52 26 PM" src="https://github.com/user-attachments/assets/5d8d862b-dccf-497a-b332-8f3b6d3b9ba4">

After doing this, Git will be aware of the change to the repository. You can view this change in GitHub Desktop. Noticed that it shows the 'DeleteMe.R' file on the left hand side and whatever code is inside of it in the middle of the interface. We can then click the button 'Commit to Main', which will approve the changes to Git. We can also write a header before we commit to briefly describe what changed in the repository. This can be very helpful in the long-run. 

<img width="350" alt="Screenshot 2024-09-26 at 3 56 05 PM" src="https://github.com/user-attachments/assets/3a1f7aae-b68e-4d93-8f7c-2b3530003e1e">

The button 'Push origin' should now appear on the interface. When pressed, it will commit these changes to the ONR_MBAP GitHub Repository. 

<img width="650" alt="Screenshot 2024-09-26 at 3 57 36 PM" src="https://github.com/user-attachments/assets/b8e9a812-99d7-416d-9571-4fe8476bd328">

Now if we go back to [ONR_MAP GitHub](https://github.com/GENES-IS-UH/ONR_MBAP), you can see that the 'DeleteMe.R' file is present! Pretty cool!

<img width="900" alt="Screenshot 2024-09-26 at 3 59 50 PM" src="https://github.com/user-attachments/assets/e81d11db-acfe-43dc-bc17-f18b4564e6ff">

Additionally the opposite is true. If we go back to the local repository and delete the 'DeleteMe.R' script, the commit the changes in GitHub Desktop and then push it to the GitHub Repository, then that script will no longer be present. 


# Conclusion

With this knowledge, you should be able to download (pull) data
