# Healthcare Predictive Analytics – Diabetes Risk Prediction Using Machine Learning

## 1. Project Overview

Healthcare Predictive Analytics is a Machine Learning project that analyzes health indicators and predicts diabetes status using patient health information.

The project uses the Diabetes Health Indicators dataset to explore relationships between health-related factors and diabetes classification.

Machine Learning classification algorithms are applied to identify patterns in the dataset and evaluate their predictive performance.

**Note:** This is an educational data analysis project and is not intended for medical diagnosis.

## 2. Project Objective

The main objectives of this project are:

- Analyze healthcare data.
- Understand diabetes-related health indicators.
- Perform data cleaning and preprocessing.
- Explore patterns using data visualization.
- Build Machine Learning classification models.
- Compare model performance.
- Identify important features affecting model predictions.

## 3. Dataset Details

**Dataset Name:** Diabetes Health Indicators Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset

**Dataset File:** `diabetes_binary_health_indicators_BRFSS2015.csv`

The dataset contains health indicators such as:

- Diabetes status
- High Blood Pressure
- High Cholesterol
- Body Mass Index (BMI)
- Smoking
- Stroke
- Heart Disease
- Physical Activity
- Fruits and Vegetables Consumption
- General Health
- Mental Health
- Physical Health
- Age
- Education
- Income

**Target Variable:** `Diabetes_binary`

- 0 – No diabetes
- 1 – Diabetes

## 4. Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 5. Project Workflow

### Step 1: Dataset Collection
Downloaded the Diabetes Health Indicators dataset from Kaggle.

### Step 2: Data Loading
Imported the dataset using Pandas.

### Step 3: Data Cleaning
- Checked duplicate records.
- Removed duplicate rows.
- Checked missing values.
- Verified dataset dimensions.

### Step 4: Exploratory Data Analysis (EDA)
Analyzed the dataset using statistical methods and visualizations.

Created visualizations for:
- Diabetes Distribution
- Age Distribution
- BMI Distribution
- Correlation Heatmap

### Step 5: Feature Selection
Separated the independent variables (X) and dependent variable (y).

- X – Health indicator features.
- y – Diabetes_binary target variable.

### Step 6: Train-Test Splitting
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

Used stratified sampling and random_state=42.

### Step 7: Machine Learning Model Building

Implemented three classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### Step 8: Model Evaluation

Compared model performance using:
- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

### Step 9: Feature Importance Analysis

Used Random Forest feature importance to identify the health indicators that contributed most to the model's predictions.

### Step 10: Model Comparison

Compared the accuracy of all three Machine Learning models using a bar chart.

## 6. Machine Learning Algorithms

### Logistic Regression
A supervised classification algorithm used to predict diabetes status.

### Decision Tree Classifier
A tree-based algorithm that makes predictions using decision rules.

### Random Forest Classifier
An ensemble learning algorithm that combines multiple decision trees to make predictions.

## 7. Project Visualizations

The project includes:

- Diabetes Distribution Chart
- Age Distribution Chart
- BMI Distribution Chart
- Correlation Heatmap
- Confusion Matrix
- Model Accuracy Comparison
- Feature Importance Chart

## 8. Project Output Files

- `Healthcare_Predictive_Analytics.ipynb` – Complete project notebook
- `model_accuracy_results.csv` – Model comparison results
- `feature_importance.csv` – Feature importance results
- `README.md` – Project documentation

## 9. Conclusion

This project demonstrates how Machine Learning techniques can be used to analyze healthcare data and classify diabetes status using health indicators.

Three classification algorithms were implemented and compared to understand their performance.

The project also demonstrates the importance of data preprocessing, exploratory data analysis, model evaluation, and feature importance in Machine Learning.

## 10. Future Enhancements

- Apply additional Machine Learning algorithms.
- Improve model performance.
- Use cross-validation and hyperparameter tuning.
- Develop an interactive healthcare analytics dashboard.
- Build a web application for educational predictions.

---

**Project Category:** Healthcare Data Analytics / Machine Learning

**Developed Using:** Python, Pandas and Scikit-learn

