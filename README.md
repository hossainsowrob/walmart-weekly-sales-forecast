# Walmart Weekly Sales Forecast

A Python (Prophet) forecast with a Power BI dashboard, built on Walmart's public weekly sales data from February 2010 to October 2012.

**Scope:** one store and department (Store 1, Department 1), not all of Walmart.

## How accurate is it?

I hid the last 26 weeks of real sales, forecast them, and compared the result with what happened.

| Method | Average miss per week | Average miss (% of sales) |
|---|---|---|
| Prophet | $1,560 | 8.5% |
| Same week last year | $1,413 | 7.7% |

![Forecast vs actual](forecast_vs_actual.png)

**What I learned:** the model was close, but simply reusing last year's sales was slightly better. With under three years of history, Prophet had little to learn beyond the yearly pattern. For this department I would start with the simple method and only switch if a model beats it.

Notebook: `forecast_accuracy_check.ipynb`

## Dashboard

![Sales overview](https://raw.githubusercontent.com/hossainsowrob/walmart-weekly-sales-forecast/main/powerbi_file%20%26%20dashboard/sale_overview.png)

## Limitations

- **The forecast to 2027 is an illustration, not a planning number.** It stretches less than three years of data across 15 years. I would only trust the first few months.
- It does not include holidays, promotions, or price changes as inputs.
- It has only been tested on one department.

## Next steps

Test more departments, add holidays, and repeat the test over several time periods.

## Files

- `python_notebook_file/`: data cleaning, exploration, and forecasting notebooks
- `powerbi_file & dashboard/`: Power BI file and screenshots
- `Data_files/`: forecast output

**Tools:** Python (pandas, Prophet), Power BI
