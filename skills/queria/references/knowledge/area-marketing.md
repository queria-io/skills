# Area marketing: trade area, competitors, customers

Read `foundation.md` first. To choose between places, use the queria-compare-areas skill. This
file covers what the measures mean.

## Entities and links

- Trade area (商圏): the area customers come from. It is a shape around a point (a radius or a
  travel time), not a municipality.
- Customers: residents, or people there in the daytime. Which one depends on the business.
- Competitors: shops of the same industry inside the trade area.
- Shop → industry: `industry_code` (日本標準産業分類) in `poi.places.places`.

## Which source for which question

| Question | Source |
|---|---|
| People and households in a trade area | the GIS tool `get_area_stats` |
| Competitors near a point, names of shops | `poi.places.places`, status other than `closed` |
| Shops per person, compared between regions | `e_stat.economic_census.establishments_by_industry_middle_and_city` (2021) |
| Is this area above or below the country | `area_profile.profile.indicators_by_industry`, same count on both sides |

**Do not rank regions by `poi` counts, or by the `*_count` columns of `area_profile`.** They
gather maps, permits and shop lists, so they include shops that have closed, and how much they
include differs by region. For restaurants, the count is 0.97 times the Economic Census in one
prefecture and 3.21 times in another. Such a ranking shows the coverage of the sources.

`poi` counts are also not a national total. When someone asks how many shops of a kind the
country has, use the Economic Census. It goes down to the middle class (中分類) of the industry,
such as 飲食店. For a finer class, such as convenience stores, give the `poi` count as a rough
figure that tends to be high, and say that an industry association or the full Economic Census
has the official one.

```sql
SELECT s.area_name, s.establishments, 1000 * s.establishments / p.value AS per_1000_people
FROM e_stat.economic_census.establishments_by_industry_middle_and_city s
JOIN e_stat.social_demographic_statistics.population_and_households_by_prefecture_annual p
  USING (area_code)
WHERE s.industry_code = '78' AND s.area_level = 'prefecture'
  AND p.item_name = 'A1101_総人口' AND p.year = 2020
ORDER BY per_1000_people DESC
```

`78` is laundry, hair and beauty, and bath services (洗濯・理容・美容・浴場業).

## Rules for measures

- Match the numerator and the denominator: the same area, the same kind of count, the nearest
  years. The figures of the 2021 Economic Census go with the 2020 census.
- Pick the population that buys. Lunch and office districts need the daytime population;
  supermarkets and clinics need residents. In a city center the first can be several times the
  second.
- `daytime_population_ratio` is a percentage of the residents of 2020. Do not divide the
  daytime population of 2020 by residents of 2025.
- Meshes and small areas are from the 2020 census. Municipality totals can be from 2025.
- Few competitors can mean little demand, or shops missing from the data. Look at demand and at
  the list of shops before you call it an opening.
- People per shop is an average. It is not the number of customers a shop will get.

## Not in the data

Sales, footfall by the hour, purchase history and rents of shops. Say so when the decision
depends on them.
