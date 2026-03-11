# Hybrid Predictive Maintenance using NASA CMAPSS Dataset

## Project Overview

This project implements a hybrid predictive maintenance system using the NASA CMAPSS turbofan engine dataset. The goal is to analyze engine sensor data to detect degradation stages, estimate remaining operational life, and generate maintenance risk alerts. The system combines clustering, classification, and regression models to simulate how modern industrial predictive maintenance systems operate.

## Dataset

The project uses the NASA CMAPSS (Commercial Modular Aero-Propulsion System Simulation) dataset, which contains time-series sensor readings from simulated aircraft engines. Each dataset includes multiple engines operating over cycles until failure.

Dataset variants used:

* FD001
* FD002
* FD003
* FD004

Each record contains:

* Engine unit ID
* Operating cycle
* Operating settings
* 21 sensor measurements

## Methodology

### 1. Data Preprocessing

* Loaded CMAPSS datasets and assigned proper column names.
* Removed unnecessary columns.
* Standardized sensor values using StandardScaler to normalize feature ranges.

### 2. Degradation Stage Discovery

K-Means clustering was applied to sensor data to automatically identify five degradation stages representing the engine health condition:

* Stage 0 – Normal
* Stage 1 – Slight degradation
* Stage 2 – Moderate degradation
* Stage 3 – Critical condition
* Stage 4 – Failure stage

### 3. Stage Classification

Machine learning models were trained to predict the current degradation stage using sensor readings.

Models used:

* Random Forest Classifier
* XGBoost Classifier

Evaluation methods:

* Cross-validation
* Confusion matrix
* Precision–Recall curves

### 4. Remaining Useful Life Prediction

A regression model was trained to estimate the remaining operational cycles of the engine.

Model used:

* Random Forest Regressor

Evaluation metrics:

* RMSE (Root Mean Squared Error)
* MAE (Mean Absolute Error)
* R² score

### 5. Risk Score Calculation

A risk score was computed by combining failure probability from the classifier with the predicted remaining life from the regression model.

Risk Score = Failure Probability × Time Remaining

The scores were normalized to produce values between 0 and 1.

### 6. Maintenance Alerts

Maintenance alerts are generated when the normalized risk score exceeds a predefined threshold. This helps identify engines that require urgent maintenance.

## Visualization

The project includes multiple visualizations to understand system behavior:

* PCA plots of cluster separation
* Sensor degradation trends
* Confusion matrices
* Feature importance charts
* Risk score trends over engine cycles
* Precision–Recall evaluation curves

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn
* Imbalanced-learn (SMOTE)

## Project Pipeline

Sensor Data
→ Feature Scaling
→ K-Means Clustering (Degradation Stages)
→ Stage Classification (RF / XGBoost)
→ Remaining Life Prediction (Regression)
→ Risk Score Calculation
→ Maintenance Alerts

## Outcome

The system successfully identifies engine degradation stages, predicts remaining operational life, and generates maintenance risk scores that can help schedule proactive maintenance before failure occurs.


Yashika
