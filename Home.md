Welcome to the **Power BI / SQL / DAX Dimensions Wiki**!  
This wiki is your central hub for best practices, reusable code snippets, and data modeling standards.

---

## Dimensions
### Dim_Date
- Covers 2000-2050 (easily extendable)
- Supports **financial year starting in July**
- Can be marked as the **offical Date Table** in Power BI

### Dim_Date_Period
- Parent of Dim_Date
- Used for defaults in Power BI
- Simplifies the selection of time intelligence (MTD, YTD, FYTD, etc.)

### Dim_Time
- Contains time-of-day information for time-based analysis. Provides granular time attributes from seconds to hours, with both 12-hour and 24-hour formats.

### Dim_Geography
- TBC

---
- Dimensions connect to the Fact table in a **star schema** layout
- The relationship between the Dim_Date and Dim_Date_Period runs both ways to allow for filtering

## Facts
### Fact_Weather
- TBC

---

## Useful Links
- https://docs.snowflake.com/en/sql-reference/functions/year
- https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/allocation-files
- https://data.gov.au/data/dataset/geocoded-national-address-file-g-naf
- https://www.abs.gov.au/census/find-census-data/datapacks?release=2021&product=GCP&geography=SAL&header=S
- https://github.com/HishamParol/Snowpark-bulk-loader/blob/main/snowpark_bulk_load.ipynb
- https://online.sqlfluff.com/

### Datasources
- https://www.data.qld.gov.au/