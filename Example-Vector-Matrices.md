# Vector Matrices

***

You can either load your vectors from a file or store them in matrix form within Matlab(tm) and then pass them to Lottie Vectors.

The program expects the matrices to be named in the Following way : 

<B>vector_positions</B> - contains the two values of the vectors position data<BR>
<CODE>
vector_positions=[  33;  5.00909;  22;  2.35619;  79;  1.29154;  15;  1.57080;  20;  3.92699;  29;  5.49779  ];
</CODE><HR>

<B>vector_position_types</B> - contains the position vector's type number from one of the following<BR>
0 = ignore vector<BR>
1 = vector is a global carteisen coordinate as position<BR>
2 = vector is a relative careisen coordinate to the position<BR>
3 = vector is a magnitude first then global angle in degrees<BR>
4 = vector is a magnitude first then global angle in radians<BR>
5 = vector is a magnitude first then relative angle in degrees<BR>
6 = vector is a magnitude first then relative angle in radians<BR>
<CODE>
vector_position_type=[ 4;  4;  4;  4;  4;  4 ];
</CODE><HR>



<B>vector_refs</B> - contains quoted text used as the vector references<BR>
<CODE>
vector_refs=["Start" ; "middle" ; "End"]
</CODE><HR>

<B>vector_forces</B> - contains the two values of the vectors force data<BR>
<CODE>
vector_forces=[  20;  0.69813;  35;  1.04720;  15;  5.06145;  25;  2.79252;  10;  5.93411;  30;  0.69813  ];
</CODE><HR>


<B>vector_force_types</B> -  contains the force vector's type number from one of the following<BR>
0 = ignore vector<BR>
1 = vector is a global carteisen coordinate as position<BR>
2 = vector is a relative careisen coordinate to the position<BR>
3 = vector is a magnitude first then global angle in degrees<BR>
4 = vector is a magnitude first then global angle in radians<BR>
5 = vector is a magnitude first then relative angle in degrees<BR>
6 = vector is a magnitude first then relative angle in radians<BR>
<CODE>
vector_force_type=[ 5; 5; 5; 5; 5; 5  ];
</CODE><HR>








