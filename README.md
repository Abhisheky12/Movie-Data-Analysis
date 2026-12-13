# Movie Data Analysis

An exploratory movie-data analysis project built around a Jupyter notebook and a CSV dataset. The notebook cleans and explores the data, then uses charts and summary statistics to examine movie genres, audience ratings, popularity, and release years.

## Project files

- `Movie_Data_Analysis.ipynb` — the data-cleaning, exploration, visualization, and conclusion notebook.
- `mymoviedb.csv` — the movie dataset used by the notebook.

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib

Install the Python packages with:

```bash
python -m pip install jupyter pandas numpy matplotlib
```

## Run the analysis

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Movie_Data_Analysis.ipynb` and run the cells in order. Keep `mymoviedb.csv` in the same directory as the notebook; the notebook loads it using a relative path.

The notebook is also configured with a Google Colab link at the top. If using Colab, upload `mymoviedb.csv` to the notebook's working directory before running the analysis.

## Analysis overview

The notebook:

1. Loads and inspects the CSV data, including its columns and duplicate rows.
2. Converts release dates to years and removes the overview, original-language, and poster-URL columns from the analysis.
3. Groups vote averages into four categories and splits multi-genre values into separate genre records.
4. Visualizes genre frequency, vote-average categories, and release years.
5. Identifies the highest- and lowest-popularity movies.

The questions explored include:

- Which genres occur most frequently?
- Which vote-average category contains the most records?
- Which movies have the highest and lowest popularity scores, and what are their genres?
- Which release year appears most often?

## Findings in the notebook

- Drama is the most frequent genre, with 3,715 genre records.
- `not_popular` is the largest vote-average category, with 2,467 records.
- *Spider-Man: No Way Home* has the highest reported popularity score (5083.954); its genres are Action, Adventure, and Science Fiction.
- *The United States vs. Billie Holiday* and *Threads* share the lowest reported popularity score (13.354).
- 2021 appears most frequently in the release-year analysis, with 1,636 records.

Genres are split into separate records before several summaries are produced, so genre and release-year counts in the notebook may count movie-genre records rather than distinct movies.
