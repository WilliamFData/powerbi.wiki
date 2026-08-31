Welcome to the DAX Library!


# Custom Totals (Sum of Row Values Instead of Recalculating)
2
 
3
## Problem
4
 
5
By default, Power BI recalculates a measure at the total level rather than summing the values shown in each row.
6
 
7
For example:
8
 
9
| Site | Value |
10
|--------|--------|
11
| A | 100 |
12
| B | 200 |
13
| C | 300 |
14
| **Total** | **650** |
15
 
16
The total may display **650** because the measure is evaluated in the grand total context, rather than simply summing the visible row values (**600**).
17
 
18
## Solution
19
 
20
Use `HASONEVALUE()` (or `ISINSCOPE()`) to detect row-level context and `SUMX()` to calculate the total as the sum of the displayed rows.
21
 
22
```DAX
23
Measure =
24
IF (
25
HASONEVALUE ( Dim_Sites[SITE_ID] ),
26
[Measure Interim],
27
SUMX (
28
SUMMARIZE (
29
Dim_Sites,
30
Dim_Sites[SITE_ID]
31
),
32
[Measure Interim]
33
)
34
)
35
```