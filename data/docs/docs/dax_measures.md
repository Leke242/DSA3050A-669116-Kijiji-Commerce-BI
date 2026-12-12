# DAX Measures

Sales measures use completed orders and the order-date reporting timeline.
Currency measures are displayed in KES; ratio measures are percentages.

## Sales

```DAX
Gross Sales =
CALCULATE (
    SUMX ( order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] ),
    KEEPFILTERS ( orders[OrderStatus] = "Completed" )
)
```
Gross value before discounts and returns.

```DAX
Discount Amount =
CALCULATE (
    SUMX (
        order_lines,
        order_lines[Quantity] * order_lines[UnitPriceKES]
            * DIVIDE ( order_lines[DiscountProduct], 100 )
    ),
    KEEPFILTERS ( orders[OrderStatus] = "Completed" )
)
```
Discount value for completed order lines.

```DAX
Net Sales Before Returns = [Gross Sales] - [Discount Amount]
```
Sales after discounts, before deducting returns.

## Returns and profitability

```DAX
Returns Value =
CALCULATE (
    SUMX (
        order_lines,
        order_lines[ReturnedQty] * order_lines[UnitPriceKES]
            * ( 1 - DIVIDE ( order_lines[DiscountProduct], 100 ) )
    ),
    KEEPFILTERS ( orders[OrderStatus] = "Completed" )
)
```
Positive return value at the discounted selling price.

```DAX
Net Revenue = [Net Sales Before Returns] - [Returns Value]
```

```DAX
COGS =
CALCULATE (
    SUMX (
        order_lines,
        ( order_lines[Quantity] - order_lines[ReturnedQty] )
            * RELATED ( products[UnitCostKES] )
    ),
    KEEPFILTERS ( orders[OrderStatus] = "Completed" )
)
```
Cost of completed-order units retained after returns.

```DAX
Gross Profit = [Net Revenue] - [COGS]
```

```DAX
Gross Margin % = DIVIDE ( [Gross Profit], [Net Revenue] )
```

## Orders and return rate

```DAX
Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( order_lines[OrderID] ),
    KEEPFILTERS ( orders[OrderStatus] = "Completed" )
)
```
Distinct completed orders with at least one matching line.

```DAX
Average Order Value = DIVIDE ( [Net Revenue], [Completed Orders] )
```

```DAX
Return Rate % =
DIVIDE (
    CALCULATE (
        SUM ( order_lines[ReturnedQty] ),
        KEEPFILTERS ( orders[OrderStatus] = "Completed" )
    ),
    CALCULATE (
        SUM ( order_lines[Quantity] ),
        KEEPFILTERS ( orders[OrderStatus] = "Completed" )
    )
)
```
Unit-based rate: returned units divided by ordered units.

## Targets

```DAX
Revenue Target = SUM ( monthly_targets[RevenueTargetKES] )
```

```DAX
Target Attainment % = DIVIDE ( [Net Revenue], [Revenue Target] )
```

```DAX
Target Variance = [Net Revenue] - [Revenue Target]
```

```DAX
Overall Target Attainment % =
DIVIDE (
    CALCULATE ( [Net Revenue], REMOVEFILTERS ( orders[SalesChannel] ) ),
    [Revenue Target]
)
```
Used on the Executive Overview card to keep attainment at the overall
store-month level when a channel is selected.

## Filter-context choices

1. KEEPFILTERS restricts sales measures to completed orders without
   overriding a conflicting status selection.
2. Calendar and Store filters affect both sales and targets. Targets are
   monthly; use full months or years for comparisons.
3. Product filters reach order_lines, so Completed Orders counts matching
   distinct orders. Return-reason filters do not flow back to line-level
   financial measures.
