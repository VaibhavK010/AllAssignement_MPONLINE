# 🚗 Car Price Prediction System

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project predicts the selling price of used cars using Machine Learning. A Random Forest Regressor is trained on the CarDekho dataset to estimate a car's price based on features such as present price, fuel type, transmission, seller type, kilometers driven, and ownership details.

The trained model is saved using Pickle and deployed as a Flask web application where users can enter car details and receive an estimated selling price instantly.

---

## Live Demo

🌐 **AutoWorth AI:** https://autoworth-ai.onrender.com

---

## Dataset

* **Dataset:** Vehicle Dataset from CarDekho
* **Source:** Kaggle
* **Records:** Approximately 300
* **Target Variable:** Selling Price

### Features Used

* Present Price
* Kilometers Driven
* Fuel Type
* Seller Type
* Transmission
* Number of Owners
* Car Age

The `Car_Name` column was removed because it contained too many unique values, and `Year` was converted into `Car_Age`.

---

## Project Workflow

1. Load and explore the dataset.
2. Clean the data and create the `Car_Age` feature.
3. Encode categorical variables.
4. Split the dataset into training and testing sets.
5. Train a Random Forest Regressor.
6. Evaluate the model using regression metrics.
7. Save the trained model using Pickle.
8. Deploy the model with a Flask web application.

---

## Model Details

* **Algorithm:** Random Forest Regressor
* **Train/Test Split:** 80:20
* **Model Serialization:** Pickle (`.pkl`)

### Evaluation Metrics

The model is evaluated using:

* R² Score
* Root Mean Squared Error (RMSE)

The notebook contains the complete training process and performance results.

---

## Web Application

The Flask application allows users to enter:

* Present Price
* Kilometers Driven
* Fuel Type
* Seller Type
* Transmission
* Number of Previous Owners
* Car Age

The application predicts and displays the estimated selling price of the car.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Flask
* Matplotlib
* Seaborn
* Pickle
* OpenDatasets
* Jupyter Notebook

---

## Repository Structure

```text
car price prediction/
│
├── app.py
├── CAR_PRICE_PREDICTOR.ipynb
├── car_price_model.pkl
├── templates/
│   └── index.html
├── vehicle-dataset-from-cardekho/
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

⭐ This project was developed as part of the AI & ML coursework using Python, Scikit-learn, and Flask.
