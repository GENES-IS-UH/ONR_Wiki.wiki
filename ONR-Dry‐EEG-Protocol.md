# Protocol Overview

If the protocol is memorized then used the following steps below in order. For more detailed information scroll below to each step's respective part. 

- **Step 1**: Measure participant's head
- **Step 2**: Insert the electrodes/ground into the cap
- **Step 3**: Insert flat QuickBits into frontal electrodes
- **Step 4**: Place the cap on the participant
- **Step 5**: Plug electrode bundle and ground into the amplifier
- **Step 6**: Power the amplifier with the battery
- **Step 7**: Open BrainVision Recorder (load workspace)
- **Step 8**: Check Ground in impedance viewer
- **Step 9**: Switch to Monitor mode and twist in electrodes
- **Step 10**: Fix remaining noisy electrodes
- **Step 11**: Explaining muscle movement artifact to the participant
- **Step 12**: Remove line noise (make sure nothing is charged)
- **Step 13**: Start the EEG recording in BrainVision Recorder (EO and EC)
- **Step 14**: Remove the EEG cap and unplug it from the amplifier
- **Step 15**: Clean the dry-EEG Cap
- **Step 16**: Remove the flat QuickBits and electrodes
- **Step 17**: Store everything in its proper place

## Step 1: Measure participant's head

Take a measuring tape and wrap it around the top of the head, then use the value in centimeters to pick the appropriate cap size. 

<img width="400" alt="Screen Shot 2024-07-12 at 4 24 20 PM" src="https://github.com/user-attachments/assets/9a2bcc69-04c7-4cbc-b077-67b40cf54978">


There are four caps available:
- M: 48-54 (2 of them)
- L: 54-60
- XL/L: 57-63

Pick the cap size that contains the circumference measurement within its range. If the measurement is shared between two caps then go with the smaller cap. Ex: If the circumference is 58, choose the L cap instead of the XL/L. However, either can be used.

## Step 2: Inserting the electrodes/ground into the cap 

Sit on a chair and place the electrode bundle *splitter box* on the back of your neck with the clip making contact with your neck. This will ensure that the electrodes 1-16 are on the left side of you and the electrodes 17-32 are on the right side. Take the cap (you do not need Bob) and position it in front of you with the black gear facing away from you and gears 16, 17, 18 being closest. Take every individual electrode and screw/twist them into the correct gear number **about halfway**. Make sure the numbers on the tags of the electrodes are the same as the numbers on the gears across the cap. Do not place the wrong electrode in the wrong gear- this error cannot be fixed nor identified in post. When finished, do the same with the ground electrode (black) and twist it into the black gear. Also be gentle with the process- the material is cheap and breaks easily. 

To screw in an electrode, place the electrode in its respective gear then turn that gear clockwise with your thumb and index finger while adding a little pressure on the top of the electrode with your other hand. 

<img width="375" alt="Screen Shot 2024-07-12 at 12 26 26 PM" src="https://github.com/user-attachments/assets/9632c1ac-159a-45e5-8b05-a21fb29f78a1"> 

<img width="425" alt="Screen Shot 2024-07-12 at 4 37 08 PM" src="https://github.com/user-attachments/assets/df4b791b-6817-4731-8d86-5199b3da4e9d">


## Step 3: Inserting the flat QuickBits into frontal electrodes

There are three types of QuickBits that can be placed onto the electrode tips. By default, electrodes 2-31 should have the medium yellow QuickBits already placed in (they can be taken out). For electrodes 1 (Fp1), 32 (Fp2), and the ground, we should use the flat heads. Underneath the cap, insert the flat heads into each electrode- add a little bit of pressure to do this. Again this is done after the electrodes have already been screwed in. 

<img width="400" alt="Screen Shot 2024-07-12 at 4 26 38 PM" src="https://github.com/user-attachments/assets/91ba573c-33fc-43be-a7cd-fd5351bf484a">



## Step 4: Placing the cap on the participant's head

