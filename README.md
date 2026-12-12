
# EEG-Based Neural Decoding

Biomedical signal processing, machine learning, and deep learning techniques for EEG-based neural decoding and brain-computer interface (BCI) applications.

Developed as part of the MSc in Biomedical Engineering at KU Leuven.

## Project Overview

This repository explores two applications of neural decoding from multichannel EEG recordings:

- Motor Imagery Decoding
- Auditory Attention Decoding

The project combines classical signal processing, statistical learning, deep learning, and optimization techniques to investigate neural decoding performance, model generalization, and EEG channel selection.

## 1. Motor Imagery Decoding

Classification of imagined left- and right-hand movements from 128-channel EEG recordings.

### Methods

- Common Spatial Patterns (CSP)
- Generalized Eigenvalue Decomposition (GEVD)
- Filter Bank Common Spatial Patterns (FBCSP)
- Log-power feature extraction
- Linear Discriminant Analysis (LDA)

### Analysis

- Spatial filter visualization
- Effect of filter dimensionality on classification accuracy
- Within-subject and cross-subject evaluation
- Model generalization and validation strategies

[View notebook](motor_imagery_decoding.ipynb)

## 2. Auditory Attention Decoding

Identification of an attended speaker from EEG recordings using linear and deep learning approaches.

### Methods

- Least-squares linear regression
- Speech envelope reconstruction
- Correlation-based auditory attention decoding
- Convolutional Neural Networks (CNNs)
- Forward and backward greedy channel selection
- Group-LASSO regularization

### Analysis

- Linear vs. CNN-based decoding performance
- Effect of EEG channel selection on classification accuracy
- Channel redundancy and selected channel subset overlap
- Computational efficiency of channel selection methods

[View notebook](auditory_attention_decoding.ipynb)

## Technical Skills

- Biomedical signal processing
- EEG analysis and neural decoding
- Spatial and spatio-temporal filtering
- Machine learning and deep learning
- Feature extraction and dimensionality reduction
- Numerical optimization and regularization
- Model evaluation and generalization analysis

## Technologies

- Python
- NumPy
- SciPy
- scikit-learn
- Matplotlib
- CVXPY
- Jupyter Notebook / Google Colab

## Repository Structure

| Notebook | Description |
| --- | --- |
| `motor_imagery_decoding.ipynb` | CSP-based motor imagery classification and generalization analysis |
| `auditory_attention_decoding.ipynb` | Linear and CNN-based auditory attention decoding and EEG channel selection |

## Data and Dependencies

The notebooks rely on datasets and the `stbsp` toolbox provided as part of the KU Leuven course.

The original datasets and course-provided toolbox are not distributed in this repository. Access to these resources is required to reproduce the experiments.

## Author and Contribution

**Maria Maistrello**

MSc in Biomedical Engineering — KU Leuven & Politecnico di Milano

This repository contains my individual contributions (Parts 3 and 4) to the university group project *Data-Driven Filter Design for Biomedical Sensor Arrays* at KU Leuven.

[LinkedIn](https://www.linkedin.com/in/maria-maistrello-36b36b2b4/)
