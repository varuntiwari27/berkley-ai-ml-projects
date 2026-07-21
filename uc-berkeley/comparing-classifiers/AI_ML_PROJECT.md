# AI/ML Project: Bank Marketing Propensity Modeling

## Project Summary

This project compares supervised classification models for predicting whether a banking customer will subscribe to a marketed product. The goal is to improve campaign targeting while keeping the model understandable enough for business stakeholders.

## Business Problem

Phone-based marketing campaigns are expensive and can frustrate customers when outreach is poorly targeted. A bank needs a model that helps prioritize likely subscribers while respecting campaign constraints, customer experience, and compliance expectations.

## Machine Learning Framing

- **Task type:** Binary classification.
- **Target:** Customer subscription outcome, `yes` or `no`.
- **Inputs:** Demographic attributes, financial context, prior contact information, campaign timing, and historical campaign results.
- **Primary decision:** Rank or classify customers by subscription propensity before campaign outreach.

## Dataset

- **Source:** UCI Machine Learning Repository, Bank Marketing dataset.
- **Local files:** `data/bank-additional.csv`, `data/bank-additional-full.csv`, and `data/bank-additional-names.txt`
- **License:** CC BY 4.0 per the UCI dataset page.
- **Important context:** The campaigns occurred from 2008 to 2010, so model behavior may not reflect current banking products, regulations, or customer expectations.

## Proposed Workflow

1. Load the bank marketing data and inspect target-class imbalance.
2. Separate categorical and numerical columns.
3. One-hot encode categorical fields and scale numerical fields where appropriate.
4. Train a simple baseline model.
5. Compare KNN, Logistic Regression, Decision Tree, and SVM models.
6. Tune hyperparameters with cross-validation.
7. Select a model based on recall, precision, F1, runtime, and interpretability.
8. Convert model results into campaign targeting recommendations.

## Evaluation Plan

- Use F1 to balance precision and recall for the subscriber class.
- Use recall when missed subscribers are the larger business concern.
- Use precision when unnecessary outreach is costly or reputationally risky.
- Use confusion matrices to explain tradeoffs to non-technical stakeholders.
- Compare runtime and interpretability, not just predictive metrics.

## Feature Ideas

- Contact month and day of week.
- Campaign contact count.
- Previous campaign outcome.
- Customer job, education, marital status, and housing/loan status.
- Economic indicators included in the dataset.
- Contact duration can be useful analytically, but should be handled carefully because it may not be available before a call is placed.

## Deliverables

- Model comparison notebook: `prompt_III.ipynb`
- Stakeholder summary: `README.md`
- Project card: `AI_ML_PROJECT.md`
- Recommended output: model recommendation with campaign targeting tradeoffs.

## Responsible Use And Limitations

- Banking outreach models need compliance, privacy, and fairness review before real use.
- Historical campaign data may encode outdated customer behavior.
- Accuracy alone is not enough because the positive class is relatively rare.
- A production model should include threshold tuning, monitoring, and a clear policy for customer contact frequency.

## Resume Bullet

Compared KNN, Logistic Regression, Decision Tree, and SVM classifiers on UCI bank marketing data, emphasizing F1, recall, interpretability, and campaign-operational tradeoffs for subscription propensity modeling.
