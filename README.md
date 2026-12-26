# Explainable phishing website detection

Two machine learning models that sort websites into **legitimate** or **phishing/suspicious**, and show which features drove each decision.

This started as a university machine learning assignment. This version adds extra checks on how far the results can be trusted.

## Results

Tested on 271 websites that were not used for training or for choosing settings:

| Model | Accuracy | F1 | ROC-AUC | Phishing/suspicious sites missed | False alarms |
|---|---|---|---|---|---|
| Decision Tree | 90.4% | 0.918 | 0.963 | 15 of 161 | 11 of 110 |
| Random Forest | 90.4% | 0.917 | 0.970 | 17 of 161 | 9 of 110 |

Always guessing the larger class would score 59.4%. The two models perform about the same on this test set.

![Confusion matrices](figures/confusion_matrices.png)

## What drives the predictions

`SFH` (server form handler: where a page sends the data typed into its forms) matters most in both models. The two explanation methods rank the features in a very similar order (Spearman correlation 0.967).

![SHAP summary](figures/shap_beeswarm.png)

## Can the score be trusted?

629 of the 1,353 rows are exact duplicates, and 65% of test rows have the same feature values as a training row. That could make the scores look too good, so I checked in two ways:

| Check | Decision Tree | Random Forest |
|---|---|---|
| Accuracy on the 95 test rows with feature values not seen in training | 85.3% | 84.2% |
| Cross-validation accuracy, normal split | 89.0% | 90.3% |
| Cross-validation accuracy, identical rows kept together | 88.3% | 89.4% |

Keeping identical rows together lowers accuracy by about one point. Accuracy on unfamiliar websites is lower, at around 84-85%, but that is measured on only 95 rows.

## Limits

- **It cannot check a live website or an email.** It needs nine features that have already been worked out for each site.
- **The feature codes are unclear.** UCI describes `1` as legitimate and `-1` as phishing, but seven of the nine features show the opposite pattern. For example, 84% of sites with `SFH = 1` are labelled phishing. The scores are not affected, but this must be resolved before new websites can be encoded.
- **It misses some phishing.** Both models missed 15 of the 139 sites labelled phishing in the test set, so neither should be used as the only protection.
- **The data is small and old.** It has 1,353 websites and dates from 2014. Phishing has changed since then.
- **"Suspicious" sites are counted as phishing.** There are 103 of them, and a different choice would change the results.
- **The Decision Tree is not easy to read in full.** The best settings gave 10 levels and 66 leaves.

## How it works

1. Load the data and check for missing values, duplicates and odd feature codes.
2. Split it 80/20 into training and test sets.
3. Choose settings with 5-fold cross-validation on the training set only.
4. Measure both models on the test set.
5. Re-check the scores with repeated rows handled separately.
6. Explain the Decision Tree with its rules, and the Random Forest with SHAP.

## Run it

Made with Python 3.14. From this folder:

```
pip install -r requirements.txt
jupyter notebook phishing_website_detection.ipynb
```

Then choose **Run > Run All Cells**. Charts are saved in `figures/` and tables in `results/`.

## Data

Abdelhamid, N. (2014). *Website Phishing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data file is unchanged.

## Use of AI

AI tools helped write and review the code and this README.
