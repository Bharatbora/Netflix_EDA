# Netflix Titles –  Cleaning

This project focuses on exploring and cleaning the **Netflix Titles** dataset. The main objective is to understand the composition of the dataset, perform basic cleaning, and prepare it for further analysis or dashboarding.

## Project Objective

The goal of this project is to:
- Explore Netflix titles to understand content types, release years, ratings, durations, and genres.
- Perform light cleaning to standardize dates, durations, and multi-label fields.

## Dataset Overview

The dataset contains information on Netflix content, including both **Movies and TV Shows**. Key columns include:

- `show_id`: Unique ID per title.
- `type`: Movie vs TV Show.
- `title`: Name of the content.
- `director`, `cast`: Creator and performers (often messy/missing).
- `country`: Production country or countries.
- `date_added`: Date added to Netflix (string like `24-09-2021`).
- `release_year`: Original release year.
- `rating`: TV/film rating (TV-MA, PG-13, etc.).
- `duration`: Either minutes for movies or “X Seasons” for shows.
- `listed_in`: Categories/genres (comma-separated).
- `description`: Short synopsis.

## Tools Used

- **Python** (Pandas, NumPy) for data cleaning .
- **Jupyter Notebook** for preparing cleaned datasets.

## Files Included

- `netflix_titles.ipynb`: Notebook cleaning steps.
- `netflix_titles_cleaned.csv`: Cleaned version of the dataset.
- `netflix_titles.csv`: Raw dataset.

## Data  Cleaning

- Peeked at sample rows to confirm schema (examples: *Sankofa*, *The Great British Baking Show*, *The Starling*, *Je Suis Karl*, *Jeans*).
- Verified `type` distribution (Movie vs TV Show) and standardized `duration` parsing.
- Checked `rating` distribution to understand content age restrictions.

### Light Cleaning Steps

- Converted `date_added` from string to consistent datetime type.
- Checked for null values and handled them accordigly
- Removed duplicates and inconsitent values
- Verifiied datatypes and converted them as per the need.

## Key Insights

- Dataset contains both standalone films and long-running series.
- Duration formatting is mostly consistent, allowing parsing into minutes or seasons.
- Ratings are skewed toward streaming-friendly TV categories (TV-MA, TV-14).
- Titles span multiple countries; some entries list several countries.
- `date_added` values suggest recent additions; full temporal trends require full dataset parsing.

## Future Work

- Normalize multi-country entries for accurate regional analysis.
- Build dashboards for type, rating, and genre trends over time (Power BI friendly).
- Consider separate fact tables for Movies (minutes) and TV Shows (seasons) or a unified fact table with a `unit` field.




