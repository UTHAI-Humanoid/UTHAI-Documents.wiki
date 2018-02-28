### 1. Overview
This section introduces how to install the ROBOTIS ROS Package for THORMANG3.

 - ROBOTIS-Framework : DXL SDK based Framework for ROBOTIS platforms
 - ROBOTIS-Framework-msgs : ROS Messages used in the ROBOTIS-Framework
 - ROBOTIS-THORMANG-MPC : ROS Packages for the Motion PC of THORMANG3
 - ROBOTIS-THORMANG-PPC : ROS Packages for the Perception PC of THORMANG3
 - ROBOTIS-THORMANG-OPC : ROS Packages for the Operating PC of THORMANG3
 - ROBOTIS-THORMANG-Common : Common ROS Packages for THORMANG3
 - ROBOTIS-THORMANG-msgs : ROS Messages used in the ROBOTIS THORMANG3 packages
 - ROBOTIS-THORMANG-Tools

### 2. Installation
#### 2.1 MPC
Install the ROBOTIS ROS Package from the MPC. 
The ROS Package is installed by default. 

1. Download Packages  
Go to the source folder in the catkin workspace and download the source from GitHub. 

  ```
$ cd ~/catkin_ws/src
$ git clone https://github.com/ROBOTIS-GIT/DynamixelSDK.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-Math.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-Framework.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-Framework-msgs.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-MPC.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-Common.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-msgs.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-Tools.git
  ```

2. Build  
After installing all dependent packages, go to the workspace and build. 
Use `j1` option when building for the first time. 

  ```
$ cd ~/catkin_ws
$ catkin_make -j1
  ```

3. :heavy_exclamation_mark:Copy Config File  
Find `ft_calibration_data.yaml` and `ft_data.yaml` from provided USB and copy them to `thormang3_manager/config/`.  


#### 2.2 PPC  
Install the ROBOTIS ROS Package from the PPC.   
The ROS Package is installed by default.   
  
1. Download Packages  
Go to the source folder in the catkin workspace and download the source from GitHub.   
  
  ```  
  $ cd ~/catkin_ws/src
  $ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-Framework-msgs.git
  $ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-msgs.git
  $ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-PPC.git
  ```    
   
2. Build  
After installing all dependent packages, go to the workspace and build. 
Use `j1` option when building for the first time.

  ```
$ cd ~/catkin_ws
$ catkin_make -j1
  ```

#### 2.3 OPC
Install the ROBOTIS ROS Package from the OPC.  
  
1. Download Packages    
Go to the source folder in the catkin workspace and download the source from GitHub.   
  
  ```  
$ cd ~/catkin_ws/src
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-Framework-msgs.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-OPC.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-msgs.git
$ git clone https://github.com/ROBOTIS-GIT/ROBOTIS-THORMANG-Common.git
  ```  
  
2. Build    
After installing all dependent packages, go to the workspace and build.   
Use `j1` option when building for the first time.  
> Dependencies : qt-ros, map_server, nav_msgs, humanoid_nav_msgs, sbpl, octomap-ros  
> sbpl : [https://github.com/sbpl/sbpl](https://github.com/sbpl/sbpl)
    
  ```
$ sudo apt install ros-kinetic-map-server
$ sudo apt install ros-kinetic-humanoid-nav-msgs
$ sudo apt install ros-kinetic-octomap ros-kinetic-octomap-msgs ros-kinetic-octomap-ros ros-kinetic-octomap-server
$ sudo apt install ros-kinetic-qt-ros
$ cd ~/catkin_ws/src
$ git clone https://github.com/AravindaDP/humanoid_navigation.git
$ cd ~/catkin_ws
$ catkin_make -j1
  ```
  
3. Troubling Shot for `libGL` in 64bit Ubuntu   
 > Reference : [Link](http://techtidings.blogspot.kr/2012/01/problem-with-libglso-on-64-bit-ubuntu.html)  
  
### 3. Update  
  When the source is modified, update & build is necessary.    
    
1. Update Packages    
  Go to the folder where source is copied and run the `pull` command.  
    
  > ex : ROBOTIS-THORMANG-OPC  
    
  ```
  $ cd ~/catkin_ws/src/ROBOTIS-THORMANG-OPC
  $ git pull
  ```
    
2. Build  
  ```
  $ cd ~/catkin_ws
  $ catkin_make
  ```
  

<br>[[&lt;&lt; Back|THORMANG3 User's Guide]]