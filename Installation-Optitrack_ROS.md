## Install ROS Melodic
https://wiki.ros.org/melodic/Installation/Ubuntu <br>

## Create Catkin Workspace
https://wiki.ros.org/catkin/Tutorials/create_a_workspace

## Download to catkin ws src folder
https://github.com/ros-drivers/vrpn_client_ros/tree/kinetic-devel <br>
https://github.com/ros-planning/navigation_msgs.git <br>
https://github.com/BmadeRobots/optitrack_fake_localization.git <br>

## Rename Folder
navigation_msgs <br>
optitrack_fake_localization <br>
vrpn_client_ros <br>

## Install ROS bridge
https://wiki.ros.org/rosbridge_suite

## Terminal
    cd ~/catkin_ws/ 
<br>

    rosdep install --from-paths ./src/
<br>

    catkin build
<br>

    source devel/setup.bash
<br>

    export ROS_MASTER_URI=http://192.168.100.170:11311
<br>

### Start rosbridge server
    roslaunch rosbridge_server rosbridge_websocket.launch
<br>

### Start Launch File
    roslaunch optitrack_fake_localization Optitrack_odom.launch
<br>