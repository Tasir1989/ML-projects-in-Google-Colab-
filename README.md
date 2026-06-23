# E-Commerce Sales Prediction using Linear Regression

## Overview
This project uses Linear Regression to predict E-Commerce Sales based on Marketing Spend.

## Tools Used
- Python
- Pandas
- Scikit-Learn
- Matplotlib
- Google Colab

## Dataset
The dataset contains:
- Marketing_Spend
- Website_Visitors
- Orders
- Sales_Amount

## Model

```python
from sklearn import linear_model

LR = linear_model.LinearRegression()
LR.fit(df[["Marketing_Spend"]], df.Sales_Amount)
```

## Prediction

```python
LR.predict([[5000]])
```

## Result
The model predicts sales revenue based on marketing expenditure and shows a positive relationship between marketing spend and sales.

## Author
Tasir Ahmad
