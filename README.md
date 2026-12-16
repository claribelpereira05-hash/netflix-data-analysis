# Netflix Content Analysis

Data cleaning and exploratory analysis of Netflix movies and TV shows using Python.

## Dataset
Netflix Movies and TV Shows from Kaggle: 8,807 rows, 12 columns (8,797 after cleaning).

## Tools
Python, pandas, NumPy, matplotlib (Google Colab)

## Data Cleaning
- Filled missing `director`, `cast` and `country` values with "Unknown"
- Dropped 10 rows with no `date_added`
- Converted `date_added` to a date and created `year_added` and `month_added`
- Fixed 3 rows where the duration was entered in the rating column
- Split `duration` into a numeric value and a unit (minutes or seasons)
- Created `main_country` from the first listed country

## Key Findings
- Movies make up about 70% of the catalog (6,131 movies vs 2,666 TV shows)
- The United States leads with 3,205 titles, followed by India (1,008) and the UK (627)
- Content added per year peaked in 2019 with 2,016 titles
- TV-MA is the most common rating (3,205 titles)
- The average movie runs about 100 minutes

## Charts
![Titles added per year](images/titles_per_year.png)
![Top countries](images/top_countries.png)
![Movies vs TV shows](images/movie_vs_tv.png)

## Files
- `netflix_analysis.ipynb`: full analysis notebook
- `netflix_titles.csv`: original data
- `netflix_cleaned.csv`: cleaned data
