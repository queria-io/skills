# Securities and company finance

Read `foundation.md` first. The data is `edinet.filings`: annual securities reports (有価証券報告書)
and their corrections. Amounts are in yen.

## Entities and links

- One company files many documents. One financial period has the first report and any number of
  corrections (訂正報告書).
- `company_financials`, `company_metrics`: one row per period, with the values of the first
  report. They do not reflect corrections.
- `company_financial_history`: one row per report, corrections included, with the time it was
  filed (`disclosed_at`) and the time the next one replaced it (`superseded_at`).

## Which date

Choose the table from the question:

- The figure as it stands now: `company_financial_history` with `superseded_at IS NULL`
- The figure people could see at a past time (backtests, screening as of a day): the rows filed
  by that time and not yet replaced. Filtering on `period_end` instead uses numbers that were
  not public yet. Half of the annual reports come 87 days or more after the period ends.

```sql
SELECT filer_name, period_end, disclosed_at, is_amendment, net_income
FROM edinet.filings.company_financial_history
WHERE disclosed_at <= TIMESTAMP '2024-12-31 23:59:59'
  AND (superseded_at IS NULL OR superseded_at > TIMESTAMP '2024-12-31 23:59:59')
  AND is_consolidated
QUALIFY row_number() OVER (PARTITION BY edinet_code ORDER BY period_end DESC) = 1
```

A company that stopped filing keeps its last period in this result. Set a lower bound on
`period_end` when you want recent accounts only.

When a figure was corrected, give both values and the date of the correction.

`fiscal_year` is the year in which the period ends. The period that ends in March 2025
(2025年3月期) has `fiscal_year = 2025`, and people call it 2024年度. Give `period_end` with every
figure. Companies close their books in different months, so equal `fiscal_year` does not mean
the same twelve months.

These are annual reports. Earnings releases (決算短信) come out earlier and are not here, so
"public by that time" means public in an annual report.

## Rules for measures

- Compare consolidated with consolidated (`is_consolidated`). Some companies have only
  non-consolidated accounts. Say when you mix them.
- `accounting_standard` changes what a line means. Ordinary income (経常利益) exists only under
  Japanese GAAP. Operating income under IFRS includes items that Japanese GAAP puts below it.
- `operating_income` is NULL for banks, insurers and US GAAP filers. NULL is not zero. Say how
  many companies a ranking leaves out, or use `net_income`.
- `net_income` is the profit of the owners of the parent.
- Some listed companies are subsidiaries of other listed companies, so a sum over an industry
  counts them twice.
- Check a ratio you compute against `company_financial_checks`, or check that the parts add up.

## Rules for comparison

- Peers share the industry (`industry`), the accounting standard and the scope of
  consolidation. State all three.
- `listing_status` and `industry` hold today's value. For a past year, `listing_status = '上場'`
  drops every company that was delisted since, and the survivors look better than the market
  did. `securities_code IS NOT NULL` keeps delisted companies as well.
- Growth across a change of accounting standard or of the length of the period is not growth.
  Check both rows.

## Not in the data

Share prices, earnings releases, forecasts and consensus. PER, PBR and returns need a price
from another source. Report facts and comparisons, and leave the decision to buy or sell to the
user.
