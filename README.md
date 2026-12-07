# Modified Model – V3

## Project
AI-Driven Predictive Failure Detection in Progressive Kubernetes Deployments

## Overview
This notebook presents an improved experimental approach to classifying normal and error-related application logs using machine learning.

## Dataset
- Total records: 17,974
- Normal records (label 0): 9,629
- Error records (label 1): 8,345

The existing label column is used as the target variable. HTTP status codes are treated as input features and are not used to generate labels.

## Experiments
1. Logistic Regression, Random Forest, and Linear SVM comparison.
2. Feature comparison using method, path, and status.
3. Five-fold Stratified Group Cross-Validation.
4. Evaluation using accuracy, precision, recall, and F1-score.

## Current Best Result
Logistic Regression with Method + Path + Status:

- Accuracy: 93.33%
- Precision: 99.20%
- Recall: 83.21%
- F1-score: 87.57%

These are preliminary cross-validation results. Further experiments are required to investigate early failure prediction using information available before a failure occurs.
