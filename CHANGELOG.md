# Changelog

What changed in each commit, newest first.

## Key findings update (2026-12-29)

- Expanded the key findings in `README.md` from five to eight after a review of the exploratory analysis
- Added findings on leftover stock, waste concentration and seasonality
- Added units wasted to the waste reason table, and a comparison of shelf life across food categories

## Documentation update (2026-12-29, `549138c`)

- Rewrote `README.md` with the dataset, key findings, test results, cleaning steps, limitations and setup instructions
- Added this changelog

## Commit #2: EDA and hypothesis testing (2026-12-29, `91df877`)

Expanded the notebook from 44 to 100 cells.

**New columns**
- `Percentage_Of_Units_Sold`, `Leftover_Pct`, `Unmet_Demand`, `Has_Leftovers`, `Ran_Out` and `Day`
- A separate `leftovers` table with `Spoilage_Pct`, the share of leftover stock that was wasted
- The new numeric columns are included in the outlier check, so rows flagged in `Has_Any_Outlier` rose from 820 (11.1%) to 1,734 (23.5%)

**Exploratory analysis**
- Record counts by business type and food category
- Monthly purchases and units sold by business type
- Remaining stock by business type and food category, plus a monthly view of supermarket prepared food
- Waste reason counts and percentages
- Scatterplots of waste rate, remaining stock, sales, shelf life and storage temperature
- Correlation matrix, and boxplots comparing records with and without waste
- Spoilage by food category, storage temperature and shelf life
- Waste ranked by business type and food category combined
- Leftovers and unmet demand by weekday and by business type

**Hypothesis tests**
- Mann-Whitney U and chi-square tests on `Is_Wasteful`, with Holm-adjusted p-values
- Spearman and Kruskal-Wallis tests on `Waste_Rate`, with Holm-adjusted p-values
- Chi-square test of business type against demand outcome

## Commit #1: Dataset and data cleaning (2026-12-24, `45d6b27`)

- Added `food_waste_dataset.csv` (8,000 records)
- Added the analysis notebook, covering:
  - Data type fixes for dates, `Promotion` and `Donation_Made`
  - New columns: `Month_Year`, `Year`, `Is_Wasteful`, `Waste_Rate`, `Demand Outcome` and `Storage_Temperature_Category`
  - Removal of rows with missing numeric values, and of the `Weather` column
  - Checks for duplicates, impossible waste amounts and stock that doesn't add up
  - Outlier detection and flags using the 1.5 × IQR rule

## Initial commit (2026-12-24, `b39c272`)

- Created the repository with a placeholder `README.md` and `.gitattributes`
