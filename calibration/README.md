# Task 1: Calibration of the spatial models

**Status: in progress.** A draft report, *Calibration and Recalibration of Spatiotemporal Engression
Models: Probabilistic PM10 forecasting in Mumbai*, is complete (December 2026). It has not yet been
reviewed. The notebooks and outputs behind it still need to be added to this folder.

The Mumbai PM10 experiment in
[engression-experiments](https://github.com/NilashaMajumdar/engression-experiments/tree/main/multivariate)
showed under-coverage of the 95% prediction intervals of MVEN, STEN and GCEN at the 30- and 90-day
horizons. This task diagnoses where, when and why it occurs, and tests two recalibration methods.
The models and forecasts of the chapter are used unchanged.

## Done (draft report)

- **Diagnosis** with coverage tables and PIT histograms by station, by forecast day and by predicted
  pollution level.
  - The under-coverage is mainly directional: MVEN and STEN under-predict, and GCEN over-predicts at
    the 90-day horizon. It is concentrated in the weeks when PM10 rises sharply after the forecast
    origin, it differs between stations, and it is not concentrated at high predicted levels.
  - At the 90-day horizon, the monsoon validation period differs strongly from the post-monsoon test
    period, which also affects the tuning.
- **Recalibration 1: ensemble spread rescaling.** One factor per model, horizon and seed, chosen to
  minimise validation CRPS. It improves coverage and CRPS in every case but cannot fix the location of
  the forecasts.
- **Recalibration 2: multi-quantile conformal recalibration.** One correction per quantile level,
  estimated from validation residuals. It is the more effective method overall (best CRPS in five of
  six model–horizon combinations). At 90 days it makes MVEN worse, because the corrections learned in
  the monsoon do not transfer to the post-monsoon period.

## To do

- [ ] Add the notebooks, outputs (tables, figures, metrics) and the report to this folder
- [ ] Document them following [CONTRIBUTING.md](../CONTRIBUTING.md): setup, contents, environment,
      how to rerun, outputs
- [ ] Review of the draft report
- [ ] Possible next steps named in the report: seasonally representative calibration data, adaptive
      conformal inference, station- and lead-time-specific corrections, level-dependent corrections,
      and evaluation over several test origins

## Starting point

The chapter's saved forecasts are in engression-experiments:
`multivariate/results/forecasts/<model>/{short,long}/H<h>_seed<s>.npy`, with shape
samples × days × stations.
