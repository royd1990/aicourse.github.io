---
title: "3.1 Convolutional Neural Networks"
parent: "3. Deep-Learning Architectures"
grand_parent: Course Modules
nav_order: 1
permalink: /modules/deep-learning/cnns/
---

# 3.1 Convolutional Neural Networks (CNNs)
{: .fs-8 }

**Week 5–6** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Explain the convolution operation and its role in feature extraction
- Describe pooling layers and their effect on spatial dimensions
- Recognize common CNN architectures (LeNet-5, VGG, ResNet)
- Apply CNNs to image classification and industrial inspection tasks

---

## Prerequisites

- [Module 2: Neural Networks and Training]({% link modules/02-neural-networks/index.md %})

---

## Topics

### Convolution and Feature Extraction

- Convolutional layers and filter (kernel) operations
- Stride, padding and output dimensions
- Feature maps and learned representations

### Pooling and Architecture Design

- Max pooling and average pooling
- Receptive fields and network depth
- Fully connected layers vs. global average pooling

### Classic CNN Architectures

- LeNet-5: the pioneering architecture
- VGG: depth and simplicity
- ResNet: residual connections and skip connections
- Modern variants: EfficientNet, ConvNeXt

### Applications

- Image classification and object detection
- Industrial inspection and quality control
- Transfer learning and fine-tuning pre-trained models

---

{: .key_concepts }
> **Key Concepts:** Convolution, kernels/filters, feature maps, pooling, stride, padding, residual connections, transfer learning.

---

## Exercises

1. Visualize the filters learned by the first convolutional layer of a pre-trained model.
2. Build a CNN from scratch for a small image classification task (e.g., CIFAR-10).
3. Apply transfer learning with a pre-trained ResNet to an industrial inspection dataset.

---

## Lab / Hands-On Activity

**Image Classification Pipeline:** Build and train a CNN using PyTorch on an image dataset. Experiment with architecture choices, then apply transfer learning using a pre-trained model.

---

## Suggested Readings

- *Deep Learning* — Goodfellow et al., Chapter 9
- Stanford CS231n: Convolutional Neural Networks for Visual Recognition

---

[Next: Recurrent Neural Networks]({% link modules/03-deep-learning-architectures/02-rnns.md %}){: .btn .btn-primary }
