## Deformation Computation Visualizer
we adopt the method of [Frame3dd](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html), using [Gnuplot](http://www.gnuplot.info/) as a visualizer platform. We directly generate gnuplot files *.plt in FrameFab.

Download and Install gnuplot by [here](http://sourceforge.net/projects/gnuplot/files/gnuplot/4.6.3/gp463-win32-setup.exe/download).

**FrameFab** generates several **aditional ouput files** used in plotting deformed frames. By default, these output files are sent to a temporary file folder. On Windows, the location of this folder defaults to **C:\WINDOWS\Temp**. If you would like your output files to be sent to another location, you can set the [environment variable](https://en.wikipedia.org/wiki/Environment_variable) **FRAMEFAB_OUTDIR** with the path to your desired temporary output directory (instructions below). The additional output files will then appear in the folder you have specified. 

## Getting stiffness computation result from FrameFab
**Note:** .plt file, .3dd file and other intermediate computational file path **IS DIFFERENT FROM THAT OF THE RESULT DIR YOU CHOOSE WHEN YOU RUN FRAMEFAB**.

### Output file type
- [x] .3dd file format by [frame3dd](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html)
- [x] .plt file format for gnuplot deformation visualing

### Instruction
 1. Set the PATH and FRAMEFAB_OUTDIR environment variables. To do this, right-click My Computer > Properties > Advanced > Environment Variables. 
 Set a new user variable name FRAMEFAB_OUTDIR with variable value to the desired path.
 Detailed information on how to set environment variables in Windows is [here](http://vlaurie.com/computers2/Articles/environment.htm), if you need it. 
 Detailed information on how to set environment variables in Windows is here, if you need it. 
 2. Navigate in your visual studio to find the stage that you need to get specific output data, set verbose = 1, write_data = 1, to allow you see copious intermediate computation related message screenplay in Console.
```C++
Stiffness::CalculateD(VectorXd &D, const VectorXd &x, int verbose, int write_data, int cut_count)
```
 Then harvest the result. The initial purpose for frame3dd file generation is for result comparsion, you can do it too by installing and using [frame3dd](http://svn.code.sourceforge.net/p/frame3dd/code/trunk/doc/Frame3DD-manual.html).
