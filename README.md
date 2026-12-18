# Snow Day Climate Normals

Winter climate normals for snowy cities in the United States and Canada, in one tidy CSV.

This dataset collects the 30 year snowfall and cold weather averages that sit behind the city pages of [Snow Day Predictor](https://snowdayspredictorr.com/), a free tool that estimates school closing odds for more than 4,400 towns. The live predictor scores tomorrow's forecast. These climate normals give the long term context: how much snow a city usually gets, how often a big storm hits, and how cold its winter nights run.

If you want to see how this background data fits into the school closing model, read the [Snow Day Predictor methodology](https://snowdayspredictorr.com/how-it-works/).

## What is in this repository

| File | What it holds |
| --- | --- |
| `city_climate_normals.csv` | One row per city, with station details and winter climate normals |
| `README.md` | This guide, including every column definition and the source terms |
| `LICENSE` | Licence for this compilation, plus the attribution lines the sources require |

Version 0.1 covers 12 cities: Boston, Buffalo, Chicago, Denver, Detroit, Minneapolis and Rochester in the United States, and Calgary, Montreal, Ottawa, Toronto and Winnipeg in Canada. More cities will be added over time.

## Sources

**United States.** NOAA National Centers for Environmental Information (NCEI), U.S. Climate Normals, 1991 to 2020. Each US row uses the NOAA station named in the `station` column.

**Canada.** Environment and Climate Change Canada (ECCC), Canadian Climate Normals, 1981 to 2010. Each Canadian row uses the ECCC station named in the `station` column.

The two countries use different normals periods and publish different statistics, so US and Canadian rows fill different columns. A blank cell means the statistic is not published for that country or station in this dataset. It never means zero.

Values match the figures shown on each Snow Day Predictor city page, which round some numbers. For research grade precision, pull the station record directly from NOAA NCEI or ECCC.

## Column guide

| Column | Unit | Meaning |
| --- | --- | --- |
| `city` | text | City name |
| `region` | text | US state or Canadian province |
| `country` | code | `US` or `CA` |
| `station` | text | Weather station the normals come from |
| `station_distance_mi` | miles | Approximate distance from the city to the station |
| `normals_period` | years | The 30 year period the averages cover |
| `source` | text | Agency and product the figures come from |
| `annual_snowfall_in` | inches | Average total snowfall per year (US rows) |
| `annual_snowfall_cm` | centimeters | Average total snowfall per year (Canadian rows) |
| `days_snow_1in_plus` | days per year | Days with at least 1 inch of new snow (US rows) |
| `days_snow_5in_plus` | days per year | Days with at least 5 inches of new snow (US rows) |
| `days_snow_5cm_plus` | days per year | Days with at least 5 cm of new snow (Canadian rows) |
| `days_snow_10cm_plus` | days per year | Days with at least 10 cm of new snow (Canadian rows) |
| `days_snow_on_ground` | days per year | Days with snow cover on the ground (Canadian rows) |
| `nights_below_0F` | nights per year | Nights when the low drops below 0°F (US rows) |
| `nights_below_minus20C` | nights per year | Nights when the low drops below minus 20°C (Canadian rows) |
| `winter_avg_low_F` | °F | Typical winter overnight low (US rows) |
| `winter_avg_high_F` | °F | Typical winter afternoon high (US rows) |
| `winter_avg_low_C` | °C | Typical winter overnight low (Canadian rows) |
| `days_max_at_or_below_32F` | days per year | Days when the high temperature stays at or below freezing (US rows where published) |
| `nights_min_below_32F` | nights per year | Nights when the low drops below freezing (US rows where published) |
| `city_page_url` | URL | The matching Snow Day Predictor city page with live odds |

## How to use it

Load the CSV into any spreadsheet, Python, R or SQL tool. A quick pandas example:

```python
import pandas as pd

df = pd.read_csv("city_climate_normals.csv")
us = df[df["country"] == "US"].sort_values("annual_snowfall_in", ascending=False)
print(us[["city", "annual_snowfall_in", "days_snow_5in_plus"]])
```

Good uses include comparing how snowy cities really are, explaining why one district closes for 4 inches while another stays open in 10, and adding long term context to school closing research.

## Why climate normals matter for snow days

A forecast tells you what tomorrow looks like. Climate normals tell you what a city is built for. Rochester averages more than 100 inches of snow a year, so its plows and buses handle storms that would shut down a district farther south. Winnipeg rarely closes for snow at all, but it sees about 52 nights a year below minus 20°C, which is why wind chill drives bus cancellations there.

That is the same idea behind the regional adjustment in the Snow Day Predictor school closing model: the same storm counts for more in places that seldom see it.

## Licence and attribution

The compilation in this repository is released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). See `LICENSE`.

Underlying source terms:

* **NOAA NCEI data** is produced by the United States government and is not subject to copyright in the United States. Please credit NOAA National Centers for Environmental Information, U.S. Climate Normals 1991 to 2020.
* **ECCC data:** Contains information licensed under the Open Government Licence – Canada. Licence text: https://open.canada.ca/en/open-government-licence-canada

## Corrections

Spotted a figure that does not match the official record? Open an issue with the city, column and the NOAA or ECCC reference, and it will be checked and fixed.

Maintained by Snow Day Predictor, https://snowdayspredictorr.com/
