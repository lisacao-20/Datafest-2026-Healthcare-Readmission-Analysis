# Datafest-2026-Healthcare-Readmission-Analysis

# Overview
This project was completed as part of ASA DataFest 2026, where our team analyzed healthcare encounter data from Stormont Vail Health Hospital to investigate factors associated with patient readmissions. Using logistic regression, we examined demographic and social determinants of health indicators to identify potential predictors of readmission.

# Research Objective
Can we identify patients at risk of readmission following an inpatient stay and help inform targeted follow-up care?

# Methods
**Exploratory Data Analysis**
- Converted categorical social screening responses into binary indicators.
- Grouped related social screening questions into broader social determinants of health domains.
- Investigated missing data, including approximately 12% missingness in age, and considered its impact on the analysis
- Examined correlations between predictors to identify potential multicollinearity
- Explored age groups and readmission patterns to identify potentially meaningful trends

**Logistic Regression**
- Developed a logistic regression generalized linear model (GLM) to predict patient readmissions
- Used an 80/20 training and testing split

**Model Evaluation**
- Compared classification thresholds of 0.5 and 0.009 and found that lower threshold improved detection (77% accuracy vs 84% recall)
- Evaluated accuracy and recall, prioritizing readmission detection

# Recommendations
- Prioritize follow-up care for potentially at-risk patients
- Improve access to outpatient care through transportation assistance
- Encourage physical activity and social connection through community programs
- Promote MyChart (digital platform) activation to improve patient engagement

# Data Restrictions 
The dataset and data analysis are not included due to ASA Datafest data-use and confidentiality requirements. Only presentation materials and findings approved for public sharing are provided in this repository.
