## 1. What is PWF?
A **PWF file format** is a mesh format used for the storage of object information in **FrameFab**. While OBJ files are compatible with FrameFab, PWF files are actually the extended version of OBJ files that containing extra information from FrameFab results.

## 2. Instructions about PWF
Take **pyramid.pwf** as an example, which is a result of **GraphCut**.
```C++
/* vertex x y z*/
v 122.966980 40.710518 10.327159
v 122.966980 40.710518 61.962955
v 84.055855 3.264418 0.000000
v 146.556137 -7.867645 0.000000
v 176.457001 48.133659 0.000000
v 132.436478 93.876434 0.000000
v 75.329422 66.145714 0.000000
v 84.055855 3.264418 -10.000000
v 146.556137 -7.867645 -10.000000
v 176.457001 48.133659 -10.000000
v 132.436478 93.876434 -10.000000
v 75.329422 66.145714 -10.000000

/* line vertex1 vertex2*/
l 1 2
l 1 3
l 1 4
l 1 5
l 1 6
l 1 7
l 3 4
l 4 5
l 5 6
l 6 7
l 7 3
l 2 3
l 2 4
l 2 5
l 2 6
l 2 7

/* pillar base-vertex fixed-vertex */
p 3 8
p 4 9
p 5 10
p 6 11
p 7 12

/* ceiling vertex1 vertex2*/
c 2 3
c 2 4
c 2 5
c 2 6
c 2 7

/* cut vertex1 vertex2 layer*/
g 1 2 1
g 1 3 1
g 1 4 1
g 1 5 1
g 1 6 1
g 1 7 1
g 3 4 2
g 4 5 2
g 5 6 2
g 6 7 2
g 7 3 2
g 2 3 2
g 2 4 2
g 2 5 2
g 2 6 2
g 2 7 2
g 3 8 1
g 4 9 1
g 5 10 1
g 6 11 1
g 7 12 1
```

 