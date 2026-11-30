# Superstore Sales Analysis

Sales and profit analysis of 9,994 Superstore orders (2014 to 2017). Technology brings the most sales and profit, while Furniture earns only 18,451 profit on 742,000 in sales.

<p align="center">
  <img src="images/profit-by-sub-category.png" alt="Profit by sub-category" width="600">
</p>
## Overview
The data is the public "Sample - Superstore" retail dataset: 9,994 order lines and 21 columns, including order and ship dates, customer segment, region, product category, sales, quantity, discount and profit. The notebook adds month, year and weekday columns from the order date, then groups sales and profit by month, category, sub-category and customer segment. All charts use Plotly.

## Results
| Category | Sales | Profit |
|----------|-------|--------|
| Technology | 836,154 | 145,455 |
| Furniture | 742,000 | 18,451 |
| Office Supplies | 719,047 | 122,491 |
| **Total** | **2,297,201** | **286,397** |

- Sales are highest in the last months of the year: November (352,461), December (325,294) and September (307,650). February is the lowest month (59,751). Months are combined across all four years.
- Tables, Bookcases and Supplies lose money. Tables have the largest loss (-17,725). Copiers and Phones are the most profitable sub-categories.
- Sales to profit ratio by segment: Home Office 7.13, Corporate 7.68, Consumer 8.66. A lower ratio means more profit per unit of sales.

Limitation: this is descriptive analysis only. It does not explain the causes, for example the effect of discounts on the Furniture losses.

<p align="center">
  <img src="images/monthly-sales.png" alt="Total sales by month of the year" width="600">
</p>
## Approach
- Load the CSV with `latin-1` encoding and check data types and summary statistics.
- Parse `Order Date` and `Ship Date`. The file mixes two date styles (`11-08-2016` and `4/15/2017`), so both are converted to one month-day-year format before parsing. No dates are lost.
- Add `Order Month`, `Order Year` and `Order Day Of Week` columns.
- Group sales and profit by month, category, sub-category and customer segment.
- Plot the results with line, bar and donut charts, and compute the sales to profit ratio per segment.

## Project structure
```
sales-analysis/
├── data/
│   └── superstore-sales.csv
├── images/
│   ├── monthly-sales.png
│   ├── profit-by-sub-category.png
│   └── sales-by-category.png
├── notebooks/
│   └── superstore-sales-analysis.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally
```bash
git clone https://github.com/anuragduttaind/sales-analysis.git
cd sales-analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/superstore-sales-analysis.ipynb
```
The notebook saves a static PNG copy of each chart so the charts also show on GitHub. This uses the `kaleido` package, which needs Google Chrome or Chromium on your computer.

## Tech stack
Python, pandas, Plotly, Jupyter
