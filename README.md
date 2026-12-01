# Machine Learning & AI Internship – Beeskilled

## Overview

This repository contains the assignments, mini-projects and final capstone project completed during my four-week Machine Learning and Artificial Intelligence internship at Beeskilled.

The internship focused on practical implementation of machine learning concepts, starting with data preprocessing and progressing through supervised learning, unsupervised learning and end-to-end machine learning model development.

## Internship Progress

| Week | Topic | Status |
|---|---|---|
| Week 1 | Data Cleaning and Preprocessing | Completed |
| Week 2 | Supervised Learning | Completed |
| Week 3 | Unsupervised Learning | Completed |
| Week 4 | Major Capstone Project | Completed |

---

## Week 1 – Data Cleaning and Preprocessing

### Assignment
- Dataset exploration using Pandas
- Identification and analysis of missing values
- Handling missing data
- Categorical data encoding
- Exploratory Data Analysis (EDA)

### Mini Project – Titanic Dataset Cleaning

Performed data cleaning and preprocessing on the Titanic dataset to prepare it for machine learning applications.

**Key implementations:**
- Missing value imputation
- Removal of unnecessary columns
- Categorical feature encoding
- Data visualization
- Exporting the cleaned dataset

---

## Week 2 – Supervised Learning

### Assignment 1 – Linear Regression

Implemented simple linear regression to predict house prices based on property area.

### Assignment 2 – Logistic Regression

Implemented binary classification to predict passenger survival using the Titanic dataset.

**Model Accuracy:** 80.45%

### Mini Project – House Price Prediction

Developed a multiple linear regression model to predict house prices using various property features.

**Key implementations:**
- Feature and target selection
- Train-test split
- Model training and prediction
- Regression and classification evaluation
- Confusion matrix
- Actual vs. predicted value visualization

---

## Week 3 – Unsupervised Learning

### Assignment 1 – K-Means Clustering

Implemented K-Means clustering on the Iris dataset to identify groups based on flower characteristics.

### Assignment 2 – Principal Component Analysis (PCA)

Applied PCA to reduce dataset dimensionality while preserving important information.

### Mini Project – Iris Flower Clustering

Developed an unsupervised learning model to group Iris flowers and compare the generated clusters with actual flower species.

**Key implementations:**
- K-Means clustering
- Feature standardization
- Dimensionality reduction
- Cluster visualization
- Comparison of predicted clusters with actual species

---

## Week 4 – Major Capstone Project

### Bank Loan Approval Prediction

Developed an end-to-end machine learning classification pipeline using Random Forest and XGBoost to predict historical loan approval outcomes.

**Key implementations:**
- Exploratory Data Analysis
- Missing value imputation using SimpleImputer
- Categorical encoding using OneHotEncoder
- Automated preprocessing using Pipeline and ColumnTransformer
- Random Forest classification
- XGBoost classification
- Model evaluation and comparison
- Five-fold cross-validation
- Model selection and sample prediction
- Model persistence using Joblib

### Model Performance

| Metric | Random Forest | XGBoost |
|---|---:|---:|
| Accuracy | 80.49% | 82.93% |
| Precision | 84.27% | 82.65% |
| Recall | 88.24% | 95.29% |
| F1-score | 86.21% | 88.52% |
| Cross-validation F1-score | 84.55% | 84.96% |

**Selected Model:** XGBoost

XGBoost achieved a test accuracy of 82.93% and was selected based on its higher mean cross-validation F1-score.

The project includes the dataset, implementation notebook, saved model, technical documentation and presentation.

This model is intended for educational purposes and is not suitable for real-world lending decisions without further validation.

---

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and preprocessing |
| XGBoost | Gradient boosting classification |
| Joblib | Model persistence |
| Jupyter Notebook | Development and experimentation |
| Git & GitHub | Version control |

---

## Skills Acquired

- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Feature Encoding and Scaling
- Supervised and Unsupervised Learning
- Regression and Classification
- Clustering and Dimensionality Reduction
- Ensemble Learning
- Machine Learning Pipelines
- Model Evaluation and Cross-validation
- Model Selection and Persistence
- Technical Documentation

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/devanshbansal3912/beeskilled-internship.git
```

Navigate to the repository:

```bash
cd beeskilled-internship
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to the respective week and open the required notebook.

---

## Conclusion

This internship provided hands-on experience with fundamental and intermediate machine learning concepts through practical assignments and projects.

The final capstone project brought together data preprocessing, ensemble learning, model evaluation, cross-validation and model persistence into a complete machine learning pipeline.

## Author

**Devansh Bansal**

GitHub: [devanshbansal3912](https://github.com/devanshbansal3912)
