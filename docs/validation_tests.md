# Validation Tests

## 1. Completed order — O000001

The order has four lines:

| Line | Quantity | Unit price (KES) | Discount |
|---|---:|---:|---:|
| O000001-L1 | 3 | 10,090.58 | blank -> 0% |
| O000001-L2 | 1 | 15,378.41 | 0% |
| O000001-L3 | 2 | 9,224.32 | 20% |
| O000001-L4 | 3 | 21,202.65 | 10% |

- Expected gross sales: KES 127,706.74.
- Expected discount: KES 10,050.523.
- Expected net sales before returns: KES 117,656.217.
- Returned quantity: 0; expected net revenue: KES 117,656.217.
- Power BI results matched these values. **Pass.**

## 2. Cancelled order — O000076

The order has four lines, but its status is Cancelled.

- Expected contribution to gross sales and net revenue: KES 0.
- Expected completed-order count: 0.
- Power BI returned blank measures; a temporary check displayed them as zero. **Pass.**

## 3. Returned item — O000011-L2

- Return ID: R00001.
- Returned quantity: 1.
- Unit price: KES 18,064.06.
- Discount: 15%.
- Expected return value: 1 × 18,064.06 × (1 − 0.15) = KES 15,354.451.
- Power BI Returns Value for order O000011: KES 15,354.451. **Pass.**

## 4. Store-month target — T202401S01

- Store: S01.
- Month: January 2024.
- Target value shown in the model: KES 8,145,028.
- Revenue Target measure: KES 8,145,028.
- The displayed values matched for this store-month. **Pass.**

The target record should also be checked against the original
monthly_targets.csv as an independent source check.
