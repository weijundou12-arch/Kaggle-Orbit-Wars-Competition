# Kaggle Orbit Wars AI Agent

This repository contains my submission agent for **Kaggle Orbit Wars**, a multi-agent real-time strategy simulation competition. The goal of the project was to build an autonomous bot that can make fast decisions under a limited per-turn runtime budget and compete against other agents on a dynamic 2D planetary map.

**Final leaderboard:** 886 / 4,729, Top 18.7%

## Project Overview

The agent is a lightweight rule-based and simulation-driven planner. Instead of training a neural network, it uses game-state parsing, future movement prediction, target scoring, and greedy action selection to decide when and where to launch ships.

The main focus of the project was to design a stable real-time decision system that balances expansion, attack, defense, and reinforcement under changing game conditions.

## Key Features

* **Real-time strategy agent** for 2-player and 4-player Orbit Wars matches
* **Tensor-based planning pipeline** implemented with PyTorch for efficient per-turn computation
* **Planet and fleet state parsing** from raw Kaggle observations
* **Future movement and arrival prediction** for orbiting planets and moving fleets
* **Candidate target scoring** based on projected garrison flow and competitive ship advantage
* **Greedy multi-wave launch selection** with source budget control
* **Dynamic ROI thresholding** to adjust aggression based on relative strength
* **Late-game suppression logic** to avoid inefficient long-distance attacks near the end of a match
* **Regrouping and reinforcement strategy** for moving ships between friendly planets
* **Separate parameter configurations** for 2-player and 4-player environments
* **CEM-tuned candidate configuration** for selected strategy parameters

## Repository Structure

```text
.
├── main.py
├── submission.py
├── params.json
├── candidate_metadata.json
└── orbit_lite/
    ├── adapter.py
    ├── aiming.py
    ├── constants.py
    ├── distance_cache.py
    ├── garrison_launch.py
    ├── geometry.py
    ├── intercept_aim.py
    ├── movement.py
    ├── movement_aiming.py
    ├── movement_step.py
    ├── obs.py
    └── planner_core.py
```

## Method

At each game step, the agent follows a deterministic planning loop:

1. Convert the raw observation into tensor-based planet and fleet states.
2. Estimate future planet positions, fleet arrivals, and garrison status.
3. Build a shortlist of offensive, defensive, and reinforcement targets.
4. Generate candidate launches from owned source planets to selected targets.
5. Estimate whether each candidate can arrive in time and capture or defend the target.
6. Score candidates using projected competitive gain.
7. Select a limited number of launch waves using a greedy budget-aware planner.
8. Apply regrouping logic for unused ships when reinforcement is beneficial.
9. Convert the sparse action payload back into the Kaggle move-list format.

## Technical Highlights

The implementation emphasizes fast and stable execution rather than heavy model training. Important components include:

* **Movement cache:** reuses future planet movement projections across turns when possible.
* **Flow-diff scoring:** evaluates launches by comparing projected ownership and garrison changes.
* **Safe-drain control:** limits how many ships can leave a source planet while keeping it defensible.
* **Intercept aiming:** computes launch angles for moving/orbiting targets instead of aiming only at current positions.
* **Runtime-safe design:** avoids excessive computation per turn and keeps the agent compatible with Kaggle submission constraints.

## Dependencies

The submission mainly depends on:

```text
Python
PyTorch
```

The code is designed for the Kaggle competition runtime and uses `submission.py` / `main.py` as the agent entry point.

## Result

The final submitted agent ranked:

```text
886 / 4,729
Top 18.7%
```

Although the submission did not receive a Kaggle medal, it demonstrates practical experience in AI agent design, heuristic optimization, simulation-based planning, and competitive leaderboard evaluation.

## Notes

This repository is intended as a portfolio version of the competition submission. The project highlights the process of building a stable decision-making agent for a dynamic multi-agent environment, including parameter tuning, runtime control, and iterative strategy refinement.
