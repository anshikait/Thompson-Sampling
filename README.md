# Thompson Sampling Experiments

## Overview
This project implements and evaluates Thompson Sampling for Multi-Armed Bandit problems, based on the paper:

*A Tutorial on Thompson Sampling* — Russo et al.

## Objectives
- Understand the exploration-exploitation trade-off.
- Implement Thompson Sampling using a Beta-Bernoulli model.
- Compare Thompson Sampling with Greedy, Epsilon-Greedy, and Random Selection.
- Evaluate cumulative reward and cumulative regret.
- Explore a simplified Gaussian bandit example as an extension.

## Algorithms Implemented
1. Random Selection
2. Greedy
3. Epsilon-Greedy
4. Thompson Sampling

## Experiment
A simulated advertisement-click scenario is used, with three arms having different unknown click-through probabilities.

## Tools
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Google Colab

## Results
Experimental graphs and observations are available in the `results/` directory.

## Reference
Russo et al., *A Tutorial on Thompson Sampling*.

Paper: https://arxiv.org/abs/1707.02038
