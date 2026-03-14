---
title: "2.1 From Perceptron to Deep Networks"
parent: "2. Neural Networks and Training"
grand_parent: Course Modules
nav_order: 1
permalink: /modules/neural-networks/perceptron-to-deep-nets/
---

# 2.1 From Perceptron to Deep Networks
{: .fs-8 }

**Week 4** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Describe the perceptron algorithm and its limitations
- Explain multi-layer perceptrons and the universal approximation theorem
- Derive the backpropagation algorithm
- Compare activation functions and optimization algorithms

---

## Prerequisites

- [Module 1: Foundations of Machine Learning]({% link modules/01-foundations/index.md %})

---

## Topics

### The Perceptron

- Perceptron algorithm and convergence
- Limitations of linear separators (XOR problem)
- Biological inspiration for artificial neurons

### Multi-Layer Perceptrons (MLPs)

- Hidden layers and network depth
- Universal approximation theorem
- Backpropagation and the chain rule
- Computational graphs

### Activation Functions

- Sigmoid, tanh and their saturation problems
- ReLU and its variants (Leaky ReLU, ELU, GELU)
- Choosing activation functions in practice

### Optimization Algorithms

- Gradient descent and learning rate
- Stochastic gradient descent (SGD) and mini-batches
- Momentum, RMSProp and Adam
- Learning rate schedules

---

{: .key_concepts }
> **Key Concepts:** Perceptron, MLP, backpropagation, chain rule, activation functions (sigmoid, ReLU), SGD, Adam optimizer, learning rate.

---

## Exercises

1. Implement a perceptron from scratch and demonstrate its failure on the XOR problem.
2. Build a two-layer MLP and train it using backpropagation on a non-linearly separable dataset.
3. Compare the convergence of SGD, SGD with momentum, and Adam on a given loss surface.

---

## Lab / Hands-On Activity

**Building Neural Networks from Scratch:** Implement a multi-layer perceptron in NumPy, then replicate the same network in PyTorch. Compare training dynamics with different optimizers.

---

## Suggested Readings

- *Deep Learning* — Goodfellow et al., Chapters 6–8
- 3Blue1Brown: Neural Networks video series

---

[Next: Regularization and Generalization]({% link modules/02-neural-networks/02-regularization.md %}){: .btn .btn-primary }
