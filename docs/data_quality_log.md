# Data Quality and Transformation Log

## 1. Mixed order date formats

- **Issue:** OrderDate contained both year-month-day and day/month/year formats.
- **Transformation:** Parsed each format explicitly in Power Query.
- **Validation:** Check for errors and blank dates after parsing and compare
  selected dates with the original source.
- **Affected records:** 11,708 of 12,000 records contained hyphens. The remaining 292 did not contain hyphens. Both formats were addressed in the date conversion..

## 2. Blank discounts

- **Issue:** The original DiscountPct column contained blank values.
- **Detection:** Entire-dataset profiling identified 539 blank values out
  of 36,073 order lines (approximately 1.49%).
- **Transformation:** The column was renamed DiscountProduct, and blank
  discounts were replaced with zero, in line with the business rule.
- **Validation:** At the final Power Query step, DiscountProduct was a
  whole-number column with 36,073 rows, no errors and no empty values.
  The number of zero values increased from 15,172 to 15,711—a difference
  of 539, matching the original blank count.
- **Result:** Pass. All order-line rows were retained.

## 3. Inconsistent sales channel labels

- **Issue:** Some channel labels differed in spelling, case or spacing.
- **Transformation:** Standardized labels and applied Clean and Trim.
- **Validation:** Check that the final distribution contains In-store, Web,
  Mobile App and Marketplace.
- **Affected records:** 203 records with these lowercase labels.

## 4. Return quantities and line grain

- **Issue:** Multiple return records for a line could duplicate sales values
  if merged directly into order_lines.
- **Transformation:** Grouped returns by LineID, summed ReturnQty and merged
  the result into order_lines. Unmatched lines were assigned zero returns.
- **Validation:** Confirm the order-line row count remains unchanged after
  the merge. The resulting table showed 36,073 lines.

## 5. Return quantity validity

- **Check:** Compared each grouped ReturnedQty with its ordered quantity.
- **Result:** All 36,073 order lines were marked valid; none had a negative
  grouped return quantity or a grouped return quantity exceeding quantity
  ordered. This check does not establish whether every individual return
  record is valid.

## 6. Order identifier uniqueness

- **Check:** Profiled OrderID in the orders table using the entire dataset.
- **Result:** The source profile showed 12,000 distinct and 12,000 unique
  OrderIDs, indicating no duplicate OrderIDs in that profile.

## Outstanding documentation

Record the exact affected-row counts for the date, discount and channel
changes. Include before-and-after screenshots showing data types and
Applied Steps, and record any unresolved anomalies without silently
removing records.
