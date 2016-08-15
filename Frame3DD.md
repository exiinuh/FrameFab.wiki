## 1. What is Frame3DD?
[Frame3DD](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html) is free open-source software for static and dynamic structural analysis of 2D and 3D frames and trusses with elastic and geometric stiffness.

## 2. Why do we reference Frame3DD in FrameFab?
we adopt the method of Frame3DD using [Gnuplot](http://www.gnuplot.info/) as a visualizer platform and you can download and Install gnuplot by [here](http://sourceforge.net/projects/gnuplot/files/gnuplot/4.6.3/gp463-win32-setup.exe/download). We directly generate gnuplot files *.plt in FrameFab.

## 3. Getting stiffness computation result from FrameFab

### 3.1 Output file type
- [x] .3dd file format by [Frame3DD](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html)
- [x] .plt file format for gnuplot deformation visualing

### 3.2 Output folder
**FrameFab** generates several **aditional ouput files** used in plotting deformed frames. These output files are sent to *FrameFab result directory*, the same one that you choose when running FrameFab. 

### 3.3 Instructions
- Navigate in your visual studio to find the stage that you need to get specific output data, set verbose = 1, write_data = 1, to allow you see copious intermediate computation related message screenplay in Console.

 ```C++
 Stiffness::CalculateD(VectorXd &D, const VectorXd &x, int verbose, int write_data, int cut_count)
 ```

- Open your mesh in FrameFab and set fixed points.
- Run *Calculate Deformation* to get output.
- Harvest the result. The initial purpose for Frame3DD file generation is for result comparsion, you can do it too by installing and using [Frame3DD](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html).