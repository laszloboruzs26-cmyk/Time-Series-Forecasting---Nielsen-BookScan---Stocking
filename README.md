# 📈 Book Sales Forecasting using Time Series, Machine Learning & Deep Learning

> End-to-end forecasting project comparing classical statistical methods, machine learning, deep learning and hybrid forecasting models for retail book sales prediction.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-Forecasting-green)
![LSTM](https://img.shields.io/badge/LSTM-DeepLearning-orange)
![SARIMA](https://img.shields.io/badge/SARIMA-TimeSeries-red)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow)

---

# 📖 Project Overview

This project develops and compares multiple forecasting approaches using historical **Nielsen BookScan** sales data.

The objective was to identify the most accurate forecasting model for predicting future demand while providing publishers with data-driven inventory and procurement insights.

Two representative books were analysed:

- 📚 The Very Hungry Caterpillar
- 📚 The Alchemist

---

# 🎯 Models Compared

## Classical Time Series
- Additive & Multiplicative Decomposition
- ACF / PACF
- Ljung–Box Test
- Augmented Dickey-Fuller (ADF)
- Auto ARIMA
- SARIMA

## Machine Learning
### XGBoost
- TimeSeriesSplit Cross Validation
- GridSearchCV Hyperparameter Tuning
- Sliding Window Forecasting

## Deep Learning
### LSTM
- TensorFlow / Keras
- Keras Tuner Hyperparameter Optimisation

## Hybrid Models
- Sequential SARIMA → LSTM
- Parallel SARIMA + LSTM

---

# 📊 Dataset

- Nielsen BookScan transactional sales data
- 61 book titles
- Weekly and monthly forecasting
- Missing values handled
- ISBN preprocessing
- Datetime indexing
- Train/Test splitting

---

# 🔬 Workflow

```text
Data Collection
      │
      ▼
Preprocessing
      │
      ▼
Exploratory Analysis
      │
      ▼
Stationarity Testing
      │
      ▼
Classical Models
      │
      ├── SARIMA
      ├── XGBoost
      ├── LSTM
      └── Hybrid Models
      │
      ▼
Hyperparameter Optimisation
      │
      ▼
Model Evaluation
      │
      ▼
Future Demand Forecast
```

---

# 📏 Evaluation Metrics

- MAE
- MAPE

---

# 🏆 Results

| Model | Very Hungry Caterpillar | The Alchemist |
|-------|------------------------:|--------------:|
| SARIMA | 33.16% MAPE | 20.60% MAPE |
| LSTM | 26.82% MAPE | 39.80% MAPE |
| Hybrid | 20.50% MAPE | 19.94% MAPE |
| ⭐ XGBoost | **8.42% MAPE** | **16.01% MAPE** |

**Key findings**

- XGBoost consistently achieved the best forecasting accuracy.
- SARIMA performed better on stable demand than highly irregular demand.
- LSTM captured temporal patterns but struggled with volatile spikes.
- Hybrid models improved on standalone statistical methods but did not outperform XGBoost.

---

# 🛠 Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- XGBoost
- TensorFlow
- Keras
- Keras Tuner
- pmdarima

---

# 💼 Business Value

This project demonstrates how advanced forecasting techniques can support:

- Inventory optimisation
- Demand planning
- Procurement decisions
- Retail analytics
- Publishing sales forecasting

---

# 🚀 Future Improvements

- DeepAR
- Chronos
- PatchTST
- Moirai
- Temporal Fusion Transformer
- TimeGPT
- AutoGluon Time Series

---

# 🎓 Skills Demonstrated

- Time Series Forecasting
- Statistical Modelling
- Machine Learning
- Deep Learning
- Hyperparameter Optimisation
- Cross Validation
- Feature Engineering
- Data Visualisation
- Python

---

# 👤 Author

**Laszlo Boruzs**

University of Cambridge – Data Science with Machine Learning & AI Career Accelerator
