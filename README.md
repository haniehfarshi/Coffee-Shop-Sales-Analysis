# Coffee shop sales analysis with Python

**When should a three-store coffee business prioritize counter coverage?** From January through June 2023, the stores recorded **$698,812.33** in sales across 149,116 transaction rows. The three hours from 8 a.m. to 11 a.m. accounted for **$256,542.79**, or **36.7%** of sales. Every location reached its highest sales during the 10 a.m. hour.

[Explore the notebook](coffee-sales.ipynb) · [Download hourly sales by store](hourly-sales.csv) · [View the Kaggle dataset](https://www.kaggle.com/datasets/ahmedabbas757/coffee-sales/data)

## Business questions

- Do the stores share a morning peak, or should managers schedule coverage at different times?
- Which location leads in total sales, and which generates the most revenue per transaction row?
- Which products should managers prioritize when checking stock before the morning rush?

## When do customers spend the most?

![Hourly sales by product category peak at 10 a.m., with coffee and tea contributing the largest shares.](images/hourly-by-category.webp)

Each bar combines sales for that hour across the six-month period. The 10 a.m. bar covers 10:00 through 10:59 a.m. and totals $88,673.39. The chart shows revenue, so the next staffing check is to compare order counts, wait times and actual hours open by location.

## How do the stores compare?

| Store | Sales | Transaction rows | Sales per row | Sales during the 10 a.m. hour |
|---|---:|---:|---:|---:|
| Hell's Kitchen | $236,511.17 | 50,735 | $4.66 | $33,605.81 |
| Astoria | $232,243.91 | 50,599 | $4.59 | $24,426.12 |
| Lower Manhattan | $230,057.25 | 47,782 | $4.81 | $30,641.46 |

Hell's Kitchen led in total sales. Lower Manhattan had the fewest rows but the highest sales per row. To investigate the difference, compare units per row and the mix of higher-priced products. The notebook counts transaction IDs without checking uniqueness, so sales per row may differ from average basket value.

## Product mix and growth

Coffee generated $269,952.45 and tea generated $196,405.95. Together they accounted for **66.7%** of sales. Check stock for both categories before opening and use hourly unit quantities to set replenishment levels.

![Monthly sales dipped in February and then climbed each month through June 2023.](images/monthly-sales.webp)

Monthly sales rose from $81,677.74 in January to $166,485.88 in June, an increase of **103.8%**. February was the lowest month at $76,145.19. Compare sales per open day and split growth into unit volume and price changes before using June as a forecast.

## Method and validation

I used pandas to check missing values, combine transaction dates and times, and calculate sales as quantity multiplied by unit price. I grouped sales by store, date, weekday, month, hour, product category and product type. Matplotlib and Seaborn show the resulting patterns.

The store, weekday, month, product category and hourly tables in the saved notebook all reconcile to $698,812.33. Both charts come from my original notebook analysis. The downloadable CSV summarizes hourly sales by store. The original Excel workbook is distributed separately through Kaggle.

## Run the analysis

1. Download [Coffee Shop Sales](https://www.kaggle.com/datasets/ahmedabbas757/coffee-sales/data) and place the workbook at `data/Coffee Shop Sales.xlsx`.
2. From the project folder, run the commands below and execute the notebook cells in order.

```bash
python -m pip install pandas matplotlib seaborn openpyxl jupyter
jupyter notebook coffee-sales.ipynb
```

## Next step

Test a shift overlap from 8 to 11 a.m. at one location. Compare similar weekdays before and during the test, tracking wait times, orders per labour hour and labour cost. A revenue peak alone cannot establish that another shift will pay for itself.
