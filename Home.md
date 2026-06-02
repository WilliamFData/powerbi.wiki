Welcome to the **Power BI / SQL / DAX Dimensions Wiki**!  
This wiki is your central hub for best practices, reusable code snippets, and data modeling standards.

---

## Table of Contents
# 📚 Navigation
- [Home](Home)
   - [Table of Contents](Home#Table-of-Contents)
   - [Dimensions](Home#Dimensions)
   - [Useful Links](Home#Useful-Links)

## 🔍 Core Sections
- [Data Dictionary](Data-Dictionary)
   - [Dim_Date](Data-Dictionary#dim_date)
   - [Dim_Date_Period](Data-Dictionary#dim_date_period)
- [DAX Library](DAX-Library)
- [Example Model Usage](Example-Model-Usage)

## 📈 Power Bi Showcases
- Cascading Date Filters
- SDLY vs SPLY
- [Using Figma for Power BI templates](Using-Figma-for-Power-BI-templates)

---

## Dimensions
### Dim_Date
- Covers 2000-2050 (easily extendable)
- Supports **financial year starting in July**
- Can be marked as the **offical Date Table** in Power BI

### Dim_Date_Period
- Parent of Dim_Date
- Used for defaults in Power BI

### Dim_Geography
- TBC

### Dim_Weather
- TBC

- The Date Dimension is marked as the **Date Table**
- Dimensions connect to the Fact table in a **star schema** layout
- Simplifies time intelligence (MTD, YTD, FYTD, etc.) and improved report performance.
- The relationship between the Dim_Date and Dim_Date_Period runs both ways to allow for filtering

---

## Useful Links
- https://docs.snowflake.com/en/sql-reference/functions/year
- https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3/jul2021-jun2026/access-and-downloads/allocation-files
- https://data.gov.au/data/dataset/geocoded-national-address-file-g-naf
- https://www.abs.gov.au/census/find-census-data/datapacks?release=2021&product=GCP&geography=SAL&header=S
- https://github.com/HishamParol/Snowpark-bulk-loader/blob/main/snowpark_bulk_load.ipynb
- https://online.sqlfluff.com/