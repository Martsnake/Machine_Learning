# 90-Day Repeat Purchase Prediction (Group 44)

Machine Learning 2026/2027 project. For every purchase we predict `repeat_purchase_90d`, whether the customer buys again within 90 days, and turn the predictions into a contact plan.

## Results

| | F1 (class 1) | Always predicting 1 |
|---|---|---|
| 12 temporal validation blocks | 0.748 | 0.706 |
| Holdout (2024 to February 2025) | 0.792 | 0.754 |
| Kaggle public leaderboard | 0.807 | – |

Final model: the average of a logistic regression (C = 0.1, 12 selected variables) and a gradient boosting (`HistGradientBoostingClassifier`, 48 variables), with a decision threshold of 0.37.

## Repository

```text
data/raw/                              train.csv, test.csv, clientes.csv, sample_submission.csv (not in Git)
data/processed/                        submission_group44.csv, written by the notebook
notebooks/Group44_2026-12-14.ipynb     Final project notebook
notebooks/Group44_form_tests.ipynb     Tests that are not in the notebook (separate form)
requirements.txt                       Python packages
```

## How to run

Python 3.12. From the root of the repository, in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

Put the four CSV files in `data/raw/` and run the notebook from start to finish from the `notebooks/` folder. A full run takes about 30 minutes and writes the Kaggle submission to `data/processed/submission_group44.csv`.

## Notebook outline

- **Group Member Contribution** and **Abstract**
- **I. Identifying Business Needs:** goal, metric (F1 of class 1, with the average precision as support) and validation design
- **II. Data Exploration and Preprocessing:** exploration, data quality, preprocessing choices and new features
- **III. Binary Classification & Optimization:** feature selection, six algorithms, tuning, model averaging, threshold and holdout check
- **IV. Open-Ended Section:** a contact plan (H1 to H5: value of the model, who to contact, when to contact, first purchases and discounts)
- **V. Deployment:** the final pipeline fitted on all of train.csv and the predictions for test.csv

## Notes

- Every preprocessing and modelling decision is made on 12 expanding temporal splits with a 90-day gap; the 2024–2025 purchases are kept apart as a final holdout.
- All the steps that learn from the data (imputation, encoding, scaling, selection) are fitted only on the train rows of each split, inside pipelines.
- test.csv is only used to produce the final predictions; nothing is learned or chosen on it.
- Tests that did not change a decision are kept commented in the notebook, with their result.
- The data files are not in the repository.