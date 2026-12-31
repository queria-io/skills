---
name: queria-describe-dataset
description: Write short dataset, schema, table, and column descriptions for a Queria dataset in FDL (datapackage.json, *.fdl.yml, *.fdl.md) and put details in README.md and guides — decide what goes where and how long each is, fix pitfalls in the data's shape before describing them, write keywords, and name columns after schema.org or, for Japanese public data, the government vocabulary (GIF). Use when writing or fixing datapackage.json or *.fdl.yml / *.fdl.md files, keywords, the dataset's README.md (説明・ドキュメント・メタデータの書き方), when naming columns or their Japanese titles (列名・英語名), or when descriptions have grown too long to read. Not for getting a dataset built or published (queria-publish-dataset), and not for exploring data that is already published (queria).
---

# Describing a Queria dataset

A Queria dataset has these places to write down what you know: the `description` of the
dataset (in `datapackage.json`), of each schema (in a `*.fdl.yml` / `*.fdl.md` file with
`schema:`), of each table and of each column (in a `*.fdl.yml` / `*.fdl.md` file with
`table:`), the guides (the Markdown body of `*.fdl.md`), the root `README.md` (the dataset's
overview), and other documents listed under `documents`. Descriptions appear as-is in lists
and search results, so they stay short. Everything else goes in the guides and documents.

Where `queria-publish-dataset` gets the dataset into the catalog, this skill decides **what
goes where, and how long it is**.

## Where it goes and how long

| Where | What | Length |
| --- | --- | --- |
| Dataset `description` (`datapackage.json`) | What the data is, and its source | 1–2 sentences (about 100 Japanese characters), a blank line, then a paragraph on the source that starts with 「出典」 |
| Schema `description` (`*.fdl.yml` / `*.fdl.md` with `schema:`) | What the schema holds | 1 sentence, when there are two or more schemas |
| Table `description` (`*.fdl.yml` / `*.fdl.md` with `table:`) | What is measured, by what unit, what one row represents, what is easy to get wrong | A summary of 1–2 sentences (about 80 characters), a blank line, up to 3 caveat bullets |
| Column `title` (table `*.fdl.yml` / `*.fdl.md`) | The name of the column | At most 20 characters, no parentheses |
| Column `description` (table `*.fdl.yml` / `*.fdl.md`) | Definition, unit, the codes and what they mean | About 50 characters, written as a definition with no period |
| `README.md` | Source and license, table list, example SQL, caveats that span several tables | No limit |
| Schema guide (body of `*.fdl.md` with `schema:`) | Notes on a schema and SQL that spans its tables | No limit |
| Table guide (body of `*.fdl.md` with `table:`) | SQL examples and caveats for one table | No limit |
| Files listed in `documents` | Guides that span schemas | No limit |

Table lists and search results show only the **first paragraph** of a table description.
Write the summary so a reader can decide from it alone whether to use the table.

```yaml
$schema: https://fdl.queria.io/schemas/v2/table.json
table: building_starts.construction_starts_by_use_and_city_annual
title:
  ja: 市区町村別・用途別の着工建築物
  en: Building starts by municipality and use
description:
  ja: |-
    建築着工統計調査の、市区町村別・用途別の着工建築物の数・床面積・工事費予定額です。1 行が 1 市区町村の 1 用途の 1 年です。

    - 市区町村と政令指定都市の区の行があるので、area_level で絞らずに合計すると二重に数えます
    - 工事費予定額は2019年までで、秘匿の値は NULL です
    - 地域コードは各年の時点のもので、合併で消えたコードは soumu.code.municipalities にありません
  en: |-
    Number, floor area, and planned construction cost of building starts by municipality and use, from the Building Starts Survey. One row is one municipality, one use, and one year.

    - There are rows for municipalities and for the wards of designated cities. Filter by area_level before you add them up, or you count them twice
    - Planned construction cost ends in 2019, and suppressed values are NULL
    - Area codes are those of each year. Codes that mergers removed are not in soumu.code.municipalities
```

Write dataset, schema, and table descriptions and the guides in plain です・ます Japanese,
and column descriptions as definitions that end in a noun (「着工建築物の床面積の合計。単位は平方メートル」).
Do not break a line inside a sentence. Use 「データセット」「テーブル」「列」「バージョン」.

## Both languages, every level

Every `title` and `description` has `ja` and `en`: the dataset, its schemas, its tables,
and its columns. A dataset that has only one language is not finished.

1. Write first in the language of the source data (Japanese for data from Japan, English
   for data published in English), to the lengths above
2. Then translate. Same facts, same numbers, same items; add nothing, drop nothing
3. In English, use the names the publisher uses for its surveys, tables, and indicators.
   Titles are noun phrases in sentence case with no period. US spelling, short direct
   sentences, no marketing words
