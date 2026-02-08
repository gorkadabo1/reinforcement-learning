# Reinforcement Learning: From Tabular Methods to Deep RL

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)
[![Gymnasium](https://img.shields.io/badge/Gymnasium-0.29+-green.svg)](https://gymnasium.farama.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive collection of Reinforcement Learning implementations covering the progression from classical tabular methods to modern deep learning approaches. This repository demonstrates both theoretical understanding and practical implementation skills across the RL landscape.

## Contents

| Notebook | Topics | Key Algorithms |
|----------|--------|----------------|
| [01_mdp_value_iteration](01_mdp_value_iteration.ipynb) | Markov Decision Processes, Bellman Equations | Value Iteration, Policy Extraction |
| [02_tabular_rl_methods](02_tabular_rl_methods.ipynb) | Model-Free Learning, Exploration | Monte Carlo, SARSA, Q-Learning |
| [03_deep_rl](03_deep_rl.ipynb) | Function Approximation, Policy Gradients | REINFORCE, A2C, PPO |
| [04_model_based_rl](04_model_based_rl.ipynb) | Planning, World Models | Dyna-Q, I2A Comparison |

## Learning Progression

```
MDP & Value Iteration → Tabular Methods → Deep RL → Model-Based RL
     (Planning)         (Q-Learning)      (PPO)      (Dyna-Q)
```

### 1. MDP and Value Iteration
- Custom GridWorld environment implementation
- Stochastic transition dynamics
- Value Iteration with convergence analysis
- Multi-goal and variable-reward MDPs
- Discussion: When is model-based planning realistic?

### 2. Tabular RL Methods
- **Monte Carlo**: Episode-based learning, exploration analysis
- **SARSA vs Q-Learning**: On-policy vs off-policy comparison
- **Q-Learning**: Full implementation solving FrozenLake-v1
- Experience replay buffer benefits

### 3. Deep Reinforcement Learning
- **Neural Network Foundations**: Activation function analysis (tanh vs sigmoid)
- **REINFORCE**: Policy gradient with multi-seed variance study
- **A2C**: Actor-Critic with learning rate hyperparameter analysis
- **PPO**: Solving continuous control with Stable-Baselines3
- Custom continuous environment (FindHome)

### 4. Model-Based RL
- **Dyna-Q**: Combining learning and planning
- Planning steps analysis: sample efficiency gains
- **Dyna-Q vs I2A**: Architectural comparison for imperfect models

## Key Results

| Environment | Algorithm | Performance |
|-------------|-----------|-------------|
| GridWorld 5x5 | Value Iteration | Optimal policy in ~50 iterations |
| FrozenLake-v1 | Q-Learning | ~74% success rate (stochastic env) |
| Pendulum-v1 | REINFORCE | High variance across seeds (~106 std) |
| CartPole-v1 | A2C | Critic LR > Actor LR crucial for stability |
| FindHome | PPO + gSDE | Smooth convergence with state-dependent exploration |
| GridWorld | Dyna-Q (n=5) | 6x faster convergence than Q-Learning |

## Key Insights

### On-Policy vs Off-Policy
- **SARSA** learns safer policies near dangerous states (accounts for exploration mistakes)
- **Q-Learning** learns optimal policy but may perform worse during training

### Learning Rate Balance in Actor-Critic
```
Critic LR > Actor LR → Stable learning (critic provides reliable baselines)
Actor LR > Critic LR → Unstable (actor chases moving target)
```

### Model-Based vs Model-Free
- **Dyna-Q**: Best when model is accurate; errors propagate directly
- **I2A**: Robust to model errors; learns to interpret imperfect predictions

## Project Structure

```
reinforcement-learning-fundamentals/
├── README.md
├── 01_mdp_value_iteration.ipynb    # Planning & MDPs
├── 02_tabular_rl_methods.ipynb     # MC, SARSA, Q-Learning
├── 03_deep_rl.ipynb                # REINFORCE, A2C, PPO
└── 04_model_based_rl.ipynb         # Dyna-Q, I2A comparison
```