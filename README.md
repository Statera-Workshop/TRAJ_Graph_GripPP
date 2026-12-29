# TRAJ_Graph_GripPP

**PAI-SG Phase 11 `GRIP++` - S-verification FAILED - challengers welcome**

> Trained and tested on KITTI labels (CC BY-NC-SA 3.0): **non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| GRIP++ | `prediction.trajectory_forecast` | supervised | from_scratch, S budget | fail(below_min) | -0.117 | 0 / 5 |

## Method

Distance graph (25 m) with spatial graph and temporal convolutions, GRU encoder-decoder. Reference: constant velocity. The loss in the table is the training ADE in metres.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Li, Ying & Chuah, GRIP++: Enhanced graph-based interaction-aware trajectory prediction for autonomous driving, 2019

## Results

Data: KITTI tracking training labels (label_02 + oxts), world frame, 5 Hz, observe 1.4 s, predict 2.4 s; split by sequence (test 0001 0006 0008 0010 0013 0016 0018); scored agents moved >= 0.5 m while observed.

Value: skill = 1 - ADE / ADE of constant velocity (one prediction per agent; higher is better, 0 = no gain).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `tr_grip` | -0.117 | 0.000 | 0.000 | 0.683 -> 0.384 | fail(below_min) |
| 778 | `tr_grip_s778` | -0.134 | 0.000 | 0.000 | 0.688 -> 0.392 | fail(below_min) |
| 779 | `tr_grip_s779` | -0.081 | 0.000 | 0.000 | 0.700 -> 0.387 | fail(below_min) |
| 780 | `tr_grip_s780` | -0.101 | 0.000 | 0.000 | 0.693 -> 0.376 | fail(below_min) |
| 781 | `tr_grip_s781` | -0.090 | 0.000 | 0.000 | 0.689 -> 0.379 | fail(below_min) |

All 5 finished seeds: mean -0.105, range -0.134 - -0.081 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| windows_train | 842 |
| windows_test | 331 |
| agents_test | 933 |
| ade_constant_velocity | 0.6354 |
| ade_standing | 7.8572 |
| fde_constant_velocity | 1.4456 |
| params | 100482 |
| ade | 0.7095 |
| fde | 1.6034 |
| train_min | 0.5 |
| peak_vram_gb | 0.1 |

</details>

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`tr_grip`): fail(below_min) - -0.11660365199013345 < 1e-06
- seed 778 (`tr_grip_s778`): fail(below_min) - -0.13446651873344018 < 1e-06
- seed 779 (`tr_grip_s779`): fail(below_min) - -0.08149150837952135 < 1e-06
- seed 780 (`tr_grip_s780`): fail(below_min) - -0.10063464948877665 < 1e-06
- seed 781 (`tr_grip_s781`): fail(below_min) - -0.09017294679328702 < 1e-06

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `tr_grip_model.pth` (0.4 MB), SHA-256 `a9f8bf99b53140b3fe77acf7603585b766bde5b92ca9a017488d99355cc9e243`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_traj.py --model grip --name tr_grip
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
