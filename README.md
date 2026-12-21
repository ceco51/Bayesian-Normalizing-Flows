# Assessing Parameter Identifiability in Agent-Based Models with Bayesian Amortized Inference

Replication materials for the paper published in the *Journal of Artificial Societies and Social Simulation* (JASSS).

The study develops a simulation-based inference workflow using conditional normalizing flows and neural summary networks to estimate model parameters, assess parameter identifiability, and evaluate the calibration of approximate Bayesian posteriors.

Two case studies illustrate the workflow:

| Case study | Observations | Summary network |
| --- | --- | --- |
| [Bounded confidence model](Bounded%20Confidence%20Model/BC-BF.ipynb) | Unordered opinion distributions | DeepSet |
| [SIR model](SIR%20Model/PaperSIR.ipynb) | Incidence and recovery time series | Custom GRU / BayesFlow TimeSeriesNetwork (CNN + GRU) |

Both notebooks use BayesFlow and Keras with the JAX backend and implement online neural posterior estimation, simulation-based calibration (SBC), and parameter recovery diagnostics.

## Getting started

Python 3.12 is recommended (the original notebooks use Python 3.12.9).

```bash
git clone https://github.com/ceco51/Bayesian-Normalizing-Flows.git
cd Bayesian-Normalizing-Flows
python -m venv .venv
```

Activate the environment:

- Linux/macOS: `source .venv/bin/activate`
- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`

Then install the dependencies and launch JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook and run its cells from top to bottom in a fresh kernel. The backend must be configured before importing Keras or BayesFlow. Saved notebook outputs and trained weights are provided for inspection and reuse.

## Repository structure

| Path | Description |
| --- | --- |
| [Bounded confidence model](Bounded%20Confidence%20Model/) | Opinion dynamics simulator, estimation notebook, four synthetic datasets and corresponding posterior samples, trained weights |
| [SIR model](SIR%20Model/) | Compartmental epidemic simulator, two estimation configurations, trained weights and training-loss histories |
| [SM_JASSS_FR.pdf](SM_JASSS_FR.pdf) | Supplementary materials |
| [requirements.txt](requirements.txt) | Python dependencies |
| [license.txt](license.txt) | MIT license |

Each model directory includes its own README describing its files. The serialized weight files are provided separately; the notebooks currently illustrate training from scratch rather than checkpoint loading.

## Citation

Renzini, F. (2026). Assessing Parameter Identifiability in Agent-Based Models with Bayesian Amortized Inference. *Journal of Artificial Societies and Social Simulation*, 29(4), 10. [https://doi.org/10.18564/jasss.6393](https://doi.org/10.18564/jasss.6393)

## License

This repository is licensed under the [MIT License](license.txt).
