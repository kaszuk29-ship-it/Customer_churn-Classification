# Customer Churn Classification using Machine Learning

## Project Overview

Customer Churn Classification is a Machine Learning project that predicts whether a customer is likely to leave a telecommunications service provider.

The project uses customer demographic information, account details, service subscriptions, contract types, and billing information to identify potential customer churn.

The main objective is to build a classification model that helps businesses understand customer retention patterns and make better decisions to reduce customer loss.

## Objectives

- Analyze customer data to understand churn patterns.
- Perform data preprocessing and feature selection.
- Apply Machine Learning techniques for classification.
- Predict whether a customer will churn or stay.
- Evaluate model performance using classification metrics.

## Dataset

**Dataset:** Telco Customer Churn

The dataset contains 7,043 customer records and 21 columns.

Some important features include:

- Gender
- Senior Citizen
- Partner and Dependents
- Tenure
- Internet Service
- Contract Type
- Monthly Charges
- Total Charges
- Payment Method
- Churn (Target Variable)

## Technologies Used

- Python
- Pandas – Data manipulation
- NumPy – Numerical operations
- Scikit-learn – Machine Learning
- Jupyter Notebook – Development environment

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is used to classify customers into two categories:

- Yes – Customer is likely to leave.
- No – Customer is likely to stay.

## Project Workflow

1. Import required Python libraries.
2. Load the customer churn dataset.
3. Perform data exploration and inspection.
4. Select relevant input features and target variable.
5. Handle missing values using SimpleImputer.
6. Scale numerical features using StandardScaler.
7. Encode categorical features using OneHotEncoder.
8. Split the dataset into training and testing sets.
9. Train the Logistic Regression model.
10. Predict customer churn.
11. Evaluate model performance.

## Model Evaluation

The model is evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 79.99% |
| Precision (Churn = Yes) | 0.65 |
| Recall (Churn = Yes) | 0.55 |
| F1-Score (Churn = Yes) | 0.59 |

The model achieved approximately **80% accuracy** on the test dataset.

## Repository Structure

```text
Customer_churn-Classification/
│
├── Customer_Churn.ipynb
├── Telco-Customer-Churn.csv
└── README.md
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/kaszuk29-ship-it/Customer_churn-Classification.git
```

### 2. Navigate to the Project Folder

```bash
cd Customer_churn-Classification
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `Customer_Churn.ipynb` and execute the cells sequentially.

## Conclusion

This project demonstrates how Machine Learning can be used to predict customer churn using customer-related data.

By implementing Logistic Regression and evaluating its performance, the project provides a foundation for understanding customer behavior and identifying customers who may leave a service.

Customer churn prediction can help businesses improve customer satisfaction, develop retention strategies, and make data-driven decisions.

## Author

**Kaviya Shree**

---

⭐ If you find this project useful, consider giving the repository a star!
