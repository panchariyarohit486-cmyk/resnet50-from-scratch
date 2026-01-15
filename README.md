# ResNet50 From Scratch – Study Notebook

This repository contains a Jupyter Notebook created **purely for learning and experimentation**.

The goal of this work was to understand how the **ResNet50 architecture behaves when trained from scratch**, instead of using pretrained ImageNet weights.

---

## Why this notebook?

- To study the internal behavior of deep CNN architectures
- To understand the role of **residual (skip) connections**
- To observe training time, convergence, and optimization challenges
- To go beyond transfer learning and learn fundamentals deeply

This is **not a production project**, only a study-oriented experiment.

---

## Dataset

- Source: Kaggle (Sports Balls Multiclass Image Dataset)
- Size: ~9,000 images
- Task: Multiclass image classification

Basic preprocessing such as resizing and normalization was applied.

---

## Model Details

- Architecture: ResNet50
- Training mode: From scratch (no pretrained weights)
- Framework: TensorFlow / Keras
- Loss: Categorical Crossentropy
- Optimizer: Adam

---

## Observations

- Training deep networks from scratch is computationally expensive  
- One epoch took approximately **25 minutes on Colab GPU**
- Residual connections are crucial for stable gradient flow
- Scratch training requires larger datasets and more compute compared to transfer learning

---

## Notes

- This notebook was created for **personal study**
- Results are exploratory, not optimized
- Dataset and model weights are not included in the repository

---

## Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
