# Customer Churn Prediction

## 📌 Project Overview

Customer churn is a major challenge for businesses. Predicting which customers are likely to leave can help companies take proactive actions to improve customer retention.

This project develops and evaluates multiple machine learning classification models to predict whether a customer will churn.

---

## 🎯 Objectives

- Preprocess customer data
- Analyze customer churn patterns
- Train multiple classification models
- Compare model performance
- Tune the best model using GridSearchCV
- Evaluate models using multiple classification metrics
- Identify important features influencing customer churn

---

## 📂 Dataset

The dataset contains customer information such as:

- State
- Account length
- International plan
- Voice mail plan
- Number of calls
- Call duration
- Customer service calls
- Churn status

### Target Variable

`Churn`

- `True` → Customer churned
- `False` → Customer did not churn

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔄 Machine Learning Workflow

1. Load the dataset
2. Explore the data
3. Check missing values
4. Check duplicate records
5. Separate features and target
6. Split data into training and testing sets
7. Encode categorical variables
8. Scale numerical features
9. Train classification models
10. Evaluate model performance
11. Perform hyperparameter tuning
12. Analyze feature importance

---

## 🤖 Machine Learning Models

The following models were trained and evaluated:

### 1. Logistic Regression

A linear classification model used as a baseline model.

### 2. Decision Tree

A tree-based model that makes predictions using decision rules.

### 3. Random Forest

An ensemble learning model that combines multiple decision trees.

### 4. Tuned Random Forest

The Random Forest model was optimized using `GridSearchCV` to find the best hyperparameters.

---

## 📊 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

Because the dataset contains fewer churned customers than non-churned customers, multiple evaluation metrics were used instead of relying only on accuracy.

---

## 📈 Visualizations

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### Model Performance Comparison

![Model Comparison](images/model_comparison.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

---

## 🔍 Key Insights

The project helps identify the customer characteristics that are most important for predicting churn.

The final model can help businesses:

- Identify customers at risk of leaving
- Improve customer retention strategies
- Focus on high-risk customer segments
- Make data-driven business decisions

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/customer-churn-prediction.git