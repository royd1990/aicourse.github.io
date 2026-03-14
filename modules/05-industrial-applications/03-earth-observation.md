---
title: "5.3 Earth Observation and Remote Sensing"
parent: "5. Industrial Applications"
grand_parent: Course Modules
nav_order: 3
permalink: /modules/industrial/earth-observation/
---

# 5.3 Earth Observation and Remote Sensing
{: .fs-8 }

**Week 10** · Lecture + Lab
{: .label .label-blue }

---

## Learning Objectives

- Describe how machine learning is applied to satellite and aerial imagery
- Apply classification algorithms to land-cover mapping tasks
- Perform change detection using multi-temporal remote-sensing data
- Work with open remote-sensing datasets and tools

---

## Prerequisites

- [3.1 Convolutional Neural Networks]({% link modules/03-deep-learning-architectures/01-cnns.md %})
- [1.2 Supervised Learning Essentials]({% link modules/01-foundations/02-supervised-learning.md %})

---

## Topics

### Remote Sensing Fundamentals

- Satellite imagery: optical, radar (SAR), multispectral
- Spatial, spectral and temporal resolution
- Data sources: Sentinel, Landsat, commercial providers

### Land-Cover Classification

- Pixel-based vs. object-based classification
- Feature extraction from spectral bands
- Deep learning for remote sensing (CNNs, U-Net)
- Accuracy assessment and confusion matrices

### Change Detection

- Multi-temporal analysis
- Bi-temporal change detection methods
- Deep learning approaches for change detection
- Applications: deforestation, urbanization, disaster response

### Multi-Source Data Integration

- Fusing optical and radar data
- Combining satellite and ground-truth data
- Challenges: co-registration, atmospheric correction, cloud masking

---

{: .key_concepts }
> **Key Concepts:** Remote sensing, multispectral imagery, land-cover classification, change detection, U-Net, multi-source fusion, Sentinel, Landsat.

---

## Exercises

1. Load and visualize a multispectral satellite image using Python.
2. Train a classifier (random forest or CNN) for land-cover mapping.
3. Perform bi-temporal change detection on a pair of satellite images.

---

## Lab / Hands-On Activity

**Remote Sensing Lab:** Work with open remote-sensing data (e.g., Sentinel-2 via Google Earth Engine or EuroSAT dataset) to classify land cover and detect changes over time.

---

## Suggested Readings

- ESA Sentinel Online documentation
- *Remote Sensing and Image Interpretation* — Lillesand, Kiefer & Chipman
- EuroSAT dataset paper — Helber et al.

---

[Previous: Robotics and Control]({% link modules/05-industrial-applications/02-robotics.md %}){: .btn .btn-outline .mr-2 }
[Next: Ethics, Security and Sustainability]({% link modules/06-ethics-security/index.md %}){: .btn .btn-primary }
