# 🎬 TMDB Movies - Analytics Dashboard

Interactive Streamlit dashboard for the TMDB movies dataset. It shows the full
exploratory data analysis (EDA) report: descriptive statistics, data cleaning,
simple and detailed plots, and two hypothesis checks.

This is the standalone web version of a bigger project (Jupyter notebook + FastAPI
REST API + Telegram bot).

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

The app opens at `http://localhost:8501`.

## Notes

- The **EDA & Analytics** tab works on its own - it reads `tmdb_cleaned_for_api.csv`
  that ships with the repo.
- The **API Explorer** and **Add Movie** tabs need the FastAPI backend. To use them
  online, set the `API_URL` secret (Streamlit Cloud) or env var to your live API URL.
