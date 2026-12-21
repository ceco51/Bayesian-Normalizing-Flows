# Susceptible–Infected–Recovered (SIR) Model

This case study applies amortized Bayesian inference to a compartmental epidemic model with a negative-binomial observation process. It examines parameter recovery under two observational configurations:

| Configuration | Observations | Summary network |
| --- | --- | --- |
| First model | Newly infected cases | Custom GRU |
| Second model | Newly infected and recovered cases | BayesFlow TimeSeriesNetwork (CNN + GRU) |

Both configurations estimate the infection rate (`lambd`), recovery rate (`mu`), observation-window offset (`D`), and initial number of infections (`I0`) using conditional normalizing flows.

## Files

| File | Description |
| --- | --- |
| [PaperSIR.ipynb](PaperSIR.ipynb) | Shared SIR simulator, two estimation workflows, training-loss plots, SBC and parameter recovery |
| `trained_weights_raw_first_model.pkl` | Trained weights for the incidence-only configuration |
| `trained_weights_raw_second_model.pkl` | Trained weights for the incidence-and-recovery configuration |
| `training_loss_first_model.csv` | Training-loss history for the first configuration |
| `training_loss_second_model.csv` | Training-loss history for the second configuration |

## Running the notebook

Follow the installation instructions in the [root README](../README.md), then execute the notebook from top to bottom in a fresh kernel. Each configuration uses 100 epochs, 120 batches per epoch, and 64 simulations per batch (768,000 simulated datasets per configuration). The supplied weights are stored separately from the training notebook.

The diagnostics assess both parameter recoverability and the calibration of the approximate posterior.
