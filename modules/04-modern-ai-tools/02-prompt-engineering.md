---
title: "4.2 Prompt Engineering"
parent: "4. Modern AI Tools and LLMs"
grand_parent: Course Modules
nav_order: 2
permalink: /modules/modern-ai/prompt-engineering/
---

# 4.2 Prompt Engineering and Fine-Tuning
{: .fs-8 }

**Week 8** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Design effective prompts for different tasks and models
- Apply techniques like few-shot prompting, chain-of-thought and role prompting
- Explain instruction tuning and RLHF
- Evaluate and iterate on prompt quality

---

## Prerequisites

- [4.1 LLMs and GPT]({% link modules/04-modern-ai-tools/01-llms-and-gpt.md %})

---

## Topics

### Prompt Design Principles

- Zero-shot, one-shot and few-shot prompting
- System prompts and role setting
- Structured output formatting
- Prompt templates and reusability

### Advanced Prompting Techniques

- Chain-of-thought reasoning
- Self-consistency and verification
- Retrieval-augmented generation (RAG)
- Tool use and function calling

### Customizing Models

- Instruction tuning
- Reinforcement Learning from Human Feedback (RLHF)
- Parameter-efficient fine-tuning (LoRA, QLoRA)
- When to fine-tune vs. when to prompt

---

{: .key_concepts }
> **Key Concepts:** Few-shot prompting, chain-of-thought, RAG, instruction tuning, RLHF, LoRA, prompt evaluation.

---

## Exercises

1. Design prompts for three different tasks (summarization, classification, code generation) and compare results.
2. Implement a chain-of-thought prompt and evaluate its effect on reasoning tasks.
3. Set up a simple RAG pipeline using a vector store and an LLM.

---

## Lab / Hands-On Activity

**Prompt Engineering Workshop:** Systematically experiment with prompt design techniques on a range of tasks. Build a simple RAG pipeline that retrieves relevant documents before generating answers.

---

## Suggested Readings

- *Prompt Engineering Guide* (DAIR.AI)
- *Training Language Models to Follow Instructions with Human Feedback* — Ouyang et al. (2022)
- *LoRA: Low-Rank Adaptation of Large Language Models* — Hu et al. (2021)

---

[Previous: LLMs and GPT]({% link modules/04-modern-ai-tools/01-llms-and-gpt.md %}){: .btn .btn-outline .mr-2 }
[Next: Chatbots and Conversational AI]({% link modules/04-modern-ai-tools/03-chatbots.md %}){: .btn .btn-primary }
