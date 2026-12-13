# Restaurant Tips: data analysis with pandas

> Starter practice project, built with help while learning pandas. Not original work.

A first end-to-end analysis of a small public dataset: 244 restaurant bills, each with the total, the tip, the day, lunch or dinner, the party size and whether the customer smoked.

## What is inside

- `tips_analysis.ipynb` - the analysis, with outputs and charts saved
- `tips.csv` - the dataset (244 rows, 1 duplicate)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook tips_analysis.ipynb
```

Run the cells from top to bottom.

## What the notebook does

1. Loads the CSV and checks shape, types, missing values and duplicate rows.
2. Cleans it: column names, a new `tip_pct` column, `day` as an ordered category.
3. Answers five questions with `groupby` and `agg`.
4. Draws four charts with matplotlib: bar chart, histogram, scatter and boxplot.
5. Ends with a short list of findings.

## What the data shows

- Saturday (87 bills) and Sunday (76) are the busiest days, and Sunday has the biggest average bill (21.41).
- The average tip is about 16% of the bill and stays between 15% and 17% on every day.
- Smokers and non-smokers tip almost the same percentage (16.3% vs 15.9%).
- Lunch bills are smaller but tip slightly higher (16.4% vs 16.0%).
- Bigger parties spend more but tip a smaller percentage (16.6% for two, 14.2% for five).
- Bill and tip are strongly correlated (0.67), bill and tip percentage are negatively correlated (-0.34).

One restaurant, 244 bills: this describes the sample, not every restaurant.

## Concepts covered

- Looking at a new dataset before analysing it: shape, types, missing values, duplicates.
- Why a percentage is a better measure than an absolute number for comparing tips.
- How `groupby` plus `agg` answers most simple questions in one line.
- How to turn a table into a chart that actually shows the answer.
