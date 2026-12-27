# EDA on Retail Sales Data

Oasis Infobyte Internship | Data Analytics | Level 1, Task 1

## Objective
Explore a retail sales dataset to find sales trends, customer patterns and product performance, and suggest business actions.

## Dataset
Bike Sales in Europe (Kaggle), saved as `sales.csv`: 113,036 rows and 18 columns.

## Tools
Python, pandas, matplotlib, seaborn, Jupyter Notebook

## Steps
1. Data inspection: shape, data types, missing values and duplicates
2. Descriptive statistics
3. Monthly and quarterly revenue trends
4. Customer age group and gender analysis
5. Top products and revenue by category
6. Correlation heatmap
7. Profit margin by sub-category

## Key Findings
- No missing values. 1,000 identical rows were kept, as there is no order ID to confirm they are errors.
- Revenue rose sharply from mid-2013.
- Adults (35-64) account for about half of the sales records.
- Bikes generate about 72% of revenue.
- Bike margins (about 30-39%) are lower than most accessory margins (about 58-60%).
- Caps and Jerseys have the lowest margins (about 14-15%).

## Recommendations
1. Cross-sell accessories with bikes.
2. Review the pricing and cost of Caps and Jerseys.
3. Plan stock and marketing before December and May-June.
4. Focus campaigns on ages 25-64 and test offers for younger customers.

## Limitations
- There is no order ID or customer ID.
- Data is missing for August-December 2014.
- The revenue drop in July 2014 and July 2016 needs further checking.

## How to Run
1. Keep `sales.csv` and `EDA_Retail_Sales.ipynb` in the same folder.
2. Open the notebook in Jupyter and select **Run All Cells**.

## Author
Sandhya Ubhale
