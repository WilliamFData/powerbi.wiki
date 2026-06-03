Welcome to the SQL Library!

## Geography Functions

### Calculate the distance between two sets of latitude/longitude:

```sql
select 
  b.site_name
, a.site_name
, a.site_type
, HAVERSINE(a.LATITUDE, a.LONGITUDE, b.LATITUDE, b.LONGITUDE) as distance_km
from cteSites a
    cross join cteSites b
where 1=1
QUALIFY ROW_NUMBER() over (PARTITION BY b.site_name order by distance_km) = 1

```

## General Functions

### Calculate the similarity between two strings

```sql
SELECT
  JAROWINKLER_SIMILARITY('string1', 'string2') AS jaro_score,
  EDITDISTANCE('string1', 'string2') AS edit_dist
```
