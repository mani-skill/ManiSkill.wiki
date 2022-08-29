# PickAndPlace

## PickCube

Pick a cube up and move it to a goal position.

```python
env = gym.make("PickCube-v0")
```

## StackCube

Place a red cube onto a green one

```python
env = gym.make("StackCube-v0")
```

## PickSingleYCB

Pick a YCB object up and move it to a goal position.

To download assets:

```bash
python tools/download.py --uid ycb
```

Use all models:

```python
env = gym.make("PickSingleYCB-v0")
```

Use a single model:

```python
env = gym.make("PickSingleYCB-v0", model_ids="002_master_chef_can")
```

Use multiple models:

```python
env = gym.make("PickSingleYCB-v0", model_ids=["002_master_chef_can", "003_cracker_box"])
```

Model ids can be found in `mani_skill2/assets/mani_skill2_ycb/info_pick_v0.json`.

## PickSingleEGAD

Pick an EGAD object up and move it to a goal position.

```python
env = gym.make("PickSingleEGAD-v0")
```

You can use a similar way as `PickSingleYCB` to select models. Model ids can be found in `mani_skill2/assets/mani_skill2_egad/info_pick_train_v0.json`.

## PickClutter (Coming Soon)

## ServeFood (Coming Soon)

# Assembly

## AssemblingKits

Insert an object into its slot on the board.

To download assets:

```bash
python tools/download.py --uid assembling_kits
```

```python
env = gym.make("AssemblingKits-v0")
```

## PegInsertionSide

Insert a peg into a box with a hole (horizontally).

```python
env = gym.make("PegInsertionSide-v0")
```

## PlugCharger

Plug a charger into a receptacle (horizontally).

```python
env = gym.make("PlugCharger-v0")
```

# Stationary Manipulation

## TurnFaucet-v0

To download assets:

```bash
python tools/download.py --uid faucet
```

Use all models:

```python
env = gym.make("TurnFaucet-v0")
```

Use a single model:

```python
env = gym.make("TurnFaucet-v0", model_ids="5000")
```

Use multiple models:

```python
env = gym.make("TurnFaucet-v0", model_ids=["5001", "5002"])
```

Model ids can be found in `mani_skill2/assets/partnet_mobility/meta/info_faucet_train.json`.

# Mobile Manipulation

# Misc

## PandaAvoidObstacles-v0

Move the end-effector of Panda to reach a goal pose. There are obstacles in the scene.

To download assets:

```bash
python tools/download.py --uid avoid_obstacles
```

```python
env = gym.make("PandaAvoidObstacles-v0")
```