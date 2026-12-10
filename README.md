# Pharmaceutical Demand Forecasting & Inventory Risk Dashboard

## Project Overview
This project applies Machine Learning and data analytics to pharmaceutical demand forecasting and inventory risk analysis. It uses historical pharmaceutical sales data to predict future demand and simulate inventory management scenarios.

The objective is to demonstrate how predictive analytics can support better stock planning and help identify potential shortages.

## Objectives
- Explore and analyse historical pharmaceutical sales data.
- Develop a Machine Learning model to forecast pharmaceutical demand.
- Generate a 30-day demand forecast.
- Simulate inventory replenishment strategies and supplier lead times.
- Visualise demand forecasts and inventory risks through a dashboard.

## Tools & Technologies
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Machine Learning
- Data Visualisation

## Dataset
The project uses the `salesdaily.csv` dataset obtained from Kaggle.

The dataset contains historical sales information for different pharmaceutical categories. Sales are used as a proxy for demand; the data does not represent actual hospital inventory or consumption records.

The analysis focuses on medicine category **N02BE**.

## Methodology
1. Data understanding and exploratory data analysis.
2. Data cleaning and preparation.
3. Feature engineering using lag features and rolling averages.
4. Model development using Random Forest and Linear Regression.
5. Model evaluation and hyperparameter tuning.
6. Recursive 30-day demand forecasting.
7. Inventory simulation under different replenishment policies.
8. Dashboard development and visualisation.

## Machine Learning Results

The tuned Random Forest model achieved:

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 9.34 |
| Root Mean Squared Error (RMSE) | 12.20 |
| R-squared (R²) | 0.40 |

The tuned Random Forest model performed better than the initial models based on the test results.

## Inventory Risk Simulation

Five inventory scenarios were evaluated using a simulated opening stock of 500 units.

| Scenario | Total Shortage | Shortage Days |
|---|---:|---:|
| No Replenishment | 543.71 | 17 |
| Immediate Replenishment | 0 | 0 |
| 3-Day Lead Time | 0 | 0 |
| 7-Day Lead Time (Reorder 150) | 211.79 | 8 |
| 7-Day Lead Time (Reorder 300) | 0 | 0 |

These results demonstrate how replenishment timing and reorder thresholds can influence inventory shortages.

## Dashboard Preview

![Pharmaceutical Inventory Dashboard](dashboard/Pharmaceutical_Inventory_Dashboard.png)

The dashboard presents:
- Forecasted pharmaceutical demand.
- Inventory stock levels across scenarios.
- Total shortage comparisons.
- Daily replenishment activity.
- Key inventory performance indicators.

## Project Structure

```text
pharmaceutical-demand-forecasting/
│
├── dashboard/
│   ├── Pharmaceutical_Inventory_Dashboard.png
│   └── README.md
│
├── pharmaceutical_demand_forecasting.ipynb
└── README.md
```

## Skills Demonstrated
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Machine Learning model development
- Hyperparameter tuning
- Time-series forecasting
- Inventory risk analysis
- Data visualisation and dashboard creation

## Limitations
- Historical pharmaceutical sales data is used as a proxy for demand.
- Inventory scenarios are simulations based on assumed stock levels and replenishment policies.
- The model's predictive performance is moderate and can be improved.
- The project does not currently incorporate real hospital inventory, batch expiry or procurement records.

## Future Improvements
- Explore additional forecasting models.
- Incorporate uncertainty into demand predictions.
- Include pharmaceutical expiry and wastage risk.
- Develop an interactive dashboard.
- Test the approach using real hospital inventory data when available.

---

**Developed as a practical Machine Learning and Business Intelligence portfolio project.**
