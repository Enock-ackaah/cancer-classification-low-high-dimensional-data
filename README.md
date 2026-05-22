# Cancer Classification in Low- and High-Dimensional Biomedical Data Using Machine Learning

## Overview

This project investigates the application of supervised machine learning methods for cancer classification using both low-dimensional and high-dimensional biomedical datasets.

The study compares model behavior, classification performance, and stability under different data structures using:

- Breast Tissue Dataset (Low-Dimensional Data)
- DNA Methylation Dataset (High-Dimensional Data)

The project focuses on the challenges associated with biomedical classification, especially in high-dimensional settings where the number of features greatly exceeds the number of samples.

---

## Research Objectives

- Evaluate machine learning methods for cancer classification
- Compare model performance across low- and high-dimensional datasets
- Investigate the impact of dimensionality on predictive performance
- Apply Principal Component Analysis (PCA) to reduce high-dimensional methylation data
- Examine model stability and generalizability

---

## Machine Learning Models Used

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- K-Nearest Neighbors (KNN)

---

## Dimensionality Reduction

Principal Component Analysis (PCA) was applied to the DNA methylation dataset to reduce the dimensionality of CpG methylation features while preserving the majority of the variance in the data.

The first 8 principal components explained approximately 81.6% of the total variance and were used as predictors in the classification models.

---

## Key Findings

### Breast Tissue Dataset
- Random Forest and Linear SVM achieved the strongest classification performance
- Non-linear models handled complex feature relationships more effectively
- KNN performed poorly due to sensitivity to outliers and overlapping classes

### DNA Methylation Dataset
- PCA successfully reduced dimensionality
- Methylation patterns showed potential for distinguishing cancer stages
- Small sample size resulted in unstable model performance
- Evidence of overfitting was observed in some classification settings

---

## Tools and Technologies

- R
- Python
- Machine Learning
- Statistical Modeling
- Principal Component Analysis
- Biomedical Data Analysis

---

## Research Areas

- Statistical Machine Learning
- Biostatistics
- Bioinformatics
- High-Dimensional Data Analysis
- Cancer Classification
- Computational Biology

---

## Repository Structure

```text
presentation/    -> Research presentation slides
code/            -> R and Python implementation
results/         -> Figures, tables, and model outputs
report/          -> Research summaries and documentation
```

---

## Author

**Enock Kumi Ackaah**  
Department of Statistics  
The University of Akron

Supervisor: Dr. Sujay Datta

---

## Future Improvements

- Increase sample size for improved model stability
- Explore deep learning methods
- Implement feature selection approaches
- Apply explainable AI (XAI) techniques
- Extend analysis to additional genomic datasets
