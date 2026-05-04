# 732A82 Deep Learning - Lab 5 Transformers & Vision Transformers

This repository contains my work for **Lab 5** in the course **732A82** at Linköping University, Statistics and Machine Learning Master's Programme. The main assignment is implemented in the Jupyter notebook and is shared here as part of my portfolio.


> **Collaboration note:** This lab assignment was completed as a **group of two**.

## What I worked on
- Built a **Vision Transformer (ViT)** for CIFAR‑10 image classification.
- Implemented **scaled dot‑product attention** and **multi‑head attention** from scratch.
- Designed **Transformer blocks** with residual connections, layer norm, and MLP.
- Implemented **patch extraction** and **patch embedding**, including a learnable class token.
- Assembled a **TinyViT** model and tested its components end‑to‑end.

## What I learned
- How self‑attention replaces convolution by modeling long‑range dependencies.
- Why scaled dot‑product attention is parallelizable but quadratic in sequence length.
- How multi‑head attention captures different feature subspaces.
- How patch tokenization enables transformers to process images.
- How class tokens and positional embeddings support global image classification.

## Repository Structure
- `Vision_transformers.ipynb` — main lab notebook.
- `Vision_transformers_ori.ipynb` — the original notebook from the professor before modification by the students.
- `utilities.py` — attention, transformer, and ViT helper code.
- `NLP_text.txt` — placeholder text input for exercises.

## Notes
- This repository is shared for educational and portfolio purposes.
- The implementation details and experiments are documented directly in the notebook.
- Appropriate python version is needed to run tensorflow
