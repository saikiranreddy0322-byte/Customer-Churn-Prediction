# Customer Churn Prediction Using Machine Learning

## Project Overview

This project develops a machine learning solution to identify telecom customers at risk of churn. The objective is to support targeted customer retention strategies through predictive analytics and actionable business insights.

## Dataset

- Dataset: IBM Telco Customer Churn
- Total customers: 7,043
- Original columns: 21
- Input features: 19
- Target variable: Churn
- Customer churn rate: 26.54%

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Methodology

1. Data loading and quality assessment
2. Missing value treatment and data cleaning
3. Exploratory data analysis (EDA)
4. Stratified training and testing split
5. Feature scaling and one-hot encoding
6. Logistic Regression and Random Forest training
7. Model comparison and classification threshold analysis
8. Model evaluation and coefficient interpretation
9. Model persistence and sample customer prediction

## Exploratory Data Analysis

- Approximately 26.54% of customers churned.
- Churned customers had an average tenure of approximately 18 months, compared with 37.6 months for retained customers.
- Month-to-month customers had a churn rate of 42.71%, compared with 11.27% for one-year contracts and 2.83% for two-year contracts.

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 73.8% | 77.0% |
| Precision | 50.4% | 55.9% |
| Recall | 78.3% | 63.4% |
| F1 Score | 0.614 | 0.594 |
| ROC AUC | 0.842 | 0.823 |

Logistic Regression was selected because of its higher recall, F1 score, ROC AUC and interpretability.

A classification threshold of 0.50 was selected to prioritise identifying customers at risk of churn.

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

The selected model correctly identified 293 out of 374 customers who churned in the test dataset.

- True Positives: 293
- True Negatives: 747
- False Positives: 288
- False Negatives: 81

## ROC Curve

![ROC Curve](images/roc_curve.png)

The model achieved an ROC AUC of 0.842, demonstrating good discrimination between churners and non-churners.

## Feature Interpretation

![Feature Importance](images/feature_importance.png)

Key model associations include:

- Shorter customer tenure and higher predicted churn risk.
- Month-to-month contracts and higher predicted churn risk.
- Two-year contracts and lower predicted churn risk.
- Differences in predicted churn risk across internet service categories.

## Business Recommendations

- Prioritise retention campaigns for customers with shorter tenure.
- Test incentives for month-to-month customers to adopt longer contracts.
- Investigate customer satisfaction among fiber optic subscribers.
- Monitor retention campaign costs and false-positive predictions.

## Sample Customer Prediction

The saved model was tested using a hypothetical customer profile.

| Attribute | Value |
|---|---|
| Tenure | 3 months |
| Contract | Month-to-month |
| Internet service | Fiber optic |
| Monthly charges | 95.00 |
| Model churn score | 89.19% |
| Classification threshold | 0.50 |
| Prediction | Churn |
| Risk status | At Risk |
| Recommended action | Retention campaign |

The model classified the customer as at risk and suggested consideration for a retention campaign.

## Model Persistence

The trained Logistic Regression pipeline was saved using Joblib.

- Model file: churn_model.pkl
- File size: 7.7 KB
- Classification threshold: 0.50
- Transformed features: 45

The saved model was successfully reloaded and verified to reproduce the original model predictions without retraining.

## Project Structure

```
Customer_Churn_Prediction/
├── data/
├── images/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── feature_importance.png
├── models/
│   └── churn_model.pkl
├── notebooks/
├── requirements.txt
└── README.md
```

## How to Run

1. Download or clone the repository.
2. Obtain the IBM Telco Customer Churn dataset and place the CSV file in the data folder.
3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook inside the notebooks folder.
6. Execute all cells in order.

## Limitations

- The test dataset was examined multiple times during model development, limiting the independence of the reported evaluation.
- Model scores have not been calibrated as real-world churn probabilities.
- Correlated features and redundant categorical indicators affect coefficient interpretation.
- Feature associations do not establish causation.
- Business recommendations require further testing to establish their effectiveness.

## Future Improvements

- Hyperparameter optimisation using cross-validation.
- Probability calibration.
- Independent external validation.
- Cost-sensitive classification threshold optimisation.
- Interactive customer churn dashboard using Power BI.
- Model deployment using Streamlit.

## Conclusion

This project demonstrates an end-to-end machine learning workflow covering data cleaning, exploratory analysis, predictive modelling, model evaluation, business interpretation and model persistence.

The results illustrate how machine learning can support data-driven customer retention decisions in the telecommunications industry.