All the environments in ManiSkill2 take the observation mode `obs_mode` as one of the input arguments for its `__init__` function. **The observation mode defines the observation space.**
In general, the observation space is a dictionary `gym.spaces.Dict`. We list common keys and values as follows. Note that some keys can be excluded for certain environments or different observation modes.

- agent: robot proprioception
  - qpos: [nq], current joint positions. *nq* is the degree of freedom.
  - qvel: [nq], current joint velocities
  - base_pose: [7], robot position (xyz) and quaternion (wxyz)
- image: RGB, depth, and other images taken by cameras
  - {camera_name}:
    - rgb: [H, W, 3], `np.uint8`
    - depth: [H, W, 1], `np.float32`. The unit is a meter. 0 stands for an invalid pixel (beyond the camera far).
    - camera_intrinsic: [3, 3], OpenCV convention
    - camera_extrinsic: [4, 4], OpenCV convention
- pointcloud: 
  - xyzw: [N, 4], point cloud fused from all cameras in the world frame. "xyzw" is a homogeneous representation. `w=0` for infinite points (beyond the camera far), and `w=1` for the rest. 
  - rgb: [N, 3], corresponding colors of the fused point cloud
- extra: a dictionary of auxiliary (task) information, e.g., goal position, end-effector position.

Note that the point cloud does not contain more information than RGB-D images unless specified otherwise.
Currently, all environments have two cameras: *base_camera* (a fixed camera) and *hand_camera* (mounted on the robot hand).

# Observation Mode

**The observation mode determines the observation space.** We list supported observations modes as follows:

- state_dict: `gym.spaces.Dict`. The observation is a dictionary of states. *image* and *pointcloud* are not included. It usually contains privileged information such as object poses. It is not supported for certain environments.
- state: `gym.spaces.Box`. It is a flat version of *state_dict*.
- rgbd: `gym.spaces.Dict`. *agent*, *extra*, *image* are included.
- pointcloud: `gym.spaces.Dict`. *agent*, *extra*, *pointcloud* are included.

We also provide additional observation modes: `rgbd_robot_seg`, `pointcloud_robot_seg`. They add a key *robot_seg*, which is the robot segmentation mask. Each non-zero (integer) pixel in the mask corresponds to a robot link.

The additional keys are included as follows:
- image:
  - {camera_name}
    - robot_seg: [H, W, 1], `np.uint32`
- pointcloud:
    - robot_seg: [N, 1], `np.uint32`

# Advanced

## Ground-truth Segmentation

Ground-truth segmentation can be used to generate training data for computer vision, reinforcement learning, and many other applications. Note that it is not allowed during evaluation.

```python
env = gym.make(env_id, enable_gt_seg=True)
```

There will be two additional keys: *visual_seg* and *actor_seg*.
- image:
  - {camera_name}
    - visual_seg: [H, W, 1], `np.uint32`. Mesh-level (part) segmentation.
    - actor_seg: [H, W, 1], `np.uint32`. Actor-level (object) segmentation.
- pointcloud:
    - visual_seg: [N, 1], `np.uint32`
    - actor_seg: [N, 1], `np.uint32`

