# Custom Totals (Sum of Row Values Instead of Recalculating)

## Problem

By default, Power BI recalculates a measure at the total level rather than summing the values shown in each row.

For example:

| Site | Value |
|--------|--------|
| A | 100 |
| B | 200 |
| C | 300 |
| **Total** | **650** |

The total may display **650** because the measure is evaluated in the grand total context, rather than simply summing the visible row values (**600**).

## Solution

Use `HASONEVALUE()` (or `ISINSCOPE()`) to detect row-level context and `SUMX()` to calculate the total as the sum of the displayed rows.

```DAX
Measure =
IF (
    HASONEVALUE ( Dim_Sites[SITE_ID] ),
    [Measure Interim],
    SUMX (
        SUMMARIZE (
            Dim_Sites,
            Dim_Sites[SITE_ID]
        ),
        [Measure Interim]
    )
)
```

## How It Works

1. When a single site is in context, return the normal calculation.
2. When the visual is evaluating the total row, iterate through each site using `SUMX()`.
3. Calculate the measure for each site individually.
4. Sum the results together to produce a "sum of rows" total.

## When to Use

✅ Ratios

✅ Percentages

✅ Complex business logic

✅ Non-additive measures

❌ Simple sums (use `SUM()` instead)

❌ Measures that should genuinely recalculate at the total level

> **Rule of thumb:** If users expect the grand total to equal the sum of the values they can see in the table, use this pattern. If the total represents a true business calculation across all data, let DAX recalculate it normally.