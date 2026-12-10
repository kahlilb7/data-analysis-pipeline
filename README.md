# Data Analysis Pipeline

A Python program that loads a CSV of movies, runs statistics on it, writes a few insights from the numbers, and exports a text report. I built it for my CS course to practice functions and file handling, and it's all plain Python with no libraries.

## What it does

Run it and it goes through the whole pipeline in order:

1. **Loads** `movies.csv` and turns each row into a dictionary (title, year, genre, rating, value).
2. **Filters** records by any column and value with `filter_data`.
3. **Computes** the min, max, and average of a numeric column with `get_category_stats`.
4. **Summarizes** the dataset: total records, number of unique genres, and average rating.
5. **Generates insights** in plain sentences, using the stats it just calculated.
6. **Exports** `report.txt` with the summary, the insights, and the top 5 movies by rating.

## Run it

```
python data_analyzer.py
```

It prints the summary and insights in the terminal and creates `report.txt` in the same folder. Python 3 is all you need.

## Things I worked through

- Splitting each CSV line by hand and mapping the columns to dictionary keys.
- Converting rating and value from strings to floats before doing any math.
- Sorting the records by rating myself with nested loops instead of calling `sorted`, so I could see how the swap logic works.

## Limits right now

- It only reads `movies.csv`, and it splits on commas, so a title with a comma in it would break a row.
- The insight sentences are written ahead of time, so they describe the stats but don't change based on what the data shows.

## Ideas for next

- Let the user pick a dataset.
- Add stronger filtering options.
- Add charts.
