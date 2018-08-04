### Lottie Vectors
# Position Map

***

The position map is a matrix of data that Lottie Vectors stores in the Matlab(tm) workspace after computing the vectors.

The data consists of cartesien coordinates of the vectors route, along with forces and copies of both sets of vectors magnitude and degrees.


A typical position map is shown below

LOTTIE VECTEURS POSITION MAP DATA

![Position Map output from Lottie Vectors](https://github.com/lottiemath/lottie_vectors/blob/master/lottie_vectors_position_map.PNG)

This is a typical position map output for 6 vectors. The data is in column order as :


Column 1 : Position X Coordinate 
Column 2 : Position Y Coordinate 
Column 3 : Position Magnitude

Column 4 : Position Degree Absolute (Where 0 degree is x=x y=+inf)
Column 5 : Position Degree Relative (Where 0 degree is direction of last heading)

Column 6 : Force Magnitude Absolute
Column 7 : Force Magnitude Relative (Relative to force's direction with last heading and position magnitude)

Column 8 : Force Degree Absolute (Where 0 degree is x=x y=+inf)
Column 9 : Force Degree Relative (Where 0 degree is direction of last heading)

Column 10 : Position to Force vector tip X Coordinate
Column 11 : Position to Force vector tip Y Coordinate

Column 12 : Position relative X Coordinate (relative from the last position)
Column 13 : Position relative Y Coordinate (relative from the last position)





   
   
   