Clip the electrode bundle to the back of the participant's clothing. Next, hold the cap with the ground facing away from you and your fingers underneath each temporal region. Turn your wrists towards you to flip the cap upside down and inside out. Place the cap on the subject with the ground and frontal electrodes making contact first (make sure there is no hair in the way). When those frontal electrodes make contact with the forehead (above the eyebrows), quickly but carefully pull the cap towards you and down to place the cap fully on the participant's head. Pull on the cap around the sides as needed to make sure it is on properly- meaning that the cap is: 

1) not crooked or slanted to the side
2) not too far back or forward 
3) ears are in place 
4) chin strap is added  

<img width="400" alt="Screen Shot 2024-07-12 at 4 44 38 PM" src="https://github.com/user-attachments/assets/72a3a7c5-cdb4-4ea6-a652-31774b8e9c21">


<img width="375" alt="Screen Shot 2024-07-12 at 4 28 55 PM" src="https://github.com/user-attachments/assets/54a8c09b-e8fc-4b6a-be5a-94c54e0f3039">


## Step 5: Plugging the electrode bundle and ground into amplifier

Connect the electrode bundle to the slot on top of the amplifier. Place it in the slot closest to the face of the amplifier (where all of the aux ports are). Also insert the ground electrode into the 'GND' slot located on the bottom right.  


## Step 6: Power the amplifier with the battery

The battery will be located below the amplifier and it is typically being charged. Disconnect the charger from the battery and using the cable that extends from the backside of the amplifier, connect that to the battery. This cable always gets disconnected and reconnected in that back slot, never disconnect the cable from the amplifier. You can also remove the charger cable from the wall to reduce line noise.


## Step 7: Open BrainVision Recorder (load workspace)

Open BrainVision Recorder by clicking on the green icon on the computer's desktop. This application will not open if the amplifier is not being powered (by the battery) and if the electrode bundle is not plugged into the amplifier. If there are issues opening this application then disconnect and reconnect the amplifier to the battery.

Open workspace: **'dry_EEG_2.rwksp'**

Picking the correct workspace is important because it provides the following:

1) Correct electrode names that we need (Fp1 vs AF3).
2) Correct channel locations for each electrode.
3) Correct filter setting for visual data quality inspection.

