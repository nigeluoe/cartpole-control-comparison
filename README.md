# CartPole Control with Dynamic Programming, Q-Learning, and MPC

This repository contains my coursework project for Robot and Reinforcement Learning, centered on solving a modified CartPole control problem with three approaches:

- Dynamic programming on a discretized state space
- Tabular Q-learning
- Model predictive control using iLQR-style trajectory optimization

The project uses a custom CartPole environment built on top of Gymnasium and includes notebooks plus saved result figures from the main experiments.

## Project Overview

The goal is to stabilize the CartPole system and compare classical planning and reinforcement learning methods under a common environment.

The implementation includes:

- `dp.py`: value iteration and policy extraction on a discretized state space
- `q_learning.py`: tabular Q-learning training loop and evaluation
- `mpc.py`: closed-loop MPC and open-loop iLQR-style control
- `robustness_evaluation.py`: disturbance robustness experiments for MPC and iLQR
- `my_cartpole_env.py`: custom CartPole environment with optional continuous actions and external disturbances
- `common.py`: shared dynamics, discretization, cost, evaluation, and rollout utilities
- `plotting.py`: plotting helpers for value functions, policies, and training returns

## Repository Structure

```text
.
├── common.py
├── dp.py
├── hyperparameters.py
├── mpc.py
├── my_cartpole_env.py
├── plotting.py
├── q_learning.py
├── robustness_evaluation.py
├── notebooks/
│   ├── dynamic_programming_analysis.ipynb
│   ├── mpc_from_script.ipynb
│   └── q_learning_experiments.ipynb
└── results/
    ├── returns.png
    ├── termination_rate_vs_disturbance2.pdf
    ├── termination_rate_vs_disturbance_ilqr.pdf
    └── termination_rate_vs_disturbance_mpc.pdf
```

## Installation

Create a Python environment and install the dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Run dynamic programming:

```bash
python dp.py
```

Run Q-learning:

```bash
python q_learning.py
```

Run MPC or open-loop iLQR:

```bash
python mpc.py
```

Run disturbance robustness experiments:

```bash
python robustness_evaluation.py
```

## Notes

- The environment supports both discrete and continuous-action settings.
- Hyperparameters for discretization, costs, evaluation, and learning are collected in `hyperparameters.py`.
- The notebooks in `notebooks/` were kept as supporting analysis artifacts, while duplicated scratch copies from the original coursework folder were intentionally excluded from this public version.

## Academic Context

This project originated as coursework. If you plan to keep it public, make sure doing so is compatible with your course or university rules before publishing.
