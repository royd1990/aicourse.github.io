---
title: "3.3 Transformers and Attention"
parent: "3. Deep-Learning Architectures"
grand_parent: Course Modules
nav_order: 3
permalink: /modules/deep-learning/transformers/
---

# 3.3 Transformers and Attention Mechanisms
{: .fs-8 }

**Week 6–7** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Explain the self-attention mechanism and its computational properties
- Describe the encoder–decoder transformer architecture
- Understand positional encoding and why it is necessary
- Compare transformers with RNNs in terms of parallelization and context

---

## Prerequisites

- [3.2 Recurrent Neural Networks]({% link modules/03-deep-learning-architectures/02-rnns.md %})

---

## Topics

### Attention Mechanisms

- Dot-product attention and scaled attention
- Multi-head attention
- From RNN attention to self-attention

### The Transformer Architecture

- Encoder and decoder stacks
- Positional encoding (sinusoidal and learned)
- Layer normalization and residual connections
- Causal masking for autoregressive generation

### Training and Scaling

- Pre-training objectives (masked language modelling, causal LM)
- Training strategies and computational costs
- Quadratic complexity and efficiency improvements (sparse attention, flash attention)

### Evolution and Impact

- From sequence-to-sequence RNNs to transformers
- BERT, GPT and the pre-training revolution
- Vision Transformers (ViT) and multimodal models

---

{: .key_concepts }
> **Key Concepts:** Self-attention, multi-head attention, positional encoding, encoder-decoder, causal masking, pre-training, quadratic complexity.

---

## Exercises

1. Compute scaled dot-product attention by hand for a small example.
2. Implement a single transformer encoder block in PyTorch.
3. Compare the training efficiency of a transformer vs. an LSTM on a sequence task.

---

## Lab / Hands-On Activity

**Transformer from Scratch:** Implement core transformer components (attention, positional encoding, encoder block) in PyTorch and train a small model on a text dataset.

---

## Suggested Readings

- *Attention Is All You Need* — Vaswani et al. (2017)
- The Illustrated Transformer — Jay Alammar
- *Deep Learning* — Goodfellow et al., Chapter 12

---

[Previous: Recurrent Neural Networks]({% link modules/03-deep-learning-architectures/02-rnns.md %}){: .btn .btn-outline .mr-2 }
[Next: Generative Models]({% link modules/03-deep-learning-architectures/04-generative-models.md %}){: .btn .btn-primary }
