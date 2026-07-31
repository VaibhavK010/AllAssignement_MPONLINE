# 🎬 Movie Recommendation System

## Student Details

* **Name:** Vaibhav Kumar
* **Registration Number:** 23BCE11814
* **Application Number:** IN26010758
* **Batch:** 2B
* **Email:** [ursaring44@gmail.com](mailto:ursaring44@gmail.com)

---

## Overview

This project is a web-based Movie Recommendation System built using Python, Flask, Pandas, and Scikit-learn. It recommends movies similar to a selected movie using a content-based filtering approach based on movie genres.

The application provides a simple web interface where users can select a movie and receive recommendations instantly.

---

## Features

* Movie recommendations based on genre similarity
* Content-Based Filtering
* Simple and user-friendly Flask web interface
* Fast recommendation generation
* Ready for local deployment

---

## Dataset

* **Dataset:** MovieLens Latest Small Dataset
* **Source:** GroupLens Research

The dataset contains:

* Movie Titles
* Genres
* Ratings

---

## Recommendation Workflow

1. Load the movie dataset.
2. Extract movie genres.
3. Convert genres into TF-IDF vectors.
4. Calculate cosine similarity between movies.
5. Recommend the most similar movies.

---

## Technologies Used

* Python
* Flask
* Pandas
* NumPy
* Scikit-learn
* HTML
* CSS

---

## Repository Structure

```text id="rj2hrq"
Movie-Recommendation-System/
│
├── app.py
├── recommender.py
├── movies.csv
├── ratings.csv
├── requirements.txt
├── templates/
│   └── index.html
├── static/
│   └── style.css
├── README.md
└── .gitignore
```

---

## How to Run

### Install Dependencies

```bash id="k9xbg9"
pip install -r requirements.txt
```

### Start the Application

```bash id="e5sgvb"
python app.py
```

Open your browser and visit:

```text id="jlwmjv"
http://127.0.0.1:5000
```

---

## Recommendation Algorithm

This project uses **Content-Based Filtering**.

The recommendation system uses:

* TF-IDF Vectorization
* Cosine Similarity

to identify movies with similar genres and recommend the closest matches.

---

## Author

**Vaibhav Kumar**

B.Tech Computer Science and Engineering

VIT Bhopal University

Registration No.: 23BCE11814

Batch: 2B

---

⭐ This project was developed as part of the AI & ML coursework using Python, Flask, and Scikit-learn.
