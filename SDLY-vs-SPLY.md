The SAMEPERIODLASTYEAR() Power BI function is great for comparing data at a month or annual level but has limitations when comparing daily or weekly metrics.

If the metric being analysed is affected by the day of the week then using SAMEPERIODLASTYEAR() can be misleading as it compares the same date last year instead of the same day.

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