# 🧠 Brain Tumor Classification using CNN

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project classifies brain MRI images into four categories using a Convolutional Neural Network (CNN). The model is trained on the Brain Tumor MRI Dataset and predicts whether an MRI scan belongs to one of the following classes:

* Glioma
* Meningioma
* No Tumor
* Pituitary

The project covers the complete deep learning workflow, including data preprocessing, model building, training, and evaluation.

---

## Dataset

* **Dataset:** Brain Tumor MRI Dataset
* **Source:** Kaggle
* **Training Images:** Approximately 5,600
* **Testing Images:** Approximately 1,600
* **Image Size:** 64 × 64 pixels
* **Classes:** 4

### Categories

* Glioma
* Meningioma
* No Tumor
* Pituitary

---

## Project Workflow

1. Load the MRI image dataset.
2. Resize all images to 64 × 64 pixels.
3. Normalize image pixel values.
4. Apply data augmentation to the training data.
5. Build a CNN model using TensorFlow/Keras.
6. Train the model with validation data.
7. Evaluate the trained model on the test dataset.
8. Visualize predictions and model performance.

---

## Model Architecture

The CNN model consists of:

* Multiple Convolutional layers
* Batch Normalization
* Max Pooling
* Dropout layers
* Global Average Pooling
* Dense output layer with Softmax activation

### Training Configuration

* **Optimizer:** Adam
* **Loss Function:** Categorical Cross-Entropy
* **Maximum Epochs:** 40
* **Callbacks:** Early Stopping and ReduceLROnPlateau

---

## Evaluation

The model performance is measured using:

* Accuracy
* Loss
* Precision
* Recall
* F1-Score
* Confusion Matrix

The notebook also includes:

* Training Accuracy Curve
* Validation Accuracy Curve
* Training Loss Curve
* Validation Loss Curve
* Sample Predictions

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Pillow (PIL)
* OpenDatasets
* Jupyter Notebook

---

## Repository Structure

```
Cancer Classification/
│
├── Cancer Classification.ipynb
├── README.md
├── .gitignore
└── brain-tumor-mri-dataset/
    ├── Training/
    └── Testing/
```

---

## Author

**Vaibhav Kumar**

B.Tech Computer Science and Engineering

VIT Bhopal University

Registration No.: 23BCE11814

Batch: 2B

---

⭐ This project was developed as part of the AI & ML coursework using TensorFlow and Python.
