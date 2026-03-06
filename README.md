# Credit Risk Segmentation

## Overview

This project analyses borrower characteristics within a consumer credit dataset to explore potential risk patterns within a loan portfolio. Because the dataset does not contain a labelled default variable, a heuristic risk scoring framework was developed to approximate borrower risk exposure.

The analysis demonstrates how loan attributes and borrower characteristics can be combined to identify potential risk segments within a portfolio.

---

## Dataset

The dataset contains borrower information including:

- Age
- Employment category
- Housing status
- Savings and checking account status
- Credit amount
- Loan duration
- Loan purpose

These variables provide insight into borrower profiles and loan characteristics.

---

## Methodology

The analysis followed several key steps:

1. **Data cleaning and preprocessing**
   - Handling missing values
   - Converting categorical variables using dummy encoding

2. **Feature scaling**
   - Normalisation of key numerical variables (credit amount, duration, age)

3. **Risk score construction**
   - A simple weighted risk score was created using loan amount, loan duration, and borrower age

4. **Risk segmentation**
   - Borrowers were segmented into three risk groups (Low, Medium, High) using quantile-based grouping

5. **Exploratory analysis**
   - Visualisations were used to examine how loan characteristics vary across risk segments

---

## Key Findings

- Borrowers in the **high-risk segment tend to take larger loans**.
- **Loan duration increases across risk segments**, indicating greater repayment uncertainty.
- The constructed risk segmentation framework highlights groups of borrowers with greater financial exposure.

---

## Tools Used

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn
## Project Notebook

You can view the full analysis here:

[Credit Risk Segmentation Notebook](Credit_Analysis.ipynb)
