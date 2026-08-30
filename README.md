

An interpretable machine-learning research prototype for distinguishing Alzheimer’s disease (AD) from healthy controls using participant-level features derived from resting-state scalp EEG.

> **Research use only:** This project is not a medical device and must not be used for diagnosis, treatment decisions or individual clinical assessment.

## Project overview

The project uses the open-access [OpenNeuro ds004504 dataset](https://openneuro.org/datasets/ds004504) to examine whether compact spectral EEG features can separate participants with Alzheimer’s disease from healthy controls. The workflow:

- loads preprocessed, eyes-closed EEG recordings;
- applies a common-average reference and a 1–45 Hz band-pass filter;
- extracts 37 participant-level spectral and signal-summary features;
- compares Random Forest and regularised Logistic Regression models;
- evaluates whether age explains the classification performance;
- interprets the fitted Logistic Regression coefficients; and
- exports the trained model and a Gradio demonstration application.

Each participant contributes one feature row. This avoids the segment-level leakage that can occur when epochs from the same person appear in both training and validation data.

## Dataset

The source dataset contains routine eyes-closed EEG recordings from 88 participants:

| Group | Participants |
|---|---:|
| Alzheimer’s disease | 36 |
| Frontotemporal dementia | 23 |
| Healthy controls | 29 |
| **Total** | **88** |

The binary analysis in this notebook uses the **65 participants with Alzheimer’s disease or healthy-control labels**. The frontotemporal-dementia group is retained in the extracted feature table but excluded from the binary models.

The recordings use 19 standard scalp channels at a 500 Hz sampling rate. The dataset is distributed under a CC0 licence. See the [dataset paper](https://doi.org/10.3390/data8060095) and [OpenNeuro DOI](https://doi.org/10.18112/openneuro.ds004504.v1.0.9) for full acquisition and preprocessing details.

## Methods

### EEG preprocessing

1. Select EEG channels.
2. Apply a common-average reference.
3. Band-pass filter from 1 to 45 Hz.
4. Estimate power spectral density using Welch’s method with two-second windows.

### Feature engineering

The notebook produces 37 features for each participant:

- absolute power summaries—mean, standard deviation, median and maximum—for delta, theta, alpha, beta and gamma bands;
- mean and standard deviation of relative power for each frequency band;
- theta/alpha, delta/alpha and slow/fast power ratios; and
- overall signal mean, standard deviation, variance and peak-to-peak amplitude.

Frequency bands are defined as delta 1–4 Hz, theta 4–8 Hz, alpha 8–13 Hz, beta 13–30 Hz and gamma 30–45 Hz.

### Model evaluation

Models are evaluated using shuffled, stratified five-fold cross-validation with a fixed random seed. Class weighting is used where appropriate. Age-only and EEG-plus-age models provide checks on whether demographic information, rather than EEG features, drives performance.

## Results

Mean cross-validation results reported by the notebook are:

| Model | Accuracy | Balanced accuracy | F1 | ROC–AUC |
|---|---:|---:|---:|---:|
| Initial Random Forest | 0.754 | 0.757 | 0.757 | 0.851 |
| Conservative Random Forest | 0.785 | 0.791 | 0.780 | 0.875 |
| **Regularised Logistic Regression—EEG** | **0.846** | **0.848** | **0.849** | **0.948** |
| Logistic Regression—age only | 0.523 | 0.528 | 0.538 | 0.560 |
| Logistic Regression—EEG and age | 0.846 | 0.848 | 0.849 | 0.943 |

For the cross-validated predictions from the best EEG-only model:

| Class | Precision | Recall | F1 | Participants |
|---|---:|---:|---:|---:|
| Healthy control | 0.81 | 0.86 | 0.83 | 29 |
| Alzheimer’s disease | 0.88 | 0.83 | 0.86 | 36 |

These are **cross-validation estimates**, not results from an independent held-out or external test cohort. They should therefore be treated as preliminary evidence of technical feasibility.

## Interpretation

The EEG-only Logistic Regression model outperformed the age-only baseline, while adding age did not improve the main classification metrics. This suggests that the model captured information in the engineered EEG features rather than relying solely on the groups’ age distributions.

At group level, the Alzheimer’s disease cohort showed a pattern consistent with greater low-frequency activity: higher delta/alpha, slow/fast and theta/alpha ratios, together with higher relative delta and theta power and lower relative alpha power. These are descriptive associations within this dataset and do not establish clinical validity or causation.

## Interactive demonstration

The notebook packages a Gradio application with three modes:

1. select a participant already represented in the project feature table;
2. upload a compatible feature CSV; or
3. upload an EEG file in EEGLAB `.set`, EDF `.edf` or MNE FIF `.fif` format.

The application is intended to demonstrate the analytical workflow. Its probability scores are not clinically calibrated, and predictions for participants used to fit the final exported model are not independent performance estimates.

## Generated files

Running the notebook produces the following principal artifacts:

```text
eeg_features_ds004504.csv
final_model_comparison_ds004504.csv
ad_hc_final_feature_table.csv
logistic_eeg_ad_hc_model.pkl
eeg_feature_columns.pkl
logistic_eeg_coefficients.csv
logistic_eeg_roc_curve.png
logistic_eeg_confusion_matrix.png
logistic_eeg_top_coefficients.png
```

It also creates a deployable application folder containing `app.py`, `requirements.txt`, the trained model, the feature-column definition and the example feature table.

## Running the notebook

### 1. Obtain the data

Download [OpenNeuro ds004504](https://openneuro.org/datasets/ds004504) or attach a Kaggle copy of the dataset. The notebook currently expects a Kaggle-style path:

```text
/kaggle/input/datasets/thngdngvn/openneuro-ds004504/ds004504
```

Change the `base_path` variable if the dataset is stored elsewhere.

### 2. Install the main dependencies

```bash
pip install jupyter numpy pandas scipy matplotlib scikit-learn mne antropy joblib gradio
```

### 3. Run the analysis

Open `notebookdc18f9022b.ipynb` and run the cells from top to bottom. For a clearer public repository, consider renaming the notebook to `openneuro_eeg_ad_classification.ipynb` before uploading it to GitHub.

## Limitations and responsible use

- The binary cohort is small: 36 Alzheimer’s disease participants and 29 healthy controls from one dataset.
- There is no untouched external test set. Model comparison and selection use the same five-fold cross-validation design, so performance may be optimistic.
- The final demonstration model is refitted on all 65 binary-classification participants.
- The engineered summary features discard channel-level spatial information.
- The workflow does not implement nested cross-validation, probability calibration or external validation.
- The source files contain boundary-discontinuity annotations, but the notebook does not explicitly remove boundary-adjacent samples.
- The uploaded-file workflow does not reproduce a complete clinical EEG quality-control process. Raw recordings may require notch filtering, bad-channel handling, artefact rejection or ICA before they are comparable with the source derivatives.
- A compatible 19-channel montage, reference, recording condition and signal scale are important for meaningful reuse.
- Dataset labels are research labels and model output must not be interpreted as a diagnosis.

## Skills demonstrated

- EEG processing with MNE-Python
- participant-level feature engineering
- leakage-aware validation design
- classification and model comparison
- confusion-matrix, F1 and ROC–AUC interpretation
- coefficient-based model interpretation
- reproducible artifact export
- deployment of a research demonstration with Gradio

## Data citation

Miltiadous, A., Tzimourta, K. D., Giannakeas, N., Tsipouras, M. G., Afrantou, T., Ioannidis, P., Grigoriadis, N., Tsalikakis, D. G., Angelidis, P., Tzallas, A. T., and Glavas, E. (2023). *A Dataset of Scalp EEG Recordings of Alzheimer’s Disease, Frontotemporal Dementia and Healthy Subjects from Routine EEG*. Data, 8(6), 95. [https://doi.org/10.3390/data8060095](https://doi.org/10.3390/data8060095)

## Author

**Atrim Das**  
[GitHub](https://github.com/Das397) · [ORCID](https://orcid.org/0009-0000-6441-3769)

