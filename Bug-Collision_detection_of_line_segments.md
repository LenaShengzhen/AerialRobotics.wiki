 For line segment collision detection in a grid map,  the method is to generate a bunch of intermediate points, and then perform point collision detection.



When the line segment crosses the grid horizontally, there is no problem at this time.

<img src="Pic/bug_01.png" alt="01" width="300"/>

But when the line segment traverses the grid diagonally, if the generated intermediate point happens to fall at the joint point of the 4 grids, the intermediate point  belongs to  which grid will affect the collision detection.

<img src="Pic/bug_02.png" alt="02" width="300"/>



In order to solve this problem, add a tiny offset to the intermediate point and this offset is still along the same direction as the line segment .



For 3D map, points that fall on the intersection of the 8 grids are treated in the same way.