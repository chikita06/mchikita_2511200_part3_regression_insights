# Residual Analysis

## Final Model
The final model used for prediction is the multiple regression model with the following predictors:

- marketing_spend
- footfall
- inventory_availability_pct
- Region_North (dummy variable)

Dependent variable:
- monthly_sales

---

## Top 5 Positive Residuals

| Rank | Residual |
|------|----------:|
| 1 | 111163.6845 |
| 2 | 101516.3154 |
| 3 | 99949.03052 |
| 4 | 99112.77654 |
| 5 | 96280.70486 |

These stores achieved much higher sales than predicted by the model. This suggests that additional business factors, such as local promotions, customer behavior, seasonal demand, or special events, influenced sales beyond the variables included in the model.

---

## Top 5 Negative Residuals

| Rank | Residual |
|------|----------:|
| 1 | -157028.2956 |
| 2 | -134476.1325 |
| 3 | -117780.4242 |
| 4 | -115006.2437 |
| 5 | -111005.2395 |

These stores recorded much lower sales than predicted by the model. Possible reasons include inventory shortages, operational issues, local competition, reduced customer demand, or other business factors that were not captured by the available predictors.

---

## Business Interpretation

Large positive residuals indicate stores where actual sales exceeded model predictions, suggesting the presence of favorable factors not included in the regression model.

Large negative residuals indicate stores where actual sales were lower than predicted, suggesting that the model may overestimate sales for some stores due to missing business variables.

Overall, the multiple regression model explains approximately **80.5%** of the variation in monthly sales (R² ≈ 0.805), making it a strong predictive model. However, some unexplained variation remains because factors such as promotions, weather, local events, customer preferences, and competitor strategies were not included in the analysis.

---