# AI/ML Project: Context-Aware Coupon Acceptance

## Project Summary

This project analyzes in-vehicle coupon survey data to understand which driver segments are most likely to accept location-based offers. The goal is to help a marketing or mobility platform decide when a coupon is worth showing, which offer type to prioritize, and which user context signals matter most.

## Business Problem

Mobile coupons can improve conversion, but irrelevant offers create notification fatigue. A business needs a data-informed way to identify high-intent situations before sending an offer.

## Machine Learning Framing

- **Task type:** Binary classification and behavioral segmentation.
- **Target:** Coupon acceptance indicator.
- **Inputs:** Destination, weather, passenger type, time, coupon type, expiration, visit frequency, age, income, occupation, and other survey attributes.
- **Primary decision:** Decide whether a driver-context combination is likely enough to accept a coupon to justify displaying it.

## Dataset

- **Source:** UCI Machine Learning Repository, In-Vehicle Coupon Recommendation dataset.
- **Local file:** `data/coupons.csv`
- **License:** CC BY 4.0 per the UCI dataset page.
- **Important context:** Responses are survey based, so acceptance intent is not the same as verified redemption behavior.

## Proposed Workflow

1. Load the coupon survey data and remove duplicate rows.
2. Profile missing values, category distributions, and target-class balance.
3. Build exploratory segments for coupon type, time of day, passenger, expiration window, age, and visit frequency.
4. Create a simple baseline using overall acceptance rate by coupon type.
5. Train interpretable classifiers such as Logistic Regression and Decision Tree.
6. Compare with ensemble models such as Random Forest or Gradient Boosting if predictive performance is needed.
7. Report acceptance lift by segment so business users can act on the findings.

## Evaluation Plan

- Use accuracy for general performance tracking.
- Use precision when the cost of sending irrelevant offers is high.
- Use recall when missing potential acceptors is more costly.
- Compare each model against a simple coupon-type baseline.
- Validate business usefulness by measuring segment-level lift over the overall acceptance rate.

## Feature Ideas

- Coupon category.
- Time of day and expiration window.
- Passenger type and destination.
- Prior visit frequency for the coupon category.
- Age, income, marital status, and occupation.
- Weather and temperature context.

## Deliverables

- Exploratory notebook: `prompt.ipynb`
- Stakeholder summary: `README.md`
- Project card: `AI_ML_PROJECT.md`
- Recommended output: ranked coupon-context segments with estimated acceptance rates.

## Responsible Use And Limitations

- The dataset captures stated intent rather than observed purchasing behavior.
- Survey categories may encode demographic patterns that require careful fairness review before real deployment.
- Coupon decisions should avoid sensitive targeting practices and should be tested with opt-out controls.
- Any production system would need live A/B testing and monitoring for user fatigue.

## Resume Bullet

Analyzed UCI in-vehicle coupon survey data to identify high-acceptance driver segments, using exploratory statistics and interpretable ML framing to translate context signals into marketing recommendations.
