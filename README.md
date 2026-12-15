# 90-Day Repeat Purchase Prediction (Group 44)

Machine Learning 2026/2027 project. Everything & Then Some wants to know, after each purchase, whether the customer will buy again within 90 days, so that it can focus its commercial actions on the customers most likely to be lost. We predict `repeat_purchase_90d` for every purchase and turn the predictions into a contact plan.

## The problem

- **Data:** 6,534 purchases from 2015 to February 2025 in `train.csv` (6,469 after dropping 65 empty rows), 986 later purchases in `test.csv`, and an optional customer table, `clientes.csv`.
- **Target:** 1 if the customer buys again within 90 days of the purchase. About 55% to 60% of the purchases repeat.
- **Metric:** the F1 of class 1 (the metric of the Kaggle competition), with the average precision (AP) as support, because the AP does not depend on a threshold and separates options that the F1 cannot.

## Approach

- **Validation:** the data are ordered in time and the target looks 90 days ahead, so every decision is made on 12 expanding temporal splits with a 90-day gap between train and validation. The purchases of 2024 to February 2025 (835) are kept apart as a final holdout, used only once to check the final model.
- **Decision rule:** options are compared fold by fold (paired); a difference within 2 standard errors is treated as inside the noise. F1 decides first and AP supports it; when both are inside the noise we keep the option that makes more sense for the data, then the simpler one.
- **Exploration:** recency and frequency are the strongest signals, with monotonic but not linear relations and long tails; many spend and count variables are near copies of each other.
- **Preprocessing:** invalid values set to missing and recovered where possible, median imputation, `log1p` for long tails, one-hot encoding with rare levels grouped, `StandardScaler`, the customer table joined by `customer_id`, and new features (for example `purchase_rate` and `discount_intensity`). Every step that learns from the data is fitted only on the train rows of each split, inside pipelines.
- **Feature selection:** a sequence of filter → RFE → L1 penalty, each variable compared with a control of the same shape (`random_noise` or a shuffled copy), keeps 12 of the 48 candidates.
- **Models:** six algorithms (logistic regression, gradient boosting, Naive Bayes, KNN, neural network and random forest), each tuned on the same splits. All are inside the noise of the logistic regression; the average of the logistic regression and the gradient boosting is the only option clearly better in AP, with the highest F1.

## Results

| | F1 (class 1) | Always predicting 1 | AP |
|---|---|---|---|
| 12 temporal validation blocks | 0.748 | 0.706 | 0.843 |
| Holdout (2024 to February 2025) | 0.792 | 0.754 | 0.864 |
| Kaggle public leaderboard | 0.807 | – | – |

**Final model:** the average of the probabilities of a logistic regression (C = 0.1, 12 selected variables) and a gradient boosting (`HistGradientBoostingClassifier`, 4 leaves, learning rate 0.03, 400 trees, 48 variables), with a decision threshold of 0.37 chosen on the validation blocks. Fitted on all of `train.csv`, it predicts a repeat for 779 of the 986 test purchases (79%).

## Open-ended section: a contact plan

- **H1, is the model worth using?** Contacting the 20% of purchases with the highest risk finds about 38% of the lost purchases, against 20% at random and 33% with a simple rule.
- **H2, who to contact?** Ranking by revenue at risk (risk × the mean value of the customer's purchases) reaches about 50% of the lost revenue with 20% of the contacts, against 26% by risk alone.
- **H3, when to contact?** Repeats are moving later; contacting at about day 35 to 40 without a new purchase avoids about 40% of the contacts that would come back anyway, without missing lost purchases.
- **H4 and H5, first purchases and discounts:** first purchases come back much less (0.33 against 0.58). A discount comes with about 6 to 10 more repeats per 100 purchases once similar purchases are compared, far from the about 45 needed to pay for it. These are associations, not causes, so we recommend an A/B test before changing the discount policy.

## Repository

```text
final_project/
    Group44_2026-12-14.ipynb       Final project notebook (the one to run)
    Group44_form_tests.ipynb       Tests left out of the final notebook (separate form)
project_by_part/                   The same project split by section, for reading only
data/raw/                          train.csv, test.csv, clientes.csv, sample_submission.csv (not in Git)
data/processed/                    submission_group44.csv, written by the notebook
requirements.txt                   Python packages
```

## How to run

Python 3.12 and pandas 3. From the root of the repository, in PowerShell:

```powershell
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Put the four CSV files in `data/raw/` and run the final notebook from start to finish. A full run takes about 30 minutes and writes the Kaggle submission to `data/processed/submission_group44.csv`. The notebooks in `project_by_part/` need the variables of the previous parts, so they are meant to be read, not run alone.

## Notes

- `test.csv` is only used to produce the final predictions; nothing is learned or chosen on it.
- Tests that did not change a decision are kept commented in the notebook, with their result. The long searches (neural network and random forest) are commented and their chosen settings are used directly.
- The data files are not in the repository.