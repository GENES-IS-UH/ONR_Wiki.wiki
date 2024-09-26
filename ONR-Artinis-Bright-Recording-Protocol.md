## Creating a Project 

Open Oxysoft

File > New Project File

Press 'Yes' for Save current project? (Even if you do not want to)

Name and save the .oxyproj file (project file) in your directory of choice


## Creating a Measurement

Measurement > Create Measurement and Start Device (Wizard)..

Name the measurement (Ex: Measurement Template)

Click on 'Browse' to make sure it is save in the correct directory. It should create a .oxy4 file. 

Click on 'Next' which will open up the Combined Devices GUI. Artinis Bright must be paired to the computer for this step to work. If pairing fails then you will want to unpair the device from the computer and then re-pair it afterwards. Or it may be that it is not paired at all.   

Click on 'Add..' and then scroll and click on 'Brite' then press okay. The 'Connect devices(s)' GUI will pop up and a number will show under bluetooth (24066), click on it. You will know that this step worked when the Brite 24066 is present on Combined Devices. This step won't work if the blue light is not flashing on the brite device. 

The 'Optode-template' window will pop up next. Scroll down and click on 'BrainCap'. Doing so will show the Optode-template layout on the right side. Then click on 'Next'.

Continue to click 'Next' until the Further Options appears, change Action to 'Do not start measurement,...' then click 'Finish'.


## Creating a Measurement Template

Once you finish creating the project and the desired measurement from the previous step, close Oxysoft. Go to the directory where these files were saved and make a copy of the project file (.oxyproj) and paste it. Then rename this copy to a .oxypt file. Once that is completed, open the project file to get back onto to OxySoft.

View > Options > Template File

Click on 'Browse' and then open the created .oxpt file.


## Loading the measurement template

Click on the green pill to start device.

Name it as the participant's ID + (figure this out later)

Click on 'Browse' and save it in the correct directory

Click 'Next' until you reach the Further Options Window. Since we are now going to run a measurement on the subject, we need to keep it as 'Start measurement after finishing wizard'. 


## Opening Phoebe

Go to **MATLAB b**, make sure you are in the following pathway
 
C: > Users > uhonr > Downloads > phoebe-master > phoebe-master

Type in 'phoebe' into the Command Window. This will open up the phobe GUI. This another word for the configuration. We will load in a text file that was created using NearSight . This text file contains information about the configuration of the optodes. 

Probe > Load Existing Probe

Open the 'digitps' text file. (Matt knows how to do this).

Go back to OxySoft and check to see if LSL is online.

Data Collection > LSL Mapping

In this window open 'Mapping Graphs'. This will allow OxySoft to communicate with Phoebe. Just press 'Okay'.

Go back to Phobe and 'START MONITORING'.

- Green: The transmitter and the receptor are both good.
- Yellow: Either the source is bad or the detector is bad (We don't know which one).
- Red: Really bad data quality needs to be fixed.

![Phoebe](https://github.com/user-attachments/assets/b9620b29-e071-4c0a-ac73-2d9d49ac9f84)



# Overview


## Turning on the device

Take the artinis bright 24 and hold on to the middle button until the light turns on. Detect the flashing blue light at the bottom which indicates pairing mode. 

## Open Oxysoft

Open the Icon that looks like a black rectangular prism named 'Oxysoft'. 

Go to File > New Project File

Save current project and that will open up a new project.


## Load in the measurement template

Measurement > Import Measurement

Click on 'Browse' and then choose the 'test project.oxyproj' file. Then open.

Now click on Measurement and click on the 'ONR pilot measurement'



 


















## Creating a new template

Measurements > Create Measurement and Start Device (Wizard)...

We will name it 'ONR Pilot Measurement' and save it under 'Artinis Testing'

Afterwards, choose one from a list of potential templates. For right now we will stick with the 'Brite 24 2x12 Channel'. There is a 2x2 grid which gives information about distances between optodes and the DPF. 

Click on Next. The 'Light Source to Optode Mapping' should be left alone. Here it shows 10 transmitters and each one communicates to two receptors. 

For the 'Device Settings' window, keep the sampling rate at 10 Hz. Everything else can be kept alone. 

For the 'Further Options', keep the box clicked. 

Afterwards a window pops up called 'Manual Optode Positioning', where you can manually specify where you want the octodes present across the scalp. 



