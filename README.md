# Neuroengineering & Rehab Core 🧠🦾

### Computational Intelligence for Hemiplegia Recovery

This repository serves as the central research hub for my transition into **Neural Engineering**. It integrates **Mathematical Modeling**, **Digital Signal Processing (DSP)**, and **Machine Learning** to decode motor intent from neural signals for assistive technology applications.

---

## 🎯 Research Objective
To develop robust algorithms capable of translating EEG/EMG data into functional commands for robotic orthoses, specifically targeting **Hemiplegia** and **Hemispatial Neglect** rehabilitation.

---

## 🔬 Mathematical & Computational Pillars

### 1. Signal Processing (DSP)
Implementation of spatial and temporal filters to isolate motor-related cortical rhythms (Mu and Beta bands). 
* **Focus:** Butterworth IIR filters, Notch filters (60Hz), and Wavelet Denoising.
* **Mathematical Rigor:** Applying the Discrete Fourier Transform (DFT) to analyze spectral density:
  $$X_k = \sum_{n=0}^{N-1} x_n \cdot e^{-\frac{i2\pi}{N}kn}$$

### 2. Dimensionality Reduction & Spatial Filtering
Using **Common Spatial Patterns (CSP)** to maximize the variance between "rest" and "motor imagery" classes.
* **Algebraic Foundation:** Solving the generalized eigenvalue problem to find spatial filters $W$ that extremize the variance ratio between two task conditions.

### 3. Machine Learning for Neural Decoding
Classifying intent using Linear Discriminant Analysis (LDA) and Support Vector Machines (SVM), validated through **Leave-One-Subject-Out (LOSO)** cross-validation to ensure clinical generalizability.

---

## 📂 Repository Structure

* `/dsp-foundations/`: Python scripts for filtering and spectral analysis.
* `/math-intuition/`: Jupyter Notebooks documenting challenges in Linear Algebra and Calculus applied to BCI.
* `/decoding-models/`: Machine Learning pipelines for intent classification.
* `/technical-reports/`: Formal documentation of experiments typeset in **LaTeX**.

---

## 🛠 Tech Stack
* **Language:** Python (MNE-Python, SciPy, Scikit-learn, NumPy).
* **Modeling:** Matplotlib/Seaborn for physiological data visualization.
* **Documentation:** LaTeX for high-precision reporting.

---

## 🧬 Biological Context (MSc Bridge)
Leveraging my Master’s expertise in **physiological adaptation** and **strength training**, this project interprets neural commands not just as data points, but as the primary drivers of neuromuscular plasticity and functional recovery.

---
*"Translating mathematical precision into the building blocks of neurorehabilitation."*
