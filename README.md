
# EEG-Based Neural Decoding

Biomedical signal processing, machine learning, and deep learning for EEG-based neural decoding and brain-computer interface (BCI) applications.

Developed as part of the course *Selected Topics in Biomedical Signal Processing* at KU Leuven (2026–2027).

## Project Overview

This repository investigates two applications of neural decoding from multichannel EEG recordings:

- Motor Imagery Decoding
- Auditory Attention Decoding

The project combines spatial filtering, statistical learning, deep learning, and numerical optimization, with a focus on model generalization, dimensionality reduction, and computational efficiency.

## 1. Motor Imagery Decoding

Classification of imagined left- and right-hand movements from 128-channel EEG recordings.

### Methodology

- Common Spatial Patterns (CSP) implementation using generalized eigenvalue decomposition.
- Filter Bank Common Spatial Patterns (FBCSP).
- Log-power feature extraction.
- Linear Discriminant Analysis (LDA).
- Spatial filter dimensionality analysis.
- Within-subject and cross-subject validation.

### Results

| Training Subject | Test Subject | Test Accuracy |
| --- | --- | ---: |
| Subject 2 | Subject 2 | 95.51% |
| Subject 3 | Subject 3 | 98.95% |
| Subject 2 | Subject 3 | 50.53% |
| Subject 3 | Subject 2 | 49.44% |

![Within-subject and cross-subject performance](figures/cross_subject_performance.png)

The FBCSP-LDA pipeline achieved high within-subject classification accuracy. However, cross-subject performance dropped to approximately chance level, highlighting the challenges associated with inter-subject EEG variability.

![Effect of CSP filter dimensionality](figures/csp_filter_dimension.png)

For Subject 3, high classification accuracy was already achieved with a single CSP filter per class and frequency band. Increasing the filter dimensionality did not consistently improve generalization.

**Key findings:**

- High subject-specific decoding performance.
- Limited cross-subject generalization.
- Increasing model dimensionality may lead to overfitting.
- Appropriate train-test splitting is essential for reliable EEG decoding evaluation.

[View notebook](motor_imagery_decoding.ipynb)

## 2. Auditory Attention Decoding

Identification of an attended speaker from multichannel EEG recordings using linear stimulus reconstruction and deep learning.

### Methodology

- Spatio-temporal EEG feature representation.
- Least-squares regression for speech envelope reconstruction.
- Correlation-based auditory attention decoding.
- Training and evaluation of a CNN-based decoder.
- Comparison of linear and nonlinear decoding approaches.

### Linear vs. CNN-Based Decoding

| Model | Parameters | Reported Test Accuracy |
| --- | ---: | ---: |
| Linear decoder | 320 | 77.00% |
| CNN | 4,699 | 72.22% |

![Linear vs CNN performance](figures/linear_vs_cnn.png)

The linear decoder achieved higher overall reported test accuracy with substantially fewer parameters. The CNN exhibited more consistent performance across recording conditions, but the training-validation gap suggested potential overfitting in the limited-data setting.

### EEG Channel Selection

Three channel selection strategies were investigated:

- Forward greedy selection
- Backward greedy selection
- Group-LASSO regularization

![Channel selection comparison](figures/channel_selection.png)

Forward greedy selection and group-LASSO achieved approximately 80% decoding accuracy with fewer than 20 of the original 64 EEG channels.

Channel subsets were also compared using Jaccard similarity to investigate channel redundancy and differences between selection strategies.

**Key findings:**

- Comparable or improved decoding performance with substantially fewer EEG channels.
- Different channel subsets can provide similar decoding performance.
- Forward greedy selection offered the best observed trade-off between decoding performance and computational efficiency.

[View notebook](auditory_attention_decoding.ipynb)

## Technologies

- Python
- NumPy
- SciPy
- scikit-learn
- Matplotlib
- CVXPY
- Jupyter Notebook / Google Colab

## Repository Structure

| File | Description |
| --- | --- |
| `motor_imagery_decoding.ipynb` | CSP-based motor imagery decoding and generalization analysis |
| `auditory_attention_decoding.ipynb` | Linear and CNN-based auditory attention decoding and channel selection |
| `figures/` | Selected experimental results and visualizations |

## Data and Reproducibility

The notebooks rely on datasets and the `stbsp` toolbox provided as part of the KU Leuven course.

These resources are not distributed in this repository. Access to the original resources is required to reproduce the experiments.

## Author and Contribution

**Maria Maistrello**

MSc in Biomedical Engineering — KU Leuven & Politecnico di Milano

This repository contains my individual contributions (Parts 3 and 4) to the collaborative university project *Data-Driven Filter Design for Biomedical Sensor Arrays*, developed together with Karolien Poppeliers.

Course-provided classification pipelines, model architectures, and utility functions are acknowledged in the notebooks where applicable.

[LinkedIn](https://www.linkedin.com/in/maria-maistrello-36b36b2b4/)
