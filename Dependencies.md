# 1. LAPACK
## 1.1 What is LAPACK
[LAPACK](http://www.netlib.org/lapack/) is written in Fortran 90 and provides routines for solving systems of simultaneous linear equations, least-squares solutions of linear systems of equations, eigenvalue problems, and singular value problems.
## 1.1 Why do we reference LAPACK in FrameFab?

A matrix's condition number is an essential indicator for its ill condition. For error analysis, please refer to [Intel developer website](https://software.intel.com/zh-cn/node/520873#28EF905D-EA65-4A4F-820B-78905610266D).

Normally,  as addressed in this [site](http://math.stackexchange.com/questions/675474/what-is-the-practical-impact-of-a-matrixs-condition-number) by [Geoff Oxberry](http://math.stackexchange.com/users/21372/geoff-oxberry).
>  a matrix with a condition number of 10e3 to 10e6 is not terribly problematic. 
>  More problematic would be extremely ill-conditioned problems, with condition numbers exceeding 10e10 or so.

Thus, an convincing solution from stiffness computation have to be safeguarded by error analysis, using rank checking, condition number calculation and RMS equilibrium error checking.

We introduce LAPACK here to calculate condition number.

## 1.2 Where to set the numerical tolerance in FrameFab?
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

## 1.3 Config LAPACK for Visual Studio 2013 C++ project
The following is copied and refined from a varies of websites to guide you through the configuration.
I know it's painful but you have to endure.

### 1.3.1 Prebuilt libraries for Microsoft Visual Studio Projects  
**Requirement:** Mingw-32bit, please download MinGW Installation Manager by following through [MingW Getting Started](http://www.mingw.org/wiki/getting_started)
- instructions
  1. Download the BLAS and LAPACK dll and lib (Win32 version) at [win32 BLAS dll](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/libblas.dll), [win32 BLAS lib](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/libblas.lib), [win32 LAPACK dll](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/liblapack.dll), [win32 LAPACK lib](http://icl.cs.utk.edu/lapack-for-windows/libraries/VisualStudio/3.6.0/Dynamic-MINGW/Win32/liblapack.lib)
  2. Link your C++ application built with MSVC with the BLAS,LAPACK (the lib files) you just downloaded. In your project properties, change the properties **"Linker > General > Additional Library Directory"** to tell Visual Studio where the libraries are, and also add the name of your BLAS, LAPACK libraries in **"Linker > Input > Additional Dependencies"**, just put **"liblapack.lib;libblas.lib"**
  3. Once your application compiled correctly, do not forget to copy the **liblapack.dll and libblas.dll** where your executable is (**ProjectDir\Win32\Debug(release)， where FiberPrint.exe exists**, if you build from src) or the make sure that the dll are on your system path or put them in the WINDOWS\system32 folder, else binary won't run.
  4. Your application will also require the GNU runtime DLLs ( both libgfortran-3.dll and libgcc_s_dw2-1.dll are needed.) from MinGW to be available. Just put the GNU runtime directory (for example, for 32 bits C:\MinGW\bin) in your PATH, you should be good to go. (For me, I copied libgfortran-3.dll and libgcc_s_dw2-1.dll to ProjectDir\Win32\Debug(release) folder)

For more information, please consult [LAPACK for Windows](http://icl.cs.utk.edu/lapack-for-windows/lapack/#libraries_intel), Especially **Using LAPACK subroutines in a Visual Studio C/C++ Project without a FORTRAN compiler** section for running lapack in VS C++ project.