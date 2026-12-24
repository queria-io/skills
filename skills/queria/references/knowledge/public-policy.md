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

"Similar" has an official meaning: the 類似団体 types of the Ministry of Internal Affairs. The type
comes from the legal status of the city, then population, then industry. Do not work it out or
choose peers by population alone. Look it up in `soumu.similar_municipality`:

- `types_by_city_annual`: the type of each municipality by fiscal year, such as `都市Ⅳ-3`
- `types`: what each type means, as ranges of population and industry shares

```sql
SELECT o.entity_name, o."経常収支比率", o."財政力指数"
FROM soumu.similar_municipality.types_by_city_annual me
JOIN soumu.similar_municipality.types_by_city_annual peer USING (fiscal_year, municipality_type)
JOIN soumu.local_finance.overview_by_city_annual o
  ON o.fiscal_year = peer.fiscal_year AND o.local_government_code = peer.local_government_code
WHERE me.fiscal_year = 2024 AND me.city_code = '01100'
ORDER BY o."経常収支比率"
```

- Join on the fiscal year too. A city changes type after a census or a change of status.
- The ministry's own averages use only rows where `is_selected` is true.
- These types are for finance and use the census population. The ministry's staff-number tables
  use the resident register population, so a few cities fall in another group there.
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
