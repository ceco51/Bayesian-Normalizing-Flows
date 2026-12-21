# Modified Bounded Confidence Model

This case study estimates the maximum confidence threshold (`epsilon_max`) of an agent-based model of opinion dynamics from cross-sectional opinion distributions. The simulator uses vectorized NumPy operations, and the BayesFlow workflow combines a permutation-invariant DeepSet summary network with a conditional normalizing flow.

## Files

| File | Description |
| --- | --- |
| [BC-BF.ipynb](BC-BF.ipynb) | Simulator, prior specification, neural posterior estimation, training-loss plot, SBC and parameter recovery |
| `data1.csv`–`data4.csv` | Synthetic opinion distributions for four online communities (Figure 4 in the paper) |
| `posterior1.csv`–`posterior4.csv` | Corresponding posterior draws of `epsilon_max` (Figure 5 in the paper) |
| `trained_weights_raw.pkl` | Serialized trained neural network weights |

## Data format

Each `dataN.csv` contains two columns:

- `agent_id`: agent identifier
- `opinion_score`: observed opinion in [0, 1]

The matching `posteriorN.csv` contains:

- `posterior_sample`: posterior draw identifier
- `epsilon_max`: estimated maximum confidence threshold for that draw

The datasets are synthetic, not collected from real online communities.

## Running the notebook

Follow the installation instructions in the [root README](../README.md), then open the notebook and execute the cells sequentially in a fresh kernel. The default training configuration uses 50 epochs, 100 batches per epoch, and 64 simulations per batch (320,000 simulated datasets in total). The notebook trains a new estimator; the supplied weight file is available for reuse with the corresponding architecture.
