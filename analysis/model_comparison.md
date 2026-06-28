# Model Comparison

## Overview

Three regression models were developed to predict **monthly_sales**:

1. Simple Regression Model 1 (Marketing Spend)
2. Simple Regression Model 2 (Footfall)
3. Multiple Regression Model

---

## Model Comparison

| Model | Dependent Variable | Independent Variables | R² | Significant Variables | Business Usefulness | Limitations |
|------|--------------------|-----------------------|------|----------------------|--------------------|-------------|
| Simple Regression - Marketing | monthly_sales | marketing_spend | 0.167 | marketing_spend | Marketing spend has a positive relationship with sales but explains only a small portion of sales variation. | Low explanatory power because many important factors are not included. |
| Simple Regression - Footfall | monthly_sales | footfall | 0.736 | footfall | Footfall is a strong predictor of monthly sales and can support store performance analysis. | Does not account for marketing, inventory, or regional differences. |
| Multiple Regression | monthly_sales | marketing_spend, footfall, inventory_availability_pct, Region_North | 0.805 | marketing_spend, footfall, inventory_availability_pct | Provides the best prediction accuracy by combining multiple business factors. | Region_North is not statistically significant. Regression shows association rather than causation. |

---

## Comparison

### Model Names

- Simple Regression - Marketing
- Simple Regression - Footfall
- Multiple Regression

---

### Variables Used

**Dependent Variable**

- monthly_sales

**Independent Variables**

Simple Regression (Marketing)

- marketing_spend

Simple Regression (Footfall)

- footfall

Multiple Regression

- marketing_spend
- footfall
- inventory_availability_pct
- Region_North

---

### R-Squared Comparison

| Model | R² |
|------|------|
| Marketing | 0.167 |
| Footfall | 0.736 |
| Multiple Regression | 0.805 |

The multiple regression model explains approximately **80.5%** of the variation in monthly sales, making it the strongest predictive model.

---

### Significant Variables

The following variables have statistically significant p-values (less than 0.05):

- marketing_spend
- footfall
- inventory_availability_pct

Region_North has a p-value greater than 0.05 and is therefore not statistically significant.

---

### Business Usefulness

The multiple regression model is the most useful model for business decision-making because it considers several important factors simultaneously.

Among all predictors, footfall has the strongest influence on monthly sales, followed by inventory availability and marketing spend.

---

### Limitations

- Regression identifies association, not causation.
- Some important business variables may not be included.
- Region_North was not statistically significant in the final model.