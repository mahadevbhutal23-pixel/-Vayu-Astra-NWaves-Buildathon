
# AstraX - Robotic Training Pipeline

## Project Overview

AstraX is a Physical AI robotic manipulation
project developed by Team Vayu Astra for the
NWaves Physical AI Buildathon 2026.

The project focuses on autonomous pick-and-place
using the SO-101 robotic arm, imitation learning,
and simulation-to-real-world transfer.

## Technologies

- NVIDIA Isaac Sim
- NVIDIA Isaac Lab
- SO-101 robotic arm
- LeRobot
- Action Chunking Transformer (ACT)
- PyTorch
- Python
- YAML
- Computer Vision
- Leader-Follower Teleoperation

## Training Workflow

1. Configure the robotic simulation environment.
2. Randomize object and target positions.
3. Collect simulated demonstrations.
4. Record physical robot demonstrations.
5. Prepare observation and action datasets.
6. Train an imitation learning policy.
7. Evaluate robotic manipulation in simulation.
8. Transfer the learned policy to physical hardware.
9. Evaluate real-world performance.

## Demonstration Collection

Reported original buildathon project records:

| Category | Episodes |
|---|---:|
| Successful simulation episodes | 20 |
| Physical robot demonstrations | 30 |
| Total recorded episodes reported | 50 |

Physical demonstration counts do not represent
verified successful autonomous executions.

## Simulation-to-Real Transfer

The sim-to-real workflow considers:

- Camera positioning and calibration
- Joint configuration
- Object localization
- Workspace randomization
- Lighting variations
- Gripper alignment
- Friction and physical contact
- Hardware calibration

## Reference Pipeline

Install the reference dependencies:

```bash
pip install -r requirements.txt
```

Generate synthetic demonstration records:

```bash
python scripts/generate.py
```

Run automated software tests:

```bash
python -m pytest tests/ -v
```

## Repository Scope

This repository contains a reconstructed
reference implementation of the project's
workspace randomization, episode recording,
and dataset preparation pipeline.

Synthetic records are intended for software
testing and are not original training data.

The original simulator assets, trained model
weights, native LeRobot datasets, and physical
robot validation are not included.

## Team Attribution

Team Vayu Astra

Don Bosco Institute of Technology,
Bengaluru, India.

NWaves Physical AI Buildathon 2026.
