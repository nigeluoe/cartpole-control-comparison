# CartPole Control as a Comparison of Discretized RL and Model-Based Control

This repository presents a small control study built around a modified CartPole system. Rather than treating CartPole as a one-method benchmark, the project compares three different decision-making paradigms under a shared environment and cost structure:

- Dynamic programming with an explicit discretized value function
- Tabular Q-learning with online interaction
- Model predictive control using iLQR-style trajectory optimization

The central idea is that these methods solve the same stabilization problem with very different assumptions about representation, planning horizon, and access to dynamics. That makes the project less about "which algorithm wins" and more about what is gained and lost when control is approximated through coarse state aggregation, trial-and-error learning, or local model-based optimization.

The environment is built on top of Gymnasium's CartPole and extended to support continuous control and external disturbances, which makes it possible to look not only at nominal stabilization but also at robustness.

## Motivation

CartPole is often used as a simple introductory environment, but it is also a useful place to study several non-trivial questions:

- How far can a discretized classical method go before approximation error dominates?
- What does a tabular RL agent learn when the state representation is intentionally coarse?
- When does model-based control outperform learned control, and how sensitive is it to disturbances and horizon choices?

This repository is best read as a compact comparison of control design choices rather than a claim of state-of-the-art performance.

## Methodological Framing

All three approaches operate on the same underlying task, but they do not see the problem in the same way:

- `dp.py` solves a discretized approximation of the control problem through value iteration. Its strength is global consistency on the chosen grid; its weakness is that the grid itself limits fidelity.
- `q_learning.py` uses the same coarse state representation but learns from interaction instead of full model sweeps. This makes it more flexible computationally, but also more sample-sensitive.
- `mpc.py` and `robustness_evaluation.py` treat the problem as a continuous-control optimization problem and replan from local dynamics. This avoids coarse tabular approximation, but introduces sensitivity to model linearization, horizon length, and local minima.

Because of that, the comparison is intentionally asymmetric in an interesting way: the discrete methods are representation-limited, while the MPC approach is optimization-limited.

## Project Overview

The implementation includes the environment, controllers, evaluation utilities, notebooks, and saved figures used to explore these tradeoffs.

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

## Experimental Notes

- The environment supports both discrete and continuous-action settings.
- Hyperparameters for discretization, costs, evaluation, and learning are collected in `hyperparameters.py`.
- The notebooks in `notebooks/` were kept as supporting analysis artifacts, while duplicated scratch copies from the original coursework folder were intentionally excluded from this public version.

## Results and Interpretation

The saved plots in `results/` should be interpreted as qualitative evidence about controller behaviour, not as a comprehensive benchmark suite.

In particular, the project is set up to highlight:

- how discretization affects value-based control,
- how training stability influences tabular Q-learning performance,
- and how disturbance sensitivity changes for MPC and open-loop iLQR-style rollouts.

This makes the repository useful both as a working implementation and as a record of the reasoning process behind controller comparison.

## Limitations

Several limitations are deliberate or unavoidable:

- The dynamic programming and Q-learning methods rely on a coarse tabular state representation.
- The MPC controller uses numerical Jacobians and local linearization, so performance depends on horizon and initialization choices.
- The project emphasizes interpretability and comparability over heavy hyperparameter tuning.
- The experimental results are informative, but they are not packaged as a rigorously repeated statistical study.

## Academic Context

This project originated as coursework. If you plan to keep it public, make sure doing so is compatible with your course or university rules before publishing.
