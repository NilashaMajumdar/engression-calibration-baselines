# Documenting work in this repository

The aim is that anyone in the group can rerun every result here without help. Each task folder needs
a README with the sections below. The READMEs in
[engression-experiments](https://github.com/NilashaMajumdar/engression-experiments) (for example
`multivariate/README.md`) are good examples to follow.

## README sections for each task

1. **Purpose**: what the task investigates, in two or three sentences.
2. **Setup**: data, splits (with dates), horizons, models, and the main settings (lookback, epochs,
   seeds, number of samples, metrics). A table of splits is the clearest way.
3. **Contents**: the folder layout, with one line per notebook or folder saying what it produces.
4. **Environment**: where it ran (Kaggle, GPU or CPU), the Python version and a `requirements-<task>.txt`
   file with pinned versions (`package==x.y.z`).
5. **Reproducing**: numbered steps. Say which notebook to run, in which order, which files to attach
   as inputs, which settings to change, and roughly how long each step takes.
6. **Outputs**: where the tables, figures and metrics are saved, and which ones go into the chapter.

## Conventions

- File names: lower case with hyphens, e.g. `calibration-pit.ipynb`. Use the same model names as
  engression-experiments (`entransformer`, `entcn`, …).
- Notebooks: keep the settings in one cell at the top. Save the package versions and settings to a
  `run_info.json` with the outputs.
- Results: put tables (CSV, and LaTeX if used in the chapter), figures (PNG and PDF) and metrics in
  `results/` inside the task folder.
- Large files: do not commit ZIP archives or Kaggle output folders. Commit only the files the README
  refers to.
- Changes go through a pull request into `main`.
