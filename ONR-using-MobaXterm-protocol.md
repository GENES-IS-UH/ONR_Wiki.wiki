# Overview

This page is really more for Leo to keep track of information from MobaXterm to better learn how to use it. 

## Getting a feel for it

- MobaXterm is an application that was available with my TIMES Window computer. It was not an application that I needed to download.
- I think I started by clicking on 'sessions', which then prompted me to enter the name of the computer I was to access `lledesma@172.27.242.22`.
- I can back use the function `cd` to take me back to my root folder
- I can use the function `ls` to help me figure out what the folders are within my working directory. 
- I can use the function `pwd` to help me get the pathway of where I am currently located in.
- I have a symbolic link named `TimesServer` that is saved in the following pathway: `/home/lledesma@times.uh.edu/external`
- This symbolic link points me to `C:\Users\lledesma.TIMES\Documents\GitHub\ONR_MBAP`. Notice how the slashes differ whether its on Windows or on MobaXterm, this is because the latter uses linux terminology.
- You can open Matlab by typing in 'matlab' on the command line

## Testing Parallel Processing in MATLAB

We will be testing parallel processing in MATLAB with dummy data.

*Sequential Processing*

```
for
end
```

*Parallel Processing*

```
parfor
end
```

*Code Used for Testing*

```
n = 200;
A = 500;
a = zeros(1,n);
b = zeros(1,n);

T1a = datetime('now');
for i = 1:n
    a(i) = max(abs(eig(rand(A))));
end
T2a = datetime('now');

T1b = datetime('now');
parfor i = 1:n
    b(i) = max(abs(eig(rand(A))));
end
T2b = datetime('now');

T2a - T1a
T2b - T1b
```
- Different values of n will be used to investigate computation time 

*Table 1 | Sequential vs Parallel Processing in MATLAB*

|   n   |  Computer | Sequential (sec) | Parallel (sec)   |   Computational Difference |       
| ------- | ----- | ----- | ----- | ---- |
|  250  |  MacBook Pro (8 cores)   |  33   |  5  | 33/5 = 6.6 times faster |
|  500  |  MacBook Pro (8 cores)   |  62   |  11  | 62/11 = 5.6 times faster |
|  750  |  MacBook Pro (8 cores)   |  93  |  16 |  93/16 = 5.8 times faster |
|  2000  |  MacBook Pro (8 cores)   |  239  | 45  | 239/45 = 5.5 times faster |

- **Conclusion**: Parallel processing on a MacBook with 8 cores is more than 5 times faster than processing in sequence. 


*Code Used for Testing*

```
n = 250;
A = 500;
a = zeros(1,n);
b = zeros(1,n);

T1b = datetime('now');
parfor i = 1:n
    b(i) = max(abs(eig(rand(A))));
end
T2b = datetime('now');

T2b - T1b
```

*Table 2 | Parallel Processing in MATLAB between PCs*

|   n   | MacBook Pro (8 cores) | RA (72 cores) |   Computational Difference | 
| ------- | ----- | ----- | ----- |
|  250    |   5s  |  83s  |  RA: 83/5 =  16.6 times slower  |
|  2500    |   56s  |  5s  |  RA: 56/5 =  11.2 times faster |
|  5000    |   94s  |  11s  |  RA: 94/11 = 8.5 times faster  |

- Did not increase n anymore than 5,000 because MacBook Pro became hot and made loud fan noises.


## Testing EEG Cleaning Parallel Processing in MATLAB

|   Files   |  Computer      |  File Type |  EEG Duration |  Sequential |  Parallel   |  Computational Difference | 
| ------- | ----- | ----- | ----- |---- |---- |---- |
|  3    |   RA  |  Color and Shape (GnG)  |  ~11 min each | 33 min |  4.17 min  |   33/4.17 =  7.9 times faster  |

## Stress on Resources

- Continuing from above

|   Files   |  Sequential     |  Parrallel |
| ------- | ----- | ----- |
| 3  | <img width="731" alt="Screenshot 2024-11-16 at 2 20 52 AM" src="https://github.com/user-attachments/assets/52796c3d-51e8-46f7-b2f9-c69cd354e913"> |<img width="731" alt="Screenshot 2024-11-16 at 2 14 25 AM" src="https://github.com/user-attachments/assets/630954e2-07ab-4545-b12d-ff62d06b3085">|

- Amazingly, running ICA sequentially causes up 50-95 CPU load but running ICA in parallel causes a 5-15 CPU load.


## How long does it take to run several files (with ICA)

|   Files   |  Computer      |  File Type |  EEG Duration |  Parallel   |  Resource Demanding | 
| ------- | ----- | ----- | ----- |---- |---- |
|  10    |   RA  |  Color and Shape (GnG)  |  ~110 min total |  4.57 min   | CPU Load: 5-15    |
|  20    |   RA  |  Color and Shape (GnG)  |  ~220 min total |  6.02 min   | CPU load: 12-20    |
|  30    |   RA  |  Color and Shape (GnG)  |  ~330 min total |  7.25 min    | CPU load:  5-15   |