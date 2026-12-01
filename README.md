# Bayesian Analysis of Gravitational-Wave Signals

Teaching notebooks that walk through a complete Bayesian analysis of a simulated gravitational-wave signal in a single detector, from the physics of the waveform to parameter estimation and model selection. Every step is derived in the text and then computed in code.

## Notebooks

| Notebook | Content |
|---|---|
| [`single_detector_gw.ipynb`](single_detector_gw.ipynb) | Binary-black-hole inspiral (0PN, stationary-phase approximation) in one detector: waveform and antenna patterns, noise PSD and inner product, likelihood, matched-filter search, nested-sampling evidence and detection decision, Fisher forecasts, MCMC parameter estimation, and a negative example on noise-only data. |
| [`lensed_gw_bayesian.ipynb`](lensed_gw_bayesian.ipynb) | Extension to a gravitationally lensed signal (point-mass lens, wave optics): lensed vs. unlensed model selection and parameter estimation. |

The notebooks are saved with their outputs, so all figures and tables can be read directly on GitHub.

## Setup

Create the conda environment and register it as a Jupyter kernel:

```bash
conda env create -f environment.yml
conda activate research
python -m ipykernel install --user --name research --display-name "Python (research)"
```

Then open a notebook, select the **Python (research)** kernel and run all cells. Everything is generated from fixed random seeds, so the numbers quoted in the text are reproduced exactly. `single_detector_gw.ipynb` runs in about a minute on a laptop.

To run a notebook from the command line:

```bash
jupyter nbconvert --to notebook --execute single_detector_gw.ipynb --inplace --ExecutePreprocessor.kernel_name=research
```

## Main dependencies

NumPy, SciPy, Matplotlib, dynesty 3.0.0, and (for the lensing notebook) SymPy and Numba. See [`environment.yml`](environment.yml) for the full list.
