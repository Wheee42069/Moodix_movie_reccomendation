# MOODIX – Movie Recommendation System

## Overview

MOODIX is a content-based movie recommendation web application that suggests movies based on similarity between movie features. The system uses Natural Language Processing techniques such as TF-IDF vectorization and cosine similarity to analyze movie data and generate personalized recommendations.

The application allows users to search for movies, discover similar titles, and interact with the recommendation system through a web interface.

---

## Features

* Search for movies and receive personalized recommendations
* Content-based filtering using **TF-IDF vectorization** and **cosine similarity**
* Integration with **TMDB API** to fetch movie metadata, posters, and ratings
* Secure **user authentication system**
* User **watchlist functionality**
* Web-based interface for interactive movie discovery

---

## Tech Stack

**Backend**
* Python
* Flask

**Machine Learning / Data Processing**
* Scikit-learn
* TF-IDF Vectorization
* Cosine Similarity
* Pandas
* NumPy

**Database**
* SQLAlchemy

**Authentication**
* streamlit-authenticator
* Werkzeug (password hashing)

**Frontend (Optional)**
* Streamlit

---

## Project Setup

### 1. Create a Virtual Environment (Recommended)

Windows

```
python -m venv venv
venv\Scripts\activate
```

macOS / Linux

```
python3 -m venv venv
source venv/bin/activate
```

---

### 2. Install Dependencies

```
pip install -r requirements.txt
```

---

### 3. Run the Flask Application

```
python app.py
```

---

### 4. (Optional) Run the Streamlit Interface

```
streamlit run app.py
```

---

## Notes

* Ensure that the `recommender.py` file exists in the project directory.
* Keep the `.yaml` configuration file for authentication in the root directory or update the file path accordingly.
* After modifying dependencies, update the requirements file using:

```
pip freeze > requirements.txt
```

---


