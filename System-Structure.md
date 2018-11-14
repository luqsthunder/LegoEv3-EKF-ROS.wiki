### General Overview from the system

Following image gives a broad vision of system, where:
*  Black and white rectangles are ROS topics;
*  Colored rectangles are ROS packages;
*  Colored ellipses are ROS nodes;
*  Arrows indicate publish/subscribe data flows.

![overview.png](https://raw.githubusercontent.com/luqsthunder/LegoEv3-EKF-ROS/master/extras/overview.png)


### Scenario Diagram

Here we see the 2D Pose scheme, including _x_ position, _y_ position and _theta_ angle wrt. z axis. 

* Robot (in blue) should follow the square of side _L_. 
* Reference point is assumed to be the center of square. 
* There are 4 walls (in brown) used as features in observation step of Kalman Filter. 
* The distance from each center of wall plane to the origin is _l_.
* The distance in the perpendicular axis from wall center to origin is _d_.

![poses.png](https://github.com/luqsthunder/LegoEv3-EKF-ROS/raw/master/extras/pose_diagram.png)