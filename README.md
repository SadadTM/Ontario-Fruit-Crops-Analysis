# Ontario Fruit Crops Analysis (2024–2025)

A statistical analysis of commercial fruit crop data in Ontario (2024–2025) using R, examining year-over-year changes in farm value and modelling how marketed production and harvested area relate to total crop value.

**[View the Full PDF Report](./Ontario_Fruit_Crops_Analysis.pdf)**

## Research Questions
- What are the summary statistics for Ontario fruit crops, and did average farm value change significantly between 2024 and 2025?
- Which crops generated the highest farm value, and which saw the largest year-over-year percentage changes?
- Does a non-linear relationship exist between marketed production and total farm value?

## Key Findings
- **No significant year-over-year mean change:** A paired t-test on matched 2024–2025 crop values yielded `t = 0.256` (`df = 15`, `p = 0.801`), with a 95% confidence interval of `[-3606.01, 4591.39]` (in thousands of dollars). A 10,000-iteration bootstrap resampling check produced a consistent 95% confidence interval containing 0.
- **High-value outliers drive the market:** Apples (\$128.2M) and Grapes (\$112.6M) accounted for the bulk of 2025 farm value, while individual crops saw large opposing swings (e.g., Apricots +617.8%, Strawberries +19.9%, Apples -17.3%, Low Bush Blueberries -35.1%) that largely offset each other in aggregate.
- **Polynomial regression & overfitting check:** Modelling farm value as a function of production, squared production, and harvested area produced an R² of **0.9661** (Adjusted R² = 0.9627), with harvested area as the strongest predictor (~\$5,856 per acre). However, 5-fold cross-validation gave an RMSE of ~21,971 vs. a standard deviation of ~43,548 (ratio ≈ 0.50), indicating moderate out-of-sample error and potential overfitting on the small sample.

## Repository Contents
- `Ontario_Fruit_Crops_Analysis.pdf` — Rendered 14-page final report with summary tables, visualizations, regression output, and code appendix.
- `source_code.Rmd` — Full R Markdown source code for data cleaning, hypothesis testing, bootstrapping, `ggplot2` plots, polynomial regression, and 5-fold cross-validation.
- `fruit_all24-25_en.xlsx` — Source dataset from the Ontario Data Catalogue.

## How to Reproduce
1. Install R and RStudio along with the required packages:

```r
install.packages(c("readxl", "dplyr", "tidyverse", "ggplot2", "kableExtra", "rmarkdown"))
```

2. Open `source_code.Rmd` in RStudio with `fruit_all24-25_en.xlsx` in the same directory.
3. Click **Knit → Knit to PDF** (requires a LaTeX distribution such as TinyTeX).

## Data Source
*Area, Production and Farm Value of Specified Commercial Fruit Crops (2024–2025)* — collected by the Ontario Ministry of Agriculture, Food and Agribusiness in cooperation with Statistics Canada (Ontario Data Catalogue). Certain crop entries are suppressed (`"x"`) due to confidentiality restrictions.

## Contributors
- Sadad Mahmood
- Arno Peng
- Zain Rizvi
