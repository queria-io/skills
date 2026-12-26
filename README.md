# Queria Skills

[日本語](README.ja.md)

[Agent Skills](https://agentskills.io/) for working with the Japanese open data on [Queria](https://queria.io). Ask a question in plain language, and your agent finds the datasets, checks their columns and runs read-only SQL, joining datasets where needed.

The data includes postal codes, corporate numbers from the National Tax Agency, gBizINFO, government statistics from e-Stat, real estate prices, National Land Numerical Information (GIS), municipality codes and calendars. The skills look up the current list of datasets in the catalog each time.

## Installation

Works in Claude (claude.ai, the desktop and mobile apps, Cowork) through the Queria MCP connector, and in agents that support the Agent Skills standard (Claude Code, OpenAI Codex, Cursor, OpenCode, and others) through the connector or the queria CLI.

### Claude (claude.ai, desktop, Cowork)

In **Customize > Plugins > Add > Add marketplace**, enter `queria-io/skills` and add the `queria` plugin. Then open the plugin's **Connectors** tab and connect Queria (`https://mcp.queria.io/hub`), which opens Queria's sign-in. The skills use the connector's tools, so connect it before you ask.

The connector alone already lets Claude read Queria's data. The plugin adds the skills: how to find tables, count around a station, compare places and write a page.

### Queria CLI

Install with the [queria CLI](https://docs.queria.io/en), whichever agent you use:

```
uvx queria skills install
```

The files go into the project you are in: `.agents/skills/`, which Codex, Cursor, OpenCode and others read, plus `.claude/skills/` wherever Claude Code is set up. Add `--global` to install them for every project on this machine. See the [CLI reference](https://docs.queria.io/en/reference/cli#queria-skills) for the options.

### Claude Code

Install from the [plugin marketplace](https://code.claude.com/docs/en/discover-plugins):

```
/plugin marketplace add queria-io/skills
/plugin install queria@queria-io
```

### OpenAI Codex

Install as a Codex CLI [plugin](https://developers.openai.com/codex/plugins):

```
codex plugin marketplace add queria-io/skills
codex plugin add queria@queria-io
```

### npx skills

Install into other Agent Skills-compatible agents with the [`npx skills`](https://skills.sh/) CLI:

```
npx skills add queria-io/skills
```

### Clone / Copy

You can also clone this repository and copy the skill folder into your agent's skills directory:

| Agent | Skill Directory | Docs |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | [docs](https://code.claude.com/docs/en/skills) |
| Cursor | `~/.cursor/skills/` | [docs](https://cursor.com/docs/context/skills) |
| OpenCode | `~/.config/opencode/skills/` | [docs](https://opencode.ai/docs/skills/) |
| OpenAI Codex | `~/.agents/skills/` | [docs](https://developers.openai.com/codex/skills/) |
| Pi | `~/.pi/agent/skills/` | [docs](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent#skills) |

## Skills

| Skill | Useful for |
| --- | --- |
| queria | Finding Japanese open data, checking table columns, running read-only SQL, joining datasets, exporting to CSV/Parquet, reporting missing data to Queria |
| queria-publish-dataset | Publishing a dataset of your own: registering it, declaring it, building, pushing |
| queria-describe-dataset | Writing short dataset, table and column descriptions with the details in the README, and naming columns after schema.org and the GIF vocabulary |
| queria-write-page | Writing a report from SQL and charts, and saving it with `create_report` or `queria report create` |
| queria-compare-areas | Comparing places in Japan for a location decision (where to open a shop, where to live) from population, daytime population, stations, competitors and land prices |

The skill itself lives in [skills/queria/SKILL.md](skills/queria/SKILL.md); what to know before analyzing companies, trade areas, hazards, land prices and public policy is in [references/knowledge](skills/queria/references/knowledge), common queries are in [references/sql-recipes.md](skills/queria/references/sql-recipes.md), and how to report problems is in [references/feedback.md](skills/queria/references/feedback.md).

If you run into a missing dataset, wrong data or a mistake in the documentation, the skill can report it with `submit_feedback` or `uvx queria feedback send`. The agent shows you the exact text first and sends it only if you agree.

Through the connector, results are shown as a table, chart or map with `show_chart`. With the CLI, results are exported to CSV/Parquet for other tools.

If you want to publish data, the two publishing skills take you from `queria create` to a dataset other people can read. The reference is at [docs.queria.io/en/publish](https://docs.queria.io/en/publish).

## Requirements

Either of these:

- The [MCP connector](https://docs.queria.io/en/mcp) `https://mcp.queria.io/hub` (bundled in the plugin as `.mcp.json`). Needs a free Queria account; the free plan runs up to 50 queries a week. Counting around a point (trade areas, travel-time areas) needs the GIS connector `https://mcp.queria.io/gis`, which has the same tools plus the GIS tools
- The [queria CLI](https://docs.queria.io/en) (PyPI: `queria`), for agents with a shell. With uv, `uvx queria` needs no install; otherwise `pip install queria` (Python 3.11+). No authentication required (anonymous access is [rate-limited](https://docs.queria.io/en/authentication))

In claude.ai's code execution, the CLI works when "Allow network egress" is on and the allowlist includes `pypi.org`, `files.pythonhosted.org`, `extensions.duckdb.org`, `queria.io` and `data.queria.io` (or all domains).

When both are there, the skills use the CLI, except for counting around a point, which needs the connector. queria-compare-areas counts around points at every step, so it uses the connector throughout when it is there.

## Data

The skills contain only instructions; they send nothing themselves. The SQL the agent writes, and the feedback you approve, go to Queria through the connector (mcp.queria.io) or the CLI (queria.io). Through the connector, result rows go back to the agent and so to its provider. See [MCP server](https://docs.queria.io/en/mcp).

## How it works

Queria publishes each dataset as a DuckLake catalog. The queria CLI ATTACHes DuckLake read-only and queries it, just like the web app. The list of datasets and their schemas is in the `mart_*` tables of the `catalog` dataset, which `list`, `search` and `info` read. If the catalog format needs a newer CLI, the error message tells you to upgrade.

## License

MIT
