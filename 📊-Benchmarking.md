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
## 📃 Automatic thread-safe logging