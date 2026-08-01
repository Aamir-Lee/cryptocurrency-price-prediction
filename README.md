# cryptocurrency-price-prediction
Machine learning and deep learning framework for Bitcoin price prediction using Random Forest, XGBoost, and LSTM with technical indicators, performance evaluation, and back-testing to assess forecasting accuracy and trading effectiveness.

# Bitcoin Price Prediction Using Machine Learning and Back-testing

## Overview

This repository contains the implementation developed for the MSc dissertation project titled:

**"Machine Learning Model to Predict the Prices of Cryptocurrency Using Back-testing Models and Make Profit Out of It"**

The project develops a complete machine learning and deep learning framework for Bitcoin price prediction using historical market data. It includes data preprocessing, feature engineering, model development, performance evaluation, visualization, and a rule-based back-testing framework to assess the practical usefulness of the generated predictions.

---

## Project Objectives

- Collect and preprocess historical Bitcoin market data.
- Generate technical indicators through feature engineering.
- Develop multiple machine learning and deep learning prediction models.
- Compare forecasting performance using standard regression metrics.
- Evaluate practical trading performance through back-testing.

---

## Dataset

**Dataset:** Bitcoin Historical Data

**Source:** Kaggle

https://www.kaggle.com/datasets/mczielinski/bitcoin-historical-data

The dataset contains historical one-minute Bitcoin market data including:

- Timestamp
- Open
- High
- Low
- Close
- Volume

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- mplfinance
- Scikit-learn
- XGBoost
- TensorFlow / Keras

---

## Feature Engineering

The following technical indicators were generated:

- SMA (10)
- SMA (20)
- EMA (10)
- EMA (20)
- RSI (14)
- MACD
- MACD Signal
- Bollinger Upper Band
- Bollinger Lower Band
- Return
- Volatility
- High-Low Difference
- Open-Close Difference

---

## Models Implemented

- Random Forest Regression
- XGBoost Regression
- Long Short-Term Memory (LSTM)

---

## Evaluation Metrics

Model performance was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- R² Score

---

## Model Performance

| Model | MAE | RMSE | MAPE | R² Score |
|------|------:|------:|------:|------:|
| Random Forest | 44.014985 | 133.666794 | 0.000726 | 0.994958 |
| XGBoost | 633.064347 | 776.247469 | 0.010219 | 0.829943 |
| LSTM | 409.764340 | 702.660885 | 0.006749 | 0.860657 |

---

## Back-testing Results

| Model | Final Portfolio | Return (%) | Trades |
|------|------:|------:|------:|
| Random Forest | 8627.823137 | -13.721769 | 218 |
| XGBoost | 10112.822784 | 1.128228 | 36 |
| LSTM | 9076.335024 | -9.236650 | 192 |

---

## Repository Structure

```
.
├── Dataset/
├── Models/
├── Results/
├── Figures/
├── Bitcoin_Price_Prediction.ipynb
├── requirements.txt
└── README.md
```

---

## Key Findings

- Random Forest achieved the highest prediction accuracy.
- XGBoost produced the best trading performance during back-testing.
- Higher prediction accuracy does not necessarily lead to higher trading profitability.
- Combining machine learning with effective trading strategies is essential for practical cryptocurrency forecasting.

---

## Future Improvements

- Incorporate news and social media sentiment analysis.
- Evaluate Transformer-based deep learning models.
- Implement reinforcement learning for trading decisions.
- Deploy the framework for real-time Bitcoin prediction.
- Improve explainability using SHAP and LIME.

---

## Aamir-Lee

MSc Dissertation Project

Advanced Computer Science

2026
