# Model Equations

## Dummy Variable Creation

The categorical variable **region** was converted into dummy variables for use in the regression model.

The original categories were:

- East
- North
- South
- West

The following dummy variables were created:

- Region_North
- Region_South
- Region_West

The **East** category was intentionally excluded and used as the **reference category**.

This approach avoids the **dummy variable trap**, which occurs when all categories are included simultaneously and causes perfect multicollinearity in the regression model.

Interpretation:

- Region_North = 1 if the store belongs to the North region, otherwise 0.
- Region_South = 1 if the store belongs to the South region, otherwise 0.
- Region_West = 1 if the store belongs to the West region, otherwise 0.
- East stores are represented when all three dummy variables are equal to 0.

Using East as the reference category allows the regression coefficients for the other regions to represent the difference in monthly sales compared with stores located in the East region.

## Simple Regression Model 1

### Dependent Variable
- monthly_sales

### Independent Variable
- marketing_spend

### Regression Equation

monthly_sales = 560777.3 + (2.129575 × marketing_spend)

### Coefficient Interpretation

- **Intercept (560777.3):** Estimated monthly sales when marketing spend is zero.
- **marketing_spend (2.129575):** Every one-unit increase in marketing spend is associated with an average increase of about 2.13 units in monthly sales.

---

## Simple Regression Model 2

### Dependent Variable
- monthly_sales

### Independent Variable
- footfall

### Regression Equation

monthly_sales = 446410.6 + (35.67803 × footfall)

### Coefficient Interpretation

- **Intercept (446410.6):** Estimated monthly sales when footfall is zero.
- **footfall (35.67803):** Every additional customer visiting the store is associated with an average increase of about 35.68 units in monthly sales.

---

## Multiple Regression Model

### Dependent Variable
- monthly_sales

### Independent Variables

- marketing_spend
- footfall
- inventory_availability_pct
- Region_North (dummy variable)

### Regression Equation

monthly_sales =
135425.9204
+ (1.17669452 × marketing_spend)
+ (33.66128796 × footfall)
+ (2924.489431 × inventory_availability_pct)
- (1027.687346 × Region_North)

---

## Coefficient Interpretation

### Intercept
Represents the estimated monthly sales when all predictor variables are zero.

### marketing_spend
Keeping all other variables constant, increasing marketing spend is associated with an increase in monthly sales.

### footfall
Stores with higher customer footfall generally achieve higher monthly sales.

### inventory_availability_pct
Higher inventory availability is associated with increased monthly sales because products are available when customers want to purchase them.

### Region_North (Dummy Variable)
The coefficient compares stores located in the North region with the reference category. In this model, the variable is not statistically significant, indicating that being located in the North region does not have a meaningful impact on monthly sales after accounting for the other predictors.

---

## Dummy Variable Explanation

The categorical variable **region** was converted into dummy variables.

Created dummy variables:
- Region_North
- Region_South
- Region_West

The **East** region was excluded to avoid the Dummy Variable Trap (perfect multicollinearity).

---

## Reference Category

The reference category is:

**East**

All dummy variable coefficients are interpreted relative to stores located in the East region.

---

## Final Model Selected

The Multiple Regression model was selected as the final model.

---

## Reason for Selecting the Final Model

The multiple regression model provides the best overall prediction performance with an R² value of approximately **0.805**, meaning it explains about **80.5%** of the variation in monthly sales.

Unlike the simple regression models, it considers multiple business factors simultaneously, including marketing spend, customer footfall, inventory availability, and regional effects. This makes it more useful for business decision-making because sales are influenced by several factors rather than a single variable.

Although the Region_North dummy variable was not statistically significant, the overall model provides a much stronger prediction than either simple regression model and is therefore selected as the final model.