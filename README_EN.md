
# Netflix 1990s Movies — Exploratory Data Analysis (Python / Pandas / Matplotlib)

## Overview
What started in 1997 as a DVD rental service, **Netflix** has grown into one of the largest entertainment companies. With thousands of titles, it’s a great playground for exploratory data analysis (EDA).

This project focuses on **movies from the 1990s** to support a production company specializing in nostalgic styles. We use `pandas` and `matplotlib` to answer simple but insightful questions about titles available on Netflix.

**Key tasks:**
1. Filter the catalog to movies released between **1990–1999** (inclusive of 1990, exclusive of 2000).
2. Identify **short Action movies** (duration < 90 minutes) and count them.
3. Compute the **mode** (most frequent value) of movie durations in the 1990s subset.

> **Note:** Confirm the semantics of `release_year`. If it denotes **original release year**, filtering by 1990–1999 is correct. If it denotes **Netflix release year**, adjust filtering accordingly.

---

## Dataset
- **File:** `netflix_data.csv`
- **Columns:**
  - `show_id` — ID of the show
  - `type` — Type of show (e.g., "Movie", "TV Show")
  - `title` — Title
  - `director` — Director
  - `cast` — Cast
  - `country` — Country of origin
  - `date_added` — Date added to Netflix
  - `release_year` — Year of release (verify semantics)
  - `duration` — Duration in **minutes**
  - `description` — Description
  - `genre` — Genre

---

## Tech Stack
- Python 3.x
- pandas
- matplotlib
- Jupyter Notebook (optional)

---

## Setup
```bash
# (optional) create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# install dependencies
pip install pandas matplotlib jupyter

# run a notebook
jupyter notebook
```

---

## Core Analysis (Code)
```python
import pandas as pd
import matplotlib.pyplot as plt

# Read data
netflix_df = pd.read_csv("netflix_data.csv")

# 1990s movies (adjust logic if release_year means Netflix release year)
movies_90 = netflix_df[(netflix_df['release_year'] >= 1990) & (netflix_df['release_year'] < 2000)]

# Short Action movies (< 90 min) of type "Movie"
short_movie = movies_90[(movies_90['duration'] < 90) & (movies_90['genre'] == 'Action') & (movies_90['type'] == 'Movie')]
short_movie_count = len(short_movie)

# Mode of duration in the 1990s subset
duration_mode = movies_90['duration'].mode().iloc[0]

print(short_movie[['title', 'duration']])
print(short_movie_count)
print("Mode of duration (1990s subset):", duration_mode)

# Optional visualization — histogram of durations (1990s)
plt.figure(figsize=(8,4))
movies_90['duration'].plot(kind='hist', bins=20, title='Distribution of Movie Durations (1990s)')
plt.xlabel('Duration (minutes)')
plt.tight_layout()
plt.show()
```

**Example output** (from a sample run):
```
                          title  duration
EVANGELION: DEATH (TRUE)²        69
Hero                             89
Look Out, Officer                88
Passenger 57                     84
Rumble in the Bronx              89
The Bare-Footed Kid              83
The End of Evangelion            87

Count of short Action movies (<90 min): 7
Mode of duration (1990s subset):  ...
```
> Actual values may differ depending on the dataset version.

---

## Reproducibility & Data Quality
- Ensure `duration` is numeric and in minutes.
- Check for missing or malformed values in `genre`, `type`, and `release_year`.
- Document any cleaning steps (e.g., trimming whitespace, standardizing genre labels).

---

## License
MIT License © 2025 Martin Karwacki
