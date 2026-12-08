# Predicting Used-Car Prices

[Русская версия](README_RU.md) · [Russian notebook](used_car_price_estimation_RU.ipynb) · [English notebook](used_car_price_estimation_EN.ipynb)

## Business objective

The project estimates used-car market prices to inform buyout offers. Model evaluation considers prediction accuracy alongside two business risks: overpayment when a price is overestimated and less attractive offers when it is underestimated. The comparison accounts for both the magnitude and direction of errors.

## Machine learning task

This is tabular regression with transaction price in RUB as the target. MAE measures absolute error, and the two pricing-risk measures account for its direction.

## Data and evaluation design

Each observation represents a vehicle with a known transaction price in rubles. Features include make, year, engine size, fuel, transmission, previous owners, service and accident history, insurance, and region. The EDA flags a mismatch between the name and original description of mileage_kmpl. Candidates use identical training and validation observations. Preprocessing takes account of the categorical handling supported by each library. The separate test is used after model selection.

## Experiments

1. **Baseline comparison.** CatBoost, LightGBM, and XGBoost are compared on MAE, RMSE, R², and the overpricing and underpricing indicators. CatBoost produced the most accurate baseline estimates.
2. **Tuning and quantile regression.** Tuning improved LightGBM and XGBoost most visibly. Quantile CatBoost with alpha 0.3 reduced large overestimates and produced more conservative offers. The final choice considers both directions of error.
3. **Interpretation and segment analysis.** SHAP describes feature contributions. Error slices by make and region identify groups where offers are less stable, complementing global importance.

## Held-out results

A tuned **CatBoostRegressor** was selected during development. The separate test set shows how accuracy and pricing-risk indicators change relative to validation.

| Metric | Validation | Held-out test |
| --- | ---: | ---: |
| MAE, RUB | 79,207 | **75,660** |
| RMSE, RUB | 98,709 | **94,724** |
| R² | 0.856 | **0.875** |
| Share of estimates more than 20% above price | 13.50% | **13.55%** |
| Modeled underpricing loss, sample total | RUB 16.75m | **RUB 19.30m** |

The underpricing total depends on sample size and composition. It describes the notebook's calculation on a specific set of transactions.

The notebooks include the saved results from the original run.

![CatBoost feature importance using SHAP](results.png)

## Interpretation

Aggregate error falls on the held-out dataset, while large overestimates remain. A buyout policy needs tolerance levels across vehicle segments and later transaction data for assessment. Source datasets are excluded.

**Tools.** CatBoost, LightGBM, XGBoost, Optuna, SHAP, and pandas.

## Project materials

- [English notebook](used_car_price_estimation_EN.ipynb)
