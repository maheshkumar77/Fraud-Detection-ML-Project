# End-to-End Multi-Dataset Fraud Detection System

## Detect froud in any payment using the 2007 data set

End-to-End Fraud Detection System Using Multiple Financial Datasets

---

## Overview

This project implements a complete machine learning-based fraud detection system using multiple real-world financial datasets. The system is designed to detect fraudulent transactions across various domains such as debit card transactions, online payments, mobile money transfers, and banking operations.

The project demonstrates the full machine learning lifecycle, including:

* Data preprocessing
* Feature engineering
* Handling imbalanced datasets
* Model training and evaluation
* Model deployment using API
* Real-time fraud prediction

This repository showcases practical experience in building scalable fraud detection systems suitable for real-world applications.

---

## Problem Statement

Financial fraud is a major challenge in modern digital payment systems. Fraudulent transactions can lead to significant financial losses for businesses and customers. The goal of this project is to develop machine learning models capable of accurately identifying fraudulent transactions in different financial systems.

---

## Datasets Used

This project includes multiple datasets representing different fraud scenarios.

### 1. Credit Card Fraud Detection Dataset

Description:

This dataset contains credit card transactions made by European cardholders. It includes both normal and fraudulent transactions.

Features:

* Time
* V1 to V28 (PCA-transformed features)
* Amount
* Class (Target variable)

Target:

Class
0 → Normal Transaction
1 → Fraud Transaction

---

### 2. Online Payment Fraud Detection Dataset

Description:

This dataset simulates online payment transactions and includes transaction types such as transfer, payment, debit, and cash withdrawal.

Features:

* step
* type
* amount
* oldbalanceOrg
* newbalanceOrig
* isFraud

Target:

isFraud
0 → Normal
1 → Fraud

---

### 3. PaySim Mobile Money Fraud Dataset

Description:

This dataset simulates mobile money transactions based on real financial behavior. It includes realistic transaction patterns and fraud scenarios.

Features:

* step
* type
* amount
* nameOrig
* oldbalanceOrg
* newbalanceOrig
* nameDest
* oldbalanceDest
* newbalanceDest
* isFraud

Target:

isFraud
0 → Normal
1 → Fraud

---

### 4. IEEE Fraud Detection Dataset

Description:

This dataset contains detailed transaction and identity information used to detect fraud in e-commerce systems.

Features:

* TransactionID
* TransactionAmt
* ProductCD
* Card details
* Address details
* Device information
* Transaction timestamp
* isFraud

Target:

isFraud
0 → Normal
1 → Fraud

---

### 5. Bank Marketing Dataset

Description:

This dataset contains banking customer information used to predict fraudulent or risky financial behavior.

Features:

* age
* job
* marital status
* balance
* housing
* loan
* duration
* campaign
* previous
* outcome

Target:

fraud or risk indicator

---

## Machine Learning Models Implemented

The following machine learning algorithms were trained and evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost
* Support Vector Machine (SVM)
* Isolation Forest
* K-Means Clustering

---

## Data Preprocessing Steps

The following preprocessing techniques were applied:

1. Handling missing values
2. Removing duplicate records
3. Encoding categorical variables
4. Feature scaling using StandardScaler
5. Handling imbalanced data using SMOTE
6. Feature selection
7. Train-test split

---

## Model Evaluation Metrics

The models were evaluated using the following performance metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

Example Performance:

Accuracy: 99.8%
Precision: 98.6%
Recall: 97.9%
F1 Score: 98.2%

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Handling Imbalanced Data
6. Model Training
7. Model Evaluation
8. Model Saving
9. API Development
10. Deployment

---

## Project Structure

fraud-detection-system/

data/
creditcard.csv
online_payment.csv
paysim.csv
ieee.csv
bank_marketing.csv

notebooks/
creditcard_eda.ipynb
paysim_eda.ipynb
ieee_analysis.ipynb

models/
creditcard_model.pkl
online_payment_model.pkl
paysim_model.pkl
ieee_model.pkl
bank_model.pkl

api/
app.py
predict.py

utils/
preprocessing.py
feature_engineering.py
evaluation.py

frontend/
ReactApp/

requirements.txt

README.md

.gitignore

---

## How to Install the Project

Step 1: Clone the repository

git clone https://github.com/your-username/fraud-detection-system.git

Step 2: Navigate to project folder

cd fraud-detection-system

Step 3: Install dependencies

pip install -r requirements.txt

---

## How to Run the Application

Run the API server:

python app.py

The server will start at:

http://127.0.0.1:5000

---

## API Endpoint

POST /predict

Example Request:

{
"Time": 0,
"V1": -1.35,
"V2": -0.07,
"V3": 2.53,
"Amount": 149.62
}

Example Response:

{
"prediction": "Fraud"
}

---

## Requirements

Python 3.x

Libraries:

pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
flask
joblib

---

## Future Improvements

* Real-time fraud detection
* Model monitoring
* Cloud deployment
* Stream processing
* Dashboard visualization
* Model retraining pipeline

---

## Use Cases

* Banking fraud detection
* Online payment security
* Financial transaction monitoring
* Risk management systems
* E-commerce fraud prevention

---

## Author

Mahesh Kumar Sahu

GitHub: https://github.com/your-username

LinkedIn: https://linkedin.com/in/your-profile

Email: [your-email@example.com](mailto:your-email@example.com)
