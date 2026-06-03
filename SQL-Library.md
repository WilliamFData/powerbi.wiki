Welcome to the SQL Library!

##Geography Functions

###Calculate the distance between two sets of latitude/longitude

```sql
select 
  b.site_name
, a.site_name
, a.site_type
, HAVERSINE(a.LATITUDE, a.LONGITUDE, b.LATITUDE, b.LONGITUDE) as distance_km
from cteSites a
    cross join SANDPIT.TEST_WF.PARK_LOAD b
where 1=1
QUALIFY ROW_NUMBER() over (PARTITION BY b.site_name order by distance_km) = 1

```