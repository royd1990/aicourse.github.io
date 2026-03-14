---
title: "1.2 Supervised Learning Essentials"
parent: "1. Foundations of Machine Learning"
grand_parent: Course Modules
nav_order: 2
permalink: /modules/foundations/supervised-learning/
---

# 1.2 Supervised Learning Essentials
{: .fs-8 }

**Week 2** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Derive and implement linear regression using the normal equation and gradient descent
- Explain logistic regression and apply it to binary classification tasks
- Train decision tree and ensemble models (random forests, boosting)
- Evaluate models using appropriate metrics and understand the bias–variance trade-off

---

## Prerequisites

- [1.1 Mathematical Preliminaries]({% link modules/01-foundations/01-math-preliminaries.md %})

---

## Topics

### Regression

- Linear regression and the normal equation
- Least-squares estimation and regularization
- Polynomial regression and feature engineering
- Evaluation: MSE, RMSE, R²

### Classification

- Logistic regression and the logistic function
- Decision boundaries and loss functions (cross-entropy)
- Evaluation metrics: accuracy, precision, recall, F1, ROC curves

### Decision Trees and Ensembles

- Decision tree construction and pruning
- Random forests and bagging
- Gradient boosting (XGBoost, LightGBM)
- Overfitting and the bias–variance trade-off

---

{: .key_concepts }
> **Key Concepts:** Normal equation, gradient descent, logistic function, cross-entropy loss, decision boundaries, random forests, boosting, bias–variance trade-off.

---

## Exercises

1. Implement linear regression from scratch and compare with scikit-learn's implementation.
2. Train a logistic regression classifier on a binary dataset and plot the ROC curve.
3. Compare a single decision tree with a random forest on a provided dataset.

---

## Lab / Hands-On Activity

**Scikit-Learn Supervised Learning:** Build regression and classification pipelines using scikit-learn. Experiment with different models, hyperparameters and evaluation metrics on real-world datasets.

---

## Suggested Readings

- *Hands-On Machine Learning* — Géron, Chapters 1–7
- *An Introduction to Statistical Learning* — James et al., Chapters 2–5

---

[Previous: Mathematical Preliminaries]({% link modules/01-foundations/01-math-preliminaries.md %}){: .btn .btn-outline .mr-2 }
[Next: Unsupervised Learning]({% link modules/01-foundations/03-unsupervised-learning.md %}){: .btn .btn-primary }
