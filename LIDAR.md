MODEL:URG-04LX-UG01

http://wiki.ros.org/hokuyo_node/Tutorials/UsingTheHokuyoNode

http://wiki.ros.org/urg_node


Quick Start 

roscore

check with: ls -l /dev/ttyACM0 , should be crw-rw-rw-

run $ sudo chmod a+rw /dev/ttyACM0

rosrun urg_node urg_node 

http://wiki.ros.org/laser_pipeline/Tutorials/IntroductionToWorkingWithLaserScannerData

rosrun rviz rviz

Add new display

Laser scan

set fixedframe to laser

set topic to /scan