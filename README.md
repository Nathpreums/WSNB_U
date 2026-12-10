# WSNB-U: Multivariate Uplift Estimation Through Local Treatment Similarities

This repository contains the implementation and experiments associated with the paper submitted to IDA 2027.

WSNB-U combines univariate uplift estimates based on local treatment similarities through a weighted selective naive Bayes model.

## Contents

- WSNB-U and WSNB-U without treatment grouping.
- MUBU-E criterion and optimization.
- Baselines: ATE, S-Learner, T-Learner and X-Learner (LR, NB, XGB for each).
- Synthetic experiments.
- Experiments on public datasets.
- Feature weight analysis.
- Industrial dataset experiment.

## Requirements

```bash
pip install numpy pandas scipy scikit-learn xgboost matplotlib tqdm nbformat
```

## Experiments

Open `WSNB_U_IDA_Experiments.ipynb` and enable the desired experiments in the configuration section.

The notebook includes model training, evaluation metrics, confidence intervals and figure generation.

## Data

Synthetic datasets are generated directly in the notebook. Public datasets must be placed in the `data/` directory.

The industrial dataset is confidential and cannot be publicly distributed.

## Results

Experimental results and figures are saved in the `results_wsnb_ida/` directory.
