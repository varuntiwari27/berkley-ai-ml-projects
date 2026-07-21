# AI/ML Project: Used Car Price Intelligence

## Project Summary

This project uses used-car listing data to estimate vehicle prices and explain which attributes drive price differences. The goal is to help dealers make better inventory, pricing, and acquisition decisions from noisy marketplace data.

## Business Problem

Used-car dealers need to price vehicles competitively while protecting margin. Manual pricing can miss interactions between mileage, age, manufacturer, condition, location, and vehicle type. A data-driven model can support pricing decisions and highlight which vehicles deserve closer review.

## Machine Learning Framing

- **Task type:** Supervised regression.
- **Target:** Vehicle listing price.
- **Inputs:** Year, mileage, manufacturer, model, condition, fuel type, title status, transmission, drive type, vehicle type, paint color, and location features where available.
- **Primary decision:** Estimate a reasonable listing price and identify the features most associated with higher or lower prices.

## Dataset

- **Source:** Kaggle Used Cars Dataset by Austin Reese, based on Craigslist vehicle listings.
- **Local file:** `data/vehicles.csv`
- **License:** CC0: Public Domain per the Kaggle dataset page.
- **Important context:** Listing price is not confirmed sale price, so the model estimates asking-price behavior.

## Proposed Workflow

1. Load the vehicle listing data and profile missingness, duplicates, and outliers.
2. Remove implausible prices, unrealistic odometer values, and unusable rows.
3. Engineer vehicle age from model year.
4. Encode categorical fields and scale numeric fields where needed.
5. Establish a baseline with median price or simple linear regression.
6. Train regularized linear models for explainability.
7. Train tree-based models such as Random Forest and Gradient Boosting for stronger predictive performance.
8. Translate model findings into pricing and inventory recommendations.

## Evaluation Plan

- Use MAE to describe typical pricing error in dollars.
- Use RMSE to penalize large mistakes.
- Use R squared to explain overall variance captured by the model.
- Review residuals by manufacturer, condition, and vehicle type to identify weak spots.
- Compare model performance against a simple baseline such as median price by year and manufacturer.

## Feature Ideas

- Vehicle age.
- Odometer mileage.
- Manufacturer and model.
- Condition and title status.
- Fuel type, transmission, drive, and vehicle type.
- Region/state, if location is reliable.
- Interaction signals such as age by mileage or manufacturer by vehicle type.

## Deliverables

- Modeling notebook: `prompt_II.ipynb`
- Stakeholder summary: `README.md`
- Project card: `AI_ML_PROJECT.md`
- Recommended output: pricing guidance with top price drivers and model-error caveats.

## Responsible Use And Limitations

- Craigslist listing data can contain duplicates, typos, missing values, and inflated or unrealistic asking prices.
- The model should support human pricing review rather than automatically setting final sale prices.
- Local market conditions change over time, so the model should be refreshed with current data.
- Any operational use should monitor pricing errors by region, vehicle segment, and price range.

## Resume Bullet

Built a used-car price modeling workflow on a 426K-row marketplace dataset, combining data cleaning, regression modeling, and feature-importance analysis to produce dealer-facing pricing recommendations.
