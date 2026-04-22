Diabetic Retinopathy Prediction

Accuracy: 75% | Records: 6,000 | Tools: Python (Pandas, Scikit-Learn)

Project Overview:

This project focuses on the early detection of Diabetic Retinopathy using clinical patient data. Developed during 
my internship at AI Variant, the model identifies high-risk patients by analyzing key health markers. The entire
workflow—from data cleaning to predictive modeling—was executed in Python.

Data Features & Clinical Logic:

The model evaluates the following features to determine the Prognosis (1 = Risk, 0 = No Risk):

Age: Tracks age-related risk progression.

Systolic BP: Monitors arterial pressure (Target < 120mmHg).

Diastolic BP: Monitors artery stiffness (Target < 80mmHg).

Cholesterol: Evaluates vascular health (Target 125-200 mg/dl).

Technical Workflow:

1. Data Preprocessing (Python/Pandas)
   
Handled a clinical dataset of 6,000 patient records.

Cleaned missing values and performed feature scaling to ensure model stability.

Conducted Exploratory Data Analysis (EDA) to find correlations between BP and Retinopathy.

2. Exploratory Data Analysis (EDA)
   
Utilized Matplotlib and Seaborn to visualize data distributions and risk factors.

3. Machine Learning Modeling
   
Implemented Logistic Regression for binary classification.

Achieved an 75% Accuracy Rate in identifying high-risk patients.

Key Libraries:

Data Handling: pandas, numpy

Visualization: matplotlib, seaborn

Machine Learning: scikit-learn


