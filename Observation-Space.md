All the environments in ManiSkill2 take the observation mode `obs_mode` as one of the input arguments for its `__init__` function. **The observation mode defines the observation space.** In general, the observation space is a dictionary `gym.spaces.Dict`. We list common keys and values as follows. Note that some keys can be excluded for certain environments or different observation modes.

- agent: robot proprioception
  - qpos: [nq], current joint positions. *nq* is the degree of freedom.
  - qvel: [nq], current joint velocities
  - base_pose: [7], robot position (xyz) and quaternion (wxyz)
- image: RGB, depth, and other images taken by cameras
  - {camera_name}:
    - rgb: [H, W, 3], `np.uint8`
    - depth: [H, W, 1], `np.float32`. The unit is a meter.
    - camera_intrinsic: [3, 3], OpenCV convention
    - camera_extrinsic: [4, 4], OpenCV convention
- pointcloud: 
  - xyz: [N, 3], point cloud fused from all cameras in the world frame
  - rgb: [N, 3], colors of point cloud fused from all cameras in the world frame
- extra: a dict of auxiliary (task) information, e.g., goal position, end-effector position.

Currently, all environments have two cameras: *base_camera* (a fixed camera) and *hand_camera* (mounted on the robot hand).

# Observation Mode

**The observation mode determines the observation space.** We list supported observations modes as follows:

- state_dict: `gym.spaces.Dict`. The observation is a dictionary of states. *image* and *pointcloud* are not included. It usually contains privileged information such as object poses. It is not supported for certain environments where the dimensions of state can be different for different assets, like *TurnFaucet*.
- state: `gym.spaces.Box`. It is a flat version of *state_dict*.
- rgbd: `gym.spaces.Dict`. *agent*, *extra*, *image* are included.
- pointcloud: `gym.spaces.Dict`. *agent*, *extra*, *pointcloud* are included.
