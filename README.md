# MountainCar-v0 with Tile Coding and Semi-Gradient SARSA

## Overview
This project implements a reinforcement learning solution for the MountainCar-v0 environment using function approximation. Since the environment has a continuous state space, tabular methods are not feasible. The solution uses:

- Tile Coding for feature representation  
- Linear function approximation  
- Semi-gradient SARSA (on-policy TD control)  

The agent learns to reach the goal by building momentum.

---

## Problem Description

State Space (continuous):
- Position ∈ [-1.2, 0.6]
- Velocity ∈ [-0.07, 0.07]

Action Space (discrete):
- 0: Push Left  
- 1: No Push  
- 2: Push Right  

Reward:
- -1 per timestep until goal is reached  

---

## Why Function Approximation

Tabular Q-learning is not suitable because:
- Infinite number of states  
- No generalization across similar states  

We approximate the action-value function:

Q(s,a) = w^T x(s)

Where:
- x(s): feature vector from tile coding  
- w: weight vector for each action  

---

## Tile Coding

Tile coding converts continuous states into sparse binary features using:
- Multiple overlapping tilings  
- Grid discretization  
- Offsets for generalization  

Configuration:
- Default: 8 tilings  
- Tiles per dimension: 8 x 8  
- Total features = num_tilings × tiles_per_tiling  

---

## Algorithm: Semi-Gradient SARSA

Update rule:

w ← w + α (r + γQ(s′, a′) − Q(s, a)) x(s)

Key properties:
- On-policy learning  
- Bootstrapping  
- Stable with scaled learning rate  

---

## Implementation Details

- TileCoder class for feature extraction  
- Sparse representation using active tile indices  
- Separate weight vector per action  
- ε-greedy policy (ε = 0.1)  
- Learning rate scaled by number of tilings  

---

## Experiments

Tested configurations:
- 4 tilings  
- 8 tilings  
- 16 tilings  

Metric:
- Episode length (steps to reach goal)  

Observations:
- More tilings improve convergence and stability  
- Higher tilings increase computational cost  

---

## Visualizations

The project generates:

1. Learning Curve  
2. Value Function Heatmap  
3. Policy Heatmap  
4. Agent Trajectory  

---

## Key Insights

- Tile coding enables generalization in continuous spaces  
- Sparse features allow efficient updates  
- More tilings improve learning but increase cost  
- The agent learns to build momentum rather than move directly to the goal  

---

## How to Run

pip install -r requirements.txt  

Open the notebook and run all the cells
---

## Common Issues

- Unstable learning: reduce alpha or divide by number of tilings  
- No convergence: check ε-greedy implementation  
- Index errors: verify tile indexing logic  

---
