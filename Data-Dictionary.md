## Dim_Date

| Column Name | Data Type | Description |
| --- | --- | --- |
| DATE_ID | int | Unique identifier for each date |
| DATE | date | The actual date value |
| DAY_OF_MONTH | int | Day number within the month (1-31) |
| MONTH | int | Month number (1-12) |
| YEAR | int | Calendar year |
| MONTH_NAME_SHORT | string | Abbreviated month name (e.g., Jan, Feb) |
| MONTH_NAME_FULL | string | Full month name (e.g., January, February) |
| DAY_OF_WEEK_NUM | int | Day of week as a number |
| DAY_OF_WEEK_DESC | string | Day of week description (e.g., Monday, Tuesday) |
| ISO_WEEK | int | ISO week number (1-53) |
| SAME_DAY_KEY | string | Key for identifying the same day of week across periods |
| START_OF_WEEK | date | First day of the week containing this date |
| END_OF_WEEK | date | Last day of the week containing this date |
| QUARTER | int | Calendar quarter (1-4) |
| FIN_YEAR | int | Financial year |
| FIN_YEAR_DESC | string | Financial year description |
| ISO_YEAR | int | ISO year (may differ from calendar year at year boundaries) |
| MONTH_YEAR | string | Month and year combined (e.g., Jan 2025) |
| DAY_OFFSET | bigint | Number of days from a reference point |
| WEEK_OFFSET | bigint | Number of weeks from a reference point |
| MONTH_OFFSET | int | Number of months from a reference point |
| YEAR_OFFSET | int | Number of years from a reference point |
| FIN_YEAR_OFFSET | int | Number of financial years from a reference point (not nullable) |

## Dim_Date_Period

| Column Name | Data Type | Description |
| --- | --- | --- |
| DATE_ID | int | Foreign key to dim_date table, linking to specific dates |
| DATE_PERIOD | string | Named time period label (e.g., Yesterday, Today, Last Week, Last Month, etc.) |
| PERIOD_ORDER | int | Numeric ordering for sorting periods chronologically |

## Dim_Time

| Column Name | Data Type | Description |
| --- | --- | --- |
| TIME_ID | int | Unique identifier for each time record (not nullable) |
| HOUR | bigint | Hour component in 24-hour format (0-23) |
| MINUTE | bigint | Minute component (0-59) |
| SECOND | int | Second component (0-59, not nullable) |
| TIME_24HR | string | Time formatted in 24-hour notation (e.g., 14:30:00) |
| TIME_12HR | string | Time formatted in 12-hour notation with AM/PM (e.g., 2:30:00 PM) |
| IS_BUSINESS_HOURS | boolean | Flag indicating whether the time falls within business hours (not nullable) |