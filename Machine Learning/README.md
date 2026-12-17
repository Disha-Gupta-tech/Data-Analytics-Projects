# Customer Churn Prediction | Machine Learning Project

## Project Overview
Customer Churn Prediction is a Machine Learning project designed to identify customers who are likely to leave a telecommunications company.

The objective is to predict customer churn, understand the key factors influencing customer decisions, and help businesses develop effective customer retention strategies.

This project is developed as part of the **Predictive Analytics and Machine Learning – Course-End Project**.

## Business Problem
Customer churn directly impacts business revenue and customer lifetime value.

The company wants to:
- Predict customers who are likely to churn.
- Identify the major factors responsible for customer churn.
- Generate churn probabilities for individual customers.
- Provide actionable insights to improve customer retention.

## Dataset
**Dataset:** Telco Customer Churn

The dataset contains customer information related to:
- Customer demographics
- Account information
- Internet and phone services
- Contract details
- Payment methods
- Monthly and total charges
- Customer churn status

**Target Variable:** `Churn`

- Yes – Customer has churned.
- No – Customer has not churned.

## Technologies & Tools
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SHAP
- Imbalanced-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Wrangling
- Loaded and inspected the dataset.
- Handled missing values.
- Converted TotalCharges into numeric format.
- Standardized categorical variables.
- Checked duplicate records and data types.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer churn distribution.
- Calculated overall churn rate.
- Examined churn by contract type and payment method.
- Analyzed tenure, monthly charges, and total charges.
- Identified high-risk customer segments.

### 3. Data Visualization
- Customer churn distribution.
- Churn rate by contract type.
- Churn comparison by payment method.
- Tenure and billing distribution.
- Correlation heatmap.

### 4. Model Building & Evaluation
Implemented and compared:
- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier

Additional techniques:
- Class weighting
- SMOTE comparison
- Hyperparameter tuning
- Cross-validation
- ROC-AUC and Precision-Recall evaluation
- Probability calibration
- Threshold selection

### 5. Model Interpretability
- Permutation Feature Importance
- SHAP explanations (optional)
- Identification of major churn drivers.

### 6. ML Pipeline Creation
- Built preprocessing pipelines using ColumnTransformer.
- Combined preprocessing and model training using Scikit-learn Pipeline.
- Saved the trained model using Joblib.
- Generated customer-level churn predictions.

### 7. Business Recommendations
- Focus on high-risk customers.
- Improve customer onboarding.
- Provide personalized retention offers.
- Review contract and payment-related issues.
- Monitor customer satisfaction and churn trends.

## Model Performance

The initial Random Forest baseline achieved the following holdout results:

| Evaluation Metric | Score |
|---|---:|
| ROC-AUC | 83.59% |
| Accuracy | 78.07% |
| Precision | 57.61% |
| Recall | 65.78% |
| F1-Score | 61.42% |

*Note: These are baseline results. Final tuned-model results should be taken from the executed notebook.*

## Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction_Project.ipynb
├── Telco-Customer-Churn.csv
├── README.md
├── Executive_Project_Report.md
│
└── outputs/
    ├── customer_churn_pipeline.joblib
    ├── model_metadata.json
    └── test_customer_churn_predictions.csv
```

## How to Run This Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run all notebook cells.
5. Review the analysis, visualizations, model evaluation, and predictions.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn shap joblib jupyter
```

## Key Learnings
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Machine Learning classification.
- Handling imbalanced datasets.
- Model evaluation and optimization.
- Feature importance and interpretability.
- Building reusable ML pipelines.

## Future Improvements
- Validate the model on time-based customer data.
- Improve probability calibration.
- Deploy the model using Streamlit or Flask.
- Develop a real-time customer churn monitoring dashboard.
- Monitor model drift and retrain periodically.

## Author
**Disha**

Aspiring Data Analyst | Machine Learning | Python | SQL | Power BI

---

**Project:** Customer Churn Prediction  
**Domain:** Telecommunications  
**Category:** Predictive Analytics & Machine Learning
