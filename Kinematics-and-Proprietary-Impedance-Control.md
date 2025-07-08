
## 📦 Install

### 🔧 ROS2 Workspace
Clone this repo inside your ros2 workspace as the `src` folder.  
This will also clone a fork of the [lbr hardware interface](https://github.com/lbr-stack/lbr_fri_ros2_stack).
```
git clone --recursive git@github.com:idra-lab/kuka_lbr_control.git src
```
Checkout the controller to the `kuka-prop-ctrl` branch
```
cd src/controller
git checkout kuka-prop-ctrl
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
Source the workspace
```
source install/setup.bash
```
### 🔧 Java Sunrise Application
- Open the Sunrise project you created following the lbr-stack documentation  
- Move [`KinematicsControl.java`](https://github.com/idra-lab/kuka_lbr_control/blob/main/assets/KinematicsControl.java) to your Sunrise application package next to `LBRServer.java` (change ip and control frequency as you prefer)
- Move [`CartesianImpedanceControl.java`](https://github.com/idra-lab/kuka_lbr_control/blob/main/assets/CartesianImpedanceControl.java) to your Sunrise application package next to `LBRServer.java` (change ip, control frequency, stiffnesses and maximum force as you prefere)
- Synchronize the Java project to update changes to the SmartPAD.  

## ⚙ Changing Controller Parameters
Different parameters like the desired null space configuration or maximum instant velocity are described [here](https://github.com/lucabeber/ros2_effort_controller/blob/kuka-prop-ctrl/README.md).  
The configuration yaml file is located in `lbr-stack/lbr_fri_ros2_stack/lbr_description/ros2_control/lbr_controllers.yaml`

## 🚀 Run Controllers
Before running controllers check that the lbr-stack is set to `position` command mode:
```
...

client_command_mode: position

...
```
in the `lbr-stack/lbr_fri_ros2_stack/lbr_description/ros2_control/lbr_system_config.yaml`

### Run Kinematics Control with Postural Task
You can run simple kinematics control solved with CLIK using the following command:
```
ros2 launch lbr_bringup hardware.launch.py ctrl:=kuka_clik_controller model:=iiwa14  # or iiwa7, med7, med14
```
And then run the application `KinematicsControl.java` on the SmartPAD.  
If you noticed strange noise coming from the actuators, lower the value of `clik_filter_alpha`. This and other parameters are set in the controller parameter file located in `lbr-stack/lbr_fri_ros2_stack/lbr_description/ros2_control/lbr_controllers.yaml`
![benchmark_kinematics](https://github.com/user-attachments/assets/de910c60-c2f8-4d45-9283-09bc340c28cb)

In this figure, you can see how the robot behaves **without external disturbances** while doing a sinusoidal trajectory (experiment from video in the README.md)

### Cartesian Impedance Control with Postural Task
The same command can also be used for Cartesian impedance control
```
ros2 launch lbr_bringup hardware.launch.py ctrl:=kuka_clik_controller model:=iiwa14  # or iiwa7, med7, med14
```
And then run the application `CartesianImpedanceControl.java` on the SmartPAD.  
![benchmark_impedance](https://github.com/user-attachments/assets/5eb8ac43-4813-4ec3-9c62-d478dc7a2070)

In this figure, you can see how the robot behaves **with external disturbances** while doing a sinusoidal trajectory (experiment from video in the README.md)

## 🧭 Tracking a reference trajectory
This controller takes a trajectory as input a `PoseStamped` message and tracks it.
You need to publish a `PoseStamped` message on the `/lbr/target_frame` topic.  
Some examples trajectories are already implemented [here](https://github.com/Hydran00/controller_evaluation) where tracking performances are also visualized as the plot showed.
```
git clone git@github.com:Hydran00/controller_evaluation.git
cd controller_evaluation/
```
Make sure that the robot type is set to `"kuka"` in the `initialize.py` file. 
Adjust the trajectory parameters in the `traj_sin.py` or `traj_lin.py` file. 
Then run the trajectory publisher:
```
source /opt/ros/humble/setup.bash
python3 traj_sin.py # traj_lin.py
```