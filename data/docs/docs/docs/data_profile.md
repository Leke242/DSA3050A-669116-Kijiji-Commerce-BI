# Source Data Profile

The files contain synthetic data for the fictional Kijiji Commerce retailer.
Row counts below were inspected using Power Query's entire-dataset profiling.

| File | Rows | Grain | Key fields | Profile notes |
|---|---:|---|---|---|
| orders.csv | 12,000 | One order | OrderID; CustomerID and StoreID references | 12,000 distinct OrderIDs; mixed OrderDate formats and inconsistent channel labels. |
| order_lines.csv | 36,073 | One order line | LineID; OrderID and ProductID references | Blank discounts observed. The pre-merge count was 36,073; the final count remained 36,073. |
| products.csv | 120 | One product | ProductID | Contains category, brand, selling-price and unit-cost information. |
| customers.csv | 2,200 | One customer | CustomerID | The profile showed 2,200 distinct CustomerIDs. |
| stores.csv | 12 | One store | StoreID | The profile showed 12 distinct StoreIDs. |
| returns.csv | 2,353 | One return | ReturnID; LineID reference | The profile showed 2,353 distinct ReturnIDs. |
| monthly_targets.csv | 288 | One store-month target | TargetID; StoreID and MonthStart | The profile showed 288 distinct TargetIDs across 24 months. |

## Data types and fields

- Order, customer, product, store, return and target identifiers are text.
- OrderDate, ReturnDate, JoinDate and MonthStart are dates.
- Quantities are whole numbers; prices, costs and targets are numeric.
- DiscountProduct is a percentage stored as a number, such as 20 for 20%.

## Follow-up checks

Exact affected-row counts for blank discounts, mixed dates and channel
normalization should be recorded in the data quality log. Foreign-key
consistency and uniqueness at the store-month combination should also be
checked explicitly.
