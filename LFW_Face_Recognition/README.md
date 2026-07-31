# 👤 Face Recognition using CNN — Labeled Faces in the Wild (LFW)

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project performs face recognition using the Labeled Faces in the Wild (LFW) dataset. A Convolutional Neural Network (CNN) is built with TensorFlow/Keras to classify face images of seven different individuals.

The project covers the complete deep learning workflow, including data loading, preprocessing, model training, evaluation, and prediction.

---

## Dataset

* **Dataset:** Labeled Faces in the Wild (LFW)
* **Source:** Scikit-learn (`fetch_lfw_people`)
* **Total Images:** Approximately 1,300
* **Image Size:** 50 × 37 pixels
* **Classes:** 7 Individuals

### People Included

* Ariel Sharon
* Colin Powell
* Donald Rumsfeld
* George W. Bush
* Gerhard Schröder
* Hugo Chávez
* Tony Blair

---

## Project Workflow

1. Load the LFW dataset.
2. Preprocess and reshape the face images.
3. Split the dataset into training and testing sets.
4. Apply data augmentation to the training data.
5. Build a CNN model using TensorFlow/Keras.
6. Train the model using validation data.
7. Evaluate the model on the test dataset.
8. Visualize predictions and model performance.

---

## Model Architecture

The CNN model consists of:

* Convolutional layers
* Batch Normalization
* Max Pooling
* Dropout layers
* Dense output layer with Softmax activation

### Training Configuration

* **Optimizer:** Adam
* **Loss Function:** Sparse Categorical Cross-Entropy
* **Callbacks:** Early Stopping and ReduceLROnPlateau

---

## Evaluation

The model is evaluated using:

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
* Scikit-learn
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Repository Structure

```text
LFW face recognition/
│
├── LFW.ipynb
├── README.md
└── .gitignore
```

---

## Author

**Vaibhav Kumar**

B.Tech Computer Science and Engineering

VIT Bhopal University

Registration No.: 23BCE11814

Batch: 2B

---

⭐ This project was developed as part of the AI & ML coursework using Python and TensorFlow.
