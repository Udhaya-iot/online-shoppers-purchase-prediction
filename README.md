# Online Shoppers Purchasing Intention Prediction

## Problem
Many people visit shopping websites, but only a few buy. This project predicts
whether a browsing session will end in a purchase (`Revenue`), which can help
a shop improve its website and marketing. It is a supervised classification task.

## Dataset
[UCI Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

File used: `online_shoppers_intention.csv` (12,330 rows, 18 columns)

## Data preparation
- No missing values were found.
- Removed 125 duplicate rows, leaving 12,205. This was a judgement call, as there is no visitor ID.
- Kept outliers, as they appear to reflect real browsing behaviour.
- One-hot encoded categorical columns and scaled numerical columns.
- Split the data 80/20 with stratification (9,764 training and 2,441 test rows).
- Preprocessing was fitted on training data only, to avoid leakage.

## EDA insights
- Only about 15.6% of sessions ended in a purchase (class imbalance).
- Buyers viewed more product pages on average (48 vs 29) and had lower exit rates.
- November had the highest purchase rate and February the lowest.
- New visitors bought more often than returning visitors.
- `PageValues` had the strongest correlation with purchase (0.49).

## Model comparison (5-fold cross-validation)
Class weights were balanced to handle the imbalance.

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.507 | 0.760 | 0.608 | 0.899 | 0.647 |
| Decision Tree | 0.505 | 0.828 | 0.627 | 0.901 | 0.667 |
| Random Forest | 0.593 | 0.779 | 0.673 | 0.927 | 0.724 |
