Welcome to the Bias_breakers wiki!
# Bias Breakers - Machine Learning Project

## 1. Introduction

**Bias Breakers** is a Machine Learning project developed as part of our ML Capstone course.

For Review 1, our project focuses on two main Machine Learning tasks:

- Classification
- Regression

The purpose of the project is to implement different Machine Learning algorithms, understand how they work on real datasets, evaluate their performance, and compare the results obtained from different models.

The project follows a complete Machine Learning workflow starting from understanding the dataset and preprocessing the data to training, prediction, evaluation, and model comparison.

---

## 2. Objectives

The main objectives of this project are:

- To understand real-world datasets before applying Machine Learning.
- To perform Exploratory Data Analysis (EDA).
- To identify and handle missing values and duplicate records.
- To preprocess numerical and categorical features.
- To implement different Machine Learning algorithms.
- To train and test the models properly.
- To evaluate the performance of each model.
- To compare different algorithms based on their evaluation results.
- To understand which models perform better for the selected problems.

---

# 3. Classification

## 3.1 Problem Statement

The classification part of the project focuses on predicting whether a patient has diabetes based on different health and demographic features.

This is a binary classification problem because the target variable has two possible outcomes.

### Target Variable

`diabetes`

The target indicates whether the patient has diabetes or not.

---

## 3.2 Dataset

The classification dataset used in this project is:

`diabetes_prediction_dataset_2000.csv`

The dataset contains information related to patients and their health conditions.

### Main Features

- Age
- Gender
- Hypertension
- Heart Disease
- Smoking History
- BMI
- HbA1c Level
- Blood Glucose Level

---

## 3.3 Classification Algorithms

The following algorithms are being implemented:

### Logistic Regression

Logistic Regression is a classification algorithm that predicts the probability of a sample belonging to a particular class.

It is used as one of the baseline models for the diabetes prediction problem.

### K-Nearest Neighbors

K-Nearest Neighbors (KNN) predicts the class of a data point based on the classes of its nearest neighboring points.

The number of neighbors is an important parameter in this algorithm.

### Gaussian Naive Bayes

Gaussian Naive Bayes is a probabilistic classification algorithm based on Bayes' theorem.

It assumes that the numerical features follow a Gaussian distribution.

### Decision Tree

Decision Tree classification makes predictions by splitting the dataset based on feature values.

The model creates a tree-like structure where each decision leads to another branch until a final class is reached.

### Support Vector Machine

Support Vector Machine (SVM) finds a decision boundary that separates different classes.

The model tries to maximize the margin between the classes.

---

## 3.4 Classification Workflow

The following steps are followed for the classification problem:

1. Load the dataset.
2. Check the shape of the dataset.
3. Examine the column names and data types.
4. Check for missing values.
5. Check for duplicate records.
6. Remove duplicate records where necessary.
7. Analyze the distribution of the target variable.
8. Perform Exploratory Data Analysis.
9. Visualize numerical features.
10. Visualize categorical features.
11. Study feature correlations.
12. Separate the input features and target variable.
13. Split the data into training and testing sets.
14. Apply preprocessing.
15. Train the classification model.
16. Generate predictions.
17. Evaluate the model.
18. Create a confusion matrix.
19. Plot the ROC curve.
20. Calculate ROC-AUC.
21. Compare the results of the classification models.

---

## 3.5 Classification Evaluation Metrics

The classification models are evaluated using the following metrics.

### Accuracy

Accuracy represents the proportion of correctly classified samples out of the total number of samples.

### Precision

Precision measures how many of the samples predicted as positive are actually positive.

### Recall

Recall measures how many of the actual positive samples are correctly identified by the model.

### Weighted F1-Score

The weighted F1-score combines precision and recall while taking the number of samples in each class into consideration.

### ROC-AUC

ROC-AUC measures how well the model can distinguish between the two classes across different classification thresholds.

### Confusion Matrix

The confusion matrix provides a detailed view of the predictions using:

- True Positive
- True Negative
- False Positive
- False Negative

### ROC Curve

The ROC curve represents the relationship between the True Positive Rate and False Positive Rate for different thresholds.

---

# 4. Regression

## 4.1 Problem Statement

The regression part of the project focuses on predicting medical insurance charges based on different personal and demographic features.

This is a regression problem because the target variable is a continuous numerical value.

### Target Variable

`charges`

The target represents the medical insurance cost.

---

## 4.2 Dataset

The regression dataset used in this project is:

`insurance.csv`

### Main Features

- Age
- Sex
- BMI
- Number of Children
- Smoker
- Region

---

## 4.3 Regression Algorithms

The following regression algorithms are being implemented:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Elastic Net Regression
5. Polynomial Regression
6. Decision Tree Regressor
7. Random Forest Regressor
8. Gradient Boosting Regressor
9. Support Vector Regression
10. K-Nearest Neighbors Regressor

---

## 4.4 Regression Workflow

The general workflow followed for regression is:

1. Load the dataset.
2. Understand the dataset structure.
3. Check data types.
4. Check for missing values.
5. Check for duplicate records.
6. Perform Exploratory Data Analysis.
7. Visualize the important features.
8. Study relationships between variables.
9. Separate features and target.
10. Split the dataset into training and testing sets.
11. Preprocess the data.
12. Train the regression model.
13. Generate predictions.
14. Evaluate the predictions.
15. Visualize the results.
16. Compare the performance of different regression models.

---

# 5. Data Preprocessing

Data preprocessing is performed before training the Machine Learning models.

The datasets contain both numerical and categorical features, so different preprocessing techniques are required.

### Numerical Features

Numerical features are scaled when required by the algorithm.

### Categorical Features

Categorical features are encoded so that they can be used by the Machine Learning models.

### Train-Test Split

The dataset is divided into training and testing data.

The training data is used to build the model, while the testing data is used to evaluate how well the model performs on unseen data.

For classification, stratified splitting is used so that the class distribution is maintained between the training and testing sets.

---

# 6. Exploratory Data Analysis

Exploratory Data Analysis is performed before model training to understand the dataset.

The analysis includes:

- Dataset shape
- Column names
- Data types
- Missing values
- Duplicate records
- Target distribution
- Numerical feature distributions
- Categorical feature distributions
- Correlation analysis
- Boxplots
- Other relevant visualizations

EDA helps us identify patterns and understand the characteristics of the data before applying Machine Learning algorithms.

---

# 7. Model Comparison

Multiple algorithms are implemented so that their performance can be compared.

For classification, the main comparison metrics are:

- Accuracy
- Precision
- Recall
- Weighted F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

For regression, appropriate regression evaluation metrics are used to compare the predicted and actual values.

The model comparison helps us understand the strengths and weaknesses of different algorithms when applied to the same dataset.

---

# 8. Project Structure

```text
Bias_breakers/
│
├── dataset/
│   ├── diabetes_prediction_dataset_2000.csv
│   └── insurance.csv
│
├── notebooks/
│   ├── classification1_LR.ipynb
│   ├── classification2_KNN.ipynb
│   ├── classification3_GNB.ipynb
│   ├── classification4_DT.ipynb
│   ├── classification5_SVM.ipynb
│   │
│   ├── linearRegression.ipynb
│   ├── ridgeRegression.ipynb
│   ├── lassoRegression.ipynb
│   ├── elasticNetRegression.ipynb
│   ├── polynomialRegression.ipynb
│   ├── 06_decision_tree_regressor.ipynb
│   ├── 07_random_forest_regressor.ipynb
│   ├── 08_gradient_boosting_regressor.ipynb
│   ├── 09_svr.ipynb
│   └── 10_knn_regressor.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md