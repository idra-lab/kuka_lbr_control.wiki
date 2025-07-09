# kuka_lbr_control Wiki
Welcome to the kuka_lbr_control wiki!  
Here you can find the documentation on how to achieve **kinematics** and **impedance control** for a KUKA LBR iiwa 7, iiwa 14, med 7 and med 14 robots. The controllers are implemented according to the [`ros2-control`](https://control.ros.org/rolling/index.html) real-time framework exploiting the state and command interfaces exposed by the [lbr-stack](https://github.com/lbr-stack/lbr_fri_ros2_stack) repository which implements `ros2-control` the hardware interfaces for the lbr robots.


## 📝 Requirements

- ROS2 [Humble](https://docs.ros.org/en/humble/Installation.html) or [Jazzy](https://docs.ros.org/en/jazzy/Installation.html)
- ROS2 control: `sudo apt-get install ros-humble-ros2-control # or sudo apt-get install ros-jazzy-ros2-control`
- KUKA Sunrise app with Fast Robot Interface (FRI) support

## ⚙️ Supported Control Modes
We currently support two control modes for the KUKA robot. Depending on the task you want to achieve, you can choose which version of our controllers to build.

| Option branch| FRI Mode (Input + Control Mode)| Implementation | Controllers | Pros | Cons |
|-----------|------------------|------------|------|------|-------|
| 1. Kinematics Control and KUKA Proprietary Impedance Control<br>[`kuka-prop-ctrl`](https://github.com/lucabeber/ros2_effort_controller/tree/kuka-prop-ctrl)<br>(suggested)| Joint Position + PositionControlMode/<br>CartesianImpedanceControlMode/<br>JointImpedanceControlMode | Sending CLIK configuration to KUKA’s control modes | 🕹️  Kinematics Control<br> 🕹️  Cartesian Impedance Control (CIC)<br> 🕹️  Joint Impedance Control (JIC) | ✅ Excellent tracking performance | ❌ No runtime stiffness tuning (CIC, JIC)<br>❌ Cannot add external torque terms (CIC, JIC)<br>❌ Secondary task conflicts with first <b>*</b> (CIC) |
| 2. Custom Torque Control<br>[`main`](https://github.com/lucabeber/ros2_effort_controller) | Joint Torque + JointImpedanceControlMode<br>(zero gains) | Sending computed torques to gravity compensated robot | 🕹️  Cartesian Impedance Control (CIC)<br> 🕹️  Joint Impedance Control (CIC) <br> 🕹️  Gravity Compensation<br>(sending zero torque) |✅ Full control flexibility<br>✅ Variable impedance support (CIC, JIC)<br>✅ Add custom force/torque contributions (CIC, JIC) | ❌ Poor tracking accuracy (up to ~2cm error) due to inaccurate robot dynamics (CIC, JIC) |

<b>*</b> From our experiments, it seems like the secondary task is **not correctly projected** in the null space of the Jacobian in the proprietary Cartesian impedance controller. We tested it by adding disturbances on the robot and checking if the robot still tries to exploit its redundancy to zero the Cartesian error, but it does not. This desired behavior can be obtained only setting the null space stiffness to zero in the Java application, but this will disable the secondary task.
```
...
((CartesianImpedanceControlMode) control_mode_).setNullSpaceStiffness(0.0);
...
```

## ⚠️ Important Disclaimer

The dynamic parameters (e.g., **mass**, **inertias**) defined in the URDF of the `lbr_description` package are **highly inaccurate**.  
As a result, **controllers from the `main` branch of [`ros2_effort_controller`](https://github.com/lucabeber/ros2_effort_controller)** will exhibit **poor tracking performance**.

To improve this, you can perform **dynamics identification** of the robot. More information on this process will be added in the future.

If you **don’t need variable impedance control or custom torque terms**, we **recommend using the [`kuka-prop-ctrl`](https://github.com/lucabeber/ros2_effort_controller/tree/kuka-prop-ctrl) branch**, which uses KUKA’s **proprietary impedance controller**. This approach provides **high tracking accuracy** by leveraging the robot's internal dynamics model.

## 🔧 Setup Sunrise Workbench and Payload
**To setup the robot for FRI follow the [documentation](https://lbr-stack.readthedocs.io/en/latest/lbr_fri_ros2_stack/lbr_fri_ros2_stack/doc/hardware_setup.html) reported in lbr-stack.**  
Then follow the robot manual to **create a tool and a frame** in the Sunrise project.  
The tool must be named `Tool` and will be used by the prepared `.java` application for controlling the robot locate in the `asset` folder of this repo. This operation must also be performed in the absence of tools to calibrate the robot flange payload.
After synchronizing the project, you can calibrate the payload in `Load data` -> Select the tool named `Tool` -> `Determining the load data`.

![Screenshot 2025-07-07 212757 (1)](https://github.com/user-attachments/assets/c2e51b40-de34-48de-b0e2-e63bbd006fcb)

## 📦 Install
Once you correctly setup FRI and chose which one of the two control modes to use, you can continue to the installations guides:
- [Install and run (Kinematics and KUKA Proprietary Impedance Control)](https://github.com/idra-lab/kuka_lbr_control/wiki/Kinematics-and-Proprietary-Impedance-Control)
- [Install and run (Custom Torque Control)](https://github.com/idra-lab/kuka_lbr_control/wiki/Custom-Torque-Control)
- [Gazebo Simulation](https://github.com/idra-lab/kuka_lbr_control/wiki/%F0%9F%93%9F-Gazebo-simulation)
- [Benchmarking](https://github.com/idra-lab/kuka_lbr_control/wiki/%F0%9F%93%8A-Benchmarking)