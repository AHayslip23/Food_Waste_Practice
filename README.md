# Food Waste Practice

A practice data analysis project that looks at where food waste comes from in food businesses, and which factors are linked to it. It covers data cleaning, feature engineering, exploratory analysis and hypothesis testing in Python.

## Dataset

`food_waste_dataset.csv` has 8,000 inventory records covering January to December 2025. Each row is one inventory record, not one business.

| Group | Columns |
|---|---|
| Identifiers | `Inventory_ID`, `Date` |
| Categories | `Business_Type` (Cafeteria, Cloud Kitchen, Restaurant, Supermarket), `Food_Category` (Bakery, Dairy, Fruits, Meat, Prepared Food, Vegetables) |
| Stock and sales | `Purchase_Quantity`, `Units_Sold`, `Remaining_Stock`, `Daily_Demand` |
| Storage | `Shelf_Life_Days`, `Storage_Temperature` (°C) |
| Waste | `Waste_Quantity`, `Waste_Reason`, `Waste_Level` |
| Other | `Promotion`, `Weather`, `Donation_Made` |

## Key findings

**1. Over-ordering is common to every business type.** About 18% of purchased units went unsold. Each business type had leftovers on 60–64% of records and ran out on 35–37%, so purchases rarely matched demand exactly.

**2. The amount left over drives the amount wasted.** Remaining stock and waste quantity are very strongly correlated (r = 0.95), while daily demand has almost no correlation with waste quantity (r = -0.04). About 27% of all leftover units were wasted.

**3. Overproduction causes most of the waste by volume.** It is the recorded reason on about a third of records with waste, but accounts for 65% of wasted units. Expiry is nearly as common but involves much smaller amounts.

| Waste reason | Records | Share of records | Units wasted | Share of units |
|---|---|---|---|---|
| Overproduction | 1,430 | 33.8% | 27,815 | 65.1% |
| Expired | 1,301 | 30.8% | 9,054 | 21.2% |
| Low Demand | 1,191 | 28.2% | 3,764 | 8.8% |
| Storage Issue | 308 | 7.3% | 2,126 | 5.0% |

**4. A small share of records creates most of the waste.** The 10% of records with the most waste account for 57% of all wasted units, and the top 1% account for 22%.

**5. Prepared food is the biggest source of waste, and short shelf life appears to be why.** Prepared food accounts for about 29% of wasted units (12,330 of 42,759) but only 19% of purchases. It also has the shortest shelf life, at three days or less. When foods with the same shelf life are compared, every category wastes a similar share of its leftovers.

| Shelf life | Average share of leftovers wasted | Range across food categories |
|---|---|---|
| 1 day | 37% | 33–38% |
| 2 days | 27% | 25–28% |
| 4 days | 19% | 19–20% |
| 7 days | 15% | 13–17% |

**6. Warmer storage goes with more waste, but the link is weaker.** Among records with waste, the waste rate rises with storage temperature (rho = 0.19) and falls with shelf life (rho = -0.28). Items stored warmer also tend to have shorter shelf lives (r = -0.49), so part of the temperature pattern may reflect shelf life.

**7. Business type affects volume, not rate.** Supermarkets produce 46% of wasted units, but they also make 45% of purchases. Waste rate did not differ significantly between business types (adjusted p = 0.39).

**8. There is no clear seasonal pattern.** The average monthly waste rate stayed between 3.4% and 4.1% all year, and whether a record had waste was not linked to the month (adjusted p = 0.81).

## Hypothesis tests

All tests use α = 0.05. P-values in the first two tables are Holm-adjusted within each table.

**Which factors differ between records with and without waste?**

| Variable | Test | Effect size | Adjusted p | Decision |
|---|---|---|---|---|
| `Daily_Demand` | Mann-Whitney U | -0.355 | < 0.001 | Reject H₀ |
| `Purchase_Quantity` | Mann-Whitney U | 0.298 | < 0.001 | Reject H₀ |
| `Shelf_Life_Days` | Mann-Whitney U | -0.058 | < 0.001 | Reject H₀ |
| `Storage_Temperature` | Mann-Whitney U | 0.058 | < 0.001 | Reject H₀ |
| `Food_Category` | Chi-square | 0.055 | 0.001 | Reject H₀ |
| `Business_Type` | Chi-square | 0.041 | 0.012 | Reject H₀ |
| `Month_Year` | Chi-square | 0.030 | 0.810 | Fail to reject H₀ |

**Among records with waste, what is linked to the waste rate?**

| Variable | Test | Effect size | Adjusted p | Decision |
|---|---|---|---|---|
| `Shelf_Life_Days` | Spearman | -0.280 | < 0.001 | Reject H₀ |
| `Storage_Temperature` | Spearman | 0.195 | < 0.001 | Reject H₀ |
| `Food_Category` | Kruskal-Wallis | 0.047 | < 0.001 | Reject H₀ |
| `Business_Type` | Kruskal-Wallis | 0.001 | 0.385 | Fail to reject H₀ |

**Do some business types overstock or run out more often?**

| Variables | Test | Effect size | p | Decision |
|---|---|---|---|---|
| `Business_Type` vs `Demand Outcome` | Chi-square | 0.043 | < 0.001 | Reject H₀ |

Effect sizes are rank-biserial (Mann-Whitney U), Cramér's V (chi-square), rho (Spearman) and epsilon-squared (Kruskal-Wallis). With more than 7,000 records, very small differences can be statistically significant, so effect size matters more than the p-value here.

## Data cleaning

- Converted `Date` to datetime, and `Promotion` and `Donation_Made` to boolean
- Dropped 613 rows (7.7%) with missing shelf life, storage temperature or daily demand, leaving 7,387
- Relabeled `Waste_Level` as "None" where no food was wasted
- Dropped the `Weather` column
- Flagged outliers with the 1.5 × IQR rule instead of removing them
- Confirmed there are no duplicate rows, and that units sold plus remaining stock equals purchases on every row

Columns created include `Waste_Rate` (waste as a % of purchases), `Is_Wasteful`, `Demand Outcome`, `Storage_Temperature_Category`, `Leftover_Pct` and `Unmet_Demand`.

## Limitations

- The results show associations, not causes. Food type, shelf life and storage temperature are related to each other, and these tests look at one factor at a time.
- `Donation_Made` has 233 blank values in the raw data. The cleaning step converts them to False, so donations may be undercounted.
- Some food and temperature combinations have very few records, such as fruit in warm storage (7 records with leftovers).

## Running the notebook

```bash
git clone https://github.com/AHayslip23/Food_Waste_Practice.git
cd Food_Waste_Practice
pip install notebook pandas numpy matplotlib seaborn scipy statsmodels
jupyter notebook "Food Donation Data Analysis Practice.ipynb"
```

## Files

| File | Description |
|---|---|
| `Food Donation Data Analysis Practice.ipynb` | Full analysis |
| `food_waste_dataset.csv` | Raw dataset |
| `CHANGELOG.md` | What changed in each commit |
