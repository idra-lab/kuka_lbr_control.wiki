## 📟 Gazebo simulation
Gazebo is able to simulate both **position** and **effort** control of robot arms. Both modality can be simulated with our controllers.
For kinematics control (joint configuration control) the first control mode is used since our CLIK controller claims the position command interfaces, while for effort control you need to use the second that controls directly the joint torques. Refer to the Wiki [home page](https://github.com/idra-lab/kuka_lbr_control/wiki) for clarifications on the two modalities. 

## Setup
Before proceeding follow the steps for [setting up the ros2 workspace](https://github.com/idra-lab/kuka_lbr_control/wiki/Kinematics-and-Proprietary-Impedance-Control#-ros2-workspace).
### 📝 Patch lbr-stack
To run the simulations, some files of the [lbr-stack](https://github.com/lbr-stack/lbr_fri_ros2_stack) must be edited to load our controller configuration file.  
To do so, you need to update `lbr-stack/lbr_fri_ros2/lbr_description/gazebo/lbr_gazebo.xacro` changing the `parameters` tag of the gazebo control plugin to point to our yaml:
```
...

<!-- ros_control-plugin -->
<gazebo>
    <plugin name="gz_ros2_control::GazeboSimROS2ControlPlugin"
        filename="gz_ros2_control-system">
        <parameters>$(find kuka_control)/config/gazebo_controllers.yaml</parameters>
        <ros>
            <namespace>/${robot_name}</namespace>
        </ros>
    </plugin>
</gazebo>

...
```
### 🚀 Run Kinematics Control
Follow the following steps to simulate the kinematics control using gazebo:
- Build the `kuka-prop-ctrl` branch of the controllers repository. If you haven't done it already, do the following:
```
cd <ros2_ws>/src/controllers/
git checkout kuka-prop-ctrl
``` 
- Run the controller
```
ros2 launch kuka_control gazebo.launch.py ctrl:=kuka_clik_controller
```
## Torque controllers setup
Due to the [reported issue](https://github.com/ros-controls/gz_ros2_control/issues/182), it is not currently possible to load multiple command interfaces in gazebo, therefore in the lbr-stack repo the torque control mode is disabled for simulation. Therefore, we need to disable position control and enable effort control. You can do it by editing `lbr-stack/lbr_fri_ros2/lbr_description/ros2_control/lbr_syste_interface.xacro` and replacing:
```
<command_interface name="position">
    <param name="min">${min_position}</param>
    <param name="max">${max_position}</param>
</command_interface>
<!-- only single command interface, refer
https://github.com/ros-controls/gz_ros2_control/issues/182 -->
<xacro:unless value="${mode == 'gazebo'}">
    <command_interface name="effort">
        <param name="min">-${max_torque}</param>
        <param name="max"> ${max_torque}</param>
    </command_interface>
</xacro:unless>
```
with this
```
<command_interface name="effort">
    <param name="min">-${max_torque}</param>
    <param name="max"> ${max_torque}</param>
</command_interface>
```
### 🚀 Cartesian Impedance Control
Follow the following steps to simulate the kinematics control using gazebo:
- Build the `main` branch of the controllers repository. If you haven't done it already, do the following:
```
cd <ros2_ws>/src/controllers/
git checkout main
cd ../..
colcon build --symlink-install
``` 
- Run the controller
```
ros2 launch kuka_control gazebo.launch.py ctrl:=cartesian_impedance_controller
```

### 🚀 Joint Impedance Control
- Follow the just mentioned step to build the correct control branch version
- Run the controller  
```
ros2 launch kuka_control gazebo.launch.py ctrl:=joint_impedance_controller
```