4. For data published in a third language, add that language to `title` and put the
   original official names in `keywords`. Descriptions stay in `ja` and `en`

## How each description starts

- Dataset: what the data is. Do not list schemas or tables; the dataset page lists them
- Table: sentence 1 says what is measured and by what unit, sentence 2 says what one row
  is (「1 行が 1 市区町村の 1 年です」). Do not write 「〜を持つテーブルです」
- Tables made from one template: put the name of what the table covers (the city, the
  year) in the summary, so search results do not show the same sentence for each
- Estimates: the first caveat says the values are estimates and what they are estimated
  from. The method and the accuracy checks go in the table's guide; end the description
  with 「推計の手順と精度の検証は、このテーブルのガイドにあります。」
- Columns: no description when the title says it all. For a column with a fixed set of
  values, list the values and their meanings (this may pass 50 characters). A caveat
  about adding values up goes in the table description, once, never in the column

## Source and terms of use

End the dataset description with a paragraph that starts with 「出典」. It does not count
toward the length.

- Up to three sources: name them. Four or more: 「出典は○○ほかです。」, with the full list in
  `sources` and in the 「出典と利用条件」 of `README.md`
- A credit or a "processed by" notice that the terms of use require goes in this
  paragraph **in the exact words the terms give**. Never rephrase or shorten it, and never
  move it to `README.md` or `licenses` alone: it would no longer show with the description
- A notice that applies to one schema or table goes in that schema's or table's description

## Write it where it is true

Pick the smallest thing the sentence is true of.

