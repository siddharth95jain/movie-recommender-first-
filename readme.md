# Movie Recommendation System
[Live demo](https://d23pf7w2agwh9e5h4khdeg.streamlit.app/)
A web app that suggests 5 movies similar to the one you pick.

## How it works
- Combines each movie's overview, genres, top 3 cast members and director into "tags"
- Turns the tags into vectors with CountVectorizer
- Compares movies using cosine similarity

## Tech stack
Python, pandas, scikit-learn, NLTK, Streamlit

## Dataset
TMDB 5000 Movie Dataset (from Kaggle)

## Run locally
```
pip install -r requirements.txt
streamlit run app.py
```