Generate collision-free convex polyhedrons in Point Cloud Map：



## IRIS

<img src="Pic/IRIS.png" alt="IRIS" width="700" />

Figure 1 shows a partial demonstration of the IRIS algorithm. (R. Deits and R. Tedrake 2015). 



- Need multiple iterations



## Safe Flight Corridors

![SFC](Pic/SFC.png)

Figure 2 shows a partial demonstration of the SFC algorithm. (S. Liu, M. Watterson, K. Mohta, K. Sun, S. Bhattacharya, C.J. Taylor, and Vijay Kumar 2017). 



- Need two points






## Stereographic Projection method
<figure class="half">
  <img src="Pic/Stereographic_Projection1.png" alt="SP1" width="400"/><img src="Pic/Stereographic_Projection2.png" alt="SP2" width="400"/>
</figure>

Figure 3 shows a partial demonstration of the algorithm. (S. Savin 2017). 

- Need to calculate the [convex hull algorithm](https://en.wikipedia.org/wiki/Convex_hull) (*the smallest convex shape enclosing a given shape*)
- The size of the [Star polyhedron](https://en.wikipedia.org/wiki/Star_polyhedron) depends heavily on the point chosen at the beginning.






## Sphere Flipping method
<figure class="half">
  <img src="Pic/Sphere_Flipping1.png" alt="SF" width="400"/><img src="Pic/Sphere_Flipping2.png" alt="SF" width="400"/>
</figure>

Figure 4 shows a partial demonstration of the algorithm. (Xingguang Zhong, Yuwei Wu, Dong Wang, Qianhao Wang, Chao Xu, and Fei Gao 2020). 

- Need to calculate the [convex hull algorithm](https://en.wikipedia.org/wiki/Convex_hull) (*the smallest convex shape enclosing a given shape*)
- The size of the [Star polyhedron](https://en.wikipedia.org/wiki/Star_polyhedron) depends heavily on the point chosen at the beginning.





---

### Reference
- [1] R. Deits and R. Tedrake, "**Computing large convex regions of obstacle-free space through semidefinite programming**",in Algorithmic Foundations of Robotics XI. Berlin, Germany: Springer, 2015, pp. 109–124.
- [2] S. Liu, M. Watterson, K. Mohta, K. Sun, S. Bhattacharya, C.J. Taylor, et al., "**Planning dynamically feasible trajectories for quadrotors using safe flight corridors in 3-d complex environments**", IEEE Robotics and Automation Let- ters, vol. 2, no. 3, pp. 1688-1695, July 2017.
- [3] S. Savin, "**An algorithm for generating convex obstacle-free regions based on stereographic projection,” in International Siberian Confer- ence on Control and Communications**", 2017.
- [4] Xingguang Zhong, Yuwei Wu, Dong Wang, Qianhao Wang, Chao Xu, and Fei Gao, "**Generating Large Convex Polytopes Directly on Point Clouds**",2020



