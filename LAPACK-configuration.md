### Why do we reference LAPACK in FrameFab?

A matrix's condition number is an essential indicator for its ill condition. For error analysis, please refer to [Intel developer website](https://software.intel.com/zh-cn/node/520873#28EF905D-EA65-4A4F-820B-78905610266D)

Normally,  as addressed in this [site](http://math.stackexchange.com/questions/675474/what-is-the-practical-impact-of-a-matrixs-condition-number) by [Geoff Oxberry](http://math.stackexchange.com/users/21372/geoff-oxberry)
>  a matrix with a condition number of 10e3 to 10e6 is not terribly problematic. 
>  More problematic would be extremely ill-conditioned problems, with condition numbers exceeding 10e10 or so.

Thus, an convincing solution from stiffness computation have to be safeguarded by error analysis, using rank checking, condition number calculation and RMS equilibrium error checking.

We introduce LAPACK here to calculate condition number.

### Where to set the numerical tolerance in FrameFab?
We wrap nearly all internally computational related tolerance and data in Stiffness\GCommon.h
For RMS tol and condition number tol, address:
```C++
#ifndef STIFF_TOL
#define STIFF_TOL 1.0e-9	// tolerance for stiffness RMS error
#endif

#ifndef MCOND_TOL
#define MCOND_TOL 1.0e12	// tolerance for stiffness matrix condition number
#endif
```

### How to config LAPACK