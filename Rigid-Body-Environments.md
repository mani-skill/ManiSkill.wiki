# PickAndPlace

## PickCube

Pick a cube up and move it to a goal position.

```python
env = gym.make("PickCube-v0")
```

Protocol:
- training demos: 1000 random seeds
- evaluation: 100 random seeds

## StackCube

Place a red cube onto a green one

```python
env = gym.make("StackCube-v0")
```

Protocol:
- training demos: 1000 random seeds
- evaluation: 100 random seeds

## PickSingleYCB

Pick a YCB object up and move it to a goal position.

To download assets:

```bash
python -m mani_skill2.utils.download --uid ycb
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

Protocol:
- training demos: 74 YCB objects * 100 random seeds
- evaluation (training assets): 74 YCB objects * 5 random seeds
- evaluation (evaluation assets): TBD

## PickSingleEGAD

Pick an EGAD object up and move it to a goal position.

```python
env = gym.make("PickSingleEGAD-v0")
```

You can use a similar way to `PickSingleYCB` to select models. Model ids can be found in `mani_skill2/assets/mani_skill2_egad/info_pick_train_v0.json`.

Protocol:
- training demos: 1600 EGAD-train objects * 5 random seed
- evaluation (training assets): a subset (100) of 1600 EGAD-train objects * 2 random seed
- evaluation (evaluation assets): 154 hold-out EGAD objects * 2 random seed

## PickClutter (Coming Soon)

## ServeFood (Coming Soon)

# Assembly

## AssemblingKits (Coming Soon)

## PegInsertionSide

Insert a peg into a box with a hole (horizontally).

```python
env = gym.make("PegInsertionSide-v0")
```

Protocol:
- training demos: 1000 random seeds
- evaluation: 100 random seeds

## PlugCharger

Plug a charger into a receptacle (horizontally).

```python
env = gym.make("PlugCharger-v0")
```

Protocol:
- training demos: 1000 random seeds
- evaluation: 100 random seeds

# Experimental

## HardReachPanda-v0 (Coming Soon)

## TurnFaucet-v0

To download assets:

```bash
python -m mani_skill2.utils.download --uid faucet
```

Use all models:

```python
env = gym.make("TurnFaucet-v0")
```

Use a single model:

```python
env = gym.make("TurnFaucet-v0", model_ids="148")
```

Model ids can be found in `mani_skill2/assets/partnet_mobility/meta/info_faucet_train.json`.

Protocol:
- training demos: 60 PartNet-mobility faucets * 100 random seeds
- evaluation (training assets): 60 held-out faucets * 5 random seeds
- evaluation (test assets): 18 held-out faucets * 10 random seeds
