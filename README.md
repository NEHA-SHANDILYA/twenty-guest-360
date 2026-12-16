# Twenty Guest 360

**A restaurant guest CRM, built as an app on [Twenty](https://github.com/twentyhq/twenty), the open-source CRM.**

Multi-outlet restaurant brands know a lot about their guests, but the data is split up. Bills sit in the POS, points sit in the loyalty system, and star ratings sit in a feedback tool. Nobody sees the whole guest. Twenty Guest 360 brings those three streams into one CRM, shows each guest on a single page, and uses Claude to say who the guest is and what to do next.

> **Status: design phase.** This repo has the product and architecture docs, a task plan and sample data. No app code is written yet. See [docs/TASKS.md](docs/TASKS.md) for the build plan.

## Features (planned)

- **Restaurant data model.** Five custom objects, `Guest`, `Visit`, `Outlet`, `LoyaltyAccount` and `Feedback`, declared with the Twenty app SDK (`defineObject`, `defineField`).
- **Guest 360 page.** One record page per guest: profile, visit timeline, spend, loyalty tier and points, recent feedback, AI summary and next-best-action.
- **AI enrichment.** Claude Haiku 5.5 (`claude-haiku-5-5`) tags guests and assigns segments. Claude Sonnet 5.5 (`claude-sonnet-5-5`) writes short summaries on request. Both return strict JSON, have a cost cap, and receive no raw phone numbers or emails.
- **Service-recovery automation.** A rating of 2 stars or lower creates a follow-up task for that outlet's manager. A nightly job flags guests who have stopped visiting.
- **Data sync in.** A POS CSV importer (stub) and signed webhook endpoints for the sibling projects `medusa-loyalty-ledger` and `formbricks-feedback-intelligence`. Every write is idempotent, so a replayed file or webhook never creates a duplicate.

## How it fits together

```
POS CSV / loyalty webhooks / feedback webhooks
        │
        ▼
Twenty app (logic functions: ingest, enrich, triggers)  ──►  Claude API
        │
        ▼
Twenty server (NestJS + Postgres + GraphQL, one schema per workspace)
        │
        ▼
Guest 360 page (page layout + front component inside Twenty's UI)
```

The details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Planned quickstart

These steps follow the current Twenty docs (December 2026). `create-twenty-app` is now retired, and the standalone `twenty` CLI replaces it.

```bash
# Prerequisites: Node 24.5+ (or 26.5.1+), Yarn 4 via Corepack, Docker
npm install -g twenty

# 1. Start a local Twenty (web, API, worker, Postgres, Redis) on http://localhost:2020
twenty local start
twenty auth login --url http://localhost:2020 --name local --use

# 2. Scaffold the app into ./app (done once; see docs/TASKS.md M0)
twenty app init guest-360 --path app --display-name "Guest 360"
cd app && yarn install

# 3. Register, install and live-sync the app
twenty app apply --create
twenty app dev

# 4. Load the sample POS export (importer is planned, see importers/README.md)
node ../importers/pos-csv/import.mjs ../data/sample-pos-export.csv   # planned
```

The Claude API key is a Twenty **server variable** (`ANTHROPIC_API_KEY`) that you set in the app's settings page inside Twenty. It is not committed and not read from `.env`. The `.env.example` file only covers the importer scripts that run outside Twenty.

## Repo layout

| Path | What it holds |
|---|---|
| `docs/PRD.md` | Problem, personas, requirements, data model, AI spec, milestones |
| `docs/ARCHITECTURE.md` | Component and sequence diagrams, where code runs, GraphQL used |
| `docs/INTERVIEW_GUIDE.md` | Pitch, walkthrough, likely questions, server study map, demo script |
| `docs/TASKS.md` | Issue-sized checklist per milestone |
| `app/` | The Twenty app (scaffolded with `twenty app init` in M0) |
| `importers/` | POS CSV importer and webhook contracts |
| `evals/` | Golden set for checking AI tagging and summaries |
| `data/sample-pos-export.csv` | 20 rows of fake POS data from Indian restaurants |

## Docs

- Twenty apps: <https://docs.twenty.com/developers/extend/apps/getting-started/quick-start>
- Twenty CLI: <https://docs.twenty.com/developers/extend/apps/operations/cli>
- Logic functions and triggers: <https://docs.twenty.com/developers/extend/apps/logic/logic-functions>
- Claude API: <https://platform.claude.com/docs>

## Licence

MIT. See [LICENSE](LICENSE). Twenty's core is AGPLv3, but the app toolkit is MIT, and Twenty's licence includes an "Application Exception". Together these let an app that talks to Twenty only through its published interfaces use its own licence. [docs/PRD.md](docs/PRD.md#licensing) explains how.

This is a clean-room portfolio project. It contains no code, data or business logic from any employer. All sample data is made up.
