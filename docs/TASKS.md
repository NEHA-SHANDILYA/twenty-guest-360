# Tasks

Each checkbox is roughly one issue or PR (half a day to two days). Acceptance criteria for each milestone are in [PRD §14](PRD.md#14-milestones).

## M0: Foundations

- [ ] **Install the toolchain.** Node 24.5+ (or 26.5.1+), `corepack enable` (Yarn 4), Docker Desktop, `npm install -g twenty`. Record versions in `docs/adr/0001-platform-spikes.md`.
- [ ] **Run Twenty locally.**
  ```bash
  twenty local start                 # web + API + worker + Postgres + Redis on http://localhost:2020
  twenty local status
  twenty auth login --url http://localhost:2020 --name local --use
  twenty auth status --remote local
  twenty doctor
  ```
  Create the first workspace and user in the browser.
- [ ] **Scaffold the app with the real command.** (`create-twenty-app` is retired; the CLI's `app init` replaces it.)
  ```bash
  cd twenty-guest-360
  twenty app init guest-360 --path app --display-name "Guest 360" --description "Restaurant guest CRM: visits, loyalty, feedback, AI insights"
  cd app && yarn install
  twenty app typecheck
  ```
  Commit the scaffold unchanged in one commit so later diffs are readable. Keep the generated `CLAUDE.md` / `AGENTS.md`.
- [ ] **First sync.** `twenty app apply --create`, then `twenty app dev`. Confirm the starter entities appear in the workspace.
- [ ] **Pin versions.** Set `engines.twenty` in `app/package.json` to the local server version, and keep `twenty-sdk`, `twenty-client-sdk` and `twenty-ui` on the versions `app init` generated.
- [ ] **Spike: field uniqueness.** Can an app field be unique (for `sourceRecordKey`, `phoneKey`, `externalFeedbackId`)? Try it, record the answer.
- [ ] **Spike: formula fields** on app objects (`count(visits)`, `sum(visits.billAmount.amountMicros)`).
- [ ] **Spike: relations to standard objects.** Relate `Outlet.manager` to `workspaceMember`, and link a `taskTarget` to an app object.
- [ ] **Spike: GraphQL shape.** Use `twenty api graphql --query '...'` to confirm filter `in`, `orderBy`, nested connection args and the `upsert` argument on create-many.
- [ ] **Spike: `ai.generate`.** Can it pick a model? Note the answer in the ADR (affects the `LlmPort` default).
- [ ] **Read the sample apps.** `packages/twenty-apps/examples/{hello-world,postcard,document-generator,media-notes}`. Note the patterns used (relation pairs, page layout + front component, command menu item → headless component → route).
- [ ] **Write ADR 0001** with spike results and decide on any PRD changes.

## M1: Data model

- [ ] Generate UUID v4 identifiers for every entity and field and store them as named constants (`src/constants/universal-identifiers.ts`, as the document-generator example does).
- [ ] `objects/outlet.object.ts` (name, code, city, address).
- [ ] `objects/guest.object.ts` (name, phones, emails, phoneKey, dates, consent, AI fields).
- [ ] `objects/visit.object.ts` (billNo, visitedAt, billAmount CURRENCY, channel, covers, itemsSummary, paymentMode, source, sourceRecordKey).
- [ ] `objects/loyalty-account.object.ts`.
- [ ] `objects/feedback.object.ts` + `validation-rules/feedback-rating.ts` (1..5).
- [ ] Relation field pairs: Visit↔Guest, Visit↔Outlet, Feedback↔Guest, Feedback↔Outlet, Feedback↔Visit, LoyaltyAccount↔Guest, Outlet→manager.
- [ ] Guest aggregates: formula fields or plain fields maintained by ingest (per the M0 spike).
- [ ] `roles/default-role.ts` with least privilege (no destroy; tasks create; workspaceMember read). Point `defaultRoleUniversalIdentifier` at it.
- [ ] `application-config.ts`: `serverVariables` (ANTHROPIC_API_KEY, LOYALTY_WEBHOOK_SECRET, FEEDBACK_WEBHOOK_SECRET, all `isSecret: true`), `applicationVariables` (AI_DAILY_TOKEN_BUDGET, LAPSED_DAYS, LOW_RATING_THRESHOLD).
- [ ] Views: All guests, Lapsed regulars (filter segment), Low ratings (rating ≤ 2), Visits by outlet. Navigation items for each object.
- [ ] `logic-functions/seed-demo.ts` creates the 4 outlets from the sample CSV. Run with `twenty app exec --name seed-demo`.
- [ ] `lib/phone.ts` normaliser (E.164, +91 default, strip spaces and leading 0) + `lib/hash.ts` + vitest tests.
- [ ] `twenty app plan` shows the expected diff; screenshot the sidebar for the README.

## M2: Ingestion

- [ ] `importers/pos-csv/import.mjs`: stream CSV, validate, normalise, compute `sourceRecordKey`, batch 200, POST to the ingest route with `TWENTY_API_KEY`, print a summary table. Exit non-zero if any rows are rejected (`--allow-rejects` flag to override).
- [ ] `logic-functions/ingest-visits.ts`: `httpRouteTriggerSettings { path: '/guest360/ingest/visits', httpMethod: 'POST', isAuthRequired: true }`, `timeoutSeconds: 30`. Batched lookups (`in` filters), create guests, create visits, update guest dates and home outlet.
- [ ] Concurrency guard for ingest (unique constraint, or KV claim per the M0 spike).
- [ ] Test: the sample imports to 19 visits; a re-import creates 0; a row with a bad phone is rejected with its row number.
- [ ] `logic-functions/webhook-loyalty.ts`: `isAuthRequired: false`, `forwardedRequestHeaders: ['x-guest360-signature']`, HMAC-SHA256 over `event.rawBody` with a timing-safe compare, upsert by `externalAccountId`, `occurredAt > lastEventAt` guard.
- [ ] `logic-functions/webhook-feedback.ts`: same pattern, upsert by `externalFeedbackId`, link guest (by phoneKey) and visit (by outlet + billNo if given).
- [ ] `importers/webhooks/contracts.md`: payload envelopes and signing for both sibling projects, plus `curl` examples for the demo.
- [ ] `importers/webhooks/send-sample.mjs`: signs and sends sample events (used in the demo and tests).
- [ ] Tests: bad signature → 401; replay → 200 with no change; out-of-order loyalty event ignored.

## M3: Triggers + Guest 360 view

- [ ] **Spike:** build T2 as `defineWorkflow` (DATABASE_EVENT on Feedback created, filter rating ≤ 2, FIND_RECORDS outlet, CREATE_RECORD task). If assignee and target wiring works, keep it. Write ADR 0002 on the outcome.
- [ ] Otherwise `logic-functions/low-rating-task.ts`: `eventTriggerSettings { on: 'recordEvent', objectUniversalIdentifier: FEEDBACK, action: 'created', condition: 'rating <= 2' }`. KV marker `task-for-feedback:<id>`, create the task and its taskTarget, set `followUpStatus`.
- [ ] Test: one 2-star feedback → 1 task; replayed event → still 1 task; 4-star → 0 tasks.
- [ ] `logic-functions/lapsed-regulars.ts`: `cronTriggerSettings { pattern: '30 2 * * *', spreadMs: 3600000 }`, pages with `enqueueJobs` and a cursor, sets the segment.
- [ ] `logic-functions/guest-360.ts`: view-model route, one nested query, phone masking, KPI maths in `lib/kpis.ts` (unit-tested).
- [ ] `front-components/guest-360.front-component.tsx`: `twenty-ui` sections (header, KPIs, insight, timeline, feedback, loyalty), with loading, empty and error states. Uses `useSelectedRecordIds()`.
- [ ] `page-layouts/guest-record.page-layout.ts`: `RECORD_PAGE` on Guest; tabs "360" (FRONT_COMPONENT widget) and "Fields".
- [ ] `command-menu-items/refresh-insight.command-menu-item.ts` + headless front component → `/s/guest360/enrich`.
- [ ] Measure view-model p95 with 200 visits (seed script); record it in the README.

## M4: AI enrichment

- [ ] `lib/llm-port.ts` interface + `lib/anthropic-adapter.ts` (`@anthropic-ai/sdk` in `dependencies`; check the bundle stays well under the 250MB cap).
- [ ] `lib/prompt-builder.ts`: allow-listed fields, hashed guestRef, comment scrubbing, caps (20 visits, 10 feedback, 500 chars). Unit tests assert that no phone number or email appears in any prompt.
- [ ] `lib/output-guard.ts`: JSON schema validation + hard rules (consent, recent low rating, low confidence). Unit tests.
- [ ] `logic-functions/on-visit-created.ts` and `on-feedback-created.ts`: `batchMode: true`, distinct guests, `enqueueJobs` with `jobId: enrich-<guestId>-<hourBucket>`, `delayMs: 600000`, limiter.
- [ ] `logic-functions/enrich-guest.ts`: budget check (kv), input hash skip, Haiku call (`claude-haiku-5-5`, structured output, low effort), write guest + feedback fields, budget increment, structured log with token counts. `retryLimit: 2`.
- [ ] `logic-functions/summarise-guest.ts`: route, Sonnet (`claude-sonnet-5-5`, server-side refusal fallback enabled), writes `aiSummary`.
- [ ] Refusal, invalid JSON, 429 and budget-exhausted paths tested with a mocked port.
- [ ] `evals/golden-guests.jsonl` (30 synthetic guests with expected segment and NBA) + `evals/run.mjs` that prints accuracy, agreement, schema validity and cost.
- [ ] Reach the eval targets (segment ≥ 80%, NBA ≥ 75%, schema 100%) and commit the report.

## M5: Hardening + release

- [ ] CI: lint, typecheck, unit tests; integration test against `twenty local start --test` (or the `spawn-twenty-app-dev-test` action in the generated workflow).
- [ ] Integration test: install the app, import the sample twice, send webhooks, assert counts, uninstall.
- [ ] README: screenshots, privacy section (what leaves the workspace, where it goes, retention), cost table, limits.
- [ ] Private deploy: `twenty auth login --url <server> --name demo` then `twenty app publish --private --remote demo`.
- [ ] Record a 3-minute demo video following INTERVIEW_GUIDE §10.
- [ ] Update CV and LinkedIn project entries (link the repo and video only after they are public).
- [ ] Stretch: Batch API backfill; npm publish with the `twenty-app` keyword; marketplace checklist dry-run; `toolTriggerSettings` on the guest-360 function so Twenty's AI chat can ask "who are my lapsed regulars in Pune?".
