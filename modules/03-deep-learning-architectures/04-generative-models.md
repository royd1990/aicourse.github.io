---
title: "3.4 Generative Models"
parent: "3. Deep-Learning Architectures"
grand_parent: Course Modules
nav_order: 4
permalink: /modules/deep-learning/generative-models/
---

# 3.4 Generative Models
{: .fs-8 }

**Week 7** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Explain the difference between discriminative and generative models
- Describe autoencoders, VAEs and their latent-space representations
- Understand the GAN training framework and its challenges
- Explain diffusion models and their role in modern content generation

---

## Prerequisites

- [3.1 Convolutional Neural Networks]({% link modules/03-deep-learning-architectures/01-cnns.md %})
- [2.2 Regularization and Generalization]({% link modules/02-neural-networks/02-regularization.md %})

---

## Topics

### Autoencoders and VAEs

- Autoencoder architecture: encoder, bottleneck, decoder
- Variational autoencoders (VAEs) and the reparameterization trick
- Latent-space interpolation and generation

### Generative Adversarial Networks (GANs)

- Generator and discriminator roles
- Adversarial training dynamics
- Mode collapse and training instability
- Variants: DCGAN, StyleGAN, conditional GANs

### Diffusion and Score-Based Models

- Forward diffusion process (adding noise)
- Reverse denoising process (generation)
- Score matching and denoising score matching
- Applications: image generation, inpainting, super-resolution

---

{: .key_concepts }
> **Key Concepts:** Autoencoders, latent space, VAE, reparameterization trick, GAN, adversarial training, mode collapse, diffusion process, denoising.

---

## Exercises

1. Train a simple autoencoder on MNIST and visualize the latent space.
2. Implement a basic GAN and generate synthetic handwritten digits.
3. Compare samples from a VAE and a GAN trained on the same dataset.

---

## Lab / Hands-On Activity

**Generative Model Playground:** Experiment with pre-trained generative models (VAE, GAN, diffusion) to generate synthetic images. Explore latent-space manipulation and conditional generation.

---

## Suggested Readings

- *Deep Learning* — Goodfellow et al., Chapter 14 (Autoencoders), Chapter 20 (Generative Models)
- *Denoising Diffusion Probabilistic Models* — Ho et al. (2020)

---

[Previous: Transformers and Attention]({% link modules/03-deep-learning-architectures/03-transformers.md %}){: .btn .btn-outline .mr-2 }
[Next: LLMs and GPT]({% link modules/04-modern-ai-tools/01-llms-and-gpt.md %}){: .btn .btn-primary }
