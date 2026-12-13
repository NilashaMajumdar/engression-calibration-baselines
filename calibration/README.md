# Task 1: Calibration of the spatial models

Status: not started.

The Mumbai PM10 experiment in
[engression-experiments](https://github.com/NilashaMajumdar/engression-experiments/tree/main/multivariate)
showed under-coverage of the 95% prediction intervals. This task:

- examines where the under-coverage occurs: by station, by forecast day and by pollution level, with
  PIT histograms;
- tests simple recalibration methods, such as rescaling the ensemble spread and conformal recalibration.

The saved forecasts from the chapter (`multivariate/results/forecasts/<model>/{short,long}/H<h>_seed<s>.npy`,
shape samples × days × stations) can be used as the starting point.

<!-- Fill in the sections from CONTRIBUTING.md: Setup, Contents, Environment, Reproducing, Outputs. -->
