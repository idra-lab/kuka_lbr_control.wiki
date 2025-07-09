## 🧭 Tracking a reference trajectory
Our controllers take a trajectory as input a `PoseStamped` message and track it.
You need to publish a `PoseStamped` message on the `/lbr/target_frame` topic.  
Some examples trajectories are already implemented [here](https://github.com/Hydran00/controller_evaluation) where tracking performances are also visualized as the plot showed [here](https://github.com/idra-lab/kuka_lbr_control/wiki/Kinematics-and-Proprietary-Impedance-Control#run-kinematics-control-with-postural-task).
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
## 📃 Automatic real-time safe logging
You can enable the option `LOGGING` in the `CMakeLists.txt` by setting the flag to `ON` of the `kuka_clik_controller` to save multiple data in a `.mat` file. The automatic logging is performed by [Matlogger2](https://github.com/ADVRHumanoids/MatLogger2/releases) tool, therefore you need to install it before compiling the workspace. This will dump the log file when the controller dies or end.  
The file is saved in `/tmp/controller_log.mat` location and can be visualized with `controller_log_analysis.py` of our repository `controller_evaluation`.
```
python3 controller_log_analysis.py
```

