---
title: Scalable Systems
parent: Optional Deep-Dives
nav_order: 3
permalink: /extras/scalable-systems/
---

# Scalable Systems
{: .fs-8 }

**Optional Workshop**
{: .label .label-purple }

---

## Overview

A deep dive into the infrastructure and engineering practices needed to train and deploy AI models at scale, from distributed training to efficient inference on edge devices.

---

## Topics

- Distributed training: data parallelism and model parallelism
- Pipeline parallelism and tensor parallelism
- Inference serving and optimization (quantization, pruning, distillation)
- Edge deployment and optimization for resource-constrained devices
- MLOps: experiment tracking, model versioning, CI/CD for ML

---

{: .key_concepts }
> **Key Concepts:** Data parallelism, model parallelism, quantization, pruning, distillation, edge deployment, MLOps.

---

## Exercises

1. Set up a simple distributed training job using PyTorch DistributedDataParallel.
2. Quantize a pre-trained model and compare inference speed and accuracy.
3. Design an MLOps pipeline for a given model deployment scenario.

---

## Suggested Readings

- PyTorch Distributed Training documentation
- *Efficient Deep Learning* — Menghani (2023)
- MLflow and Weights & Biases documentation
