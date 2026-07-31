# 🖼️ CIFAR-10 Image Classification using CNN

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project classifies images from the CIFAR-10 dataset using a Convolutional Neural Network (CNN). The model is built using TensorFlow/Keras and is trained to recognize ten different object categories from 32 × 32 RGB images.

The project covers the complete deep learning workflow, including data preprocessing, model training, evaluation, and prediction.

---

## Dataset

* **Dataset:** CIFAR-10
* **Source:** TensorFlow (`tf.keras.datasets`)
* **Training Images:** 50,000
* **Testing Images:** 10,000
* **Image Size:** 32 × 32 RGB
* **Classes:** 10

### Categories

* Airplane
* Automobile
* Bird
* Cat
* Deer
* Dog
* Frog
* Horse
* Ship
* Truck

---

## Project Workflow

1. Load the CIFAR-10 dataset.
2. Normalize image pixel values.
3. Apply data augmentation to the training images.
4. Build a CNN model using TensorFlow/Keras.
5. Train the model on the training dataset.
6. Evaluate the model on the test dataset.
7. Visualize predictions and model performance.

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
* **Batch Size:** 64
* **Maximum Epochs:** 30
* **Learning Rate Scheduler:** ReduceLROnPlateau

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
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Repository Structure

```text
CIFAR 10/
│
├── CIFAR-10.ipynb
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
