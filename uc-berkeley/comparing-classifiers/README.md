# Assignment 17.1: Comparing Classification Models for Bank Marketing

## Overview
This project compares the performance of four supervised machine learning classifiers:

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree
- Support Vector Machine (SVM)

The goal is to evaluate how effectively each model predicts whether a customer will subscribe to a bank product based on historical marketing campaign data. The analysis focuses on model performance, interpretability, and suitability for real-world business decision-making.

This work was completed as part of **Required Assignment 17.1: Comparing Classifiers**.

---

## Business Problem
A Portuguese banking institution conducted multiple telephone-based marketing campaigns to promote financial products. These campaigns are costly and time-sensitive, so the bank wants to improve targeting efficiency.

**Objective:**  
Predict whether a customer will subscribe to a bank product (`yes` or `no`) based on demographic, financial, and campaign-related features.

Accurate predictions can help:
- Reduce unnecessary outreach
- Increase conversion rates
- Optimize future marketing strategies

---

## Data Source
The dataset is sourced from the **UC Irvine Machine Learning Repository** and contains results from multiple direct marketing campaigns conducted via phone calls.

- Origin: Portuguese banking institution
- Target variable: `y` (subscription outcome)
- Feature types: Categorical and continuous variables related to customer profile and campaign history

Dataset link (as referenced in the assignment):  
https://archive.ics.uci.edu/dataset/222/bank+marketing

- **Citation / DOI:** Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- **License:** CC BY 4.0

The included `data/bank-additional-names.txt` file contains the dataset citation request and source details; keep that file with the dataset when redistributing or presenting this work.

---

## My Approach

- Preserved the assignment framing but made the modeling comparison explicit: baseline behavior, tuned performance, runtime, and interpretability.
- Encoded categorical features and scaled numerical features before comparing KNN, Logistic Regression, Decision Tree, and SVM models.
- Used recall and F1 alongside accuracy because the positive class is the business outcome of interest and the dataset is imbalanced.
- Favored Logistic Regression in the final recommendation because it gives a practical balance of speed, interpretability, and performance.

---

## Project Structure
```
├── README.md
├── prompt_III.ipynb
└── data/
    ├── bank-additional.csv
    ├── bank-additional-full.csv
    └── bank-additional-names.txt
```

- `README.md`: Project summary and findings
- `prompt_III.ipynb`: Jupyter Notebook containing data preparation, modeling, evaluation, and analysis
- `data/`: Folder containing the dataset

---

## Methodology

### 1. Data Preparation
- Loaded and inspected the dataset
- Handled categorical variables using appropriate encoding techniques
- Scaled numerical features where required
- Split data into training and testing sets

### 2. Exploratory Data Analysis
- Analyzed distributions of key features
- Examined relationships between predictors and the target variable
- Identified class imbalance in the response variable

### 3. Modeling
The following models were trained and evaluated:

- **K-Nearest Neighbors (KNN)**
- **Logistic Regression**
- **Decision Tree**
- **Support Vector Machine (SVM)**

Each model was evaluated using:
- Cross-validation
- Hyperparameter tuning (GridSearch where applicable)
- Performance metrics aligned with the business goal

---

## Evaluation Metrics
Because the dataset is imbalanced and the business goal prioritizes identifying potential subscribers, the following metrics were emphasized:

- Accuracy
- Precision
- Recall
- F1-score

**Recall** was especially important to minimize missed opportunities for successful subscriptions.

---

## Results Summary
- **Logistic Regression** provided strong baseline performance with good interpretability and balanced recall.
- **Decision Trees** captured non-linear patterns but showed signs of overfitting.
- **KNN** was sensitive to feature scaling and computationally less efficient.
- **SVM** achieved competitive accuracy but required more tuning and offered limited interpretability.

Overall, **Logistic Regression** delivered the best balance between performance, speed, and interpretability for this business use case.

---

## Key Findings
- Customer subscription behavior is influenced by both demographic and campaign-specific factors.
- Simpler models can perform comparably to more complex ones when properly tuned.
- Model interpretability is crucial for business adoption in marketing contexts.

---

## Recommendations
- Use **Logistic Regression** as the primary model for deployment due to its transparency and reliable performance.
- Incorporate recall-focused evaluation when optimizing future models.
- Explore ensemble methods (e.g., Random Forest, Gradient Boosting) as a next step.
- Collect additional behavioral and temporal features to further improve predictions.

---

## Limitations

- The dataset is historical marketing data from 2008-2010, so campaign behavior may not reflect current customer behavior or regulations.
- Class imbalance means accuracy alone can overstate model usefulness; threshold tuning and calibration would be needed before deployment.
- The analysis compares standard supervised models but does not fully optimize feature selection, class weighting, or cost-sensitive decision rules.
- Business deployment would require monitoring drift, customer-contact policies, and fairness/privacy considerations.

---

## Next Steps
- Address class imbalance using resampling techniques
- Test ensemble and boosting models
- Integrate model predictions into marketing campaign workflows
- Monitor model performance over time with new campaign data

---

## Notebook Link
[Open the notebook](prompt_III.ipynb)

`prompt_III.ipynb`

---

## Attribution and Provenance

- This analysis is maintained in this repository by **varuntiwari27**.
- Dataset credit remains with the UC Irvine Machine Learning Repository and the original Bank Marketing dataset authors.
- Course prompt text and assignment framing are retained as coursework context where present in the notebook.
