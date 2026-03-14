---
title: Tools and Setup
parent: Resources
nav_order: 2
permalink: /resources/tools-setup/
---

# Tools and Setup
{: .fs-8 }

Instructions for setting up your Python development environment for the course labs.

---

## Python Environment

We recommend using Python 3.10+ with a virtual environment or conda.

### Option A: pip + venv

```bash
python -m venv ai-course-env
source ai-course-env/bin/activate   # macOS/Linux
# ai-course-env\Scripts\activate    # Windows

pip install --upgrade pip
pip install numpy pandas matplotlib scikit-learn jupyter
pip install torch torchvision torchaudio
pip install transformers datasets
```

### Option B: conda

```bash
conda create -n ai-course python=3.10
conda activate ai-course

conda install numpy pandas matplotlib scikit-learn jupyter
pip install torch torchvision torchaudio
pip install transformers datasets
```

---

## Core Libraries

| Library | Purpose |
|:--------|:--------|
| **NumPy** | Numerical computing and linear algebra |
| **Pandas** | Data manipulation and analysis |
| **Matplotlib / Seaborn** | Data visualization |
| **Scikit-learn** | Classical ML algorithms and evaluation |
| **PyTorch** | Deep learning framework |
| **Hugging Face Transformers** | Pre-trained models and tokenizers |
| **Jupyter** | Interactive notebooks for labs |

---

## Additional Tools (Module-Specific)

| Module | Additional Libraries |
|:-------|:--------------------|
| 5.1 IIoT | `scipy`, `tslearn` |
| 5.2 Robotics | `gymnasium`, `pybullet` |
| 5.3 Earth Observation | `rasterio`, `geopandas`, `earthengine-api` |
| 6 Ethics | `fairlearn`, `aif360`, `shap` |

---

## Jupyter Notebooks

All course labs are provided as Jupyter notebooks. To start:

```bash
jupyter notebook
```

Or use **JupyterLab** for a more modern interface:

```bash
pip install jupyterlab
jupyter lab
```

---

## IDE Recommendations

- **VS Code** with Python and Jupyter extensions
- **PyCharm Professional** (free for students)
- **Google Colab** for cloud-based execution (no local setup required)
