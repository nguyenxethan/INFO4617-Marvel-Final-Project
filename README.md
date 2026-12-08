# INFO 4617 Final Project
## Marvel Cinematic Universe: Financial Success and Wikipedia Article Size

**Author:** Ethan Nguyen

## Project Overview

As a Marvel fan, I wanted to explore whether the financial success of Marvel Cinematic Universe (MCU) movies relates to the amount of content written about them online. For this project, I collected data on 37 MCU movies released between 2008 and 2025 using TMDB and Wikipedia.

## Research Question

How do production budgets and worldwide box office revenues of MCU movies released between 2008 and 2025 relate to their Wikipedia article sizes?

## Data Sources

- [The Movie Database (TMDB) API](https://developer.themoviedb.org/docs/getting-started): Movie titles, release dates, production budgets, worldwide box office revenues, and average user ratings.
- [Wikipedia API](https://en.wikipedia.org/w/api.php): Wikipedia article titles and article sizes measured in bytes.

## Tools and Libraries

- Python
- Jupyter Notebook
- Requests
- Pandas
- Matplotlib
- Seaborn
- Time

## How to Run the Project

1. Download the Jupyter notebook from this repository.
2. Make sure Python and Jupyter Notebook are installed.
3. Install the required libraries using:

   `pip install requests pandas matplotlib seaborn`

4. Create a TMDB account and obtain an API key.
5. Replace the API key placeholder in the notebook with your own API key.
6. Open the notebook and run all cells from top to bottom.

The notebook collects data from both APIs, combines the datasets, checks for missing values, exports the combined dataset as `mcu_movies.csv`, and creates the visualizations.

## Visualizations

The notebook contains four visualizations:

1. Box Office Revenue vs. Wikipedia Article Size
2. Top 10 MCU Movies by Wikipedia Article Size
3. Budget and Revenue of Movies with the Largest Wikipedia Articles
4. Correlation Between MCU Movie Variables

My presentation and written analysis mainly focus on the first and fourth visualizations.

## Key Findings

- Production budget had a correlation of 0.47 with Wikipedia article size.
- Box office revenue had a correlation of 0.38 with article size.
- Movie ratings had a correlation of 0.44 with article size.

Overall, movies with larger budgets and higher revenues generally tend to have larger Wikipedia articles. However, financial success is not the only factor that influences how much content is written about a movie.

## Limitations

Wikipedia article size does not directly measure popularity. Other factors, such as cultural impact, release dates, production history, and contributions from Wikipedia editors, may influence article size. Box office revenue also does not necessarily represent profit.

## Repository Contents

- `README.md`: Project overview and instructions.
- `proposal.md`: Original research proposal.
- Jupyter notebook: Data collection, cleaning, analysis, and visualizations.
- `report.md`: Final written analysis.
