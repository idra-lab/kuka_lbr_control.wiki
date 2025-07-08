## 📦 Install

### 🔧 ROS2 Workspace

Clone this repo inside your ros2 workspace as the `src` folder.  
This will also clone a fork of the [lbr hardware interface](https://github.com/lbr-stack/lbr_fri_ros2_stack).
```
git clone --recursive git@github.com:idra-lab/kuka_lbr_control.git src
```
Checkout the controller to the `main` branch
```
cd src/controller
git checkout main
```
Install ros2 dependencies
```
cd <ros2_workspace>/
rosdep install --from-paths src -i -r -y
```
Build the workspace
```
colcon build --symlink-install
```
### 🔧 Java Sunrise Application
- Open the Sunrise project you created following the lbr-stack documentation  
- Move [`TorqueControl.java`](https://github.com/idra-lab/kuka_lbr_control/blob/main/assets/TorqueControl.java) to your Sunrise application package next to `LBRServer.java` (change ip and control frequency as you prefer)
- Synchronize the Java project to update changes to the SmartPAD 

## 📈 (Optional) Perform dynamics identification
To better estimate the mass matrix which will be used in the Cartesian impedance control, it is suggested to perform the identifaction of the dynamics property of each link [1,2,3]. When we will be able to perform the identification, we will update the URDFs with correct values and add a guide.


## 🚀 Run Controllers
Before running controllers check that the lbr-stack is set to position command mode:
```
...

client_command_mode: position

...
```
in the `lbr-stack/lbr_fri_ros2_stack/lbr_description/ros2_control/lbr_system_config.yaml`

## References  
[1] [Dynamic identification of the Kuka LWR robot using motor torques and joint torque sensors data](https://www.sciencedirect.com/science/article/pii/S147466701642937X)  
[2] [Dynamic Identification of the KUKA LBR iiwa Robot With Retrieval of Physical Parameters Using Global Optimization](https://ieeexplore.ieee.org/document/9112185)  
[3] [Identifying the dynamic model used by the KUKA LWR: A reverse engineering approach
](https://ieeexplore.ieee.org/document/6907033)