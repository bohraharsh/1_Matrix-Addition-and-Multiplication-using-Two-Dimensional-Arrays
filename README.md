# 1_Matrix-Addition-and-Multiplication-using-Two-Dimensional-Arrays
**Course:** 26GE005 Problem Solving Using C (Mini Project)  
**Department:** Electronics and Communication Engineering  
**Institution:** Bannari Amman Institute of Technology, Sathyamangalam  
**Team:** 1st Team | **Faculty:** SAVEETHA R | **Academic Year:** 2026–27 (Semester I)

## Overview
A modular C program that reads two integer matrices (up to 10 × 10), validates their dimensions, and performs matrix addition and matrix multiplication using two-dimensional arrays and user-defined functions.

## Functions Used
- `Rmat()` – Reads elements into a 2D array.
- `addmat()` – Computes element-wise sum when `r1 == r2 && c1 == c2`.
- `mulmat()` – Computes matrix product when `c1 == r2`.
- `pmat()` – Prints a matrix in tab-aligned format.

## How to Compile and Run
```bash
gcc matrix_ops.c -o matrix_ops
./matrix_ops
```
*(On Windows: run `matrix_ops.exe`)*

## Sample Run
```text
Enter rows and columns of Matrix A: 2 2
Enter rows and columns of Matrix B: 2 2
Enter elements of Matrix A:
2 1
3 4
Enter elements of Matrix B:
5 6
7 1

Matrix Addition:
7	7
10	5

Matrix Multiplication:
17	13
43	22
```

## Team Members & Contribution
| No. | Name | Register Number | Contribution |
| --- | --- | --- | --- |
| 1 | HARSH BOHRA D | 7376261EC205 | GitHub repository, report, and C code |
| 2 | ARULNITHI P | 7376261EC128 | C code and testing |
| 3 | ARSHAD T S | 7376261EC125 | C code, testing, and input/auto-fill updates |

## Reference
- Reema Thareja, *Programming in C*, Oxford University Press, Second Edition, 2016.
-
