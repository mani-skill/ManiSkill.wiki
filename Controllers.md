Controllers are interfaces between policies and robots. The policy outputs actions to the controller, and the controller converts actions to control signals to the robot. For example, the `arm_pd_ee_delta_pose` controller takes the relative movement of the end-effector as input, and uses [inverse kinematics](https://en.wikipedia.org/wiki/Inverse_kinematics) to convert input actions to target positions of robot joints. The robot uses a [PD controller](https://en.wikipedia.org/wiki/PID_controller) to drive motors to achieve target joint positions.

The controller defines the action space of an environment. The robot can have separate controllers for its arm, gripper and other components. The action space is a concatenation of the action space of each controller.

# Supported Controllers (Panda)

All "pd" controllers translate input actions to target joint positions `qpos_{target}` (and velocity) for the internal built-in PD controller.

For simplicity, we use the name of the arm controller to represent each combination of the arm and gripper controllers, since there is only one gripper controller currently.

## Arm controllers
- arm_pd_joint_pos: can be used for motion planning, but note that the target velocity is always 0.
- arm_pd_joint_delta_pos: `qpos_{target}(t)=qpos(t) + a`
- arm_pd_joint_target_delta_pos: `qpos_{target}(t)=qpos_{target}(t-1) + a`
- arm_pd_ee_delta_pos: `pos_{target}(t)=pos(t) + a`, `qpos_{target}(t)=IK([pos_{target}(t), quat(t)])`
- arm_pd_ee_delta_pose: `pose_{target}(t)=pose(t) + a`, `qpos_{target}(t)=IK(pose_{target}(t))`
  
  Rotation is represented as axis-angle.
  The delta pose can be represented in one of the following frames:
  - `frame="base"`: robot base frame
  - `frame="ee"`: robot ee frame

- arm_pd_ee_target_delta_pos: `pos_{target}(t)=pos_{target}(t-1) + a`
- arm_pd_ee_target_delta_pose: `pose_{target}(t)=pose_{target}(t-1) + a`
- arm_pd_joint_vel: note that stiffness or "P" is set 0 in this case.
- arm_pd_joint_pos_vel: extend `arm_pd_joint_pos` to support target velocities
- arm_pd_joint_delta_pos_vel: extend `arm_pd_joint_delta_pos` to support target velocities

## Gripper controllers
- gripper_pd_joint_pos (mimic): two gripper fingers have the same target position.