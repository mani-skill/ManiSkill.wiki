# Excavate
Lift a number of particles to a specific height

```
env = gym.make("Excavate-v0")
```

Initial state:
* Random bucket position & rotation
* Random heightmap

End goal:
* The number of lifted particles within a given range
* The lifted particles are higher than h
* Spilled particles < 20
* Particles velocity < 0.05

# Fill
Fill particles from a bucket into the target beaker

```
env = gym.make("Fill-v0")
```

Initial state: 
* Random bucket rotation
* Random beaker position

End goal: 
* The number of particles inside the target beaker is > 90%
* Particles velocity < 0.05

# Pour
Pour water from a bottle into the target beaker

```
env = gym.make("Pour-v0")
```

Initial state:
* Random bottle position (gripper holds the bottle)
* Random water level within the bottle
* Random beaker position

End goal:
* The water level in the target beaker reaches the red line
* Spill particles < 100
* Bottle keeps upright
* Robot arm velocity < 0.05

# Hang
Hang a noodle on the rod

```
env = gym.make("Hang-v0")
```

Initial state:
* Random gripper position
* Random rod position & rotation	

End goal:
* Part of the noodle higher than the rod
* Two ends of the noodle are on different sides of the rod
* The noodle is not touching the ground
* The gripper is open
* Particles velocity < 0.05

# Write (coming soon)
Write the target pattern using a stick

# Pinch (coming soon)
Pinch plasticine into a target shape

# Note
All soft body environments share the same protocol and observation modes:

Protocol:
* Training demos: 200 random seeds
* Evaluation: 100 random seeds

Observations:
* RGBD
* Point Cloud

# Troubleshooting
If the soft body environments throw an **memory error** on `gym.make`, `env.reset`, or `env.step`. You can try compiling warp in debug mode.
```bash
python warp_maniskill/build_lib.py --mode debug
```
Remember to compile again in release mode after you finish debugging.

In debug mode, if the error becomes `unsupported toolchain`, it means you have a conflicting CUDA version. For example, your conda may have installed a CUDA-10.2, but our soft body environments require CUDA-11.3 or above.

The simplest way around this issue is to eliminate the CUDA in conda. For example, if you install torch by `pip install torch` instead of `conda install torch`, you can still use torch GPU, and it will not interfere with other programs.