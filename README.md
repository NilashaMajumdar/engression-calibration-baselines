# Engression: calibration and simple baselines

Follow-up work on the engression book chapter. The chapter's experiments (code, tuning studies,
results and data) are in
[engression-experiments](https://github.com/NilashaMajumdar/engression-experiments).
This repository holds the two follow-up tasks that build on them.

## Tasks

| | Task | Folder | Status |
| --- | --- | --- | --- |
| 1 | Calibration of the spatial models (Mumbai PM10) | [`calibration/`](calibration/) | 	In progress: draft report done (diagnosis and two recalibration methods); code and review pending |
| 2 | Comparison with simple baselines (malaria, dengue, Mumbai) | [`baselines/`](baselines/) | Not started |

### 1. Calibration of the spatial models

The Mumbai PM10 experiment showed under-coverage of the 95% prediction intervals. This task:

- examines where the under-coverage occurs: by station, by forecast day and by pollution level, with PIT histograms;
- tests simple recalibration methods, such as rescaling the ensemble spread and conformal recalibration.

### 2. Comparison with simple baselines

This task:

- prepares short-lag, one-step-ahead versions of the malaria, dengue and Mumbai datasets, with fixed
  train/validation/test splits;
- compares engression with simple, interpretable baselines such as linear quantile regression, to show
  how much the deep models gain over simple ones.

## Repository layout

```
calibration/   Task 1: notebooks, outputs and README
baselines/     Task 2: notebooks, outputs and README
```

Each task folder has its own README with the setup, environment and steps to rerun it.
New work should be documented in the same way; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Data

The data are the same as in the chapter and are in
[`engression-experiments/data/`](https://github.com/NilashaMajumdar/engression-experiments/tree/main/data):

- Venezuela dengue and malaria, weekly cases ([Epicasting](https://github.com/mad-stat/Epicasting))
- Mumbai PM10, daily, 17 stations ([GraphSVR](https://github.com/ctanujit/GraphSVR/tree/main/Data))

## Environment

The chapter experiments ran on Kaggle (Tesla T4 GPU, Python 3.13). The univariate and multivariate
parts need different Darts versions; see the requirements files in engression-experiments. Each task
here lists its own requirements in its folder.
