---
title: "1.3 Unsupervised Learning"
parent: "1. Foundations of Machine Learning"
grand_parent: Course Modules
nav_order: 3
permalink: /modules/foundations/unsupervised-learning/
---

# 1.3 Unsupervised Learning
{: .fs-8 }

**Week 3** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Apply k-means and hierarchical clustering to group data points
- Evaluate cluster quality using appropriate metrics
- Perform dimensionality reduction with PCA and t-SNE
- Understand when and why to reduce dimensionality

---

## Prerequisites

- [1.1 Mathematical Preliminaries]({% link modules/01-foundations/01-math-preliminaries.md %})

---

## Topics

### Clustering

- k-Means algorithm and initialization strategies
- Hierarchical clustering (agglomerative, divisive)
- Evaluating cluster quality: silhouette score, elbow method
- Applications: customer segmentation, anomaly detection

### Dimensionality Reduction

- Principal Component Analysis (PCA)
- t-SNE for visualization
- When and why to reduce dimensionality
- Trade-offs: information loss vs. interpretability

---

{: .key_concepts }
> **Key Concepts:** k-Means, hierarchical clustering, silhouette score, PCA, eigendecomposition, t-SNE, curse of dimensionality.

---

## Exercises

1. Apply k-means clustering to a dataset and determine the optimal number of clusters.
2. Perform PCA on a high-dimensional dataset and visualize the first two principal components.
3. Compare t-SNE and PCA visualizations on the same dataset and discuss differences.

---

## Lab / Hands-On Activity

**Clustering and Visualization:** Use scikit-learn to cluster a real-world dataset (e.g., customer data or sensor readings). Apply PCA and t-SNE to visualize high-dimensional data in 2D.

---

## Suggested Readings

- *Pattern Recognition and Machine Learning* — Bishop, Chapter 9
- *Hands-On Machine Learning* — Géron, Chapters 8–9

---

[Previous: Supervised Learning Essentials]({% link modules/01-foundations/02-supervised-learning.md %}){: .btn .btn-outline .mr-2 }
[Next: From Perceptron to Deep Networks]({% link modules/02-neural-networks/01-perceptron-to-deep-nets.md %}){: .btn .btn-primary }
