

## 1Map_Generation

### GridMap

Inflate obstacles on the grid map

The size of the obstacle expansion is the radius of the quadrotor

<figure class="half">
<img src="Gif/obstacle.gif" alt="obstacle" width="400"/> <img src="Gif/Inflate_obstacle.gif" alt="Inflate_obstacle" width="400"/>
</figure>

Expanding obstacles allows the quadrotor to be seen as a point in a grid map.


---
### PointCloudMap

Inflate obstacles on the point cloud map

The size of the obstacle expansion is the radius of the quadrotor

<figure class="half">
		<img src="Gif/point-cloud.gif" alt="point-cloude" width="400"/>
		<img src="Gif/point-cloud2.gif" alt="point-cloude2" width="400"/>
</figure>

In order to save calculations, only the surface of the object is used as an obstacle point cloud.


