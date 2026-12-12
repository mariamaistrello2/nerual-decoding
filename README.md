
# Biomedical Signal Processing & Neural Decoding

A collection of data-driven signal processing and machine
learning methods applied to biomedical sensor arrays, with
a focus on EEG processing and brain-computer interfaces (BCIs).

Developed as part of the MSc in Biomedical Engineering
at KU Leuven.

## Project Overview

This project explores four applications of biomedical
signal processing, ranging from artifact removal and spike
sorting to EEG-based neural decoding.

| Part | Topic | Methods |
| --- | --- | --- |
| 1 | EEG Artifact Removal | CCA, GEVD-MWF |
| 2 | Threshold-Based Spike Sorting | Matched Filtering, Max-SNR, Max-SPIR |
| 3 | Motor Imagery Decoding | CSP, FBCSP, LDA |
| 4 | Auditory Attention Decoding | Linear Regression, CNN, Group-LASSO |

## My Contribution

This project was developed collaboratively as a university
group assignment. My individual contributions focused on
Parts 3 and 4, covering EEG-based neural decoding,
machine learning, and channel selection.

### Part 3 — Motor Imagery Decoding

Classification of imagined left- and right-hand movements
from 128-channel EEG recordings.

- Implementation of Common Spatial Patterns (CSP)
  using generalized eigenvalue decomposition.
- Spatial filtering and log-power feature extraction.
- Filter Bank Common Spatial Patterns (FBCSP) combined
  with Linear Discriminant Analysis (LDA).
- Analysis of the impact of spatial filter dimensionality
  on classification performance.
- Within-subject and cross-subject evaluation.
- Investigation of generalization and potential biases
  in EEG decoding.

[View notebook](notebooks/03_motor_imagery_decoding.ipynb)

### Part 4 — Auditory Attention Decoding

Identification of an attended speaker from multichannel
EEG recordings using stimulus reconstruction and
classification methods.

- Least-squares linear decoding for speech envelope
  reconstruction.
- Correlation-based auditory attention decoding.
- Training and evaluation of a CNN-based decoder.
- Comparison of linear and deep learning approaches.
- EEG channel selection using:
  - Forward greedy selection
  - Backward greedy selection
  - Group-LASSO
- Analysis of decoding accuracy, channel redundancy,
  and computational efficiency.

[View notebook](notebooks/04_auditory_attention_decoding.ipynb)

## Technologies

- Python
- NumPy
- SciPy
- scikit-learn
- Matplotlib
- CVXPY

## Repository Structure

- `notebooks/`: Signal processing and neural decoding
  implementations.
- `figures/`: Selected visualizations and results.
- `requirements.txt`: Python dependencies.

## Data and Dependencies

This project uses datasets and the `stbsp` toolbox provided
as part of the KU Leuven course.

The original datasets and course-provided toolbox are not
distributed in this repository. Access to these resources
is required to reproduce the full experiments.

## Acknowledgments

Developed as part of the Data-Driven Filter Design for
Biomedical Sensor Arrays assignment at KU Leuven.

Credit to all group members for their respective
contributions.