Click here to learn how to create a new workspace: [Creating a Workspace for Dry‐EEG](https://github.com/Private-Projects237/EEG/wiki/Creating-a-Workspace-for-Dry%E2%80%90EEG) (FOR LEO ONLY)

## Step 8: Checking Ground in impedance viewer

You can check the impedance using the second icon (rectangle) in BrainVision Recorder. Here you can verify that you used (kinda) the correct workspace because it will show you the names of the electrodes and their locations on the scalp. We need to see Fp1 and Fp2 on the front part of the scalp and not AF3 or AF4. If the latter, change to the correct workspace. 

The electrodes should be all red, this is to be expected and will likely not change. The ground may be green or yellow, if so it will make the next part easier. If red then try to wipe the **forehead region** (NOT ELECTRODES) with a wet wipe where the ground and frontal electrodes are making contact. If the wipe contains alcohol then wait for it to dry or else it will damage the electrodes! It is ideal and possible to make the ground green so see if wiping the forehead helps.

![Impedance](https://github.com/user-attachments/assets/d60430e9-3fa5-4a3e-9c31-f1bf6c829643)


## Step 9: Switching to Monitor mode and twisting in electrodes 

'Monitor' is the screen showing you all of the channels and their recorded electrical activity over time. To view this, click on the eye icon. If the filter setting is **off** then you will be visualizing something like below, which is non-readable. 

![BrainRecording0](https://github.com/user-attachments/assets/c881d806-c507-4de2-959a-b76770a9aa05)

You have to make sure the filter setting is on by clicking on the waves icon (three blue squiggly lines next to the 'i' icon). For the **'dry_EEG_2.rwksp'** workspace, the filter should be keeping in frequencies between 0.5 and 45 Hz. 

![BrainRecording1_red2](https://github.com/user-attachments/assets/3c9faef0-98d1-4f4e-89c6-b1eff1fdbb6c)

Make sure that you are viewing this in the correct scale! There should a 100 microVolts (uV) in the bottom left part of the screen, if this number is not equal to 100 (it is 200 or maybe 50), then click on the icons in red to manipulate the scale.


![BrainRecording1_red](https://github.com/user-attachments/assets/baa6ee97-d45c-4440-9ca3-42ff4a85d69f)

Communicate with the participant about what you will now start doing. That you will be twisting the electrodes in and moving hair around in the process. Mention that they will feel pressure and that if it becomes uncomfortable that they should let you know!


Now start twisting in all of the electrodes. Most of them should be twisted all the way in. If the participant complains of great discomfort then untwist that electrode. After twisting wiggle the electrode around. You can go up/down left/right or in circles. The goal is to move the hair around to make better contact with the scalp. 


## Step 10: Fixing remaining noisy electrodes


After you twist in several electrodes and move the electrodes around in a left/right up/down or squiggly motion, you will see visually that the data quality will start to improve. Eventually there will be a few electrodes that will look considerably noisier than the rest, this is an indication that you are almost done. The next step is to go to these noisy electrodes one by one and either twist them in more or wiggle them around until better connections are made. 

![BrainRecording2](https://github.com/user-attachments/assets/a37f791d-6501-4173-9bb3-f26b98d553ac)

To find which electrodes need more work on the cap, you can use the image below as a guide. From the noisy electrodes above, FC1, C3, CP6, CP2, Cz, FC2, F4 and a couple of others need more attention. The image below informs you of where the electrodes on the cap are- keep in mind these will have numbers so use your best judgment to guess where the channel is. Once found, wiggle it around a bit and look visually at the screen, if found the electrode should skyrocket out of view. 

Additionally, the electrode names also give you clues about where to look. These names start with a letter (F = frontal, C = central, T = temporal, P = Parietal, O = Occipital) which give you information about the scalp region they are located in. If you see FC then that would mean FrontalCentral. The numbers themselves in the name give in you information about lateralization, with even numbers being on the right side of the scalp and odd on the left. If the name ends with a 'z' then that means it is in the midline of the cap. 

**TP9** and **TP10** are the electrodes behind the ears. 

![10-20SystemImage](https://github.com/user-attachments/assets/443a5977-d2d7-4204-b69a-f4be0acae2c6)


In cases where some electrodes continue to look noisy, this indicates that there is a poor connection between the QuickBit and the participant's scalp. If there is a braid in the way preventing this connection, then move QuickBit around the brain for it to make contact with the scalp. If the QuickBit is not long enough to do so, you can always remove the QuickBit (yellow) and replace it with a red one. Please only do this for electrodes TP9 TP10 or other electrodes that are close to the edge of the cap- do not do this for electrodes that required the full cap to be removed. 


<img width="573" alt="Screen Shot 2024-07-12 at 5 28 44 PM" src="https://github.com/user-attachments/assets/2e4aa00e-f207-45e6-97d2-4671776a1961">


Once everything is corrected for, the final data should look like below. If so you can begin the recording. Notice the scale is still the same at 100 microVolts. 

![BrainRecording3](https://github.com/user-attachments/assets/92604950-1412-45a4-93ce-13621871fb1d)

## Step 11: Explaining EEG movement artifacts to the participant

dry-EEG is **substantially noisier than wet-EEG**. For this reason, we must stress to the participant how important it is for body movement to be mitigated during the recordings. Eye blinks are okay if not excessive. They should not wonder their eyes around the room. I don't think blinks and eye movement artifacts are visible in the dry-EEG but their effects will be present in the data cleaning process. However, you can instruct the participant to move their head around a bit and observe how that changes the EEG recordings. Everything should go absolutely berserk. Tell them that this movement makes it impossible to obtain good readable EEG data so they can understand. 


## Step 12: Removing line noise

BrainVision recorder will not show you if line noise is present and contaminating the data. You will have to make sure that the cable that charges the battery is disconnected from the wall and nothing is being charged in the vicinity. This mainly includes tablets and VR controllers. 


## Step 13: Start the EEG recording in BrainVision Recorder

We will be making two recordings! Both will be resting-state EEGs except the first will be with eyes open and the second with eyes closed. Each one will be 5 minutes long.

Click on the 'Start/ Resume Recording' button, it has a green triangle on it that looks like a play button. 

![StartRecording](https://github.com/user-attachments/assets/2a023f83-b285-4496-97e6-7daa123a0d5d)

- Choose the following directory to save the file in: Grigorenko Lab (Z:) > ONR > Neuroimaging Pilot. Click on the drop down arrow to arrive to this directory. 

- For naming the files, write in the participant's ID number followed by '_dry_rsEEG_EO.eeg' or '_dry_rsEEG_EC.eeg'. The 'EO' at the end of the name means eyes-open and 'EC' mean eyes-closed. 
- Ex: '001_dry_rsEEG_EO.eeg'
- EX: '001_dry_rsEEG_EO.eeg'
- Below we have an example for saving eyes-open rsEEG. 
- For this condition, have the fixation cross open on the VR computer and explain the rules. They will be looking at the cross for five minutes and they need to do their best to remain still. You will let them know verbally when the five minutes are up. 
- Once ready to record click 'Save'

![RecordingSavePathway](https://github.com/user-attachments/assets/e9e4f4d4-38e0-4fd9-a810-7a4d1c1bf2a5)

When the data starts recording you will see a change in the bottom of the window. A timer will start. Once that timer reaches 5 minutes you can stop the recording by clicking on the red square button.

![StopRecording](https://github.com/user-attachments/assets/b6dd1367-8a27-4dfe-bbe7-374c2362e048)

When you do a second recording a new window will pop like the one below. Press 'No', we do **not** want to append the data. 

![AppendData](https://github.com/user-attachments/assets/7a6ed0b9-ca6b-49c0-ad29-ae0a77c7cde2)

After pressing 'No', repeat the previous steps to save the file for the eyes-closed condition. Tell the participant that now their eyes will be closed for five minutes and that you will verbally tell them when the time is up. Again, stress that they should remain still. 

Also, if visually a channel looks like it became noisier after the first recording, quickly try to fix it before starting the next one. 

## Step 14: Removing the EEG cap

Now that the recordings have been obtained, gently remove the cap from the participant. Start by taking off the chin strap then slowly pull the cap off. Be careful while doing this. There may be cases where the participant's hair may have gotten tangled around an electrode QuickBit, thus pulling on their hair. In these cases, turn the gears slightly to loosen the electrode and remove the hair from the QuickBit with your fingers. 

Once the cap is off, unplug the electrode bundle from the amplifier. Do the same for the ground. 

## Step 15: Cleaning the dry-EEG Cap

Hold the dry-EEG cap inside out, which will expose all of the electrode QuickBits (It might be easier if you have the electrode bundle over your neck just like in **Step 4**). Take the dry-EEG cleaning spray bottle and spray ~4 times onto a towel. DO NOT SPRAY THE QUICKBITS DIRECTLY. Take this towel and gently wipe over the exposed electrode Quickbits. Aka the electrodes that were making contact with the scalp. Once wiped (should take a minute or so), take the dry side of the towel and wipe them dry.  

Also, do the same procedure for the chin strap.

<img width="500" alt="Screen Shot 2024-07-19 at 6 39 00 PM" src="https://github.com/user-attachments/assets/12c46fac-1fdf-4ecc-aac5-3b5aa00675e4">


## Step 16: Removing the flat QuickBits and electrodes

Now that everything is cleaned and disinfected, we can start removing the electrodes from the cap. Start by first removing the three flat QuickBits. They should be immediately stored into their respective bag. Then remove the ground electrode and place it in its bag. Now choose a side (left or right) and start removing each electrode one by one. Do this by twisting the gear counterclockwise. It is important to do one side first or else the electrodes will become extremely tangled with each other.


## Step 17: Store everything in its proper place

Put the cap bag in the bag that it came from (its respective size). The dry-EEG electrodes need to go back inside the bubble wrap bag and the whole thing can be placed back into Leo's fun box. 

# Quality Control 

## How will data look during preprocessing?


From the data collected in the images of step 10, when filtered in EEGLAB and re-referenced to TP9 and TP10, we can see that the data looks very clean. This is ideally what we want all of the recordings to look like. 


![BrainRecording4](https://github.com/user-attachments/assets/d5966130-ce44-4cb0-8114-04bfcf14f5ae)

