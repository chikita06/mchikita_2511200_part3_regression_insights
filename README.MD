# Part 3: Regression Insights

## Business Problem Summary

The objective of this project is to identify the business factors that influence monthly sales across retail stores using linear regression analysis. The analysis helps determine which variables have the strongest relationship with sales and provides business recommendations based on statistical evidence.

---

# Dataset Description

- Dataset Name: business_regression_data.xlsx
- Total Records: 320
- Total Variables: 14

The dataset contains information about store performance, marketing activities, customer traffic, inventory levels, customer ratings, and regional information.

---

# Dependent and Independent Variables

## Dependent Variable

- monthly_sales

## Independent Variables Considered

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- holiday_flag
- customer_rating
- region
- store_type

---

# Regression Approach

Three regression models were developed.

## Simple Regression Model 1

Dependent Variable:
- monthly_sales

Independent Variable:
- marketing_spend

Results:
- R² = 0.167
- Marketing spend is statistically significant.
- Marketing spend alone explains about 17% of the variation in monthly sales.

---

## Simple Regression Model 2

Dependent Variable:
- monthly_sales

Independent Variable:
- footfall

Results:
- R² = 0.736
- Footfall is statistically significant.
- Footfall alone explains approximately 73.6% of the variation in monthly sales.

---

## Multiple Regression Model

Dependent Variable:
- monthly_sales

Independent Variables:
- marketing_spend
- footfall
- inventory_availability_pct
- Region_North (Dummy Variable)

Results:
- R² = 0.805
- Adjusted R² = 0.802

The multiple regression model provides the highest predictive performance and explains approximately 80.5% of the variation in monthly sales.

---

# Dummy Variable Approach

The categorical variable **Region** was converted into dummy variables.

Dummy variable created:

- Region_North

Reference Category:

- East

To avoid the dummy variable trap, only one dummy variable (Region_North) was included in the regression model while East was treated as the baseline category.

---

# Model Comparison Summary

| Model | Independent Variables | R² | Conclusion |
|------|------------------------|------|------------|
| Simple Model 1 | marketing_spend | 0.167 | Weak predictor |
| Simple Model 2 | footfall | 0.736 | Strong predictor |
| Multiple Regression | marketing_spend, footfall, inventory_availability_pct, Region_North | 0.805 | Best performing model |

The multiple regression model provides the highest explanatory power and is selected as the final model.

---

# Final Model Selected

The Multiple Regression Model was selected because:

- Highest R² value (0.805)
- Uses multiple important business variables
- Produces better predictions than either simple regression model
- Provides stronger business insights for decision-making

---

# Business Recommendation

Based on the regression analysis:

- Increase customer footfall through promotions and customer engagement activities.
- Continue investing in marketing because it has a positive effect on sales.
- Maintain high inventory availability to prevent lost sales.
- Do not make business decisions based solely on Region_North because it was not statistically significant.

---

# Assumptions and Limitations

Assumptions:

- Linear relationship exists between predictors and monthly sales.
- Observations are independent.
- Residual errors are randomly distributed.
- Predictor variables have limited multicollinearity.

Limitations:

- Regression identifies association rather than causation.
- Some business factors affecting sales may not be included in the dataset.
- Region_North was not statistically significant in the final model.

---

# Screenshots Included

The repository includes the following screenshots:

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png

---

# Repository Structure

```
part3_regression_insights/
│
├── data/
│   └── business_regression_data.xlsx
│
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
│
├── outputs/
│   ├── regression_summary.xlsx
│   ├── model_equations.md
│   └── final_recommendation.md
│
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
│
└── README.md
```