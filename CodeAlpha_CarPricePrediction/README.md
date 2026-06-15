# 🚗 CodeAlpha — Task 3: Car Price Prediction

## Overview
Predict used car selling prices using regression models based on brand, year, km driven, fuel type, and engine specs.

## Dataset
- **Source:** [CodeAlpha Dataset](https://www.codealpha.tech)
- **Auto-generated** into `dataset/car_data.csv` when running the notebook
- Columns: name, year, selling_price, km_driven, fuel, seller_type, transmission, owner, engine, max_power, seats

## Notebook: `car_price_prediction.ipynb`
| Section | Content |
|---------|---------|
| 1 | Library setup |
| 2 | Dataset download & loading |
| 3 | EDA (distributions, brand analysis, scatter plots) |
| 4 | Feature engineering & preprocessing pipeline |
| 5 | Multi-model comparison (Linear, Ridge, Lasso, RF, GBM, XGB) |
| 6 | Hyperparameter tuning |
| 7 | Residual & prediction analysis |
| 8 | Feature importance |
| 9 | Predict on new cars |
| 10 | Summary |

## Setup
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
jupyter notebook car_price_prediction.ipynb
```
