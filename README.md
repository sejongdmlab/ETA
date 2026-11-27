# ETA

This article provides executables of all frameworks and all datasets used in our research of Top-k Erasable Pattern Mining Approach in Incremental Environments.

The executables include all the frameworks, such as ETA, EPAS+K, UEP+K, MED+K, and IWEI+K and all the datasets which are used in our experiments: Accidents, Pumsb, Bms-pos, Retail and T10I4D200K—T10I4D1000K.

All executables were compiled to run on 64-bit architectures.

Please refer to the following guide:

1. Note that the name of the executable for each algorithm is as follows:

| Original Name   | ETA | EPAS+K | UEP+K  | MED+K | IWEI+K | 
| --------------- | ----| -----  | ------ | ----- | ------ | 
| Executable Name | ETA | EPAS+K | UEP+K  | MED+K | IWEI+K |  

2. The parameters of the executables are as follows:

 for ETA
```bash
[0]          [1]       [2]                        [3]                    [4]               [5]
[Executable] [K-value] [Erasable Data Path(.dat)] [Insertion Portion(%)] [Division Number] [Output File Name(.txt)]
```
 for EPAS+K
```bash
[0]          [1]       [2]                        [3]                    [4]               [5]                  [6]
[Executable] [K-value] [Erasable Data Path(.dat)] [Insertion Portion(%)] [Division Number] [Approximate Factor] [Output File Name(.txt)]
```
 for UEP+K
```bash
[0]          [1]       [2]                        [3]                         [4]                    [5]               [6]
[Executable] [K-value] [Erasable Data Path(.dat)] [Uncertain Data Path(.txt)] [Insertion Portion(%)] [Division Number] [Output File Name(.txt)]
```
 for MED+K
```bash
[0]          [1]       [2]                        [3]                    [4]               [5]               [6]
[Executable] [K-value] [Erasable Data Path(.dat)] [Insertion Portion(%)] [Division Number] [Decaying Factor] [Output File Name(.txt)]
```
 for IWEI+K
```bash
[0]          [1]       [2]                        [3]                      [4]                    [5]               [6]              [7]              [8]
[Executable] [K-value] [Erasable Data Path(.dat)] [Weight Data Path(.txt)] [Insertion Portion(%)] [Division Number] [Minimum Weight] [Maximum Weight] [Output File Name(.txt)]
```

3. Next, the characteristics of each dataset are as follows:

|  Dataset     | Number of Transactions| Number of Items | Average Transaction Length |
| ------------ | --------------------- | --------------- | -------------------------- |
| Accidents    | 340,183               | 468             | 33.8                       |
| Pumsb        | 49,046                | 2,113           | 73.6                       |
| Bms-pos      | 515,597               | 1,657           | 6.5                        |
| Retail       | 88,162                | 16,470          | 10.3                       |
| T10I4D200K   | 200,000               | 1,000           | 10.0                       |
| T10I4D400K   | 400,000               | 1,000           | 10.0                       |
| T10I4D600K   | 600,000               | 1,000           | 10.0                       |
| T10I4D800K   | 800,000               | 1,000           | 10.0                       |
| T10I4D1000K  | 1,000,000             | 1,000           | 10.0                       |

The datasets can be found at https://drive.google.com/file/d/1qQfnSyoniXbeK-vN872Sr2iHe0BMcnmY/view?usp=sharing.

4. For example
```bash
ETA.exe 50 "../Data/Accidents.dat" 20 4 ETA.txt 
```
will run ETA on Accidents, with the k set to 50, the total insertion portion set to 20%, the division number set to 4, and the output file specified as ETA.txt.

```bash
EPAS+K.exe 200 "../Data/Pumsb.dat" 20 4 0 EPAS+K.txt 
```
will run EPAS+K on Pumsb, with the k set to 200, the total insertion portion set to 20%, the division number set to 4, the approximate factor set to 0, and the output file specified as EPAS+K.txt.

```bash
UEP+K.exe 200 "../Data/Bms-pos.dat" "../Data/Bms-pos(unc).txt" 20 4 UEP+K.txt 
```
will run UEP+K on Bms-pos, with the k set to 200, the total insertion portion set to 20%, the division number set to 4, and the output file specified as UEP+K.txt.

```bash
MED+K.exe 800 "../Data/Retail.dat" 20 4 1 MED+K.txt 
```
will run MED+K on Retail, with the k set to 800, the total insertion portion set to 20%, the division number set to 4, the decaying factor set to 1, and the output file specified as MED+K.txt.

```bash
IWEI+K.exe 250 "../Data/Accidents.dat" "../Data/Accidents(wei).txt" 20 4 1 1 IWEI+K.txt 
```
will run IWEI+K on Accidents, with the k set to 250, the total insertion portion set to 20%, the division number set to 4, the minimum and maximum weights both set to 1, and the output file specified as IWEI+K.txt.

5. The output directory "/out" is required for writing result patterns for all algorithms.

6. The complete results of the brute-force evaluation are provided in this repository.