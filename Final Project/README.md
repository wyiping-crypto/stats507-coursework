# Evaluating Denoising Autoencoder Imputation for Diabetes Classification under Missing Health Information

Yiping Wang — University of Michigan, DATASCI 507 Final Project

## Overview

This project evaluates whether denoising autoencoder (DAE) imputation improves diabetes classification relative to median, K-nearest neighbors (KNN), and iterative imputation, as well as histogram-based gradient boosting (HGB) with native missing-value handling.

## Dataset

The experiment uses all 253,680 observations and 21 predictors from the 2015 BRFSS Diabetes Health Indicators dataset. The binary outcome identifies reported diabetes (1); class 0 includes no diabetes and prediabetes, as checked against the companion three-category file.

- Dataset background: https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators

The notebook downloads the data with KaggleHub and validates the binary file using SHA-256, schema and record-count checks. No raw dataset needs to be committed to the repository.

## Experimental design

| Setting | Value |
|---|---|
| Imputer reference records | 50,736 |
| Classifier training records | 152,208 |
| Held-out test records | 50,736 |
| MCAR missingness | 0%, 20%, 40% |
| Repetitions | 3 |
| Prediction pipelines | 10 |
| Classification evaluations | 90 |
| Random seed | 507 |

Median, KNN, iterative and DAE imputation are each paired with logistic regression and MLP classifiers. HGB is evaluated with median imputation and native missing-value handling. All competing pipelines use matched missingness masks. Imputers and scaling parameters are fitted on the separate reference partition.

Primary metrics are standardized masked-entry RMSE, AUROC, Brier score and computational runtime. Reconstruction RMSE is undefined at 0% missingness. Repetition standard deviations are descriptive, not confidence intervals.

## Reproduce the experiment

1. Clone or download the repository and open its project directory.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open `Final_Experiment.ipynb` (or the supplied notebook under its original filename) in Jupyter or VS Code and select the corresponding Python kernel.
4. For a fresh run, edit `OUT = Path('rerun_253680')` in the configuration cell to `OUT = Path('reproduction_253680')`. Choose a directory that does not already contain incompatible results. The notebook also contains a dependency installation cell.
5. Leave `DATA = None` for KaggleHub download, or set `DATA` to the path of the original dataset ZIP or directory for offline execution.
6. Restart the kernel and run all cells. The notebook writes its tables, checkpoints and figures to `OUT`. Matching checkpoints can be reused; use a fresh folder to measure runtime independently.

## Main findings

DAE achieves the lowest mean standardized reconstruction RMSE at 20% (1.0235) and 40% (1.0377) missingness. Its predictive benefits are clearer for logistic regression than for MLP. At 40% missingness, native HGB attains the highest mean AUROC (0.79300) and lowest Brier score (0.10236) among the evaluated pipelines. The results indicate that better reconstruction does not consistently translate into better downstream prediction.

## Repository contents

- `Final_Experiment.ipynb`: complete experimental implementation.
- `requirements.txt`: Python dependencies.
- `Final_Report.pdf`: final IEEE conference report.
- `result/`: full-dataset experimental outputs, including configuration, split indices, numerical summaries and figures.


Keep the full-sample outputs separate from earlier pilot or subsample experiments. Exact runtimes and numerical reproducibility may depend on software versions and hardware; the notebook records software versions in its configuration.

## Generative AI disclosure

Generative AI assisted with research design, literature identification, code development, debugging and proofreading.
