# husky_base_description
husky_base_description provides the URDF/Xacro description of the Husky mobile robot base.

It contains the robot structure, meshes, and launch files required to visualize the robot model or publish its TF tree in ROS 2.
## Launch Files

### Visualize the Robot Model

Launch RViz together with the robot model and the joint state publisher:

```bash
ros2 launch husky_base_description display.launch.py
```

![Husky Robot Visualization in RViz with Joint State Publisher GUI](../docs/images/husky_rviz_joint_state_publisher.png)

### Publish the Robot TF Tree

Run only the robot description and TF publisher:

```bash
ros2 launch husky_base_description robot_state_publisher.launch.py
```
This is typically used when the robot model is required by other packages.