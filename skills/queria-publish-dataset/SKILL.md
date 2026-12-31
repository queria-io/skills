---
name: queria-publish-dataset
description: Publish a dataset of your own to Queria (data.queria.io) with FDL — register it, describe it in datapackage.json and *.fdl.yml / *.fdl.md files, import CSV/JSON/Parquet or build with DuckLake/dbt, check with fdl check, and publish with fdl publish. Covers QUERIA_FDL setup, license registry rules, primary keys, assets, and common publish errors. Use when you have data of your own (自分のデータ) and want it in Queria's catalog, or when fdl check, fdl commit, or fdl publish is failing. Not for querying data that is already published (that is the queria skill), and it does not decide what your descriptions should say (queria-describe-dataset does).
---

# Publishing a dataset on Queria

Queria hosts datasets in the FDL format (https://fdl.queria.io): Parquet data files paired
with Data Package 2.0 manifests and Apache Iceberg v3 metadata, published as immutable versions.
Publishing means two things: producing the data, and declaring what it is. **How you produce
the data is up to you** — CSV/JSON/Parquet files imported directly with `fdl table add`, dbt,
a Python script, or a DuckLake catalog. This skill covers declaring and publishing.

There is no "official dataset" tier. The datasets already in the catalog belong to one
account and sit alongside yours on equal terms.

Where `queria-describe-dataset` decides **what each description should say**, this skill
gets the dataset into the catalog and keeps it there.

## Before you start

- A shell with the queria CLI (`uvx queria`, PyPI: `queria`) and the FDL CLI, 0.51 or later
  (`fdl`, PyPI: `fdl-cli`). The MCP connector cannot create or publish datasets; in a chat without a
  shell, explain the steps below and leave running them to the user.
- **Setting `QUERIA_FDL` is required when using `uvx queria fdl`.** Even if FDL 0.51 or
  later is on `PATH`, `uvx queria fdl` finds the older FDL bundled with `queria` first and
  fails. Install FDL and point `QUERIA_FDL` at it (or download a `cli-v` release `0.51.0` or later
  from https://github.com/queria-io/fdl/releases and point `QUERIA_FDL` to that binary):

```bash
uv tool install 'fdl-cli>=0.51'
export QUERIA_FDL="$(uv tool dir --bin)/fdl"
uvx queria fdl --version
```

- `uvx queria login` — publishing needs an account; reading does not. `queria fdl` passes
  your Queria token automatically.

## The loop

From a CSV, JSON, or Parquet file:

```bash
uvx queria dataset create my_dataset  # register it (private unless you pass --public)
mkdir my_dataset && cd my_dataset
uvx queria fdl init
uvx queria fdl table add ../sales.csv
uvx queria fdl host add s3://datasets/<handle>/my_dataset/ \
  --url https://data.queria.io/datasets/<handle>/my_dataset/
# add title, language, licenses, etc. to datapackage.json, and optional *.fdl.yml / *.fdl.md
uvx queria fdl check
uvx queria fdl publish -m "First version"
```

`fdl init` creates `datapackage.json`, `README.md`, and `.gitignore` (keep this directory in
Git, and never change the permanent `id` in `datapackage.json`); `fdl table add` imports a
file as `<schema>.<table>` (default schema `main`, override with `--name <schema>.<table>`);
`fdl host add` configures the publish target; `fdl check` validates descriptions and table
references; `fdl publish` commits uncommitted changes, uploads data files, Iceberg v3
metadata, and the commit manifest, assigns the next SemVer version, and publishes it.

To inspect the diff before publishing, run `commit`, `diff`, and `publish` separately:

```bash
id=$(uvx queria fdl commit -m "Update")
uvx queria fdl diff latest "$id"
uvx queria fdl publish "$id"
```

### Building with DuckLake or dbt

For multi-table transforms or incremental builds, point `datapackage.json` at a DuckLake
catalog and fetch the latest published catalog before building (skip `ducklake fetch` on the
first build):

```json
{
  "fdl:ducklake": { "catalog": "metadata.db", "path": "tables/" }
}
```

```bash
uvx queria fdl ducklake fetch
```

```sql
ATTACH 'ducklake:metadata.db' AS lake (DATA_PATH 'tables/', OVERRIDE_DATA_PATH true, DATA_INLINING_ROW_LIMIT 0);
CREATE OR REPLACE TABLE lake.main.towns AS SELECT * FROM 'towns.csv';
```

Do not ask the user which build tool to standardize on. Use what the repository already has;
if there is nothing, `fdl table add` or the smallest script that writes a table is enough.

We recommend, but do not require, building in three steps: raw (the data as fetched, the
only step that reads the fetched files), stg (one raw table typed, renamed, and normalized),
and mart (joins, reshaping, and the grain; the tables you declare live here). Keep fetch
scripts to fetching and converting file formats, and do content transformations in stg and
mart. See https://docs.queria.io/en/publish/conventions#transformation-steps.

Write the tables people query as tables, not views (in dbt, `+materialized: table` for the
models you declare). A view is computed from its sources every time it is read, and
`fdl commit` computes each view in full to profile it, so views make queries and commits
slow. Views are fine for intermediate steps you do not declare.

### Publishing from CI

Set `QUERIA_TOKEN` (from https://queria.io/en/settings/keys with "Allow modifying datasets
and reports" enabled, or via GitHub Actions OIDC registration) and run `uvx queria fdl` with
`QUERIA_FDL` set. To run `fdl` directly without the `queria` CLI:

```bash
export AWS_ENDPOINT_URL=https://data.queria.io
export AWS_ACCESS_KEY_ID=queria
export AWS_SECRET_ACCESS_KEY=queria
export AWS_SESSION_TOKEN="$QUERIA_TOKEN"
export AWS_REGION=auto
fdl publish -m "Scheduled update"
```

## The description

Descriptions are written in the FDL format. Adding `$schema` enables JSON Schema
validation and editor completion.

| File | Content |
| --- | --- |
| `datapackage.json` (repository root) | Dataset settings, descriptions, and publish host |
| `README.md` (repository root) | Dataset overview document |
| `*.fdl.yml` / `*.fdl.md` (with `schema:`) | Schema description and guide |
| `*.fdl.yml` / `*.fdl.md` (with `table:`) | Table and column descriptions and guide |

Example `datapackage.json` (keep the `id`, `resources`, and `fdl:publish` written by `fdl`):

```json
{
  "$schema": "https://fdl.queria.io/schemas/v2/dataset.json",
  "id": "019a3c4e-0000-7000-8000-000000000001",
  "name": "calendar",
  "title": { "ja": "日本の暦", "en": "Japanese calendar" },
  "description": {
    "ja": "1955 年から 2027 年までの日付に、祝日・曜日・元号を付けたデータです。",
    "en": "A date spine from 1955 to 2027 with holidays, weekdays, and Japanese eras."
  },
  "language": "ja",
  "keywords": ["暦", "祝日", "calendar"],
  "licenses": ["CC-BY-4.0"],
  "contributors": [
    { "id": "cao", "title": "Cabinet Office", "roles": ["rightsHolder"] }
  ]
}
```

Example table description file (such as `docs/calendar_day.fdl.md`; start directly with `---`):

```markdown
---
$schema: https://fdl.queria.io/schemas/v2/table.json
table: calendar.day
title:
  ja: 日本の暦
  en: Japanese calendar
description:
  ja: 日ごとの祝日・曜日・元号・年度です。1 行が 1 日です。
  en: Holidays, weekdays, Japanese eras, and fiscal years by day. One row is one day.
primary_key: [date]
columns:
  - name: date
    title:
      ja: 日付
      en: Date
---
祝日は内閣府の「国民の祝日」に従います。
```

Write every `title` and `description` in both `ja` and `en`, down to the columns. `language`
names the default language. Queria requires `title` and `language` in `datapackage.json`.
`queria-describe-dataset` says what each field should hold and how long it should be.

You can place `*.fdl.yml` and `*.fdl.md` anywhere in the dataset directory. `table:
<schema>.<table>` (or `schema: <schema>`) identifies what each file describes. The Markdown
body below the frontmatter in `*.fdl.md` is the guide; translate a guide by placing a
body-only file beside it with the BCP 47 tag before `.md` (such as `README.en.md` or
`docs/calendar_day.fdl.en.md`).

With dbt, add `"fdl:dbt": { "manifest": "target/manifest.json" }` to `datapackage.json` and
list `*.fdl.yml` in `.dbtignore` when placing description files under dbt model paths. Keep
dbt's yml to what the build needs, such as tests: writing the same property in both dbt's
yml and an FDL description file causes an error.

The root `README.md` is the dataset's overview. List additional documents by relative path
under `documents` of the dataset, a schema, or a table. Set `hidden: true` on a table (or
`"fdl:undescribed": "hidden"` in `datapackage.json`) to keep a table out of listings.

**Never write column types in `*.fdl.yml` / `*.fdl.md`.** Types, column order, and
nullability are read from the data, so they cannot drift from it.

**Declare `primary_key`** with the list of columns that identifies one row. `fdl check`
verifies that the columns exist, and `fdl commit` / `fdl publish` checks uniqueness and
non-NULL values against the actual data.

**Licenses**: Writing an ID string alone fills in title, URL, and terms (`commercial_use`,
etc.) only for the **29 entries** in FDL's license registry
(https://github.com/queria-io/fdl/blob/v2/crates/fdl/schemas/licenses.json — includes
selected SPDX identifiers such as `CC-BY-4.0` and Japanese terms of use such as
`JP-PDL-1.0`). For any license outside those 29 entries — **including SPDX identifiers such
as `MIT`** — write an object with `id`, `title`, `url`, and `commercial_use` (plus
`share_alike` / `attribution_required`), otherwise Queria refuses to publish.

**Row-referenced assets**: Place files in `data/assets/<sha256>.<ext>` and mark the hash
column with `asset: true`. `fdl commit` verifies each file's SHA-256 hash and includes only
files referenced by table rows.

## What to infer, and what to ask

Keep going rather than stopping on thin input, except where a wrong guess is expensive.

| Field | What to do |
| --- | --- |
| `name` | Infer from the directory name, lowercase it, and echo it for confirmation |
| `language` | The default language of the dataset. Default `ja` |
| `title` / `description` | Draft from what the data actually contains, then show it |
| `licenses` | **Always ask.** Never guess — Queria refuses any license without `commercial_use` (either from the 29-entry registry or an explicit object) |
| visibility | Private unless the user explicitly says public. Do not offer to flip it |

## Errors

| What you see | Cause | Fix |
| --- | --- | --- |
| `uvx queria fdl` runs an older FDL or rejects subcommands | `QUERIA_FDL` is not set, so `uvx queria` picked its bundled older FDL | Set `export QUERIA_FDL="$(uv tool dir --bin)/fdl"` (or the binary path) and verify `uvx queria fdl --version` prints `0.51` or later |
| `expected YAML front matter` in `*.fdl.md` | Comments or blank lines appear before `---` | Start the file on line 1 with `---` |
| Invalid JSON in `datapackage.json` | Comments (`//`) or trailing commas in JSON | Remove comments and trailing commas |
| Schema validation error in `fdl check` | Unknown key, unqualified table name (missing `<schema>.`), or invalid type | Fix the file and property named in the error; always use `<schema>.<table>` |
| Primary key duplicate or NULL error in `fdl commit` | Duplicate rows or NULLs in `primary_key` columns | Fix the data or the declared `primary_key` |
| Asset missing or hash mismatch in `fdl commit` | `asset: true` column names a hash absent from `data/assets/` and the host, or the file hash differs | Place the matching file at `data/assets/<sha256>.<ext>` |
| Queria refuses publish (`title`, `language`, `commercial_use`, unknown `entity`) | Queria checks required metadata, license terms, and entity vocabulary on publish | Fix what the error names (`title`/`language`, license object with `commercial_use`, or valid `entity`), then run `queria fdl publish` again |
| `fdl commit` / `fdl publish` refuses inlined rows | DuckLake inlined rows into the catalog | Set `DATA_INLINING_ROW_LIMIT 0` when attaching DuckLake |
| `fdl publish` refuses `--data-only` / `--meta-only` commit | Another version was published after the commit was created | Re-run from the latest version on the host |

## Verify as a reader

A publish that succeeded is not the same as a dataset someone can use. Read it back through
the public path before reporting done:

```bash
uvx queria info my_dataset
uvx queria schema my_dataset
uvx queria sql "SELECT * FROM my_dataset.main.some_table LIMIT 5"
```

## Constraints

- Never change or remove the permanent `id` in `datapackage.json` after initialization.
- Do not make a dataset public without being asked to.
- `queria dataset delete` is immediate. Confirm the name with the user before running it.

Full reference: https://docs.queria.io/publish

Done. Next: `queria-describe-dataset`, to write the descriptions that make the dataset
usable by someone who did not build it.
