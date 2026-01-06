# 🧬 Raman-GAN: Data Augmentation for Skin Cancer Detection

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Framework](https://img.shields.io/badge/Framework-TensorFlow%202.x-orange)
![Technique](https://img.shields.io/badge/Technique-Generative%20Adversarial%20Networks%20(GANs)-purple)
![Domain](https://img.shields.io/badge/Domain-Biomedical%20Spectroscopy-green)

## 📌 Project Overview
**Raman-GAN** is a research project focused on using **Generative Adversarial Networks (GANs)** to synthesize realistic **Raman Spectra** for skin cancer lesions (Melanoma, BCC, SCC). 

In medical datasets, rare diseases are often underrepresented. This project solves the **Data Imbalance** problem by learning the distribution of real spectral data and generating high-fidelity synthetic samples, improving the performance of downstream diagnostic classifiers.

## ⚙️ Key Methodologies

### 1. Generative Adversarial Network (GAN)
* **Generator:** Takes random noise as input and outputs a 1D spectral sequence (Raman shift intensities).
* **Discriminator:** Tries to distinguish between real patient spectra and synthetic spectra.
* **Objective:** Trained via Minimax game until the generator produces spectra indistinguishable from real data.

### 2. Spectral Preprocessing
* **Smoothing:** Applies **Savitzky-Golay filters** to remove noise from raw spectroscopic data.
* **Normalization:** Standardizes signal intensities for stable GAN training.

### 3. Validation & Analysis
* **PCA Visualization:** Uses **Principal Component Analysis** to verify that generated data overlaps with the manifold of real data (preserving biological features).
* **Metrics:** Evaluates quality using **RMSE** (Root Mean Square Error) and **Frechet Distance**.

## 📂 Dataset
The input data consists of Raman Spectra intensities across various wavenumbers ($cm^{-1}$), categorized into classes like:
* **MEL:** Melanoma
* **CBC:** Basal Cell Carcinoma
* **CEC:** Squamous Cell Carcinoma
* **Normal:** Healthy tissue

## 🚀 How to Run
1.  **Clone the repository**
2.  **Install Dependencies**

## 🛠️ Tech Stack
* **Deep Learning:** TensorFlow, Keras.
* **Data Analysis:** Pandas, NumPy, Scikit-learn (PCA).
* **Signal Processing:** SciPy (Signal smoothing).
* **Visualization:** Matplotlib, Seaborn.

## 📚 References & Acknowledgements
This project is based on the research and code presented in the following paper:
> **"Data augmentation using generative adversarial networks (GANs) for Raman spectral classification"**
> *Chemometrics and Intelligent Laboratory Systems, Volume 229, 2022.*
> [Read the paper on ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0169743922001459?via%3Dihub)

We express our gratitude to the authors for their contributions to the field of Raman Spectroscopy and Machine Learning.