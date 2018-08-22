
# Vector Types (can be mixed) 

***

 0 = ignore position (skip whole vector)

 1 = position is a global carteisen coordinate

 2 = position is a relative carteisen coordinate to the last position




***

 Y AXIS ANGLE VECTORS

***


 The following vector types (3 and 4) have angles taken from the Y
 axis, clockwise. So 0deg is 12 o'clock, and 180deg is 6 o'clock.
 In these types the x-axis is parallel to 90 and 180 degrees.

 3 = position is magnitude first then global angle vector in degrees

 4 = position is magnitude first then global angle vector in radians




***

 RELATIVE ANGLE VECTORS

***


 The Following vectors take there angle from the last heading.
 So if we were traveling 90deg from last position by the Y axis
 and the new the position is 100deg by the Y axis.
 Our vector would be 10deg.
 Relative vectors require a last angle to work on. If you specify
 a relative vector as the first vector then it's treated as one
 from the absolute Y axis from the origin.

 5 = position is magnitude first then relative angle vector in degrees

 6 = position is magnitude first then relative angle vector in radians




***

 X AXIS ANGLE VECTORS

***


 The next vector types (7 and 8) have angles taken from the X
 axis, anti-clockwise. So 0deg is 3 o'clock, and 180deg is 9 o'clock.
 In these types the y-axis is parallel to 90 and 180 degrees.

 7 = position is magnitude first then global angle vector in degrees

 8 = position is magnitude first then global angle vector in radians

