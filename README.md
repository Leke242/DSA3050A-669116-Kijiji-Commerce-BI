# DSA3050A-669116-Kijiji-Commerce-BI

# Kijiji Commerce Business Intelligence Report

## Project overview

This project presents an end-to-end Power BI solution for Kijiji Commerce,
a fictional Kenyan omnichannel retailer. It examines sales, profitability,
returns and performance against monthly store targets.

The dataset is synthetic and does not represent actual customer transactions.

## Tools

- Power BI Desktop: Power Query, data modelling, DAX and reporting.
- GitHub: version control and project documentation.

## Dataset

The original files are stored in `data/raw/`.

| File | Rows | Description |
|---|---:|---|
| orders.csv | 12,000 | Order dates, customers, stores, channels and status. |
| order_lines.csv | 36,073 | Quantities, prices, discounts and shipping costs. |
| products.csv | 120 | Product categories, brands and costs. |
| customers.csv | 2,200 | Customer segments, counties and acquisition channels. |
| stores.csv | 12 | Store names, regions and types. |
| returns.csv | 2,353 | Return dates, reasons, quantities and line references. |
| monthly_targets.csv | 288 | Monthly revenue targets by store. |

`DATA_DICTIONARY_AND_RULES.txt` contains the supplied data definitions
and business rules.

## Repository structure

- `data/raw/` — original data and dictionary.
- `powerbi/` — Power BI report.
- `docs/` — data profile, quality log, model design, DAX catalogue,
  validation tests and executive summary.
- `screenshots/` — report, model and Power Query evidence.

## Opening and refreshing the report

1. Download the repository and open
   `powerbi/Kijiji_Commerce_Management_Report.pbix` in Power BI Desktop.
2. Go to **File → Options and settings → Data source settings**.
3. For each CSV source, select **Change Source** and locate the matching
   file in the downloaded `data/raw/` folder.
4. Repeat for all seven files, then select **Refresh**.

The original source paths point to a folder on the author's computer and
must be changed when opening the report elsewhere.

## Data preparation and model

Power Query was used to inspect data types, address mixed order-date
formats, standardize sales channels, handle blank discounts and group
returned quantities by order line.

The model connects orders and order lines to customer, store, product and
Calendar tables. Returns are connected to order lines. Monthly targets
remain at store-month grain and are filtered by Store and Calendar.

See `docs/data_quality_log.md` and `docs/model_design.md` for details.

## Key business rules

- Only completed orders contribute to sales, profitability and completed
  order counts.
- Gross sales are calculated before discounts and returns.
- Blank discounts are treated as zero.
- Return value is calculated at the discounted selling price.
- Net revenue is sales after discounts and returns; shipping is excluded.
- COGS is based on units retained after returns.
- The primary sales timeline is the original order date.
- Targets are stored by store and month, not by order or product.

See `docs/dax_measures.md` for the formulas and `docs/validation_tests.md`
for the worked checks.

## Report pages

1. **Executive Overview:** key metrics, monthly revenue and sales channels.
2. **Sales and Customers:** category, store, customer and product analysis.
3. **Returns and Profitability:** return rate, reasons, margins and the
   financial effect of returns.
4. **Target Monitoring & Decisions:** revenue against targets by month
   and store.
5. **Store Details:** drill-through analysis for an individual store.

## Selected findings

- In 2024–2025, In-store net revenue was approximately KES 286.07 million,
  compared with KES 85.64 million for Marketplace.
- Electronics gross margin was 24.03%, compared with 27.94% overall.
- Central Hub 1 achieved 44.70% of its 2024 revenue target.
- “Wrong item” accounted for 1,076 returned units, compared with 942
  recorded as “Not as expected.”

These figures are subject to the report's filter context.

## Limitations

- Targets are provided by store and month, not product or channel.
- Return reasons do not filter the line-level financial measures through
  the model's single-direction relationships.
- Completed orders are counted from order lines, assuming each completed
  order has at least one line.
- Dashboard patterns indicate areas for investigation; they do not prove
  the cause of a result.
- The final discount-column check and remaining data-quality counts must
  be confirmed against the Power Query steps.

## AI assistance

AI assistance supported Power Query, DAX, validation, documentation. The student is responsible for reviewing the work and
explaining the final solution.
