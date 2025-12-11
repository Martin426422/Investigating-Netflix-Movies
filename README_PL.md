
# Filmy z lat 90. na Netflix — Eksploracyjna Analiza Danych (Python / Pandas / Matplotlib)

## Przegląd
Netflix, który wystartował w 1997 jako wypożyczalnia DVD, urósł do jednego z największych graczy w branży rozrywki. Ogromny katalog tytułów to świetne pole do **EDA**.

Ten projekt skupia się na **filmach z lat 90.** — na potrzeby firmy producenckiej specjalizującej się w nostalgicznych stylach. Z użyciem `pandas` i `matplotlib` odpowiadamy na kilka prostych pytań o tytuły dostępne na Netflix.

**Główne zadania:**
1. Filtrowanie filmów z lat **1990–1999** (włącznie z 1990, bez 2000).
2. Identyfikacja **krótkich filmów akcji** (czas trwania < 90 minut) i ich zliczenie.
3. Wyznaczenie **modu** (najczęstszej wartości) czasu trwania w podzbiorze lat 90.

> **Uwaga:** Potwierdź znaczenie kolumny `release_year`. Jeśli to **rok premiery oryginalnej**, filtr 1990–1999 jest poprawny. Jeśli to **rok dodania do Netflixa**, należy odpowiednio zmienić kryteria.

---

## Dane
- **Plik:** `netflix_data.csv`
- **Kolumny:**
  - `show_id` — ID tytułu
  - `type` — typ (np. „Movie”, „TV Show”)
  - `title` — tytuł
  - `director` — reżyser
  - `cast` — obsada
  - `country` — kraj pochodzenia
  - `date_added` — data dodania do Netflix
  - `release_year` — rok wydania (sprawdź semantykę)
  - `duration` — czas trwania w **minutach**
  - `description` — opis
  - `genre` — gatunek

---

## Technologia
- Python 3.x
- pandas
- matplotlib
- Jupyter Notebook (opcjonalnie)

---

## Uruchomienie
```bash
# (opcjonalnie) wirtualne środowisko
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# instalacja zależności
pip install pandas matplotlib jupyter

# uruchom notebooka
jupyter notebook
```

---

## Kod analizy
```python
import pandas as pd
import matplotlib.pyplot as plt

# Wczytanie danych
netflix_df = pd.read_csv("netflix_data.csv")

# Filmy z lat 90. (dostosuj, jeśli release_year to rok dodania na Netflix)
movies_90 = netflix_df[(netflix_df['release_year'] >= 1990) & (netflix_df['release_year'] < 2000)]

# Krótkie filmy akcji (< 90 min) typu "Movie"
short_movie = movies_90[(movies_90['duration'] < 90) & (movies_90['genre'] == 'Action') & (movies_90['type'] == 'Movie')]
short_movie_count = len(short_movie)

# Modu czasu trwania
duration_mode = movies_90['duration'].mode().iloc[0]

print(short_movie[['title', 'duration']])
print(short_movie_count)
print("Moda czasu trwania (lata 90.):", duration_mode)

# Opcjonalnie: histogram czasów trwania
plt.figure(figsize=(8,4))
movies_90['duration'].plot(kind='hist', bins=20, title='Rozkład czasu trwania filmów (lata 90.)')
plt.xlabel('Czas trwania (minuty)')
plt.tight_layout()
plt.show()
```

**Przykładowy wynik** (na bazie uruchomienia):
```
                          title  duration
EVANGELION: DEATH (TRUE)²        69
Hero                             89
Look Out, Officer                88
Passenger 57                     84
Rumble in the Bronx              89
The Bare-Footed Kid              83
The End of Evangelion            87

Liczba krótkich filmów akcji (<90 min): 7
Moda czasu trwania (lata 90.):  ...
```
> Rzeczywiste wartości mogą się różnić w zależności od wersji danych.

---

## Reprodukowalność i jakość danych
- Upewnij się, że `duration` jest numeryczne i w minutach.
- Sprawdź braki danych oraz niespójności w `genre`, `type`, `release_year`.
- Opisz kroki czyszczenia (np. usuwanie białych znaków, standaryzacja gatunków).

---

## Licencja
MIT License © 2025 Martin Karwacki
