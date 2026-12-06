# Home Credit Default Risk

Predicting which loan applicants will have payment difficulties, using the
[Kaggle "Home Credit Default Risk" competition](https://www.kaggle.com/competitions/home-credit-default-risk)
(307,511 applicants, 7 related tables).

This is the follow-up to [credit-risk-prediction](https://github.com/OlgaKoleda/credit-risk-prediction), which used
one clean table. Here most of the work is **combining tables**: summarising each applicant's earlier loans,
applications and payments into features a model can use.

## Plan

The project is done in 1-hour sessions, as part of a learning schedule
(`learning/SCHEDULE.md` in credit-risk-prediction):

| Session | Topic | In this project |
|---|---|---|
| 6 | LightGBM settings | First model on the main application table only |
| 7 | Hyperparameter tuning with Optuna | Tune LightGBM in 20 trials |
| 8 | Review | Tuned and calibrated model vs. the first one |
| 19 | SQL with DuckDB | Features from the credit bureau tables, in SQL |
| 20 | Review | Features from earlier applications; do they help? |
| 21 | Polars | The same features in Polars; speed vs. pandas and DuckDB |
| 22 | MLflow | Track model runs: main table, + bureau, + earlier applications |

## Setup

1. Download the data: see [data/README.md](data/README.md).
2. Create an environment and install the packages:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

## Project structure

```
├── data/          # Kaggle files (not committed, see data/README.md)
├── images/        # Charts saved by the notebooks
├── notebooks/     # Numbered notebooks, one or more per session
├── src/           # Reusable code (feature building, model)
├── requirements.txt
└── README.md
```