| The sentence is true of | Where it goes |
| --- | --- |
| One column | that column's `description` |
| One table | that table's `description` (or its guide in `*.fdl.md`, if it does not fit in 3 bullets) |
| More than one table | the 「注意」 of `README.md` (or the schema's `*.fdl.md` within one schema) |
| What people call this dataset | `keywords` |
| Something you can run as SQL | the 「使い方」 of `README.md`, or the guide of that table or schema |

**Once it is written small, do not repeat it upward.** Two copies drift apart when only
one gets fixed.

## Fix pitfalls in the data first

A caveat is a sign the table could be shaped better. Before writing one, check whether the
shape can prevent the mistake:

- Rows of different grain in one table → split the table
- Only a 5-digit municipality code → also provide the 6-digit local government code
- Values for different years side by side → tell them apart by column name

Keep in the description only what comes from the source and cannot be changed:
suppression, coverage, the source's own inconsistencies.

## What stays out of descriptions

- Validation numbers ("matches the national total", "0 mismatches") → dbt tests, or `CONTRIBUTING.md`
- Numbers that change with every update (row counts, totals) → nowhere; the table page shows row and NULL counts
- The method and accuracy checks of an estimate → the table's guide
- Full license text → `licenses` and the 「出典と利用条件」 of `README.md`
- Processing and build steps → `CONTRIBUTING.md` (not listed in `documents`)
- Runnable SQL → the 「使い方」 of `README.md`, or a guide

## README.md layout

`README.md` is the dataset's overview: Queria shows it on the dataset page, and GitHub on the
repository's front page. Use this order:

1. `# <dataset title>` and 1–2 sentences on what the data is
2. `## 出典と利用条件` — links to the sources and the terms of use
3. `## テーブル` — table name, contents, and row count. Link each table to its guide
4. `## 使い方` — SQL that runs as-is against the published dataset
5. `## 注意` — caveats that span several tables

Write the columns, grain, and caveats of each table in the table's guide.

## Where the files go

Place schema and table description files anywhere in the dataset directory as `*.fdl.yml`
or `*.fdl.md`. Which target a file describes is determined by `schema: <schema>` or
`table: <schema>.<table>` inside the file. With dbt, you can also place them next to the
model's `.sql` and add `*.fdl.yml` to `.dbtignore`.

In `*.fdl.md`, start the file directly with YAML frontmatter (`---`) — no leading comments
or blank lines — and write the guide in the Markdown body below it. To translate a guide,
place a body-only file beside it with the BCP 47 tag before `.md` (such as `README.en.md`
or `census_population.fdl.en.md`). Other documents sit wherever you like and are listed
under `documents` of `datapackage.json`, a schema, or a table.

```text
README.md                                                    # the dataset's overview
README.en.md                                                 # English translation of overview
datapackage.json                                             # dataset metadata, licenses, documents
.dbtignore                                                   # list *.fdl.yml under dbt model paths
docs/
  catalog.md                                                 # guide spanning schemas (listed in documents)
  census.fdl.md                                              # schema: census description and guide
models/census/census_population_and_households_by_city_2020.sql
models/census/census_population_and_households_by_city_2020.fdl.md  # description and guide
```

Example table file (`models/census/census_population_and_households_by_city_2020.fdl.md`):

```markdown
---
$schema: https://fdl.queria.io/schemas/v2/table.json
table: census.population_and_households_by_city_2020
title:
  ja: 市区町村別人口
  en: Population by municipality
description:
  ja: |-
    国勢調査の市区町村別の男女別人口です。1 行が 1 市区町村の 1 回の調査です。
  en: |-
    Population by sex and municipality from the Population Census. One row is one municipality in one census.
columns:
  - name: area
    title:
      ja: 地域コード
      en: Area code
    entity: jp.city
---
Use `area` to join with municipal boundary tables.
```

Relative links between Markdown files and images inside the dataset directory are distributed
together. Build and maintenance steps go in `CONTRIBUTING.md`, which is not listed in
`documents`.

## Naming columns

Column names follow a vocabulary chosen by the kind of data:

- General data (maps, places, data from outside Japan) → schema.org terms in snake_case
- Japanese public-sector data (municipal and national statistics, registers) → GIF English
  names in snake_case; when a GIF term only adds a qualifier to a schema.org term
  (`latitudeOfRepresentativePoint`), use the schema.org one (`latitude`)
- `title` → the GIF Japanese name either way, the IMI term when GIF has none, the source's own
  heading when neither does

`queria-io/vocabulary` holds the vocabularies that tie names together. Fetch
`https://raw.githubusercontent.com/queria-io/vocabulary/main/data_elements.csv` and check
`entities/` in https://github.com/queria-io/vocabulary for allowed `entity` identifiers
(such as `jp.city`, `jp.prefecture`, `jp.legal_entity`, `country`, or custom account
identifiers `<account>.<name>`). Each row of `data_elements.csv` is one data element (what
a column represents): `name` (the name for Japanese public data), `title`, `schema_org`,
`gif_term`, `imi_term`, the `entity` it identifies, and `aliases` (other names in use for it).

1. The element is in `data_elements.csv` → use `name` for Japanese public data, or `schema_org`
   in snake_case for general data (falling back to `name`), plus its `title` and `entity`
2. Not there → find the term in your vocabulary and use it in snake_case
   (`nameKana` → `name_kana`)
3. In no vocabulary → name it yourself

Do not rename existing columns just to match. Abbreviations such as `lat` or `pref_code`
are the exception: add the new column beside the old one, mark the old one deprecated in
its `description`, and drop it later — never rename in place.

Column names differ; `entity` names do not. Cross-dataset joins follow the entity
name, so the name of the column does not matter to them.

## keywords

`keywords` feeds the search index. Put in the words that classify the dataset **and the
other names people call it by**, so someone who does not know the official name can still
find it.

```yaml
keywords: [統計, 人口, 社会, e-Stat, 政府統計, 社会・人口統計体系, SSDS]
```

Words specific to one table go in that table's own `keywords`, not the dataset's.

## Doing a pass over a real dataset

1. Read the data before writing about it. Query the published dataset, or the local build.
   Do not describe what you assume is there.
2. Write each table's summary sentence, then its caveats. Anything that does not fit in 3
   bullets goes in the table's guide (`*.fdl.md`).
3. Move validation numbers, license text, and build steps out of the descriptions.
4. Write `README.md` in the layout above. Run every SQL example in 「使い方」.
5. Check that no sentence from the old descriptions was lost: each one is now in a
   description, a guide, a document, or the maintainers' file.

See `references/splitting-a-dataset.md` for a worked before/after on a real dataset.

## Before you stop

- Do every `title` and `description` have both `ja` and `en`, down to the columns?
- Does the first paragraph of each table description tell a reader whether to use the table and what one row is?
- Is every notice the terms of use require in the 「出典」 paragraph, word for word?
- Does any column title have parentheses, or any column lack a title?
- Could this sentence be said about something smaller than where you put it?
- Is the same thing written in two places?
- Could the shape of a table or column prevent the mistake instead of a caveat?
- Did SQL, validation numbers, or build steps end up in a description?
- Does every SQL example in the guides and documents run?
- Is any new column an abbreviation listed in `aliases` in `data_elements.csv`?
- Does `uvx queria fdl check` (with `QUERIA_FDL` pointing to FDL 0.51 or later) pass?

Full reference: https://docs.queria.io/publish/writing-descriptions (what goes where) and
https://docs.queria.io/publish/conventions (names, types, grain, keys) — if this skill and
those pages disagree, the pages are right.

Done. Next: publish the change with `queria-publish-dataset`.
