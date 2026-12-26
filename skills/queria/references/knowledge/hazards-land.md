# Hazards and land prices: flood, landslide, terrain, what land costs

Read `foundation.md` first.

## Which source for which question

| Question | Source |
|---|---|
| Neighborhoods in a flood or landslide zone, near a station, with a land price | `area_profile.profile.indicators_by_small_area` (one row per 町丁目) |
| Residents by flood depth in a city | `area_profile.profile.indicators_by_mesh_250m` |
| Zoning, hazards and elevation of one point | the GIS tool `get_place_profile` |
| Official land prices over time | `reinfolib.real_estate.land_prices` |
| Prices land actually sold for | `reinfolib.real_estate.trade_prices` |

Neighborhoods deep in a flood zone, with the most residents aged 75 and over first (Hino City,
`13212`):

```sql
SELECT area_name, census_population, census_population_75_over, flood_depth_max_m,
  flood_share, nearest_flood_evacuation_site_distance_m
FROM area_profile.profile.indicators_by_small_area
WHERE city_code = '13212' AND flood_share >= 0.5 AND flood_depth_max_m >= 3
ORDER BY census_population_75_over DESC
```

Neighborhoods less than 1 km from a station and outside both zones, cheapest first:

```sql
SELECT area_name, nearest_station_name, nearest_station_distance_m,
  residential_price_median_yen_per_m2, residential_price_year
FROM area_profile.profile.indicators_by_small_area
WHERE city_code = '13212' AND nearest_station_distance_m < 1000
  AND flood_depth_max_m = 0 AND landslide_warning_share = 0
  AND residential_price_median_yen_per_m2 IS NOT NULL
ORDER BY residential_price_median_yen_per_m2
```

## Reading hazard values

- `0` is outside the zone. `NULL` is no data. Most of the country is `NULL` for 内水
  (`pluvial_flood_*`), so filter with `IS NOT NULL` and say how much of the area has data.
- River flood (洪水) has no `NULL`: the zones are published river by river, and nobody can tell
  which places are missing. `0` there means "not in a published zone".
- **Never call a place safe because it is outside a zone.** Say which hazards you checked, and
  point to the city's hazard map for a decision about evacuation or a purchase.
- `flood_depth_max_m` is the upper limit of the deepest class that covers at least 1% of the
  area. It is not the depth of the whole neighborhood. Show `flood_share` next to it.
- Counting everyone in the meshes that touch a zone gives more people than live inside it. Say
  so when you report the total.
- Distances to stations and evacuation sites are straight lines from one point of the area.
- Relative height (比高) compares a point with the ground within about 250 m. It is near 0
  everywhere on a flat lowland, so it does not show that a place is low. A point 1 m above its
  surroundings still floods when the expected depth is 3 m.

## Reading land prices

- `land_price_type`: `0` is 地価公示 (January 1), `1` is 都道府県地価調査 (July 1). Keep to one of
  them in a time series.
- The surveyed points change. When the count changes between years, part of the change in the
  median comes from that. Show the count, or use `change_rate`, which compares the same point.
- `residential_price_median_yen_per_m2` is one value per town, so the 丁目 of a town nearly
  always share it. Do not rank them against each other by price. It is `NULL` for more than half of the small areas in the country.
- In `trade_prices`, `property_type = '宅地(土地)'` is land without a building. Compare
  `trade_price / area`, use the median, and show the number of sales. With fewer than about 5,
  one sale moves it.
- An official price is an appraisal of a standard lot, and a sale price depends on the lot. Do
  not subtract one from the other and call the result a discount.

## Not in the data

Rents, asking prices, the price of a particular lot, and flood damage to buildings. The
values are no basis for a property disclosure statement (重要事項説明) or a building permit.
