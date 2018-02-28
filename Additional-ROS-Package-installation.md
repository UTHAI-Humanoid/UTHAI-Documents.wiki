### 1. Overview
The followings are required ROS Packages for THORMANG3 when installing desktop-full.

### 2. Installation
#### 2.1 MPC
Install the below ROS Package from the MPC.
The Package is installed by default.

1. urg_node  
  ROS Package for Lidar
  
  ```
  $ cd ~/catkin_ws/src
  $ git clone https://github.com/ros-drivers/urg_node
  $ git clone https://github.com/ros-drivers/urg_c
  $ git clone https://github.com/ros-perception/laser_proc
  ```
  > Reference : [http://wiki.ros.org/urg_node](http://wiki.ros.org/urg_node)  

#### 2.2 PPC
Install the below ROS Package from the PPC.
The Package is installed by default.

1. uvc_camera  
  ROS Package for USB camera
  
  ```
  $ sudo apt install libv4l-dev
  $ cd ~/catkin_ws/src
  $ git clone https://github.com/ktossell/camera_umd
  ```  
  > Reference : [http://wiki.ros.org/uvc_camera](http://wiki.ros.org/uvc_camera)  
  
2. realsense  
  > Reference : [http://wiki.ros.org/RealSense](http://wiki.ros.org/RealSense)  
  

<br>[[&lt;&lt; Back|THORMANG3 User's Guide]]