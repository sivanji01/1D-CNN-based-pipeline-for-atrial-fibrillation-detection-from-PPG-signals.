# Atrial Fibrillation Detection Using PPG Signals and 1D CNN

A biomedical signal-processing and machine learning project exploring the detection of Atrial Fibrillation (AF) using Photoplethysmography (PPG) signals.

The project combines signal preprocessing, frequency-domain analysis using the Fast Fourier Transform (FFT), and a 1D Convolutional Neural Network (CNN) to classify PPG segments as AF or Non-AF.

## Project Overview

Atrial Fibrillation is a common cardiac arrhythmia associated with an irregular heartbeat. This project investigates how PPG signals can be processed and analysed using deep learning to distinguish between AF and Non-AF patterns.

The main objective was to develop a machine learning pipeline that converts raw PPG recordings into frequency-domain features and uses them for binary classification.

## Methodology

The project follows these steps:

### 1. Data Preparation
- Used AF and Non-AF PPG recordings from the MIMIC PPG AF dataset.
- Sampling frequency: 125 Hz.
- Extracted the PPG signal from CSV files.

### 2. Signal Preprocessing
- Applied a Butterworth bandpass filter (0.5–5 Hz) to reduce unwanted frequency components.
- Removed the baseline using median subtraction.
- Applied normalization using the interquartile range (IQR).

### 3. Signal Segmentation
- Divided the recordings into 5-second windows.
- Each window contains 625 samples.
- Used 50% overlap between consecutive windows.

### 4. Frequency-Domain Analysis
- Applied the Fast Fourier Transform (FFT) to each normalized segment.
- Extracted the magnitude spectrum.
- Normalized the FFT magnitude.
- Each 5-second segment produces 313 frequency-domain features.

### 5. Deep Learning Model

A 1D Convolutional Neural Network was developed to classify the FFT features.

The architecture includes:
- Conv1D layers with 64, 128 and 256 filters.
- Batch normalization and ReLU activation.
- Max pooling and dropout for regularization.
- Global average pooling.
- A dense layer followed by a sigmoid output for binary classification.

### 6. Model Training and Evaluation

- Training and testing split: 80:20.
- Stratified splitting to maintain class proportions.
- Optimizer: Adam.
- Loss function: Binary cross-entropy.
- Early stopping and learning-rate reduction callbacks.
- Evaluation using precision, recall, F1-score, AUC and a confusion matrix.

## Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Signal processing | SciPy, NumPy |
| Data handling | Pandas |
| Deep learning | TensorFlow / Keras |
| Machine learning evaluation | Scikit-learn |
| Visualization | Matplotlib |



## Key Learning Outcomes

Through this project, I gained practical experience in:

- Processing physiological signals.
- Filtering and normalizing PPG data.
- Understanding frequency-domain features using FFT.
- Building a 1D CNN for biomedical signal classification.
- Training and evaluating a deep learning model.
- Applying Python-based machine learning techniques to a healthcare problem.

## Limitations and Future Improvements

- Evaluate the model using recording-level train/test splitting to reduce the risk of data leakage between overlapping windows.
- Explore additional signal features and preprocessing methods.
- Compare time-domain and frequency-domain model inputs.
- Improve generalization using independent validation recordings.
- Investigate model performance on larger and more diverse datasets.

## Disclaimer

This is an academic research project developed for learning and experimentation. It is not a clinically validated diagnostic system and should not be used for medical decision-making.
