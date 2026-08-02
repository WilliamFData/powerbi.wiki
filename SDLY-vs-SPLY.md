SDLY (Same Day Last Year) and SWLY (Same Week Last Year) are day-of-week aligned alternatives to Power BI's built-in SAMEPERIODLASTYEAR() function, which returns SPLY (Same Period Last Year) — a straight calendar-date shift of exactly one year.

SPLY is fine for month- or year-level comparisons, where weekday alignment doesn't matter much. But for daily or weekly metrics affected by day-of-week patterns (e.g. weekend uplift in retail sales), SPLY can compare a Monday to a Sunday and produce a misleading variance. SDLY and SWLY correct for this by shifting to the same weekday (or same week-position) in the prior year, rather than the same calendar date.

The example below compares Sales for 17th of Feb 2025:
<img width="888" height="253" alt="image" src="https://github.com/user-attachments/assets/4d3f1271-e8a6-479f-8113-ce16139a501c" />

The SAMEPERIODLASTYEAR() function compares the same date last year but this is a different day of the week leading to a large variance.

The same is true when comparing metrics at a week granularity:
<img width="948" height="326" alt="image" src="https://github.com/user-attachments/assets/3790ff98-401b-4455-99da-bc16204789b5" />

The SAMEPERIODLASTYEAR() function includes dates from two separate weeks.

The below DAX formula aims at correcting the above issues:

```dax
Sales LY Adjusted = 
    SWITCH(TRUE()
        , HASONEVALUE(dim_date[DATE]), [Sales SDLY]
        , DISTINCTCOUNTNOBLANK(dim_date[DATE]) < 7, [Sales LY]
        , HASONEVALUE(dim_date[START_OF_WEEK]), [Sales SWLY]
        , [Sales LY]
    )
```

**When to use this pattern**

This adjusted approach is worth the extra complexity when day-of-week effects are material to the metric — retail and hospitality sales, foot traffic, call centre volume, anything with a strong weekly cadence. For metrics without a meaningful weekday pattern (e.g. total monthly headcount, average account balance), plain SAMEPERIODLASTYEAR() is simpler to maintain and the added precision isn't worth the extra measure complexity.

It's also worth noting the trade-off: SDLY/SWLY comparisons are less standard than SPLY, so if you're building for a wider audience (execs, other analysts), a footnote or tooltip explaining why the YoY % looks different from a simple date-shift is good practice — otherwise it can look like a data quality issue rather than an intentional design choice.