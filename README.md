# Bank Marketing: Term Deposit Conversion Analysis

## Project overview

This project explores which customer segments had higher term-deposit subscription rates in the historical bank marketing dataset. The goal is to identify promising segments for further campaign testing, not to define a guaranteed ideal customer.

## Data

The source file is `data/bank.csv`. It contains 41,188 records and a target column, `y`, indicating whether a term deposit was subscribed to (`yes` or `no`). The analysis removes 1,784 exact duplicate rows, leaving 39,404 records and an overall subscription rate of 11.67%. Exact duplicates are treated as duplicate records; the dataset has no customer ID to verify unique individuals.

## Analysis

The notebook `analysis.ipynb` includes data checks and conversion comparisons by age, occupation, marital status, education, financial fields, campaign history, and contact channel. It also compares combinations of age group and occupation for groups with at least 100 records, using 95% Wilson confidence intervals. Proportion z-tests and a chi-square test are used for selected comparisons.

Among the age–occupation combinations, the highest observed conversion rates were:

- Age 65+ and retired: 47.04% (523 records; 95% CI: 42.80%–51.32%).
- Age 17–25 and student: 37.27% (440 records; 95% CI: 32.88%–41.88%).
- Age 26–35 and student: 27.30% (370 records; 95% CI: 23.01%–32.05%).

The age 26–35 and admin. group had the largest subscription count among the age–occupation combinations: 632 subscriptions from 4,270 records (14.80% conversion).

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, and statsmodels.

To run the notebook, install the dependencies and open `analysis.ipynb` in Jupyter. The notebook reads the CSV using the relative path `data/bank.csv`.

## Limitations

These are descriptive results from a historical dataset. Segment conversion rates do not establish causation, guarantee an individual outcome, or prove future campaign performance. Counts refer to dataset records, not independently verified unique customers. Recommendations should be treated as hypotheses for controlled campaign testing.
