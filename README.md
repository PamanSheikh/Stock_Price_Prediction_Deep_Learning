# Title :  Stock Price Prediction Using DNN & LSTM

## Project Overview

This project predicts the **future closing price of a stock** using historical data and deep learning techniques. Two types of models are implemented:

- **Deep Neural Network (DNN)** – A fully connected neural network that learns patterns in stock prices.
- **Long Short-Term Memory (LSTM)** – A recurrent neural network that captures temporal dependencies in sequential stock data.

The goal is to compare these models and analyze which one performs better in predicting stock prices.

---

## Dataset

- **Source:** Yahoo Finance (via `yfinance` library)  
- **Stock Example:** Apple (AAPL)  
- **Timeframe:** 2018-01-01 to 2023-12-31  
- **Features:** `Open`, `High`, `Low`, `Close`, `Volume`  
- **Target:** `Close` price  

**Data Split:**  
- Training set: 80%  
- Test set: 20%  

---

## Features

- Historical stock prices as input  
- Sequence creation: Each input sample contains **60 previous days** to predict the next day  
- Data normalization using `MinMaxScaler`

---

## Models

### 1. Deep Neural Network (DNN)

- Fully connected layers with ReLU activation  
- Linear output layer for regression  
- Pros: Simple, fast to train  
- Cons: Cannot capture temporal dependencies

### 2. Long Short-Term Memory (LSTM)

- LSTM layers with dropout to prevent overfitting  
- Dense output layer for regression  
- Pros: Captures sequential patterns and trends  
- Cons: Slower to train, more complex

---

## Evaluation Metrics

- **RMSE (Root Mean Square Error)** – Measures average error magnitude  
- **MAE (Mean Absolute Error)** – Measures average absolute difference  
- **R² Score** – Measures variance explained by the model



