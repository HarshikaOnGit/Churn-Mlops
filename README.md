# churn-mlops

Customer churn prediction for TelcoNova: the reference project of the MLOps course.
It turns Kevin's exploratory notebook into a reproducible Python package.

## Project layout

- `src/churn/` - the package: data simulator, config, features, prepare, train
- `params.yaml` - every tunable value of the pipeline (seed, test size, model)
- `notebooks/` - the original notebook, kept for history, not run
- `tests/` - unit tests

## Quick start

Requires [uv](https://docs.astral.sh/uv/) and Python 3.12 (installed by uv).

Linux / macOS:

    make install
    make data
    make train

Windows (PowerShell):

    uv sync
    uv run python -m churn.data --n 5000 --seed 42 --out data/raw/customers.csv
    uv run python -m churn.prepare
    uv run python -m churn.train

Expected result: `roc_auc=0.8428 accuracy=0.7940 (baseline 0.7270)`,
identical on every run.

## Change the model

Edit `params.yaml` (for example `train.model` or `max_depth`), never the code,
then run the training again.
