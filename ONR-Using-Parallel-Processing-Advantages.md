# Overview

Below we will be testing the parallel processing in MATLAB on different computers to track the duration it takes to complete a task. 


## Sequential vs Parallel Loops in MATLAB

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

## Part 1: Sequential vs Parallel Processing in MATLAB

*Computational Task Used for Testing*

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
- Different values of n will be used to investigate computational time. 

- Test in this section were done on a local MacBook Pro with an M1 chip. 


|   n   |  Computer | Sequential (sec) | Parallel (sec)   |   Computational Difference |       
| ------- | ----- | ----- | ----- | ---- |
|  250  |  MacBook Pro (8 cores)   |  33   |  5  | 33/5 = 6.6 times faster |
|  500  |  MacBook Pro (8 cores)   |  62   |  11  | 62/11 = 5.6 times faster |
|  750  |  MacBook Pro (8 cores)   |  93  |  16 |  93/16 = 5.8 times faster |
|  2000  |  MacBook Pro (8 cores)   |  239  | 45  | 239/45 = 5.5 times faster |

- **Conclusion**: Parallel processing on a MacBook with 8 cores is more than 5 times faster than processing in sequence. 


## Part 2: Parallel Processing Between Computers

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

|   n   | MacBook Pro (8 cores) | RA (72 cores) |   Computational Difference | 
| ------- | ----- | ----- | ----- |
|  250    |   5s  |  83s  |  RA: 83/5 =  16.6 times slower  |
|  2500    |   56s  |  5s  |  RA: 56/5 =  11.2 times faster |
|  5000    |   94s  |  11s  |  RA: 94/11 = 8.5 times faster  |

- Did not increase n anymore than 5,000 because MacBook Pro became hot and made loud fan noises.

- **Conclusion**: Parallel processing on RA with 72 cores is more than 8-16 times faster than processing on a MacBook Pro with 8 cores.

## Part 3: Testing ICA Sequentially vs in Parallel in RA

|   Files   |  Computer      |  File Type |  EEG Duration |  Sequential |  Parallel   |  Computational Difference | 
| ------- | ----- | ----- | ----- |---- |---- |---- |
|  3    |   RA  |  Color and Shape (GnG)  |  ~11 min each | 33 min |  4.17 min  |   33/4.17 =  7.9 times faster  |

- **Conclusion1**: Unsurprisingly, running some EEG cleaning functions in parallel lead to much faster processing times than running them sequentially. 

|   Files   |  Sequential     |  Parrallel |
| ------- | ----- | ----- |
| 3  | <img width="731" alt="Screenshot 2024-11-16 at 2 20 52 AM" src="https://github.com/user-attachments/assets/52796c3d-51e8-46f7-b2f9-c69cd354e913"> |<img width="731" alt="Screenshot 2024-11-16 at 2 14 25 AM" src="https://github.com/user-attachments/assets/630954e2-07ab-4545-b12d-ff62d06b3085">|

- **Conclusion2**: Amazingly, running ICA sequentially caused 50-95 CPU load but running ICA in parallel caused 5-15 CPU load.


## Part 4: How long does it take to run several files (with ICA)

|   Files   |  Computer      |  File Type |  EEG Duration |  Parallel   |  Resource Demanding | 
| ------- | ----- | ----- | ----- |---- |---- |
|  10    |   RA  |  Color and Shape (GnG)  |  ~110 min total |  4.57 min   | CPU Load: 5-15    |
|  20    |   RA  |  Color and Shape (GnG)  |  ~220 min total |  6.02 min   | CPU load: 12-20    |
|  30    |   RA  |  Color and Shape (GnG)  |  ~330 min total |  7.25 min    | CPU load:  5-15   |

- **Conclusion**: RA has the potential to clean several EEG files in an extremely short amount of time and should be used for everything EEG cleaning or processing related. 

## Part 5: Difference in parallel processing duration between copied files and files linked from the server?

|   Files   |  Computer      |  File Type |  EEG Duration |  Computation Approach  |  Copied_XDF |  Server_XDF   | 
| ------- | ----- | ----- | ----- |---- |---- |--- |
|  10    |   RA  |  Color and Shape (GnG)  |  ~110 min total |  Parallel   | 4.57 min   |  7.22 min |
|  20    |   RA  |  Color and Shape (GnG)  |  ~220 min total |  Parallel   |  6.02 min    |  6.45 min |
|  30    |   RA  |  Color and Shape (GnG)  |  ~330 min total |  Parallel   |  7.25 min   |  8.37 min  |

**Conclusion**: Running parallel processing is faster on copied XDF files than going through the server- however, not by a lot.


## Part 6: Parallel Processing Times for Marker Extraction

|   Files   |  Computer      |  File Type |  EEG Duration |  Computation Approach  |  Cores Used   | Resources Demanded |  Duration |
| ------- | ----- | ----- | ----- |---- |--- |--- | -- |
|  3    |   SAS  |  Full GnG and Nback  |  ~550 min total |  Serial   |  12   |     |    |
|  3    |   SAS  |  Full GnG and Nback  |  ~550 min total |  Parallel   |  12   |     |    |
|  10    |   SAS  |  Full GnG and Nback  |  ~550 min total |  Parallel   |  12   |     |    |
|  20    |   SAS  |  Full GnG and Nback   |  ~1,100 min total |  Parallel   |  12   |     |      |
|  30    |   SAS  |  Full GnG and Nback   |  ~1,650 min total |  Parallel   |   12   |     |         |
