# Predicting Significant Flight Delays (January 2020)

## Overview

This project builds a machine learning model to predict whether a U.S. domestic commercial flight will arrive **15 minutes or more late**, defined as a *significant delay*. Using January 2020 flight data, the project compares multiple models and demonstrates that **Random Forest** significantly outperforms Logistic Regression in identifying delayed flights.

The project emphasizes **proper evaluation under severe class imbalance**, focusing on metrics that reflect real-world usefulness rather than misleading accuracy.

---

## Problem Statement

Airlines and airports benefit from early identification of delayed flights to improve:

- Passenger communication  
- Crew and gate scheduling  
- Operational resource planning  

This is a **binary classification problem**:

- `0` → On-time arrival  
- `1` → Arrival delayed by ≥ 15 minutes (`ARR_DELAY15`)

---

## Dataset

- **Scope:** U.S. domestic flights  
- **Timeframe:** January 2020  
- **Target Variable:** `ARR_DELAY15`

### Class Imbalance

Only **~17.5%** of flights are delayed, while **~82.5%** arrive on time.  
Because of this imbalance, **accuracy alone is not a reliable metric**.  
Evaluation focuses on **Recall**, **F1-score**, and **ROC AUC**.

---

## Key Predictive Features

Only features known *prior to takeoff* were used:

- **Scheduled Time Block** – Delay rates increase throughout the day  
- **Origin Airport** – Congestion and weather effects  
- **Airline Carrier** – Operational differences between airlines  
- **Flight Distance** – Longer flights are more prone to accumulated delays  

---

## Models Evaluated

### Logistic Regression
- Linear baseline model
- Performs poorly under class imbalance
- Near-zero recall for delayed flights

### Random Forest Classifier
- Non-linear ensemble model
- Captures complex feature interactions
- Provides substantially better real-world performance

---

## Model Performance Summary

| Metric (Delayed Flights) | Logistic Regression | Random Forest |
|--------------------------|--------------------|---------------|
| Accuracy                 | ~83%               | ~83%          |
| Recall                   | ~0.4%              | Significantly higher |
| F1-Score                 | 0.007              | **0.200** |
| ROC AUC                  | Low                | **0.723** |

**Key Insight:**  
Despite similar accuracy, Logistic Regression effectively fails to identify delayed flights, while Random Forest delivers meaningful predictive value.

---

## Why Random Forest Performs Better

Flight delays result from **non-linear interactions** such as:
- Airline-specific operations at congested airports  
- Late departure times combined with long distances  

Random Forest models these conditional relationships effectively, while Logistic Regression cannot represent them with a linear decision boundary.

---

## How to Run

1. Clone the repository
2. Install dependencies:
   `pip install pandas numpy scikit-learn matplotlib seaborn`
3. Run all

