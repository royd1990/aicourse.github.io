---
title: "3.2 Recurrent Neural Networks"
parent: "3. Deep-Learning Architectures"
grand_parent: Course Modules
nav_order: 2
permalink: /modules/deep-learning/rnns/
---

# 3.2 Recurrent Neural Networks (RNNs)
{: .fs-8 }

**Week 6** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Explain how RNNs process sequential data through hidden state recurrence
- Describe the vanishing gradient problem and how LSTMs/GRUs address it
- Apply RNNs to time-series forecasting and sequence modelling tasks
- Compare RNNs with other sequential architectures

---

## Prerequisites

- [2.1 From Perceptron to Deep Networks]({% link modules/02-neural-networks/01-perceptron-to-deep-nets.md %})

---

## Topics

### Vanilla RNNs

- Recurrence and hidden state propagation
- Backpropagation through time (BPTT)
- The vanishing and exploding gradient problems

### LSTM and GRU

- Long Short-Term Memory (LSTM) architecture
- Gates: forget, input, output
- Gated Recurrent Units (GRU) as a simplified alternative
- Bidirectional RNNs

### Applications

- Time-series forecasting
- Speech recognition
- Predictive maintenance with sensor data
- Sequence-to-sequence models

---

{: .key_concepts }
> **Key Concepts:** Recurrence, hidden state, BPTT, vanishing gradients, LSTM gates, GRU, bidirectional RNNs, sequence-to-sequence.

---

## Exercises

1. Implement a vanilla RNN cell from scratch and observe the vanishing gradient problem.
2. Train an LSTM on a time-series forecasting task and compare with a simple RNN.
3. Build a sequence-to-sequence model for a simple translation task.

---

## Lab / Hands-On Activity

**Time-Series Forecasting:** Use PyTorch to build an LSTM model that forecasts sensor readings from an industrial dataset. Evaluate prediction quality and compare with baseline methods.

---

## Suggested Readings

- *Deep Learning* — Goodfellow et al., Chapter 10
- Colah's Blog: Understanding LSTM Networks

---

[Previous: Convolutional Neural Networks]({% link modules/03-deep-learning-architectures/01-cnns.md %}){: .btn .btn-outline .mr-2 }
[Next: Transformers and Attention]({% link modules/03-deep-learning-architectures/03-transformers.md %}){: .btn .btn-primary }
