# World Happiness Report 2016 – Data Analysis

Practice project from the IBM course "Generative AI: Enhance your Data Analytics Career". I used generative AI to help write the code and checked every result against the data.

## Data
World Happiness Report 2016: 157 countries, 13 columns (happiness score, economy, health, family, freedom, trust, generosity, region).

## Tools
Python · pandas · matplotlib · Jupyter

## What I did
1. **Cleaning:** converted text-typed numeric columns to numbers and filled missing values with column medians (Lower CI 4, Upper CI 2, Economy 1, Health 2).
2. **Analysis and visualisation:** top-10 countries by GDP and life expectancy, correlation analysis with a heatmap, scatter plot of happiness against GDP by region, and average happiness score by region (pie chart).

## Key findings
- Strongest correlations with the happiness score: economy (0.79), health (0.76), family (0.74).
- Weaker: freedom (0.57), trust in government (0.40), generosity (0.16).
- Western Europe, North America and Australia/New Zealand score highest; Sub-Saharan Africa lowest.
- Correlation is not causation.

## Files
- `world_happiness_analysis.ipynb` – notebook
- `2016.csv` – data
