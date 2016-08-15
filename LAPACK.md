## 1. What is LAPACK?
[LAPACK](http://www.netlib.org/lapack/) is written in Fortran 90 and provides routines for solving systems of simultaneous linear equations, least-squares solutions of linear systems of equations, eigenvalue problems, and singular value problems.
## 2. Why do we reference LAPACK in FrameFab?

A matrix's condition number is an essential indicator for its ill condition. For error analysis, please refer to [Intel developer website](https://software.intel.com/zh-cn/node/520873#28EF905D-EA65-4A4F-820B-78905610266D).

Normally,  as addressed in this [site](http://math.stackexchange.com/questions/675474/what-is-the-practical-impact-of-a-matrixs-condition-number) by [Geoff Oxberry](http://math.stackexchange.com/users/21372/geoff-oxberry).
>  a matrix with a condition number of 10e3 to 10e6 is not terribly problematic. 
>  More problematic would be extremely ill-conditioned problems, with condition numbers exceeding 10e10 or so.

Thus, an convincing solution from stiffness computation have to be safeguarded by error analysis, using rank checking, condition number calculation and RMS equilibrium error checking.

We introduce LAPACK here to calculate condition number.

## 3. Where to set the numerical tolerance in FrameFab?
We wrap nearly all internally computational related tolerance and data in Stiffness\GCommon.h.

For RMS tol and condition number tol, address:
```C++
#ifndef STIFF_TOL
#define STIFF_TOL 1.0e-9	// tolerance for stiffness RMS error
#endif

#ifndef MCOND_TOL
#define MCOND_TOL 1.0e12	// tolerance for stiffness matrix condition number
#endif
```

## 4. Using LAPACK in Visual Studio 2013 C++ project
The following is copied and refined from a varies of websites to guide you through the configuration.
I know it's painful but you have to endure.

### 4.1 MinGW instructions
1. Download MinGW-32bit Installation Manager by following through [MingW Getting Started](http://www.mingw.org/wiki/getting_started).
2. **"My Computer > Properties > Advanced > Environment Variables"**:  add *$(MINGWDIR)\bin*

### 4.2 LAPACK instructions
1. Download the BLAS and LAPACK dll at [win32 BLAS dll](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/libblas.dll), [win32 BLAS lib](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/libblas.lib), [win32 LAPACK dll](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/liblapack.dll), [win32 LAPACK lib](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/liblapack.lib).
2. **"Linker > General > Additional Library Directory"**: add *include* path.
3. **"Linker > Input > Additional Dependencies"**: add *liblapack.lib;libblas.lib*.
4. **"My Computer > Properties > Advanced > Environment Variables"**:  add *$(LAPACKDIR)\bin*

For more information, please consult [LAPACK for Windows](http://icl.cs.utk.edu/lapack-for-windows/lapack/#libraries_intel), Especially **Using LAPACK subroutines in a Visual Studio C/C++ Project without a FORTRAN compiler** section for running lapack in VS C++ project.
