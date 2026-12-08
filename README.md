# SO-101 Paper & Cup Manipulation

Teaching a low-cost robot arm (SO-101, ~$300) to clear paper balls into a glass cup and then lift the cup, using imitation learning, with a classical pipeline as a baseline.

**Final demo goal:** pick a crumpled paper ball → drop it into a glass cup → repeat → grasp and lift the cup.

## Why this is hard
- **Deformable objects:** paper balls change shape on contact.
- **Transparent objects:** glass breaks depth sensing and confuses vision.
- **Long-horizon tasks:** small per-step errors compound across subtasks.

## Approach
| | End-to-end (main) | Modular (baseline) |
|---|---|---|
| Method | Teleoperated demos → ACT, then SmolVLA (language-conditioned subtasks) | Segmentation → grasp point → custom C++ IK / MoveIt 2 |
| Strength | Learns from data, handles deformable objects | Interpretable, no demos needed |

System backbone: **ROS 2** (C++ `ros2_control` hardware interface, policy inference / camera / safety monitor as nodes).

## Evaluation
- Success rate per subtask **and** for the full task, ≥50 trials per condition, with Wilson confidence intervals
- Held-out (unseen) cups and paper balls to measure generalization
- Failure analysis by category

## Hardware & Environment
- SO-101 leader + follower arms, scene camera + wrist camera
- Ubuntu 24.04, ROS 2 Jazzy, LeRobot
- **AMD RX 7900 XTX with ROCm (no CUDA)**: setup notes in `docs/`

## Progress
- [ ] Week 1: Ubuntu + ROCm setup, ACT training sanity check on AMD GPU
- [ ] Weeks 1–4: Hardware setup, teleoperation, ROS 2 integration
- [ ] Weeks 5–8: Evaluation protocol + modular baseline (C++ FK/IK, PID)
- [ ] Weeks 9–13: ACT on subtasks, chained with a ROS 2 state machine
- [ ] Weeks 14–17: Generalization + SmolVLA
- [ ] Weeks 18–20: Final evaluation, demo video, write-up

## Docs
- `docs/01-rocm-setup.md`: running LeRobot on AMD consumer GPUs *(coming soon)*
