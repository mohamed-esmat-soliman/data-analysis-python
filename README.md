# Restaurant Tips: data analysis with pandas

> Starter practice project, built with help while learning pandas. Not original work.

An end-to-end analysis of a small public dataset: 244 restaurant bills, each with the total, the tip, the day, lunch or dinner, the party size and whether the customer smoked. The notebook runs top to bottom, removes one duplicate row, and answers five questions about tipping.

## The questions and what the notebook finds

Every number below is the output of a cell in `tips_analysis.ipynb`, after the duplicate row is removed (243 bills).

| Question | Answer |
| --- | --- |
| Do tips come out higher at dinner than at lunch? | No. Dinner bills average 20.80 against 17.23 at lunch, but the tip percentage is lower: 15.95% at dinner against 16.43% at lunch. |
| Do Saturday and Sunday bring bigger bills and better tips? | Bigger bills, not better tips. Saturday and Sunday average 20.89 a bill against 17.62 on Thursday and Friday, with a slightly lower tip percentage: 15.96% against 16.34%. |
| Do smokers tip a different percentage? | Barely. 16.33% against 15.93%, a gap of 0.4 percentage points, over 92 and 151 bills. |
| Does the tip percentage fall as the table gets bigger? | Yes, from two people to five: 16.58%, 15.22%, 14.59%, 14.16%. |
| How strong is the link between the bill and the tip? | Strong in dollars, weaker in percentage: correlation 0.67 between bill and tip, and -0.34 between bill and tip percentage. |

Three more numbers the analysis turns up:

- The average tip is **16.08% of the bill** (median 15.5%) and **3.00 dollars**.
- **Saturday is the busiest day and the least generous one**: 87 bills and the lowest average tip percentage of the four days, 15.31%.
- **Sunday has the largest average bill** (21.41) and 16.69%, so the busiest day and the most expensive day are not the same day.

One restaurant and 243 bills: this describes the sample, not a rule for every restaurant. The party-size-1 row reads 21.75% on only 4 bills, so it is not a real pattern.

## What is inside

- `tips_analysis.ipynb` - the analysis, every cell run in order with its tables and charts saved
- `tips.csv` - the dataset (244 rows, 1 duplicate)
- `requirements.txt` - the two libraries the notebook imports

## How to run

```bash
pip install -r requirements.txt
jupyter notebook tips_analysis.ipynb
```

Run the cells from top to bottom. The notebook reads the CSV with `pd.read_csv("tips.csv")`, a relative path, so it works as-is after a clone and in Colab as long as `tips.csv` sits next to it.

Jupyter itself is the program that opens the notebook rather than a library the notebook imports, so it is not listed in `requirements.txt`.

## How the notebook is organised

1. **Data Overview** - load the file, then shape, column types, summary statistics, missing values and duplicate rows.
2. **Cleaning / Checks** - column names in lowercase, a `tip_pct` column, `day` as an ordered category, the duplicate row removed, and checks that nothing impossible is left.
3. **Exploratory Analysis** - one table per question, then five charts: average bill by day, average tip percentage by day, the distribution of tip percentage, bill against tip, and the spread of tip percentage per day.
4. **Key Insights** - the findings in one list.

## Concepts covered

- Looking at a new dataset before analysing it: shape, types, missing values, duplicates.
- Why a percentage is a better measure than an absolute number when comparing tips across bills of different sizes.
- How `groupby` plus `agg` answers most simple questions in one line.
- How to turn a table into a chart that actually shows the answer.
- Why a small group (four bills of party size 1) can produce a number that should not be trusted.
