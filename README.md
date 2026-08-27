# SageMath Computations for “An Exact Counting Formula for the Mutual Position of Two Plane Conics”

This repository contains the SageMath worksheet accompanying the paper:

**An Exact Counting Formula for the Mutual Position of Two Plane Conics**
Tianhao Wang
[arXiv link](https://arxiv.org/abs/2608.22961)

The worksheet contains the computations to verify Theorem 2.2 in the paper.

## File

* `computation.ipynb`: a CoCalc Sage worksheet containing the SageMath code.

## How to run the worksheet

The worksheet is intended to be run in CoCalc.

1. Download `computation.ipynb` from this repository.
2. Open a CoCalc project.
3. Upload `computation.ipynb` to the project.
4. Open the worksheet and run the cells in order.

No local SageMath installation is required.

## SageMath version

The worksheet was tested using:

```text id="spx18p"
SageMath version: SageMath 10.7
Platform: CoCalc
```

## Expected output

Here is an example of the expected output:
```
Working with field: Finite Field in z2 of size 5^2 

Conic C has equation: X^2 + Y^2 + Z^2 with matrix representation:
 [1 0 0]
[0 1 0]
[0 0 1]
Conic D has equation: X^2 - 2*X*Y + Y^2 - 2*Y*Z + Z^2 with matrix representation:
 [1 4 0]
[4 1 4]
[0 4 1] 

C, D intersect at b_1 = 4 number of F_q-rational points.
C*, D* intersect at b_2 = 4 number of F_q-rational points.
E_1:  Elliptic Curve defined by y^2 = x^3 + 3*x^2 + x + 4 over Finite Field in z2 of size 5^2 with trace of Frobenius: 6
E_2:  Elliptic Curve defined by y^2 = x^3 + x^2 + 2*x + 1 over Finite Field in z2 of size 5^2 with trace of Frobenius: -10

Number of points external to C and internal to D: 128
The theorical result is: 128
```

