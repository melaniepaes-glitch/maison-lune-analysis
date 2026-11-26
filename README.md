# Maison Lune — Retail Data Analysis

An end-to-end retail data analysis project for Maison Lune's founders, evaluating revenue growth, sales performance, customer behaviour and the financial impact of returns to support next year's business planning.

## Key findings

1. **Revenue growth:** Delivered revenue grew by [growth]% in 2024, with November 2024 reaching $146,353.02. Inventory and operational capacity should be prioritised ahead of Black Friday.
2. **Customer retention:** Repeat buyers represent [customer share]% of customers and generate [revenue share]% of delivered revenue, providing evidence to guide customer retention investment.
3. **Product concentration:** Dresses generate approximately 44.7% of line revenue, while the Elise Wrap Dress alone accounts for 24.4%. The buying team should prioritise stock availability and reduce dependence on a single style.
4. **Channel performance:** Web and app orders have identical median values of $184.90, despite mean values of $240.07 and $236.05 respectively. Channel investment should focus on adoption, conversion and retention rather than typical order value.
5. **Shopping behaviour:** Sunday at 21:00 is the busiest day-hour combination, with 227 orders. Approximately [evening share]% of orders occur between 20:00 and 23:00, making evening hours a priority for promotional campaigns.

## Charts

### Monthly revenue and growth trend

![Monthly revenue](charts/monthly_revenue.png)

### Product concentration

![Top 10 styles](charts/top_10_styles.png)

### Customer shopping patterns

![Orders heatmap](charts/orders_heatmap.png)

Additional visualisations:

- [Revenue by category](charts/revenue_by_category.png)
- [Order value by channel](charts/order_value_by_channel.png)

## Data

The analysis uses four raw CSV exports covering January 2023 to December 2024 across nine European countries.

| Dataset | Records | Description |
|---|---:|---|
| orders.csv | 9,810 | Order headers, reduced to 9,780 unique orders |
| order_lines.csv | 19,714 | Individual product purchase lines |
| products.csv | 992 | Product SKUs and attributes |
| returns.csv | 3,066 | Returned product lines and refunds |

See [Data Quality Report](data_quality.md) for detailed cleaning decisions, validation checks and their numerical impact.

## Decisions

### Duplicate orders

I verified that all 30 duplicate order rows were identical before removing them. This reduced the dataset from 9,810 to 9,780 unique orders without discarding conflicting transactions.

### Data types

Order totals were originally stored as text. I removed currency symbols and thousands separators before converting them to numeric values, and converted date columns to datetime format.

### Order statuses and returns

I standardised status spelling, case and whitespace, including merging `canceled` and `cancelled`. Gross delivered revenue includes delivered orders only; net delivered revenue subtracts refunds associated with those orders, while fully returned orders are excluded to avoid double counting refunds.

### Missing order totals

All 114 missing totals occurred during Black Friday week in November 2023. I reconstructed 93 non-promotional totals from order lines, including 80 delivered orders, and retained 21 missing promotional totals rather than invent discount values.

### Revenue source of truth

All 8,200 non-promotional orders with recorded totals reconciled within one cent, whereas all 1,466 promotional orders showed discrepancies. I therefore used order-header totals for overall revenue and order-line values for product-level revenue before promotional discounts.

### Product colours and styles

Missing product colours were labelled `unknown` rather than assigned an assumed colour. Repeated style names were retained because they represent legitimate product variants distinguished by SKU.

### Large orders

I used the interquartile range method to flag unusual order values rather than automatically remove them. The largest order contained 103 units, suggesting a plausible bulk purchase.

**What went wrong:** Re-running the missing-value reconstruction initially reported zero reconstructed orders because the totals had already been repaired. I corrected the reconstruction flag using the original raw dataset.

**What I would do differently:** Preserve the original data and create explicit cleaning audit flags from the beginning, making every transformation easier to trace and reproduce.

## Interview script

### 1. What problem did you work on, and for whom?

I worked on a retail data analysis project for the founders of Maison Lune to determine whether its 2024 revenue growth was genuine, identify key revenue drivers and assess the financial impact of returns. The objective was to support business strategy, marketing investment and inventory planning.

### 2. What data did you use, and what are its limits?

I used four CSV datasets covering January 2023 to December 2024, including 9,810 order records and 19,714 order lines. After removing 30 exact duplicates, I retained 9,780 unique orders. Of the 114 missing order totals, I reconstructed 93 and left 21 unresolved because promotional discounts could not be reliably recovered. The absence of product costs, marketing expenditure and website traffic data limited the analysis of profitability, acquisition costs and conversion rates.

### 3. How did you go about it, and why that way?

I used Python and pandas in Jupyter Notebook to inspect, clean and validate the datasets before conducting exploratory data analysis. I reconciled order totals against order-line values to justify reconstructing missing non-promotional totals. I then used joins, groupings and aggregations to analyse business performance, followed by line charts for trends, bar charts for comparisons and a heatmap for shopping patterns.

### 4. What did you find?

The Elise Wrap Dress alone accounted for approximately 24.4% of delivered order-line revenue before promotional discounts. This revealed significant dependence on a single product style, highlighting the importance of stock availability and product diversification.

### 5. How do you know it is right?

I reconciled order-line values against 9,666 originally recorded order totals. All 8,200 non-promotional orders matched within one cent, while all 1,466 promotional orders showed discrepancies. I calculated the leading style's revenue share using total line revenue across all styles rather than only the top 10.

### 6. With one more day, what would you do?

I would investigate the return rates and refund costs of the Elise Wrap Dress to determine whether its high gross revenue contribution translates into strong net revenue. I would also analyse return reasons across sizes and colours to identify potential sizing or product quality issues.

### 7. What did you hand to an AI assistant, and what did you check yourself?

I used an AI assistant to generate an initial cleaning draft, suggest pandas queries, develop plotting code and help structure my findings. I ran the code myself, inspected outputs, validated row counts, checked duplicates and reconciled order totals against order-line values. I chose to reconstruct 93 non-promotional totals based on numerical evidence and verified that differences from expected outputs were caused by documented cleaning decisions.

## How to run

Clone the repository and open the project folder in VS Code.

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

Open `analysis.ipynb`, select the virtual environment as the kernel and restart the kernel and run all cells.

The notebook reads the raw CSV files from `data/`, produces cleaned datasets and saves five PNG visualisations in `charts/`.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook · GitHub
