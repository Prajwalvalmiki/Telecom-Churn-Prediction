# 📊 Telecom Customer Churn Prediction

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. This project analyzes customer behavior and builds a Machine Learning model to predict whether a customer is likely to leave the telecom service.

The project includes data cleaning, exploratory data analysis (EDA), feature engineering, model building, evaluation, and visualization using Python.

---

## 🎯 Project Objective

- Analyze customer churn patterns.
- Identify factors influencing customer churn.
- Build a Machine Learning model to predict customer churn.
- Help telecom companies improve customer retention.

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- Jupyter Notebook

---

## 📂 Dataset

- IBM Telco Customer Churn Dataset
- Total Records: **7043**
- Features: **21**

Target Variable:

- Churn (Yes / No)

---

## 📋 Project Workflow

### 1. Data Collection
- Loaded IBM Telecom Customer Churn dataset.

### 2. Data Cleaning
- Checked missing values.
- Converted TotalCharges to numeric.
- Removed null values.
- Removed customerID column.

### 3. Exploratory Data Analysis (EDA)
- Customer Churn Distribution
- Churn by Gender
- Churn by Contract Type
- Churn by Payment Method
- Monthly Charges Distribution
- Tenure vs Churn
- Confusion Matrix

### 4. Data Preprocessing
- Label Encoding
- Standard Scaling
- Train-Test Split (80:20)

### 5. Machine Learning Model
- Logistic Regression

### 6. Model Evaluation
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1 Score
- Classification Report

---

## 📈 Project Results

- Successfully predicted customer churn using Logistic Regression.
- Generated confusion matrix and classification report.
- Achieved good prediction accuracy.

---

## 💡 Business Insights

- Customers with Month-to-Month contracts have higher churn.
- Customers with higher monthly charges are more likely to churn.
- Customers with shorter tenure have a higher probability of leaving.
- Electronic Check users show relatively higher churn.

---

## 📁 Project Structure

```
Telecom-Churn-Prediction/
│
├── data/
├── Images/
├── Model/
├── Notebook/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Future Improvements

- Random Forest Classifier
- XGBoost
- Hyperparameter Tuning
- Cross Validation
- Deployment using Streamlit or Flask

---

## 👨‍💻 Author

**Prajwal Valmiki**

Aspiring Data Analyst | Python | SQL | Power BI | Excel | Machine Learning

---