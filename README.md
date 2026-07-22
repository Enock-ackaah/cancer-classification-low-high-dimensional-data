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

## Limitations

This study has several limitations that should be considered when interpreting
the results:

- The Breast Tissue dataset contains only 106 observations and 9 predictors.
  Although it represents a relatively low-dimensional classification problem,
  the limited sample size reduces the precision and generalizability of the
  reported performance estimates.

- The osteosarcoma DNA-methylation dataset has an extreme high-dimensional,
  small-sample structure, with approximately 480,000 CpG features but only
  15 samples used in the final classification analysis.

- Model performance in the DNA-methylation analysis was highly sensitive to the
  selected train-test partition. Therefore, high performance under an individual
  split may reflect the specific allocation of samples rather than stable
  predictive ability.

- Principal Component Analysis reduced the dimensionality of the methylation
  data, but it may also have removed potentially relevant information contained
  in the original CpG features. Model performance was also affected by the
  number of principal components retained.

- The study relied primarily on train-test partitioning. More robust evaluation
  strategies, including repeated cross-validation, nested validation, and
  independent external validation, would provide stronger estimates of model
  reliability.

- No independent external dataset was used to determine whether the fitted
  models would generalize to patients or samples obtained from another
  population, institution, or laboratory.

- The models were developed for methodological and educational research. They
  have not been clinically validated and should not be used for diagnosis,
  treatment selection, or other patient-care decisions.

Future research should use larger development cohorts, independent validation
datasets, regularization and feature-selection methods, and more comprehensive
reliability-assessment frameworks.

## Citation

Please cite the original master’s paper as:

> Ackaah, E. K. (2026). *Cancer Classification in Low- and
> High-Dimensional Data: A Comparative Study Using Supervised and
> Semi-Supervised Machine Learning* [Master’s paper, The University
> of Akron].

### BibTeX

```bibtex
@mastersthesis{ackaah2026cancer,
  author  = {Ackaah, Enock Kumi},
  title   = {Cancer Classification in Low- and High-Dimensional Data:
             A Comparative Study Using Supervised and Semi-Supervised
             Machine Learning},
  school  = {The University of Akron},
  year    = {2026},
  address = {Akron, Ohio},
  type    = {Master's Paper}
}
```

A journal manuscript based on this research has been submitted to
*Precision Oncology*. The journal citation and DOI will be added after
publication.

## License

The original code developed for this repository is available under the
[MIT License](LICENSE).

The datasets used in this study were obtained from external sources and remain
subject to the terms, licenses, and citation requirements of their original
providers. The MIT License does not transfer ownership of or grant additional
rights to those datasets.

Unless explicitly stated otherwise, the master’s paper, manuscript text,
tables, figures, and third-party materials are not covered by the software
license. Users should cite the original study and data sources when reusing
the analysis.

## Author

**Enock Kumi Ackaah**  
M.S. in Statistics, The University of Akron  
Applied Statistics | Machine Learning | Biomedical Data Science

- GitHub: [Enock-ackaah](https://github.com/Enock-ackaah)
- LinkedIn: [Enock Kumi Ackaah](https://www.linkedin.com/in/ackaah-enock-kumi)
- Email: kumiackaahenock@gmail.com

**Research Advisor:** Professor Sujay Datta  
Department of Statistics, The University of Akron
