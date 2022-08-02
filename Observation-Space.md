By default, the observation space is a `gym.spaces.Dict`, a dictionary observation space. In the dictionary observation space, there are several keys which are defined as follows

- agent: robot proprioception
  - qpos: joint positions: [nq]
  - qvel: joint velocities: [nq]
  - base_pose: [7], robot position (xyz) and quaternion (wxyz)
- image: RGB, depth images
  - {camera_name}:
    - rgb: [H, W, 3]
    - depth: [H, W, 1]
    - camera_intrinsic: [3, 3]
    - camera_extrinsic: [4, 4]
- pointcloud: 
  - xyz: [N, 3], point cloud fused from all cameras in the world frame
  - rgb: [N, 3], colors of point cloud fused from all cameras in the world frame
- extra: a dict of auxiliary (task) information, e.g., goal position, end-effector position.

Currently all environments have two camera names: `base_camera` and `hand_camera`.

# Observation Mode
There are different observation modes which determine the observation space:

- state_dict: It is a dict of states containing `agent` and `extra`. It usually contains privileged information such as object poses.
- state: A flat version of state_dict. Thus, it corresponds to `gym.spaces.Box` instead of `gym.spaces.Dict`.
- rgbd:  A `gym.spaces.Dict` observation space with keys `agent`, `image`, `extra`, which are describe above.
- pointcloud: A `gym.spaces.Dict` observation space with keys `agent`, `pointcloud`, `extra`.
