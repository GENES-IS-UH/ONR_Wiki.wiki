# Overview

This page will give some detailed information about the BrainCap and how to collect fNIRS recordings for the ONR neuroimaging pilot. 

# Part 1: Equipment
- BrainCap
- Black USB to micro-USB cable

## BrainCap

The cap contains 22 boxes which have nodes inside of them. In each node there are four receptors and one transmitter. When placing the cap, start with the front nodes. Place them above the eyebrows and ask the participant to onto the seams of the cap. Take the back part of the cap and pull it down until it fits nicely. Then tell the participant to place on the chin strap. 

| BrainCap  |   
|-------------------|
|<img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/a37289fe-e1cc-42ed-ac78-cbe495fd9d14">|

## Black USB wire

Take wire and connect the micro USB part to the black box on the BrainCap on its underside. The USB part gets connected to the back of the EEG computer.

| Black USB wite  |   
|-------------------|
|<img width="430" alt="Screen Shot 2024-06-23 at 12 08 31 PM" src="https://github.com/user-attachments/assets/7524ea83-6877-4622-9b5f-d3f323e3e4e8">|



# MATLAB

Open MATLAB (B version) and follow this directory:
- C:/Users/uhonr/BrainCap/App

In the Command Window type in 'ponir_app'

This will open up the UI Figure Window. Click on the correspond COM number (Room1 = COM6; Room2 = COM3) and the press 'Connect'. If successful the message 'BrainCap found at COM6'. Afterwards click on the tap on top called 'Quality Control'. There you will see the Responding Nodes- make sure all 22 are present if not disconnect and reconnect the BrainCap USB to the computer (wait 30 seconds before reconnecting). Press 'start' if all nodes are present. The nodes on the screen will light up into different colors (similar to impedance in BrainVision Recorder):

- Red: Bad Quality (Full Readjustment, go one in deeper)
- Yellow: Sub-par Quality (Wiggle the node or go one in deeper)
- Green: Good Quality

## Readjusting the nodes

Grab the plastic base of the node. Pull it gently towards you and use your other finger to turn the tab on the top to the right to unlock it. Next push down on the gear and pin it to the next lower setting by turning it back to the left. Afterwards close and reopen the 'ponir_app'.

## All nodes are green

Go back to the 'Main Panel' tab
