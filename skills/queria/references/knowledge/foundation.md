# Foundation: entities, codes and dates

Read this with the domain file you need. It says what the tables are about, how they connect,
and where a join or a sum goes wrong. Table names are starting points: check the columns before
you write SQL.

## Entities and links

| From | To | How to join |
|---|---|---|
| Company (`edinet_code`, `securities_code`) | Legal entity | `legal_entity_number` in `edinet.filings.companies` |
| Legal entity | Municipality of its head office | `legal_entity_number` → `houjin_bangou.legal_entities.legal_entity_numbers`, then `city_code` |
| Shop or facility | Municipality | `city_code` in `poi.places.places` |
| Shop or facility | Operating company | `operator_legal_entity_number` in `poi.places.places` (often NULL) |
| Small area (町丁・字等) | Municipality | `key_code` in `e_stat.boundary.small_area_boundaries`; `prefecture_code \|\| city_code` is the municipality (2020 census) |
| Municipality | Prefecture | `area_code` → `prefecture_code` in `soumu.code.municipalities` |
| 250m mesh | 1km mesh | first 8 of the 10 digits |

- A municipality code has 5 digits, or 6 with a check digit. Join on the first 5, as text: a
  numeric cast drops the leading zero.
- Codes change with mergers and reorganized wards. Join sources of the same date. When a code
  finds no match, look for the new one in `soumu.code.municipality_changes`.
- A mesh crosses municipal borders, so its code does not give the municipality.
- The address of a legal entity is its registered head office. It does not say where the
  company has factories, shops or employees.
- `address` in `edinet.filings.companies` has no prefecture. Take it from the legal entity:

```sql
SELECT h.prefecture, count(*) AS companies
FROM edinet.filings.companies c
JOIN houjin_bangou.legal_entities.legal_entity_numbers h USING (legal_entity_number)
WHERE c.listing_status = '上場'
GROUP BY ALL ORDER BY companies DESC
```

- `9999999999999` is not a legal entity. Some sources use it for "others" or a foreign body.
  Exclude it before you count or group by legal entity.

## What counts as a municipality

Municipality tables mix levels. Ordinance-designated cities (政令指定都市) appear as a city and again
as its wards (行政区). The 23 special wards of Tokyo (特別区) are municipalities, but some tables
also have one row for all of them (`13100`).

In `area_profile.profile.indicators_by_city`:

- Sum over the country: `area_level <> 'ward'`. The special wards are inside `13100`.
- Count or rank municipalities: drop `13100` and wards of designated cities, keep the 23.

```sql
SELECT city_code, prefecture, city_and_county, census_population
FROM area_profile.profile.indicators_by_city
WHERE (area_level <> 'ward' AND city_code <> '13100') OR parent_city_code = '13100'
```

Say which of these your number uses. Before you sum any other table by area, check that the
rows do not contain each other.

## Dates

Every number has up to three dates. Find out which one a column holds.

- What the value describes: a census day, a fiscal year, the end of a financial period
- When it became public: a filing date, a release date
- When the row was made: the version of the dataset

What to watch for:

- A Japanese fiscal year (年度) runs from April to March, and is named after the year it starts.
  Some `fiscal_year` columns hold the year the period ends.
- Codes and names change with mergers. `soumu.code.municipality_changes` maps old codes to new
  ones, from April 2007.
- A status column (listed, open, industry) usually holds the value today, not the value in the
  year of the other columns.

## The same word, different numbers

Population comes in several kinds. Do not put two kinds in one ratio or one change:

- Census (国勢調査): people who usually live there, every five years
- Resident register (住民基本台帳): registered people, every year
- Projection (社人研): an estimate for the future. Its value for a past year is still an estimate
- Daytime population (昼間人口): residents plus people who come in, less people who go out, for
  work and school. It leaves out shoppers and tourists

A 0 or a missing row can mean suppressed (秘匿), not collected, or none. Read the column
description before you report zero.
