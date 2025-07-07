# kuka_lbr_control Wiki
Welcome to the kuka_lbr_control wiki!  
Here you can find the documentation on how to achieve **kinematics** and **impedance control** for a KUKA LBR iiwa 7, iiwa 14, med 7 and med 14 robots.


## 📝 Requirements

- ROS2 [Humble](https://docs.ros.org/en/humble/Installation.html) or [Jazzy](https://docs.ros.org/en/jazzy/Installation.html)
- ROS2 control: `sudo apt-get install ros-humble-ros2-control # or sudo apt-get install ros-jazzy-ros2-control`
- KUKA Sunrise app with Fast Robot Interface (FRI) support

## ⚙️ Supported Control Modes
We currently support two control modes for the KUKA robot. Depending on the task you want to achieve, you can choose which version of our controllers to build.

| Option branch| FRI Mode (Input + Control Mode)| Controller | Pros | Cons |
|-------|------------------|------------|------|------|
| 1. Kinematics Control and KUKA Proprietary Impedance Control<br>[`kuka-prop-ctrl`](https://github.com/lucabeber/ros2_effort_controller/tree/kuka-prop-ctrl)(suggested)| Joint Position + PositionControlMode/<br>CartesianImpedanceControlMode | KUKA’s internal impedance control | ✅ Excellent tracking performance | ❌ No runtime stiffness tuning<br>❌ Cannot add external torque terms |
| 2. Custom Torque-Based Impedance Control<br>[`main`](https://github.com/lucabeber/ros2_effort_controller) | Joint Torque + JointImpedanceControlMode<br>(zero gains) | Custom impedance (added torque on top of gravity compensation) | ✅ Full control flexibility<br>✅ Gravity compensation </br> Variable impedance support<br>✅ Add custom force/torque contributions | ❌ Poor tracking accuracy (up to ~1cm error) due to inaccurate robot dynamics |


## ⚠️ Important Disclaimer

The dynamic parameters (e.g., **mass**, **inertias**) defined in the URDF of the `lbr_description` package are **highly inaccurate**.  
As a result, **controllers from the `main` branch of [`ros2_effort_controller`](https://github.com/lucabeber/ros2_effort_controller)** will exhibit **poor tracking performance**.

To improve this, you can perform **dynamics identification** of the robot. More information on this process will be added in the future.

If you **don’t need variable impedance control or custom torque terms**, we **recommend using the [`kuka-prop-ctrl`](https://github.com/lucabeber/ros2_effort_controller/tree/kuka-prop-ctrl) branch**, which uses KUKA’s **proprietary impedance controller**. This approach provides **high tracking accuracy** by leveraging the robot's internal dynamics model.

## 📦 Install
**To setup the robot for FRI follow the [documentation](https://lbr-stack.readthedocs.io/en/latest/lbr_fri_ros2_stack/lbr_fri_ros2_stack/doc/hardware_setup.html) reported in lbr-stack.**  
Once you correctly setup FRI and chose which one of the two control modes to use, you can continue to the installations guides:
- [Installation (Kinematics and KUKA Proprietary Impedance Control)](https://github.com/idra-lab/kuka_lbr_control/wiki/Installation-(KUKA-Control))
- [Installation (Custom Torque-Based Impedance Control)](https://github.com/idra-lab/kuka_lbr_control/wiki/Installation-(Custom-Torque%E2%80%90Based-Impedance-Control))
