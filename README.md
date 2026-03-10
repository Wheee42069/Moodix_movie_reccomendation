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

<img width="1919" height="870" alt="Screenshot 2026-03-10 161708" src="https://github.com/user-attachments/assets/9c31ab0d-fe8e-42a2-a50b-fdfb4ac99d32" />
<img width="1892" height="853" alt="image" src="https://github.com/user-attachments/assets/04571c41-50ca-4214-ace4-42fad85661cb" />
<img width="1903" height="510" alt="image" src="https://github.com/user-attachments/assets/e3853427-f425-448f-9ab5-2649454674fc" />


