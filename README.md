# One-Step Feature Learning in Two-Layer Networks: Polynomial Features

This repository contains the numerical experiments accompanying the manuscript
by Ethan Young, Guido Montúfar, and Rishi Sonthalia. Each notebook contains the
complete code for its experiments. The `figures/` folder contains the seven
numerical figures from the manuscript and experimental appendix.

## Notebooks and figures

| Notebook | Generated figures |
| --- | --- |
| [synthetic_experiments.ipynb](synthetic_experiments.ipynb) | [Polynomial hierarchy approximation](figures/theorem8_matrix_comparison.png), [step-size sweep](figures/theorem8_stepsize_sweep.png) |
| [real_data_experiments.ipynb](real_data_experiments.ipynb) | [Empirical covariance spectra](figures/realdata_powerlaw_spectra.png), [one-step feature spectra](figures/realdata_scaling_feature_spectra.png), [first-layer spectra across depth](figures/deep_first_layer_spectra.png), [first-layer concentration and alignment](figures/deep_first_layer_summary.png) |
| [operator_norm_counterexample.ipynb](operator_norm_counterexample.ipynb) | [Quadratic approximation error](figures/moniri_operator_norm_comparison.png) |

## Setup

Python 3.10–3.12 is recommended. Install the numerical dependencies and JupyterLab:

```bash
python -m venv ../colt-features-venv
source ../colt-features-venv/bin/activate
python -m pip install numpy==1.26.4 scipy==1.13.1 pandas==2.3.3 matplotlib==3.9.4 threadpoolctl jupyterlab ipykernel
jupyter lab
```

Launch JupyterLab from the repository root and run the cells of each notebook in
order using a fresh kernel. The notebooks export publication-size PNGs into
`figures/`. Reduced runs and intermediate numerical tables are written outside
the repository by default.

## Running the experiments

### Gaussian synthetic experiments

The default paper mode uses the manuscript dimensions, parameter settings, and
seed schedules. The step-size sweep uses three proportional dimension triples,
seven step sizes, and ten paired repetitions at each triple.

- Set `COLT_SYNTHETIC_MODE=quick` before starting Jupyter for a reduced test.
- Set `COLT_SYNTHETIC_OUTPUT_ROOT` to retain intermediate CSVs and PDFs at a
  chosen location.

The notebook contains the numerical implementation of the polynomial hierarchy,
the variance contractions, and the spectral diagnostics, together with the
historical rounded tables used to verify the calculations.

### MNIST and Fashion-MNIST experiments

The default configuration reproduces the manuscript's experiments on the
official train/test splits of [MNIST](https://storage.googleapis.com/cvdf-datasets/mnist/)
and [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist).
The notebook downloads and verifies the original IDX archives when needed.

- Set `ONE_STEP_QUICK_TEST=1` and `DEEP_SPECTRUM_QUICK_TEST=1` for reduced tests.
- Set `ONE_STEP_DATA_ROOT` to a directory containing `mnist/` and
  `fashion-mnist/` if the data have already been downloaded.
- Set `ONE_STEP_OUTPUT_ROOT` to choose where the intermediate results are saved.
- Set `ONE_STEP_FORCE_RERUN=1` and `DEEP_SPECTRUM_FORCE_RERUN=1` to recompute
  rather than reuse matching caches.

By default, datasets and intermediate results are cached outside the repository,
under the user's cache directory. The published manuscript uses MF scaling for
the deeper-network experiment.

### Operator-norm comparison

The notebook contains all 70 historical trial records, recovered from the
original notebook's printed output to six decimal places. The default mode
redraws the figure directly from these records.

| `COLT_MONIRI_MODE` | Description |
| --- | --- |
| `saved` (default) | Regenerate the plot from the embedded trial records on CPU. |
| `full` | Recompute the 70 manuscript-scale trials using PyTorch with CUDA. |
| `quick` | Run smaller numerical trials on CPU or CUDA. |

For fresh trials, install [PyTorch](https://pytorch.org/get-started/locally/) for
your hardware. Set `COLT_MONIRI_OUTPUT_ROOT` to retain intermediate trial tables
and reduced-run figures at a chosen location.

The historical finite-size experiment uses the noise-label direction
`X.T @ y / n` for its rank-one proxy. The proposition uses the initialized
residual direction `X.T @ (y - f0) / n`; these are asymptotically equivalent
under the pure-noise model. The notebook preserves the original experimental
convention for reproduction and computes the full gradient with the residual.

## Verification

- All 210 manuscript-scale synthetic fits and the full feature-matrix comparison
  have been rerun from the standalone notebook. The retained numerical summaries
  agree to six decimal places (maximum absolute difference below 5 × 10⁻⁷).
  The original full-precision spectral arrays were unavailable for comparison.
- The operator-norm figure was regenerated from all 70 embedded trial records.
  The reconstructed summary matches the original recorded statistics within
  their rounding precision. Fresh CUDA trials have not been rerun locally.
- All four real-data PNGs exactly match the historical validated full-run
  checksums and the manuscript's raster files. The scientific functions and
  manuscript configurations were checked against that original run.
  Reduced fresh computations and cache replay passed using temporary synthetic
  IDX fixtures; the official-data full runs were not repeated because dataset
  downloads were inaccessible in the validation environment.

The bundled synthetic and operator-norm PNGs are newly regenerated images.
The bundled image-experiment PNGs are the original validated full-run outputs.
Small rendering differences can occur with different hardware or package versions.

## Citation

Please cite the accompanying manuscript if you use these experiments.
See [CITATION.cff](CITATION.cff) for citation metadata.
