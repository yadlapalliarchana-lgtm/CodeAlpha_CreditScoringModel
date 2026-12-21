# CodeAlpha_CreditScoringModel.ipynb

# CodeAlpha_CreditScoringModel

## 1. Project Overview

The Credit Scoring Model is a Machine Learning project that predicts the credit risk of individuals based on their financial and personal information.

The model classifies customers into two categories:
- Good Credit Risk
- Bad Credit Risk

This project is developed as part of the CodeAlpha Machine Learning Internship.

## 2. Project Objective

The main objective is to develop a classification model that analyzes customer information and predicts creditworthiness using Machine Learning algorithms.

## 3. Dataset Information

**Dataset Name:** German Credit Risk Dataset

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/uciml/german-credit

**Dataset Size:** 1,000 records

### Dataset Features

| Column | Description |
|---|---|
| Age | Customer's age |
| Sex | Customer's gender |
| Job | Job category (0–3) |
| Housing | Housing status |
| Saving accounts | Savings category |
| Checking account | Checking account category |
| Credit amount | Requested credit amount in DM |
| Duration | Credit duration in months |
| Purpose | Purpose of the credit |
| Risk | Good or Bad credit risk |

**Target Column:** Risk

## 4. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 5. Machine Learning Algorithms

The following classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## 6. Project Workflow

1. Dataset collection
2. Data loading
3. Exploratory Data Analysis (EDA)
4. Data cleaning and preprocessing
5. Handling missing values
6. Encoding categorical features
7. Splitting data into training and testing sets
8. Training Machine Learning models
9. Model evaluation
10. Comparing model performance
11. Making sample predictions
12. Saving the trained model

## 7. Model Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

## 8. Project Files

- `CodeAlpha_CreditScoringModel.ipynb` – Complete project implementation.
- `credit_scoring_model.pkl` – Saved trained Machine Learning model.
- `README.md` – Project documentation.

## 9. How to Run the Project

1. Download the project notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Download the German Credit Risk dataset from Kaggle.
5. Upload the CSV dataset into Google Colab.
6. Update the dataset loading code with the CSV filename.
7. Run all notebook cells sequentially.

## 10. Expected Outcome

The project produces credit risk predictions and compares the performance of three Machine Learning classification algorithms.

The evaluation results help identify the model with the best performance according to the selected evaluation metric.

## 11. Disclaimer

This project is developed for educational and internship purposes only. Its predictions should not be used for actual financial or loan approval decisions.

## 12. Internship Details

**Organization:** CodeAlpha

**Domain:** Machine Learning

**Project:** Credit Scoring Model
