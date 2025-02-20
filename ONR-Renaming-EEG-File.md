## Brief Introduction into BVR EEG Files

BrainVision Recorder creates **3 files** after each recordings. These are the:

- 001_EO_DE.eeg (contains EEG data)
- 001_EO_DE.vhdr (contains channel information like their location)
- 001_EO_DE.vmrk (contains marker information)

Additionally, there are contents within files that **must all be renamed**. What happens if you forget to do this? My code will be **unable to read in the files** and I will not be happy since it's tedious to figure this out at post. 

## What Not to Do

Do not just rename the .eeg file, everything else must be renamed. Below we have a case where Dry EEG files were named as 'WE' instead of 'DE'.

| What Not to Do |
|----------------|
| <img width="641" alt="Screenshot 2025-02-20 at 11 13 38 AM" src="https://github.com/user-attachments/assets/5aa32979-571b-4c41-85ac-760304bb3a64" /> |

## What to Do

1. Start by renaming all of the files- make sure their names are all identical.

| Rename all of the files |
|-------------------------|
|<img width="641" alt="Screenshot 2025-02-20 at 11 19 05 AM" src="https://github.com/user-attachments/assets/9733fdf8-1a13-4ed7-b43f-09a147a9aa21" />|

2. Open the .vhdr file with NotePad. Rename the 'DataFile' and 'MarkerFile' within it (highlighted blue). 

| Rename Files Inside `.vhdr` |
|-----------------------------|
| <img width="641" alt="Screenshot 2025-02-20 at 11 20 41 AM" src="https://github.com/user-attachments/assets/378b8086-45e3-4c69-aa50-b77b0c520ff1" /> |

3. Open the .vmrk file with NotePad. Rename the 'DataFile' within it (highlighted blue)

| Rename Files Inside `.vmrk` |
|-----------------------------|
| <img width="641" alt="Screenshot 2025-02-20 at 11 21 43 AM" src="https://github.com/user-attachments/assets/ea7d40be-68d4-43f6-b380-98941a94791d" />  |

4. Tell a trusted adult (Leo Only)





