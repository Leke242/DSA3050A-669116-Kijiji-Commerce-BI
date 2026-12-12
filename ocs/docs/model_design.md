# Model Design

## Overview

The model uses separate sales, return and target tables connected through
shared dimensions. Sales performance is reported by the original order date.

## Tables and grain

| Table | Purpose and grain |
|---|---|
| orders | One row per order; includes status, date, customer and store. |
| order_lines | One row per order line; contains quantities, prices and discounts. |
| returns | One row per return event; contains reason, date and quantity. |
| monthly_targets | One row per store-month revenue target. |
| products | Product dimension, with category, brand and unit cost. |
| customers | Customer dimension, including segment and acquisition channel. |
| stores | Store dimension, including store name and region. |
| Calendar | One row per date, used for reporting periods. |
| ReturnsByLine | Return quantities grouped by LineID for the Power Query merge. |

## Relationships

All relationships below are active, one-to-many, and use single-direction
filtering from the first table to the second.

| One side | Many side |
|---|---|
| customers[CustomerID] | orders[CustomerID] |
| stores[StoreID] | orders[StoreID] |
| stores[StoreID] | monthly_targets[StoreID] |
| Calendar[Date] | orders[OrderDate] |
| Calendar[Date] | monthly_targets[MonthStart] |
| orders[OrderID] | order_lines[OrderID] |
| products[ProductID] | order_lines[ProductID] |
| order_lines[LineID] | returns[LineID] |

## Grain and calculation safeguards

- Returns were grouped by LineID before being merged into order_lines,
  preventing multiple return records from multiplying sales lines.
- ReturnsByLine is disconnected in the model because its grouped quantity
  has already been merged into order_lines.
- Completed orders are counted using distinct OrderIDs from the filtered
  order lines. This assumes completed orders have at least one line.
- Targets remain in monthly_targets at store-month grain; they are not
  merged into order transactions.
- The Calendar filters sales by OrderDate and targets by MonthStart.
  Target comparisons should use full months or years.

## Filter limitations

Targets are not supplied by product or sales channel. The Executive Overview
uses an overall attainment measure that ignores SalesChannel filters.

Return-reason selections do not filter back to the line-level financial
measures through the single-direction relationship. The return KPI cards
therefore show overall values for the other applicable filters.
