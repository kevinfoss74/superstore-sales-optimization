# Superstore Sales Analysis

Exploratory analysis of four years of retail sales (2015–2018) and a classification model that flags high-value order lines, evaluated by business cost.

## Business questions
- How have sales evolved over time?
- Which regions, categories and states sell most?
- Do weekends sell differently from weekdays?
- How long does each shipping mode take?

## Key findings
| Topic | Result |
|---|---|
| Sales growth | 2018 was the strongest year ($722K), up from $480K in 2015 |
| Geography | California ($446K) and New York ($306K) lead |
| Products | Phones ($328K) and Chairs ($323K) are the top sub-categories |
| Weekends | About 35% of sales in 2 of 7 days: higher per day than weekdays |
| Shipping | Standard Class averages 5.0 days, First Class 2.2 |

## Modelling approach
- Target: order line above the 2015 median sale value
- Assumed costs: $100 per false negative, $10 per false positive
- Models: Decision Tree, Random Forest, Logistic Regression
- Time-based validation: select on 2016, test on 2017 and 2018
- Baseline: prioritise every line
- Uncertainty: bootstrap confidence interval

## Tools
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn

## How to run
1. `pip install -r requirements.txt`
2. Place `train.csv` (Superstore sales dataset) in `data/`
3. Run `notebooks/superstore_analysis.ipynb`

In Google Colab, upload the notebook and `train.csv`, then run all cells.
