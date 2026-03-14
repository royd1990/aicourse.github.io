---
title: "4.1 LLMs and GPT"
parent: "4. Modern AI Tools and LLMs"
grand_parent: Course Modules
nav_order: 1
permalink: /modules/modern-ai/llms-and-gpt/
---

# 4.1 Large Language Models and GPT
{: .fs-8 }

**Week 7–8** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Explain the architecture and training pipeline of large language models
- Describe tokenization, embeddings and decoding strategies
- Compare open-source and proprietary LLM offerings
- Evaluate the capabilities and limitations of current LLMs

---

## Prerequisites

- [3.3 Transformers and Attention]({% link modules/03-deep-learning-architectures/03-transformers.md %})

---

## Topics

### LLM Architecture

- Transformer decoder stacks for causal language modelling
- Tokenization: BPE, WordPiece, SentencePiece
- Token embeddings and positional encodings
- Causal masks and autoregressive generation

### Training Pipeline

- Pre-training on large text corpora
- Fine-tuning for downstream tasks
- Instruction tuning and alignment
- Scaling laws and emergent capabilities

### Decoding Strategies

- Greedy decoding
- Beam search
- Temperature sampling, top-k and top-p (nucleus) sampling

### The LLM Landscape

- GPT series (OpenAI)
- Open-source models: Llama, Falcon, Mistral
- Comparison of capabilities, licensing and costs

---

{: .key_concepts }
> **Key Concepts:** Causal language model, tokenization (BPE), embeddings, pre-training, fine-tuning, scaling laws, decoding strategies, open-source vs. proprietary.

---

## Exercises

1. Tokenize a text passage using different tokenizers and compare vocabulary sizes.
2. Experiment with decoding strategies (greedy, beam search, sampling) and compare output quality.
3. Compare the output of an open-source LLM with a proprietary offering on the same prompt.

---

## Lab / Hands-On Activity

**Exploring LLMs:** Use the Hugging Face Transformers library to load and interact with a pre-trained language model. Experiment with tokenization, generation parameters and prompt design.

---

## Suggested Readings

- GPT-3 paper: *Language Models are Few-Shot Learners* — Brown et al. (2020)
- Llama technical reports
- Hugging Face documentation: Transformers library

---

[Next: Prompt Engineering]({% link modules/04-modern-ai-tools/02-prompt-engineering.md %}){: .btn .btn-primary }
