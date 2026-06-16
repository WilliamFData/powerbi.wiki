The SAMEPERIODLASTYEAR() Power BI function is great for comparing data at a month or annual level but has limitations when comparing daily or weekly metrics.

If the metric being analysed is affected by the day of the week then using SAMEPERIODLASTYEAR() can be misleading as it compares the same date last year instead of the same day.

The example below compares Sales for 17th of Feb 2025:
<img width="888" height="253" alt="image" src="https://github.com/user-attachments/assets/6566fd8b-d314-4de5-ae0b-7330ac1b78a6" />

The SAMEPERIODLASTYEAR() function compares the same date last year but this is a different day of the week due to how many days in the year. 