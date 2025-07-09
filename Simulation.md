## 📟 Gazebo simulation
Gazebo is able to simulate both **position** and **effort** control of robot arms. Both modality can be simulated with our controllers.
For kinematics control (joint configuration control) the first control mode is used since our CLIK controller claims the position command interfaces, while for effort control you need to use the second that controls directly the joint torques. Refer to the Wiki [home page](https://github.com/idra-lab/kuka_lbr_control/wiki) for clarifications on the two modalities. 

## Setup
### 📝 Patch lbr_stack
To run the simulations, some files of the [lbr-stack](https://github.com/lbr-stack/lbr_fri_ros2_stack) must be edited to load our controller configuration file.  
To do so, you need to update `lbr_stack/lbr_fri_ros2/lbr_description/gazebo/lbr_gazebo.xacro` changing the `parameters` tag of the gazebo control plugin to point to our yaml:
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

### 🚀 Cartesian Impedance Control
Follow the following steps to simulate the kinematics control using gazebo:
- Build the `main` branch of the controllers repository. If you haven't done it already, do the following:
```
cd <ros2_ws>/src/controllers/
git checkout main
``` 
- Run the controller
```
ros2 launch kuka_control gazebo.launch.py ctrl:=cartesian_impedance_controller
``

### 🚀 Joint Impedance Control
Follow the following steps to simulate the kinematics control using gazebo:
- Build the `main` branch of the controllers repository. If you haven't done it already, do the following:
```
cd <ros2_ws>/src/controllers/
git checkout main
``` 
- Run the controller
```
ros2 launch kuka_control gazebo.launch.py ctrl:=joint_impedance_controller
``