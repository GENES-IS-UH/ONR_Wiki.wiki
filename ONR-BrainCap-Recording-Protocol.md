# Overview

This page will give some detailed information about the BrainCap and how to collect fNIRS recordings for the ONR neuroimaging pilot. 

# Part 1: Equipment

There are three components to the BrainCap. The cap itself, the blackbox that it connects to, and the black USB cable.

**BrainCap**: The cap contains 22 boxes which have nodes inside of them. In each node there are four receptors and one transmitter. When placing the cap, start with the front nodes. Place them above the eyebrows and ask the participant to hold onto the seams of the cap. Take the back part of the cap and pull it down until it fits nicely. Then tell the participant to place on the chin strap or do it yourself.

**BlackBox**: Charges the BrainCap and connects it to the computer (using the black USB cable) for data recording. To charge the BrainCap, have the black cable connected to one of the adapters on the white power box at the corner of the room (where all of the other devices are being charged). To start a recording, connect the blackbox to a USB port in the back of the EEG computer.


| BrainCap_v2  |  Black Box | Black Box USB wire| Charging Station |
|--------------|------------|-------------------|-------------------|
| <img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/31a54061-c73f-49b7-97e2-ab10a63fc583"> |  <img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/950059d9-163e-4bc4-9626-e4250e207e98">| <img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/d2caa959-1a91-4507-aaaf-ef0e78d5f248">| <img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/bad997f4-e722-4ca2-b6a7-5b9f34a8c223"> |



### Getting Started
**1.** Disconnect the BlackBox USB cable from the adapter in the power box (charging station).

**2.** Bring the whole BrainCap system (cap, black box, black USB cable) over to computer desk.

**3.** Connect the black USB cable to the back of the EEG computer.

**4.** Turn on the BlackBox by holding down (1 second) to the single button located on the side of the box where the lights are. 

**5.** The light will turn purple for 20-30 seconds, when green the cap is ready to be placed.

**6.** Place the BrainCap onto the subject's head

# Part 2: Running the Ponir App in MATLAB B

Open MATLAB (B version) and follow this directory:
- `C:\Users\uhonr\BrainCapV2\App`

In the Command Window type in 'ponir_app'

This will open up the UI Figure Window. **The COM number should be set to 10**. Press 'Connect'. 

![Ponir_Pic_Updated](https://github.com/user-attachments/assets/25de9560-b22d-4f2f-9004-8e06739bf8a9)
 

Next click on 'Quality Control' and press 'start'. The colors will indicate the quality of the channels. Adjust the nodes to see if that increases the channel quality (green = good; yellow = okay; red = bad). To adjust the node, grab the plastic base of the node and pull it gently towards you and use your other finger to turn the tab on the top to the right to unlock it. Next push down on the gear and pin it to the next lower setting by turning it back to the left. Afterwards close and reopen the 'ponir_app' and run the Quality Control again. 


# Part 3: Checking Node Presence and Quality

| BrainCap Layout and All Nodes|
|------------------------------|
|![Screenshot 2025-01-25 at 8 08 03 PM](https://github.com/user-attachments/assets/7ee98d20-5142-4835-b0cd-97bc6a511e7f)|

# Part 4: Starting a Recording Session


1. **Filename**: name the EEG file before starting the recording
    - `Ex: 001_EO_BC`
    - `Ex: 001_EC_BC`

2.  **Scan Duration (s)**: Set the recording length to 300 seconds. 

3. **Start the Recording**: Press 'Start'

| GUI of Ponir App Running |
|--------------------------|
| ![Ponir_App_Running](https://github.com/user-attachments/assets/dfcbfa73-1f0e-4b6d-a4e0-269a3e84c439) |


All recordings will be automatically saved in
- `C:\Users\uhonr\BrainCapV2` (There is a shortcut labeled `BrainCapV2` on the sidebar in File Explorer)

# Part 5: Putting Up Equipment

1. Remove the BrainCap from the subject's head
2. Turn off the BlackBox by holding the power button for 4 seconds
3. Disconnect the black USB cable from the back of the EEG computer
4. Move the whole BrainCap set up back to the Charging station and connect the black USB cable to an adapter.
5. **Clean** the BrainCap using a microfiber towel with the cap cleaner solution in it. 


