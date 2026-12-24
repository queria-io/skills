# Public policy: issues, projects, budgets, outcomes

Read `foundation.md` first.

## Entities and links

Issue → policy → project → budget → output → outcome.

- Project (事業) → budget: `review_year`, `project_id` in `rssystem.review`
- Project → who received the money: `rssystem.review.expenditures`
- Municipality → finance: `soumu.local_finance.overview_by_city_annual` (`city_code`,
  `fiscal_year`)
- Municipality → people, births, jobs: `area_profile.profile.indicators_by_city`

The data does not hold the links from a project to its outcome. `rssystem.review.projects` has
the issue and the purpose in words (`issues`, `purpose`), and `source_url` opens the sheet with
the targets and results. Do not join a budget to an indicator and call the result an effect.
Write the chain, and mark each step as data, sheet or your assumption.

## Money

- What the national government spent on a project: `execution_amount` in
  `rssystem.review.budgets`. The same `budget_year` appears in several sheets, so take the
  latest `review_year`.
- `amount` in `expenditures` follows the money through each stage. When a grant passes from the
  ministry to a prefecture and on to a city, each stage has a row, so **the sum of a project
  counts the same yen more than once**. In the 2025 sheets, more than a quarter of the projects
  add up to at least 1.5 times what was spent. Compare the sum with `execution_amount`, and add
  only the blocks (`block_number`) of one stage.
- The sheet of year N describes the spending of year N-1.

```sql
SELECT p.project_name, p.ministry, b.review_year, b.budget_year, b.initial_budget,
       b.execution_amount, p.source_url
FROM rssystem.review.projects p
JOIN rssystem.review.budgets b USING (review_year, project_id)
WHERE p.project_name LIKE '%児童手当%'
QUALIFY row_number() OVER (PARTITION BY project_id, budget_year ORDER BY review_year DESC) = 1
```

- Subsidies in `gbizinfo` are incomplete for recent years. A fall in the last years is the lag
  of the source.

## Similar municipalities

"Similar" has an official meaning: the 類似団体 groups of the Ministry of Internal Affairs. The
group comes from the legal type, then population, then industry.

1. Type, `entity_category_code` in `e_stat.local_finance.fiscal_capacity_by_city_annual`:
   designated city `1`, special ward `2`, core city `8`, former special city `9`, other city
   `3` and `4`, town or village `5`. Types 1, 2, 8 and 9 are groups of their own, with no
   further split.
2. Other cities: registered population (住民基本台帳) of 50,000, 100,000 and 150,000 as the steps;
   then the share of workers in the secondary and tertiary sectors (90%), then in the tertiary
   sector (65% when the first is met, 55% when not).
3. Towns and villages: population steps of 5,000, 10,000, 15,000 and 20,000; then 80%, then 60%
   when the first is met.

Divide by all workers, including those whose industry is unknown. The shares in
`soumu.local_finance` leave them out, so they put too many cities in the service group. Peers
of an ordinary city with 100,000 to 150,000 people and a service economy:

```sql
WITH workers AS (
  SELECT area_code AS city_code,
         max(value) FILTER (item_name = 'F1102_就業者数') AS total,
         max(value) FILTER (item_name = 'F2211_第2次産業就業者数') AS secondary,
         max(value) FILTER (item_name = 'F2221_第3次産業就業者数') AS tertiary
  FROM e_stat.social_demographic_statistics.labor_by_city_annual
  WHERE year = 2020 GROUP BY ALL
)
SELECT o.entity_name, o."経常収支比率", o."財政力指数"
FROM soumu.local_finance.overview_by_city_annual o
JOIN e_stat.local_finance.fiscal_capacity_by_city_annual c USING (city_code, fiscal_year)
JOIN workers w USING (city_code)
WHERE o.fiscal_year = 2024 AND c.entity_category_code IN ('3', '4')
  AND o."住民基本台帳登載人口" >= 100000 AND o."住民基本台帳登載人口" < 150000
  AND (w.secondary + w.tertiary) / w.total >= 0.9
  AND w.tertiary / w.total >= 0.65
```

For April 2025 this method gives the published number of cities in all 16 groups.

- Without the type, cities with wider powers and costs enter the group.
- Neighbours are a second comparison. They share a labour market but not a size.
- Give the number of peers, their average and the rank, and name the group.

## Rules for indicators

- Read the direction before you judge. A high 経常収支比率 means little room in the budget. A high
  財政力指数 means more of its own revenue.
- Use rates to compare places and counts to size a measure. A ranking by difference and one by
  rate name different places, so say which one you used.
- A projection is what happens if past trends go on. Actual minus projection is not the effect
  of a policy.
- Small municipalities swing from year to year. Use several years for births and moves.
