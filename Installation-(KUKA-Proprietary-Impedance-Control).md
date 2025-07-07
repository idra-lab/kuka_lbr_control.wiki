
### Install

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
rosdep install --from-paths src -i -r -y
```
Build the workspace
```
colcon build --symlink-install
```
 