# Netflix Movie Duration Analysis

This directory contains a Jupyter Notebook executing exploratory data analysis (EDA) to investigate historical trends in Netflix movie durations. The project explores the hypothesis that films have been getting shorter over the past decade (2011–2020).

---

## Overview

The analysis follows a structured data science workflow:
1. **Initial Manual Study**: Modeling movie duration estimates from 2011 to 2020 as list structures and visualizing the downward trend using a standard line plot.
2. **Data Ingestion**: Loading a comprehensive CSV dataset (`netflix_data.csv`) covering global shows, movies, and metadata.
3. **Data Cleaning & Filtering**: Extracting records categorized exclusively as `type == "Movie"` and selecting columns of interest: `title`, `country`, `genre`, `release_year`, and `duration`.
4. **Scatter Visualization**: Generating a scatter plot mapping release year against duration to check the distribution of film durations over several decades.
5. **Detailed Subset Investigation**: Identifying short films (durations less than 60 minutes) and categorizing them by genre (e.g., Children, Documentaries, Stand-up, etc.).
6. **Categorical Scatter Plotting**: Using conditional coloring arrays (red for children's movies, blue for documentaries, green for stand-up, black for others) to observe if specific genres explain the prevalence of shorter films.

---

## Folder Contents

| File Name | Format | Description |
| :--- | :--- | :--- |
| [`Netflix Duration.ipynb`](file:///c:/Users/HP/OneDrive/Desktop/Projectssssss/Netflix%20Duration/Netflix%20Duration.ipynb) | Jupyter Notebook | Core Python script executing the dataset load, filtering, subset coloring, and Matplotlib plotting routines. |

---
## Key Results & Achievements

* **Hypothesis Validation**: Confirmed the hypothesis that movies on Netflix are getting shorter, showing a clear visual decline in average running times from 2011 to 2020.
* **Genre Attribution**: Proved via a colored scatter plot that the decline is not uniform across all cinema but is highly concentrated in specific genres: **Documentaries** (blue), **Children's movies** (red), and **Stand-Up specials** (green), which frequently run under 60 minutes.

  
## Key Findings

The notebook answers the prompt: *Are we certain that movies are getting shorter?*
* **Conclusion**: Yes. Based on scatter visualizations, there is a visible concentration of shorter films in recent years, particularly driven by genres like Documentaries, Children's programming, and Stand-Up specials.

---

## Usage

To execute the notebook:
1. Install the required Python packages:
   ```bash
   pip install pandas matplotlib numpy jupyter
   ```
2. Open a terminal, navigate to this folder, and run:
   ```bash
   jupyter notebook "Netflix Duration.ipynb"
   ```
3. Run the cells sequentially to reproduce the line plots, scatter plots, and subset evaluations.

## Dependencies
* **Python 3.7+**
* **Pandas** (for dataframe structures)
* **Matplotlib** (for scatter and line charts)
* **NumPy** (for numerical operations)
