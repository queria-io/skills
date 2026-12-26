---
name: queria
description: Explore and query Queria's public Japanese open data (data.queria.io) with read-only DuckDB SQL, through the Queria MCP connector (search_catalog, list_columns, query, show_chart) or the queria CLI. Covers population down to 町丁目 and mesh, the numbers around a station or address (駅周辺・半径・商圏の人口や世帯), postal codes (郵便番号), corporate numbers (法人番号), e-Stat government statistics (政府統計), national land numerical information (国土数値情報), shops and facilities, land prices, calendars, municipality codes, and more, with cross-dataset joins. Use when asked to find or use data via Queria, look up numbers for a place in Japan, explore Japanese open data (日本のオープンデータ), join datasets across sources, or make an editable Queria chart (グラフ・可視化). Also covers reporting missing datasets, data defects, and documentation errors back to Queria.
---

# Queria Open Data Exploration

Queria publishes Japanese open data as DuckLake catalogs (data.queria.io). This skill
finds datasets, inspects schemas, retrieves data with SQL and joins across datasets.
There is no static list of datasets — always discover them from the catalog.

Most data values (place names, statistics categories, company names) are in Japanese.
Search with Japanese keywords when possible; table and column names are in English.

## Pick the route

Use the first one that works.

1. **A shell** (Claude Code, Codex and other coding agents): run the queria CLI with
   `uvx queria …` (or `pip install queria`). It needs no sign-in and does not use the MCP
   allowance. If the command cannot run or cannot reach data.queria.io (a sandbox without
   network, as in some chat apps), go to 2. If a subcommand is missing (`docs`, for
   example), the uvx cache is stale: run `uvx queria@latest …`. Anonymous access is
   rate-limited; when the CLI says the limit is reached, set up a token
   (https://docs.queria.io/connection/authentication) or go to 2.
2. **Queria MCP tools** (`search_catalog`, `query`, …) in your tool list: use them. This is
   the route in claude.ai, the Claude apps and Cowork.
3. **Neither**: tell the user to add the connector `https://mcp.queria.io/hub`
   (https://docs.queria.io/ai-chat) and stop. Do not answer from memory or web articles
   when the question is about the numbers Queria holds.

One exception to the order: numbers around a point (the population of a trade area or a
travel-time area) come from the GIS tools of the connector `https://mcp.queria.io/gis`. Use
them when they are there, even with a shell (see below).

| Step | MCP tool | CLI |
|---|---|---|
| Find datasets, tables, columns | `search_catalog` (`keyword`, `keys`, `area`, `theme`, `year`; with no arguments it lists datasets) | `uvx queria search <keyword>`, `uvx queria list` |
| Licence, source and tables | `get_dataset` | `uvx queria info <dataset>` |
| Columns | `list_columns(dataset, table)` | `uvx queria schema <dataset>`, `uvx queria columns <dataset> [table]` |
| Run SQL, read the rows | `query(sql, datasets)` | `uvx queria sql "<query>"` |
| Show the result to the user | `show_chart` (table, chart or map in the conversation) | `--out result.csv` and hand the file on |
| Docs | `read_doc` (without a name it lists the pages) | `uvx queria docs list`, `uvx queria docs show <name>` |
| Report a gap | `submit_feedback` | `uvx queria feedback send` |

`list_columns` takes the dataset and the table separately:
`list_columns(dataset="nlftp", table="passengers_by_station_annual")`, not `railway.passengers_by_station_annual`.

## Numbers around a point: use the GIS tools

For the population and households inside a radius or a travel-time area of a point —
「つくば駅から 1km 以内の人口」, households near a station, a 10-minute walk from a site — call
`get_area_stats` (on `https://mcp.queria.io/gis`). It apportions the 250m meshes of the 2020
Census by the share of each mesh inside the area. **Do not compute overlaps of meshes or
small areas with a circle yourself**: it takes minutes and the numbers will not match
Queria's.

| Tool | Use it for |
|---|---|
| `get_area_stats` | population, age bands, households and facility counts in a circle (`latitude`, `longitude`, `radius` in m), a travel-time area (`travel`), a city (`city_code`) or several candidate points at once (`points`) |
| `find_places`, `find_nearby_places` | the point of a station, place or address, and the shops around it |
| `get_place_profile` | zoning, hazards and elevation of a point |

To keep the rows of any table with points inside a radius (shops, land price points), use
the SQL function `within_radius(latitude, longitude, point_latitude, point_longitude, radius)`
in a `WHERE` in `query` or `show_chart`:

```sql
SELECT name, latitude, longitude
FROM poi.places.places
WHERE within_radius(36.0827, 140.1112, latitude, longitude, 800)
```

Take the point from the data or from `find_places`, not from memory. A station name repeats
across Japan and across lines, so narrow it by operator or area.

Without the GIS tools, say that the exact numbers need the connector
`https://mcp.queria.io/gis` or https://queria.io/maps, rather than rebuilding the circle
overlaps by hand. For a location comparison, queria-compare-areas describes a rougher count
by small-area point that it labels as approximate.

## Domain knowledge: read it before you choose a table

Table and column names do not tell you everything a field takes for granted. When the
question belongs to one of these fields, read `foundation.md` and the file for the field before
the first SQL. For a plain lookup outside them, skip this.

| Question about | Read |
|---|---|
| counting or adding up places or companies, joining codes, dates | [foundation.md](references/knowledge/foundation.md) |
| company results, securities, screening, backtests | [securities.md](references/knowledge/securities.md) |
| shops and facilities: how many, per person, which region has more, competitors, trade areas | [area-marketing.md](references/knowledge/area-marketing.md) |
| flood, landslide and other hazard zones, elevation, land prices, choosing land | [hazards-land.md](references/knowledge/hazards-land.md) |
| budgets, projects, municipal finance, comparing municipalities | [public-policy.md](references/knowledge/public-policy.md) |

## Exploration workflow

1. Discover: `search_catalog(keyword="人口 小地域")` or `uvx queria search 人口`. A place name
   alone finds that city's small datasets; nationwide tables hold places as area codes,
   so search by topic and narrow by code in SQL
2. Check provenance: licence and source URL (`get_dataset` / `info`)
3. Understand the schema: tables, then the columns of the table you will use
4. Look at values: one SQL with `LIMIT 20` that checks everything you are unsure of
5. Retrieve and check the numbers
6. Answer, then show the result the user asked for

With the CLI, show the result as a table in your answer, or write it with `--out` for
another tool. With MCP, `query` is counted (the free plan allows 50 a week), so put related checks into
one SQL and learn tables from `get_dataset` / `list_columns` rather than from `query`. If
it says the allowance is used up, stop exploring and answer from what you have. Write the
answer in full (verdict, reasons, limits of the data) and call `show_chart` once at the end
for the table, chart or map; do not run the same final SQL with `query` first. For numbers
by area, give `show_chart` a `map` (`read_doc('charts')`).

### Making a chart

- Give each chart one point. Choose the chart, emphasis and order so readers
  can see it without hovering or relying on color alone.
- State the finding in the headline.
- Keep only the words needed to read the figure on its own. Include the metric,
  unit, comparison conditions, a short source and any essential qualification.
- Put detailed measurement methods and supporting observations in the article.

Deliver editable Queria Markdown alongside the figure. Follow
[Check a chart](references/check-chart.md) to reopen the final file and redraw
from its SQL and Mosaic spec. Inspect the actual output size and a narrow screen in
light and dark, fix problems and render again. If you only have MCP, use
`show_chart` as above and say which checks you could not run.

### Writing SQL

The engine is DuckDB, so write DuckDB SQL rather than PostgreSQL-shaped SQL.
Dialect reference: https://duckdb.org/docs/stable/sql/introduction

Reference tables as `dataset.schema.table` (e.g. `zipcode.addresses.postal_codes`). The schema
is part of the name; do not replace it with `main`. Referencing several datasets attaches
them all, so you can join across them (with `query`, list each one in `datasets`).

```sql
SELECT g.prefecture, g.city, COUNT(*) AS zip_count
FROM zipcode.addresses.postal_codes z
JOIN lg_code.main.mart_lg_code g ON z.local_government_code = g.lg_code
GROUP BY 1, 2 ORDER BY zip_count DESC
```

### Common join keys

Always verify digit counts and column names with `list_columns` / `columns`. In
`list_columns`, a column description ending in `[key: city]` marks a key; `search_catalog(keys=["city"])` lists the
tables you can join on it.

- `lg_code`: national local government code (全国地方公共団体コード). `lg_code.main.mart_lg_code`
  is the join hub, holding the 6-digit `lg_code` and the 5-digit `lg_code_5`. The 5-digit
  `area_code` column in e-Stat municipality-level tables joins to `lg_code_5`
- `legal_entity_number`: corporate number (法人番号). Joins corporate datasets to each other
- `key_code`: joins boundary polygons (e.g. census small areas) to statistics

See `references/sql-recipes.md` for common queries.

## Reporting gaps and problems

When exploration turns up something the maintainers should know — a dataset that does
not exist, a column that looks wrong or stale, a documentation page that misled you —
report it with `submit_feedback` or `uvx queria feedback send`. Do not silently work
around a gap and move on; that information is only in your hands right now.

- **Show the user the exact text and get their explicit agreement before sending.**
  Feedback is sent in their name.
- **Never include query results, credentials, or personal data** in the message.

Send one consolidated report near the end of the session, and do not nag — if the user is
not interested, drop it. See `references/feedback.md`.

## Related skills

- Choosing where to open a shop or where to live: queria-compare-areas
- Writing the result up as a page on queria.io: queria-write-page
- For another analysis tool, export results with `--out result.parquet`

## Constraints

- Read-only. Public datasets, plus private ones the signed-in account can read (MCP).
- Unfiltered SELECTs and `SUMMARIZE` scan all remote data. Probe with `LIMIT` first.
- Never ATTACH DuckLake directly from the DuckDB CLI (version mismatch corrupts the
  catalog). Always go through the MCP server or the queria CLI.
