# E-Commerce Transactions Analysis

I wanted to take a raw transaction dataset and work through the full analytical process, from cleaning the data to building KPIs and preparing outputs that could support a business intelligence dashboard.

**Tools:** Python (pandas, NumPy, Matplotlib, Seaborn), SQL, Jupyter  
**Status:** Notebook, SQL queries, CSV rollups, and chart exports complete. Power BI dashboard integration is a next step.

## Results at a glance

The included rollups cover **50,000 recorded transactions**, **100 distinct customer-name values**, 8 product categories, and 10 countries from March 2023 to March 2025. Total recorded purchase amounts are approximately **25.16 million** (about **503.16 per transaction**; the source does not establish a currency here).

| Finding | What the data shows |
| --- | --- |
| Monthly revenue | Most months between April 2023 and February 2025 fall close to 1 million. July 2023 is the highest at about 1.11 million. |
| Product categories | Sports leads at 3.20 million (12.7% of recorded revenue). Toys and Books follow closely; all eight categories are fairly evenly represented. |
| Countries | France leads at 2.55 million, followed closely by Canada and the USA. The difference between the highest and lowest countries is only about 74,000. |
| Payment methods | Cash on Delivery leads at 4.28 million (17.0%), closely followed by UPI. This is not evidence of payment preference without additional context. |
| Repeat purchasing | Every customer-name value in the customer rollup appears on more than one transaction. That is a reason to examine how the dataset was constructed, not proof of customer loyalty. |

The last recorded month, March 2025, contains only 538 transactions compared with 1,926 in February. I would confirm the date coverage before treating the drop as a business trend. I would also validate the revenue and customer definitions before recommending a marketing or inventory decision.

**Dataset limitations:** The original source, currency and reuse license have not been verified in this repository. Customer-name values are not necessarily unique customer identities. These are descriptive findings from the included dataset, not evidence about a real business or its customers.

## Explore the analysis

[View the exported notebook in your browser](https://nbviewer.org/github/Romago10/Project3-Ecommerce-Analysis/blob/main/notebooks/Project3_Ecommerce_Analysis_Final.html) or open the [source notebook](notebooks/Project3_Ecommerce_Analysis_Final.ipynb).

![Monthly revenue trend](powerbi/monthly_revenue_trend.png)

![Product categories by revenue](powerbi/top_categories.png)

More outputs: [countries](powerbi/top_countries.png), [payment methods](powerbi/revenue_by_payment.png), [customer spending](powerbi/top_customers.png), and [repeat vs one-time customers](powerbi/repeat_vs_onetime.png).

## Reproduce the analysis

The original notebook records Python 3.10.5. Use a virtual environment and install the listed dependencies from the repository root:

```bash
python -m venv .venv
# Activate .venv using the command appropriate for your shell.
python -m pip install -r requirements.txt
cd notebooks
python -m jupyter notebook Project3_Ecommerce_Analysis_Final.ipynb
```

The notebook's paths are relative to `notebooks/`. Run the cells in order. It reads `../data/ecommerce_transactions.csv` and regenerates the cleaned CSV, five rollups, and six PNG charts. Running it will overwrite the corresponding output files, so use a separate checkout if you want to preserve the originals.

The dependencies list reflects the notebook imports; it is not a fully locked environment.

## Repository structure

- [data/](data/): raw data, cleaned dataset, and KPI rollups
- [notebooks/](notebooks/): original notebook and HTML export
- [sql/queries.sql](sql/queries.sql): queries assuming the cleaned dataset has been loaded into an `ecommerce_transactions` table
- [powerbi/](powerbi/): exported charts prepared for dashboard integration

## Next steps

Validate the dataset provenance and customer identifiers, add more robust data quality checks, and integrate the rollups into a Power BI dashboard.
