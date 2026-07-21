
# What Drives the Price of a Used Car?

This project explores a dataset of over 400,000 used car listings to understand the key factors that influence a car's selling price. Using Python and machine learning, we identify price drivers and build predictive models to help used car dealers make better inventory and pricing decisions.

---

## Dataset Source

The notebook identifies the data as a Kaggle used-car listings dataset. The original dataset contained roughly 3 million records; this repository uses the course-provided 426K-row subset at `data/vehicles.csv` for reproducible analysis.

- **Source:** [Kaggle Used Cars Dataset by Austin Reese](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data/data)
- **Original collection:** Craigslist vehicle listings
- **License:** CC0: Public Domain

---

## My Approach

- Treated price as the target variable and built the workflow around dealer-facing interpretability: which listing attributes appear to move price most.
- Cleaned noisy marketplace data by filtering implausible prices, handling missing values, and engineering vehicle age from model year.
- Compared regularized linear models with tree-based regressors to balance explainability against predictive performance.
- Framed the final output as inventory and pricing guidance rather than only a model-score exercise.

---

## Summary of Findings

- **Top Price Drivers**: Age, mileage, manufacturer (e.g., Toyota), vehicle type (e.g., pickup), condition, and transmission type.
- **Best Performing Model**: Gradient Boosting Regressor with R Square = 0.85
- **Key Recommendation**: Dealers should focus on low-mileage, newer vehicles from high-retention brands and price vehicles based on multiple features, not just make/model.

---

## Models Used

- Linear Regression
- Ridge and Lasso Regression (with hyperparameter tuning)
- Random Forest Regressor
- Gradient Boosting Regressor (GridSearchCV used for tuning)

---

## Limitations

- Craigslist listings can include errors, duplicates, missing fields, and non-standard seller descriptions.
- Asking price is not the same as final sale price, so the model estimates listing behavior rather than transaction value.
- Location, timing, and market conditions can change quickly; results should be refreshed before using the analysis for current pricing decisions.
- The strongest model may not explain every individual listing well, especially for rare manufacturers, custom vehicles, or outlier mileage/condition combinations.

---

## How to Use

1. Clone the repository or download the notebook.
2. Ensure you have `pandas`, `numpy`, `scikit-learn`, `matplotlib`, and `seaborn` installed.
3. Run the notebook top to bottom to reproduce results.
4. Review the final section for actionable business recommendations.

---

## Notebook Link

[Open the notebook](prompt_II.ipynb)

---

## Attribution and Provenance

- This analysis is maintained in this repository by **varuntiwari27**.
- Dataset credit remains with Kaggle and the original data publisher.
- Course prompt text and assignment framing are retained as coursework context where present in the notebook.
