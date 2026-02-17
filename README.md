# CO-Emission-Forecasting-Using-Machine-Learning-and-Time-Series-Feature-Engineering
Machine learning-based CO₂ emission forecasting (2021–2030) using lag features and time-series modeling. Compared Linear, SVR, Random Forest, XGBoost, LightGBM, and MLP models. Includes evaluation metrics, feature importance, future prediction, and 2030 global emission visualization.
CO₂ Emission Forecasting Using Machine Learning

This project develops a machine learning-based framework to forecast country-level CO₂ emissions using time-series feature engineering and multiple regression models.

The study compares classical and advanced ML models to predict future emissions up to 2030 and provides visual analytics including residual analysis, feature importance, and global emission mapping.

📊 Dataset

Source: Kaggle – CO₂ Emissions by Country

Target Variable: value (CO₂ emissions in kilotons)

Features:

Year

Country Name

Lag Features (t−1, t−2, t−3)

Rolling Mean (3-year window)

⚙️ Methodology
1️⃣ Data Preprocessing

Missing value handling

Time-based train-test split

Feature scaling (StandardScaler)

One-hot encoding (Country variable)

Lag and rolling mean feature engineering

2️⃣ Machine Learning Models Compared

Linear Regression

Ridge Regression

Support Vector Regression (SVR)

Random Forest

XGBoost

LightGBM

Multi-Layer Perceptron (MLP)

3️⃣ Evaluation Metrics

MAE (Mean Absolute Error)

RMSE (Root Mean Square Error)

R² Score

📈 Visualizations Included

Model Performance Comparison (RMSE Barplot)

Actual vs Predicted Curves

Residual Distribution

Feature Importance (Tree Models)

Correlation Heatmap

Scatter Plot with R²

Boxplot Comparison

2030 Global CO₂ Emission Choropleth Map

🔮 Future Forecasting

The best-performing model was used to forecast CO₂ emissions for all countries from 2021 to 2030 using recursive lag-based prediction.

Output:

future_co2_predictions_2021_2030.csv

2030 Global Emission Map (Plotly Choropleth)

🛠️ Technologies Used

Python

Scikit-learn

XGBoost

LightGBM

Seaborn & Matplotlib

Plotly

Pandas & NumPy

📂 Saved Outputs

best_model.pkl

preprocessor.pkl

model_comparison.csv

future_co2_predictions_2021_2030.csv

🎯 Key Contribution

Time-series feature engineering with lag-based ML forecasting

Multi-model comparison

Country-wise recursive future prediction

Journal-quality visualization

Global emission mapping for policy insight

🚀 Author

Sourav Sana
Electrical & Electronic Engineering
