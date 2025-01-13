## Equipment
- Empatica Watch (2 of them)
- Empatica Watch Chargers (2 of them)
- iPads with **empatica**care installed

| Empatica Watch and Charger |
|-----------------|
| <img width="400" alt="Screenshot 2024-11-24 at 7 31 51 PM" src="https://github.com/user-attachments/assets/1cefe1a4-0688-445b-806a-2795323cc78e"> |


## Part 1: Creating a new ID in the Empatica website
1. Log into the Empatica Website [Click Here](https://auth.carelab.empatica.com )

|Empatica Website|
|----------------|
|<img width="900" alt="Screenshot 2025-01-10 at 2 50 10 PM" src="https://github.com/user-attachments/assets/3ab03a53-2278-4a86-b383-3ec51acb4887" />|

2. Click **Add participant** in the upper right hand corner (Unless that ID already exists; ex: 1-40) to create a new ID.
3. Click **Customized IDs**
4. Write in the number ex: `001`- this will be converted into `1277-1-1-001`
5. Click **Add Participants**
6. Click **Download Credentials**

## Part 2: Saving Participant's Credentials (QR Code) on the Server

1. Go to the 'Downloads' folder and right-click on the zip file that was just downloaded and press 'Extract All...' followed by 'Extract'.
2. Copy/Cut this folder into the following pathway (server) and rename it to its ID number (ex: `001`)
    - `Z:\ONR\Neuroimaging Pilot\Empatica Watch\ParticipantIDs`
3. Go into the renamed folder and open the QR code there- this is needed to pair the watch to the iPad. 

| Extracting File| Renamed File on the Server|
|----------------|---------------------------|
|<img width="600" alt="Screenshot 2025-01-10 at 2 53 08 PM" src="https://github.com/user-attachments/assets/7d707fc4-dd22-4080-a0e7-42c20ea1c5ec" />| <img width="600" alt="Screenshot 2025-01-10 at 2 54 32 PM" src="https://github.com/user-attachments/assets/7d19108f-1791-4b4e-b936-5f7bffbe7676" />|


## Part 3: Pairing the Watch to the iPad/Recording Data

1. Grab an iPad and open the EmpaticaCare app.
2. Click **Login with QR Code** and scan the subject's QR code from the previous steps
3. **Start pairing**. Choose a watch to pair with the iPad and make sure it is charging! Uncharge watches that we do not want paired - the name of the watch is on its bottom side. (Tip- if watch is not found unplug and replug the charger cable/watch)
4. **Pair with this device**
5. Follow the instructions on the iPad (Next > Next > Next > Done)

The watch will now begin to record data automatically. There is no start or stop button to worry about!

| Watch Status Now in Monitoring|
|-------------------------------|
|If the watch is collecting data correctly- it's status will change to 'Monitoring' on the website. 
<img width="800" alt="Screenshot 2025-01-12 at 6 46 36 PM" src="https://github.com/user-attachments/assets/aa0ce738-a9ab-4a76-82a0-b208cc86e147" /> |


## Part 4: Ending the Recording Session

1. Click the three dots on the APP and 'Logout'
2. **Sync data and logout**

The data will now be available on the website and can be viewed in the 'DIGITAL BIOMAKERS' tab. 

3. Click back on the 'PARTICIPANTS' tab and on the row of the Empatica Watch just used, click on the 3 dots followed by `END: FULL TERM`
4. Type in 'FULL TERM' and then click 'END: FULL TERM'

Their data is now saved on the website- no more edits can be done to these data. Their status will change to 'FULL TERM'.

|END: FULL TERM|
|--------------|
|<img width="143" alt="Screenshot 2025-01-12 at 7 03 46 PM" src="https://github.com/user-attachments/assets/fa07c0d4-e1f6-4ec6-8f44-48d5bf5713e1" />|


# MISC (Extra Information)

HOW TO DOWNLOAD THE DATA:
- Log in and stop monitoring
- Click on the Download Hub Icon and click Download for the digital biomarkers
- Select the Range (Day) 
- You must choose the day first before you can choose a participant 
- Choose what ID you want to download
- Select the biomarkers you want to download 
- Accelerometer Standard Deviation 
- Respiratory Rate
- Wearing Time
- Pulse Rate
- Skin Temperature
- Review and Download
- It will download as a zip file. Unzip the files and place it in the Participants folder where their Credentials are. Create a new folder called “Data” 
Pathway to the files: files.times.uh.edu > labs > Grigorenko > ONR > Neuroimaging Pilot > Empatica Watch > Empatica 

FAQ:
HOW TO CHECK IF EMBRACEPLUS IS RECORDING DATA?
- When EmbracePlus is recording data, the display background is light
- When EmbracePlus is not recording data, the display background will turn dark
 
- HOW TO CHECK IF EMBRACEPLUS IS CONNECTED TO THE COMPANION APP?
- The Empatica heart will be visible if EmbracePlus is connected to the companion app/system via Bluetooth, and not visible if it is disconnected. Although EmbracePlus can work stand-alone for several hours, the more it stays connected to the companion app/system, the better. This ensures that the recorded data are always synchronized.
 
- HOW TO CHECK THE BATTERY PERCENTAGE?
- By pressing one of the buttons on the right side of the EmbracePlus, the time will disappear, and the battery percentage will be shown. You can go back to the time by pressing one of the buttons, otherwise, the display will automatically switch back to the current time after 10 seconds.
 
HOW TO CLEAN THE WATCH
To sanitize the EmbracePlus, follow these four simple steps:
1. Take a polyester/cellulose wipe. 
2. Soak the wipe in 70% isopropyl alcohol for 5 minutes. 
3. Thoroughly wipe the EmbracePlus for at least 90 seconds. 
4. Let EmbracePlus dry before using it again.


Pictures of how to do each step:
- Logging into the Care Lab Portal (Use your credentials)

2)Click on the Add participants 
3)Choose customized ID’s 
4) Type in your ID and press enter so that the ADD PARTICIPANTS button will become active
5) Download and save the Participant credentials


Understanding each Column within the carelab website
Status: There are 5 different levels of “Status” for participants. Waiting, Monitoring, Paused, Early Term and Full term. See below for a full description of each level.
 
Data Sync: This column is the Time frame when the Participant has synched data from the Care app to the Cloud.
 
Monitoring Period: The Time frame of when the watch was monitoring that participant 
 

HOW TO DOWNLOAD THE DATA:
- Log in and stop monitoring
- Click on the Download Hub Icon and click Download for the digital biomarkers
- Select the Range (Day) 
- You must choose the day first before you can choose a participant 
- Choose what ID you want to download
- Select the biomarkers you want to download 
- Accelerometer Standard Deviation 
- Respiratory Rate
- Wearing Time
- Pulse Rate
- Skin Temperature
- Review and Download
- It will download as a zip file. Unzip the files and place it in the Participants folder where their Credentials are. Create a new folder called “Data” 
Pathway to the files: files.times.uh.edu > labs > Grigorenko > ONR > Neuroimaging Pilot > Empatica Watch > Empatica 




