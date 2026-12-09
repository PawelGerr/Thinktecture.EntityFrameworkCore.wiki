There are two complementary ways to give an AI coding assistant accurate, up-to-date knowledge of `Thinktecture.EntityFrameworkCore`: an **agent skill** in the repository [PawelGerr/agent-skills](https://github.com/PawelGerr/agent-skills), installed via CLI or as a Claude Code plugin, plus **Context7 (MCP)** for on-demand documentation retrieval.

They work well together: the skill ships a concise, opinionated decision guide and worked examples that help an agent pick the right API; Context7 provides the full, current documentation on demand.

# Agent Skill

The repository [PawelGerr/agent-skills](https://github.com/PawelGerr/agent-skills) contains an AI agent skill for this library. The skill is a self-contained package of project knowledge that AI coding agents (Claude Code, Cursor, and others) load on demand.

* **Name:** `thinktecture-entityframeworkcore`
* **Purpose:** Teaches the agent how to **consume** these EF Core extension packages in an application. It helps the agent to pick the right API and to generate idiomatic usage that is correct for the provider (SQL Server / PostgreSQL / MySQL / SQLite).
* **Location:** It lives under [`skills/thinktecture-entityframeworkcore`](https://github.com/PawelGerr/agent-skills/tree/main/skills/thinktecture-entityframeworkcore) in the repository `PawelGerr/agent-skills`.
* **Structure:** A top-level `SKILL.md` (the decision guide the agent reads first) plus a `references/` folder with deeper, feature-specific pages.

## Coverage

The skill helps agents choose and implement the library's features:

* Bulk Insert, Bulk Update, and Bulk Insert-or-Update (Upsert)
* Bulk Insert from Query and Bulk Update from Query
* Entity inheritance (TPH) in bulk operations and temp tables
* Bulk operation output: the affected rows of bulk update and upsert
* Temp tables (all-in-one and two-step workflows)
* Collection parameters (temp-tables *light*)
* Window functions (`RowNumber`, `NTile`, and aggregates)
* Bitwise aggregates (PostgreSQL, MySQL)
* Table hints (SQL Server)
* Nested (virtual) transactions
* DbContext lifetime and change tracking
* Dedicated `TRUNCATE TABLE` support
* Multi-tenant (per-tenant) databases
* Changing the default schema at runtime
* Migration helpers (include-columns, identity column, clustered/non-clustered PK, if-(not-)exists checks)

## Installing

Install the skill with the [`skills`](https://github.com/vercel-labs/skills) CLI:

``` bash
npx skills@latest add PawelGerr/agent-skills --skill thinktecture-entityframeworkcore
```

Optional flags:

| Flag | Effect |
|------|--------|
| *(none)* | Installs at **project** scope (the default), for Claude Code into `.claude/skills/` |
| `-g` | Installs at **user** scope (global, available across projects) |
| `-a claude-code` | Targets a specific agent (e.g. `claude-code`) |
| `-y` | Skips interactive prompts |

In Claude Code, you can install the skill as a plugin instead:

```
/plugin marketplace add PawelGerr/agent-skills
/plugin install thinktecture-entityframeworkcore@pawelgerr
```

> The skill contains **no executable code** — it is Markdown guidance that the agent reads. It does not run during your build.

# Context7 (MCP)

[Context7](https://context7.com) indexes this library's documentation for retrieval through its MCP server, giving an agent the full, current docs on demand.

* **Library ID:** `/pawelgerr/thinktecture.entityframeworkcore`

Reference this ID in your prompts (or configure it in your Context7-enabled client) to pull current documentation for `Thinktecture.EntityFrameworkCore` while coding.
