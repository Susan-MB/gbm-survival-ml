                         **Glioblastoma Survival Prediction using Machine Learning**

This project applies ML techniques to predict whether a glioblastoma patient will survive mroe than a year based on clinical and tumor-related features. Th goal was to build a simple but interpretable model for clinical risk stratification.

Dataset
Source - TCGA (The Cancer Genome Atlas)
Contians clinical and survival data for GBM patients
Features include:
- Year of diagnosis
- Tumor Dimensions
- Survival Time Information

Target Variable:
- 0 indicates survival of 1 or less than 1 year
- 1 indicates greater than  a year

Methods
Models used 
- Logistic Regression
- Random Forest Classifier

Evaluation Techniques
- Train-test split (80/20)
- 5-fold Cross Validation
- Confusion Matrix
- ROC-AUC score
- Sensitivity & Specificity

Key Findings
- LR performed slightly better than RF
- Model shows good ability to distinguish between different survival groups
- Tumor-related clinical features are imporatant predictors
- Model is more reliable for risk stratificationt than exact survival prediction

Future Scope
- Add gene expression data
- Use survival analysis (Cox model)
- Improve interpretability with SHAP values
- External validation dataset
- Hyperparameter tuning

Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- SHAP

Author
Susan Maria Binu



