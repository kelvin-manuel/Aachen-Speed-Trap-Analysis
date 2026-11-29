# Aachen Speed Trap Analysis

Data analysis and machine learning on real speed trap data from Aachen (2020–2026), using Python, pandas and scikit-learn.

## Overview
Course project for *Introduction to Data Science* at RWTH Aachen University.
Based on 2,564 mobile speed trap deployments on 160 streets from the Open Data Portal Aachen, we answered two research questions:

1. **Does the city place speed traps to earn money?** (i.e. to maximize the number of captured violations)
2. **Can we predict where the next speed trap will be placed?**

## Key Findings
- **Traps are mostly used on working days:** 2,315 deployments on Monday–Friday vs. only 249 on weekends.
- **A typical deployment catches few violations:** median of 24 violations, and 78% of all deployments record at most 50.
- **No evidence for a revenue motive:** streets that are checked more often do record more violations per deployment (Spearman ρ = 0.43, 95% CI [0.25, 0.57]), but this is explained by traffic volume (ρ = 0.46), not by a higher share of speeding drivers (ρ = −0.08).
- **Predicting trap locations:** a tuned logistic regression reduces the test log-loss from 0.68 (baseline) to 0.60, but a more complex MLP does not rank regions better than a simple recent-frequency baseline (day AUC 0.71 for both).
- **Recently checked streets are avoided:** a stratified permutation test shows that the same street is checked again within a week less often than expected by chance (p ≈ 0.0002), although the effect is small (about 7%).

## Methods
- Exploratory data analysis and visualization (histograms, boxplots, scatter plots)
- Clustering of streets into regions with k-means (elbow method, silhouette score)
- Spearman rank correlation with bootstrap confidence intervals
- Feature engineering with leakage-free time-series features
- Logistic regression, categorical naive Bayes and MLP, tuned with expanding-window cross-validation
- Model evaluation with log-loss, ROC AUC, day AUC, calibration curves and an ablation study
- Stratified permutation test

## Tech Stack
Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · Jupyter Notebook
