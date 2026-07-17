**# Thiranex Real-World Data Project — Health Domain

## Predicting Breast Cancer Diagnosis from Patient Tumor Measurements
**File:** `Task4_Health_Real_World_Project.ipynb`

End-to-end applied data science project using the Wisconsin Breast Cancer Diagnostic dataset —
569 patient records with 30 tumor measurements (cell radius, texture, smoothness, concavity, etc.)
used to classify diagnoses as malignant or benign.

## Key Steps
- Data quality check: missing values and duplicates
- Statistical summary of tumor measurement features
- Visualizing diagnosis distribution and feature distributions by diagnosis
- Correlation analysis to identify the most predictive features
- Building and comparing two classification models: Logistic Regression and Random Forest
- Model evaluation: confusion matrices, classification report, ROC curve and AUC
- Feature importance ranking
- Written conclusions with clinical context

## Key Findings
- Both models achieve high accuracy (95%+) at distinguishing malignant from benign tumors
- Cell shape irregularity (worst concave points, worst perimeter, worst radius) are the strongest predictors
- ROC-AUC confirms strong separability between the two diagnosis classes
- In a real clinical deployment, false negatives (missed malignant cases) matter more than overall accuracy

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn, scikit-learn

## Folder Structure
├── Task4_Health_Real_World_Project.ipynb
├── breast_cancer_patient_data.csv
└── plots/          # saved chart images**
