# Overview

To test the .xdf preprocessing pipeline using small .xdf files. This will speed up the debugging process. If all .xdf files can go through the full preprocessing pipeline without any errors, then the code would be transferred to the main files.

## Selection Files


| File Name     |    EEG Min    |   Saved Markers  |   Room Num  |
| ------------- | ------------- |-----------|-------|
| 050_Day1_GnG.xdf |    14  |      240    |  2   |
| 073_Day1_GnG.xdf |    6   |    90  |  2   |
| 162_Day3_GnG.xdf |   12    |   210   |  1   |
| 186_Day1_GnG_2.xdf | 11    |   210   |  1   |
| 216_Day1_GnG.xdf |   18    | 1050  |  1  |
| 309_Day2_GnG.xdf  | 6   |  418 |   2 |
| 332_Day1_GnG.xdf  | 12  |  840    |  2  |
| 359_Day3_GnG.xdf |  9   | 1050  |  2 |
| 037_Day1_Nback_2.xdf| 12  | 144   |  2  |
| 041_Day2_Nback.xdf |  14  |  144   | 1   |
| 050_Day1_Nback_2.xdf | 16  | 414  |  2  |
| 082_Day1_Nback.xdf   |  7  |  54    |  1  |
| 127_Day3_Nback.xdf   | 14  |   162    |  1   |
| 145_Day2_Nback.xdf  |   15   |  162    |   1   |
| 153_Day3_Nback_2.xdf |   12   |  144    |   1    |
| 173_Day1_Nback.xdf |   11    |   414    |   2    |
| 179_Day1_Nback.xdf |   12   |  576   |   2  |
| 195_Day2_Nback.xdf |   17  | 576    |  2   | 
| 206_Day2_Nback.xdf |  10 |  576 |   1  |  
| 228_Day2_Nback_2.xdf |  6  |  67  |  2   |
| 274_Day1_Nback_2.xdf |  11  |  144 |  1   | 
| 284_Day2_Nback.xdf |  12  | 126 |  2  |

- Files that have '_2' had their names changed to not include them- or else the could would not run on them.

## Test Design

- We will create a test directory that mocks the folder structure of the main directory
- We will have outputs for the data processed serially and for the data processed in parallel
- All test will be run on the SAS computer with these following requirements
    - MATLAB v9.8.0.1359463 (R2020a)
    - 

## Test Layout

A directory 'TESTS' has been created with the same filenames as in the regular ONR_MBAP directory. 


# Adding Markers to EEG

### Running Steps Serially





 


           

   



 




              
