# Multi-Class Image Classification — Skin Disease Detection 🔬🧠

A deep learning group project building a Convolutional Neural Network (CNN) to classify multiple types of skin diseases from images, supporting early diagnosis and clinical decision-making.

> **Type:** Group project — Moringa School Data Science Programme (2023)
> **My contributions:** Data cleaning & preprocessing, Exploratory Data Analysis (EDA), and data visualizations

---

## Project Overview

Skin disease diagnosis traditionally relies on expert dermatologists, which limits accessibility in low-resource settings. This project explores whether a CNN model can accurately classify multiple skin disease categories from images, potentially supporting faster and more accessible diagnosis.

---

## My Contributions

### Data Cleaning & Preprocessing
- Audited the image dataset for corrupted, duplicated, or mislabelled samples
- Standardised image dimensions and colour channels for model input consistency
- Applied normalisation and augmentation pipelines (flipping, rotation, zoom) to improve model generalisation
- Split dataset into training, validation and test sets with stratified sampling to handle class imbalance

### Exploratory Data Analysis (EDA)
- Analysed class distribution across disease categories — identified and documented class imbalance
- Examined image quality, resolution consistency, and colour distribution across classes
- Investigated pixel intensity distributions per class to understand visual separability

### Visualizations
- Sample image grids per disease class for visual inspection
- Class distribution bar charts highlighting imbalance
- Pixel intensity histograms per category
- Training/validation accuracy and loss curves
- Confusion matrix heatmap for model evaluation

---

## Modelling (Team)

The team designed and trained a **Convolutional Neural Network (CNN)** for multi-class image classification:

- Architecture: Sequential CNN with convolutional, pooling, dropout and dense layers
- Framework: TensorFlow / Keras
- Training: Early stopping and learning rate scheduling to prevent overfitting
- Evaluation: Accuracy, loss curves, confusion matrix, and classification report

---

## Tech Stack

- **Python** — numpy, pandas, matplotlib, seaborn
- **Deep Learning** — TensorFlow, Keras
- **Image processing** — OpenCV, PIL
- **Evaluation** — scikit-learn (confusion matrix, classification report)

---

## Key Findings

- Data augmentation significantly improved model generalisation on unseen images
- Class imbalance was a key challenge — addressed through stratified sampling and augmentation
- The CNN achieved strong performance on the majority classes with more limited accuracy on underrepresented disease categories
- Visual inspection of misclassified images revealed that visually similar conditions were the main source of error

---

## Limitations

- Dataset size limited generalisation on minority classes
- Model not validated on external clinical datasets
- Real-world deployment would require regulatory approval and clinical validation

---

## Authors

Group project — Moringa School Data Science Programme, 2023
