
# AstraX | Vayu Astra

### Physical AI • Autonomous Robotics • Sim-to-Real Learning

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA-Isaac_Sim-76B900?logo=nvidia&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![LeRobot](https://img.shields.io/badge/LeRobot-Imitation_Learning-yellow)
![Robot](https://img.shields.io/badge/Robot-SO--101-blue)
![Tests](https://github.com/mahadevbhutal23-pixel/Vayu-Astra-NWaves-Buildathon/actions/workflows/python-tests.yml/badge.svg)

## 🏆 Achievement

**2nd Place — NWaves Physical AI Buildathon 2026**

- Team: Vayu Astra
- Institution: Don Bosco Institute of Technology
- Location: Bengaluru, India
- Project: AstraX
- Domain: Physical AI and Autonomous Robotics

## Project Overview

AstraX is a Physical AI robotic manipulation
project designed around the SO-101 robotic arm.

The project explores autonomous pick-and-place,
imitation learning, computer vision, robotic
simulation, and simulation-to-real-world transfer.

The objective is to enable robots to learn
manipulation tasks from demonstrations and
execute learned behaviours on physical hardware.

## Core Technologies

| Technology | Application |
|---|---|
| SO-101 | Robotic manipulation |
| NVIDIA Isaac Sim | Physics-based simulation |
| NVIDIA Isaac Lab | Robot learning environment |
| LeRobot | Robot learning framework |
| ACT | Imitation learning architecture |
| PyTorch | Deep learning |
| Computer Vision | Visual observations |
| Python | Software development |
| YAML | Workspace configuration |
| pytest | Automated testing |
| GitHub Actions | Continuous integration |

## System Architecture

```mermaid
flowchart TD
    A[Workspace Configuration] --> B[Robotic Simulation]
    B --> C[Object Randomization]
    C --> D[Demonstration Collection]
    E[Physical Robot Teleoperation] --> D
    D --> F[Dataset Preparation]
    F --> G[ACT Imitation Learning]
    G --> H[Simulation Evaluation]
    H --> I[Sim-to-Real Transfer]
    I --> J[Physical Robot Evaluation]
```

The architecture illustrates the original project
methodology, not the executable scope of this
reconstructed repository.

## Key Features

- Physics-based robotic simulation methodology
- Randomized object and target configurations
- SO-101 robotic manipulation
- Leader-follower teleoperation
- Demonstration-based robot learning
- Observation and action recording
- Dataset preparation
- ACT imitation learning methodology
- Simulation-to-real-world transfer
- Automated reference software validation

## Original Project Results

| Metric | Reported Result |
|---|---:|
| Successful simulation episodes | 20 |
| Physical robot demonstrations | 30 |
| Total reported episodes | 50 |
| Competition achievement | 2nd Place |

Physical demonstration counts do not represent
verified successful autonomous executions.

## Repository Structure

```text
Vayu-Astra-NWaves-Buildathon/
├── .github/
│   └── workflows/
│       └── python-tests.yml
├── configs/
│   └── station.yaml
├── docs/
│   └── TRAINING.md
├── nwaves_hackathon/
│   ├── __init__.py
│   ├── layout.py
│   ├── recorder.py
│   └── to_lerobot.py
├── scripts/
│   └── generate.py
├── tests/
│   └── test_project.py
├── .gitignore
├── requirements.txt
├── Robotic-Arm-WinnersPPT.pdf
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/mahadevbhutal23-pixel/Vayu-Astra-NWaves-Buildathon.git

cd Vayu-Astra-NWaves-Buildathon
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Generate synthetic demonstration records:

```bash
python scripts/generate.py
```

Run automated tests:

```bash
python -m pytest tests/ -v
```

## Automated Software Validation

The reference pipeline includes six automated tests:

- Configuration loading
- Layout generation
- Reproducible randomization
- Workspace boundary validation
- Episode recording
- Dataset conversion

GitHub Actions automatically executes the tests
and synthetic data generation workflow.

## Project Documentation

- [Original Buildathon Presentation](./Robotic-Arm-WinnersPPT.pdf)
- [Training and Sim-to-Real Documentation](./docs/TRAINING.md)
- [Automated Workflow Results](https://github.com/mahadevbhutal23-pixel/Vayu-Astra-NWaves-Buildathon/actions)

## Repository Scope

This repository is a reconstructed reference
implementation and portfolio documentation of
Team Vayu Astra's original buildathon project.

The executable reference pipeline supports
workspace randomization, episode recording,
intermediate JSONL dataset preparation, and
synthetic software testing.

Original simulator assets, trained ACT weights,
native LeRobot datasets, and physical robot
validation are not included.

Synthetic test records are not original
buildathon demonstrations.

## Future Development

- Advanced robotic perception
- Multimodal sensor integration
- Adaptive manipulation
- Reinforcement learning
- Improved sim-to-real generalization
- Real-time edge AI deployment
- Autonomous industrial applications

## Team Vayu Astra

Don Bosco Institute of Technology  
Bengaluru, Karnataka, India

Original project developed collaboratively
by Team Vayu Astra.

---

**AstraX — Bridging Artificial Intelligence
and Physical Robotics.**
