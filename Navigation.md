GPS Coords = WayPoint1, WayPoint2 .. WayPointN, RobotCoords
GPS Coords -> 2D Nav Goals

http://wiki.ros.org/cob_tutorials/Tutorials/Navigation%20%28slam%29

https://www.youtube.com/watch?v=HIK1KBw-Jn4

https://answers.ros.org/question/223524/is-it-possible-to-navigate-and-build-map-at-the-same-time/

May need to work on visualizing Odometer Data First

PROGRESS:
---
1/26/2018

No progress with the last package (no documentation). Currently trying to learn how to use the laser_geometry package which appears to be a more standard way to convert laserScans to pointCloud.

http://wiki.ros.org/laser_geometry

http://library.isr.ist.utl.pt/docs/roswiki/laser_pipeline(2f)Tutorials(2f)IntroductionToWorkingWithLaserScannerData.html

---
1/19/2018

LaserScan data needs to be converted to PointCloud data so that it will be easier to apply transformations on it when converting to the base link/frame.

Found 2 packages that do this:

https://github.com/tu-darmstadt-ros-pkg/hector_laserscan_to_pointcloud <-- currently using this one

https://github.com/team-vigir/vigir_lidar_proc

To install the package, just have to download it from github and move it into catkin workspace with the other packages. Then do catkin_make and source catkin_ws.

Next have to do rosrun [package name] [node name] - note that autocomplete with tab may not find the package name on the first run.

Next step will be to do:

rosrun hector_laserscan_to_pointcloud laserscan_to_pointcloud_node

and test the conversion from laserscan to pointcloud

---
1/13/2018

Need to create a transformPoint function that converts laser scan data from base_laser to base_link.

Currently transformPoint (catkin_ws/src/robot_set_tf/src/tf_broadcaster.cpp) can convert arbitrary point from base_laser to base link

(http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF).

Next need to convert from laser scan data, perhaps like so:

https://answers.ros.org/question/60239/how-to-extract-and-use-laser-data-from-scan-topic-in-ros-using-c/

---
It seems that Odometry info is already being published from the motor controller.

Hecktor Slam does not require odom data but it cannot handle fast turns. So not an option.

Following Navigation Stack Tutorial:
http://wiki.ros.org/navigation/Tutorials/RobotSetup

* 1.2 Transform Configuration (other transforms) - TODO
* 1.3 Sensor Information (sensor sources)
* 1.4 Odometry Information (odometry source) -TODO
* 1.5 Base Controller (base controller)
* 1.6 Mapping (map_server)
* 2. Navigation Stack Setup
* 2.1 Creating a Package
* 2.2 Creating a Robot Configuration Launch File
* 2.3 Costmap Configuration (local_costmap) & (global_costmap)
* 2.3.1 Common Configuration (local_costmap) & (global_costmap)
* 2.3.2 Global Configuration (global_costmap)
* 2.3.3 Local Configuration (local_costmap)
* 2.3.4 Full Configuration Options
* 2.4 Base Local Planner Configuration
* 2.5 Creating a Launch File for the Navigation Stack
* 2.6 AMCL Configuration (amcl)
* 3. Running the Navigation Stack
