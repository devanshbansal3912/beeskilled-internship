# Bank Loan Approval Prediction

**Beeskilled Machine Learning & AI Internship — Week 4 Capstone Project**

## Project Overview

This project implements an end-to-end binary classification pipeline to predict historical bank loan approval status using applicant information. Random Forest and XGBoost are trained and compared to identify the better-performing model.

## Objectives

- Explore and preprocess the loan prediction dataset.
- Implement reusable preprocessing and classification pipelines.
- Train and evaluate Random Forest and XGBoost classifiers.
- Select a model using five-fold cross-validation.
- Predict a hypothetical applicant's loan status and save the trained pipeline.

## Dataset

The project uses the Kaggle Loan Prediction dataset (`Dataset.csv`), with 614 records and 13 original columns. The target is `Loan_Status`: Y (approved) and N (rejected).

The nine model input features are:

| Feature | Description |
|---|---|
| Dependents | Number of dependents |
| Education | Education category |
| Self_Employed | Self-employment status |
| ApplicantIncome | Applicant income |
| CoapplicantIncome | Co-applicant income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment term |
| Credit_History | Credit history indicator |
| Property_Area | Property location category |

`Loan_ID` is excluded as an identifier. Gender and marital status are excluded to reduce fairness concerns, although this does not guarantee fairness.

## Methodology

1. **Exploratory data analysis:** inspect dataset dimensions, data types, missing values, descriptive statistics and target distribution.
2. **Feature selection:** separate input features and encode the target as 1 (approved) or 0 (rejected).
3. **Train-test split:** use an 80:20 stratified split with `random_state=42` (491 training and 123 testing records).
4. **Preprocessing:** impute numerical missing values using the median and categorical missing values using the most frequent category. Apply one-hot encoding to categorical features with unknown categories ignored.
5. **Pipeline construction:** use `Pipeline` and `ColumnTransformer` to combine preprocessing with classification. Learn preprocessing parameters from training data only to avoid preprocessing leakage.
6. **Model training:** train Random Forest and XGBoost on the same training split.
7. **Evaluation:** calculate accuracy, precision, recall, F1-score, confusion matrices and classification reports on the test split.
8. **Model selection:** compare mean five-fold cross-validation F1-scores on training data.
9. **Prediction and persistence:** predict a hypothetical applicant's status and save the selected pipeline using Joblib.

Feature scaling is not required for these tree-based classifiers.

## Algorithms

### Random Forest

An ensemble of decision trees trained using bootstrap sampling and random feature selection. The classifier combines tree probabilities to produce predictions.

- `n_estimators=100`
- `random_state=42`

### XGBoost

A gradient boosting algorithm that builds trees sequentially to reduce the loss of the existing ensemble.

- `n_estimators=100`
- `learning_rate=0.1`
- `max_depth=3`
- `random_state=42`
- `eval_metric="logloss"`

These are baseline hyperparameters, not optimized settings.

## Results

The following results were obtained from the project notebook. Precision, recall and F1-score use approval (1) as the positive class.

| Model | Accuracy | Precision | Recall | F1-score | Mean CV F1-score |
|---|---:|---:|---:|---:|---:|
| Random Forest | 80.49% | **84.27%** | 88.24% | 86.21% | 84.55% |
| XGBoost | **82.93%** | 82.65% | **95.29%** | **88.52%** | **84.96%** |

XGBoost was selected based on its higher mean cross-validation F1-score (0.849558 versus 0.845505). It also achieved higher test accuracy by 2.44 percentage points and higher recall, while Random Forest achieved higher precision. The cross-validation difference is small and does not establish universal superiority.

### Sample Prediction

The selected XGBoost pipeline returned `1` for a hypothetical applicant, representing predicted approval. This is a demonstration of inference, not a real lending recommendation.

## Technologies Used

- Python and Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Joblib

## Project Structure

```text
Major Project - Bank Loan Approval/
├── Dataset.csv
├── Loan_Approval_Prediction.ipynb
├── loan_prediction_model.pkl
└── README.md
```

## How to Run

1. Open the project directory and install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib notebook
   ```

2. Ensure `Dataset.csv` is in the same directory as the notebook.
3. Open `Loan_Approval_Prediction.ipynb` in Jupyter Notebook and run all cells in order.
4. Review the evaluation metrics, confusion matrices and model comparison chart.
5. Running the model-saving cell generates `loan_prediction_model.pkl`.

## Conclusion

The project demonstrates a complete machine learning workflow, including data exploration, preprocessing, ensemble learning, evaluation, cross-validation and model persistence. XGBoost achieved the highest test accuracy (82.93%) and mean cross-validation F1-score (84.96%) among the two evaluated models.

## Limitations and Future Scope

The dataset is small, and the model predicts historical approval labels rather than creditworthiness or repayment outcomes. Excluding sensitive features does not eliminate potential bias. The reported results are from a single test split and training-set cross-validation. Future work could include hyperparameter tuning, additional independent validation, fairness assessment and a demonstration interface.

This project is intended for educational purposes and is not suitable for real-world lending decisions without substantial further validation.
