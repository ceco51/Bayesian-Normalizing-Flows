# Assessing Parameter Identifiability in Agent-Based Models with Bayesian Amortized Inference

## Overview

This repository contains the replication materials for the paper *Assessing Parameter Identifiability in Agent-Based Models with Bayesian Amortized Inference*, published in the Journal of Artificial Societies and Social Simulation (JASSS).

The study develops a simulation-based inference workflow using conditional invertible neural networks (cINNs) and neural summary networks to estimate model parameters, assess parameter identifiability, and support model validation via simulation-based calibration.

The workflow is implemented in Python using BayesFlow and Keras and illustrated through two agent-based models:

- A modified bounded confidence model of opinion dynamics.
- A susceptible–infected–recovered (SIR) model of epidemic dynamics.

## Repository Contents

- **Jupyter notebooks**  
  Model implementations and end-to-end Bayesian estimation pipelines, including neural network training, parameter recoverability tests, simulation-based calibration (SBC), and predictive checks.

- **Synthetic datasets and posterior estimates**  
  CSV files containing four synthetic opinion distributions used as empirical-like observations (Figure 4), together with their corresponding estimated posterior distributions (Figure 5).

- **Trained neural network weights**  
  Serialized `.pkl` files containing the trained weights of the conditional invertible neural networks and their associated neural summary networks, enabling posterior inference without retraining.

- **Training diagnostics**  
  CSV files containing training losses across epochs, enabling inspection of convergence and training dynamics.

- **Supplementary materials**  
  Additional methodological details, computational experiments, and diagnostic results.

## Citation

Renzini, F. (2026). Assessing Parameter Identifiability in Agent-Based Models with Bayesian Amortized Inference. *Journal of Artificial Societies and Social Simulation*, 29(4), 10.

https://doi.org/10.18564/jasss.6393
