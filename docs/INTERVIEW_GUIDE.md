# Interview guide: Twenty Guest 360

For: NestJS / CRM backend interviews (HighLevel, Plane, Outsourced Pro and similar).
Voice: first person ("I"). Keep it honest. Everything below is either something I built in this repo or something I learned by reading Twenty's code and docs. I say which is which.

---

## 1. Honest framing (read this first)

- **What I built:** a Twenty *app*. That means objects, logic functions, triggers, a front component, Claude enrichment, and idempotent ingestion, all written with `twenty-sdk` and `twenty-client-sdk`.
- **What I did not build:** Twenty's server. I don't have commits in `twenty-server`.
- **Where the NestJS depth comes from:** I studied how Twenty's NestJS server turns my app's manifest into Postgres tables, a generated GraphQL schema and queued jobs. I can walk through those modules (§8). When I'm asked about NestJS, I talk about Twenty's real modules and about my own production NestJS work, and I keep the two clearly apart.
- **Say it this way:** "The app is the part I built. The server is the part I studied so that I'd know what my app actually costs the platform."

## 2. 60-second pitch

> Restaurant brands have three systems that each know a slice of the guest: the POS knows the bills, loyalty knows the points, and the feedback tool knows the ratings. Nobody sees the whole person. Twenty Guest 360 is an app for Twenty, the open-source CRM, that brings those three streams into one guest record. I added five custom objects with Twenty's app SDK, built idempotent importers so that replaying a CSV or a webhook never creates duplicates, and added a Guest 360 page inside Twenty's UI. Claude Haiku tags each guest with a segment and a next-best-action as strict JSON, under a daily cost cap, and it never sees a phone number. When a guest leaves a 2-star rating, a database-event trigger creates exactly one task for that outlet's manager, even if the event is delivered twice. It's built as an app rather than a fork, so it installs into any Twenty workspace and stays MIT-licensed. To build it properly, I also read how Twenty's NestJS server works underneath: per-workspace Postgres schemas, a GraphQL schema generated from metadata, and BullMQ workers.

## 3. 3-minute walkthrough

1. **Problem (20s).** Three silos, one guest. Low ratings get lost, and lapsed regulars go unnoticed.
2. **Why Twenty (20s).** It's an open-source CRM on NestJS, Postgres and GraphQL, and it has an app platform. I get auth, permissions, views, workflows and an API for free, and I only build the restaurant domain.
3. **Data model (30s).** Outlet, Guest, Visit, LoyaltyAccount and Feedback. Relations are declared as `defineField` pairs (MANY_TO_ONE plus ONE_TO_MANY). Guests are matched on a hashed, normalised phone number. One decision I'd defend: a custom Guest object instead of extending Person, because consumer guests at high volume shouldn't clutter sales contacts.
4. **Ingestion (40s).** The CSV importer posts batches of 200 to an authenticated route. Each visit gets a `sourceRecordKey` built from a hash of source, outlet and bill number. Existing keys are skipped. Webhooks are HMAC-verified on the raw body, deduplicated by external id, and loyalty updates carry an `occurredAt` guard, so an old event can't overwrite a newer balance.
5. **Triggers (30s).** A record-event trigger on Feedback with the condition `rating <= 2` creates a task for the outlet manager, and it's idempotent on the event id. A cron with `spreadMs` finds lapsed regulars. Visit-created events run in `batchMode` and enqueue debounced enrichment jobs.
6. **AI (40s).** Haiku does the high-volume tagging, and Sonnet writes a summary only when someone asks. Output is a strict JSON schema, and code-level rules override the model (no marketing actions without consent, a recent bad rating forces a recovery call). There's a daily token budget in the KV store and an input hash that skips unchanged guests. An eval set of 30 labelled guests gates releases.
7. **Close (20s).** I'd show the demo next (§10). Then point out what I'd change for production: Batch API backfills, a unique constraint for ingestion, and a decision between a native workflow and a logic function for the task trigger.

## 4. STAR story: building a feedback-to-recovery loop

(Generic and clean-room. It's based on the kind of work I've done on F&B CRM and loyalty, with no employer specifics. Add a real number only if it's public or approved.)

- **Situation.** A multi-outlet restaurant CRM collected post-meal ratings, but low ratings only showed up in weekly reports. By the time an outlet saw a complaint, the guest had already gone.
- **Task.** Make sure every low rating reaches the right outlet the same day, with enough context to act on, and without duplicate alerts when upstream systems retry.
- **Action.**
  - Modelled feedback as an event linked to the guest, the outlet and, where possible, the bill.
  - Added a trigger on low ratings that created one owned follow-up item for the outlet manager. Idempotency came from the feedback's external id, so retries and replays were safe.
  - Put guest context (visit count, last order, loyalty tier) into the alert, so the manager could tell a regular from a first-timer.
  - Added outlet-level reporting on response time.
- **Result.** Low ratings became same-day actions instead of weekly-report rows, and duplicate alerts stopped. [Add a shareable metric, for example "median first response went from days to hours".] Guest 360 rebuilds the same loop in the open on Twenty, which is why I chose this project.

## 5. Likely questions with strong answers

### Platform and architecture

**Q1. Why build an app instead of forking Twenty?**
A fork means owning merges against a repo that changes daily. It also puts my code under AGPLv3, section 13 included. Twenty's app platform gives me stable interfaces (the manifest, logic functions, front components, GraphQL), and the "Twenty Application Exception" says an app that only uses those interfaces isn't covered by AGPL. So I can license it MIT. The trade-offs are that I can't change server behaviour, and I'm limited by the sandbox: function timeouts, a 250MB cap on dependencies, and front components running in a Web Worker. For a domain extension that's the right trade.

**Q2. How does Twenty do multi-tenancy?**
Each workspace has its own Postgres schema. `WorkspaceSchemaService.createWorkspaceDBSchema` in `engine/workspace-datasource` creates the schema using `getWorkspaceSchemaName(workspaceId)`. Metadata (objects, fields, apps) lives in the core schema. When metadata changes, a workspace migration adds the real tables and columns in that workspace's schema (`engine/workspace-manager/workspace-migration`). The benefits: strong isolation, per-tenant custom columns without a generic attribute-value table, and easy per-tenant export or delete. The costs: many schemas (catalog bloat), migrations that have to fan out across every workspace, and connection and pooling planning. The alternatives are a shared table with a `tenant_id` column plus row-level security (cheaper, but it can't give each tenant different columns), or a database per tenant (stronger isolation, heavier operations).

**Q3. How does a custom object become a GraphQL type?**
My `defineObject` becomes manifest metadata. The server stores object and field metadata, runs a migration for the workspace schema, and then the workspace schema builder (`engine/api/graphql/workspace-schema-builder`) generates types, inputs, filters and connections from that metadata. Resolvers come from `workspace-resolver-builder`, and queries run through the query runner and Twenty's ORM layer (`engine/twenty-orm`). The schema is per workspace and cached (`engine/workspace-cache`), so a metadata change has to invalidate it. That's why `twenty app dev` regenerates my typed `CoreApiClient` after each sync.

**Q4. Walk me through NestJS modules and DI in a codebase like Twenty.**
Each feature is a module (`@Module` with `imports`, `providers`, `exports`). Services are `@Injectable()` and get dependencies through constructor injection. `WorkspaceSchemaService` is a good example: it takes a TypeORM repository (`@InjectRepository(WorkspaceEntity)`), the core `DataSource` (`@InjectDataSource()`) and `TwentyConfigService`. Configurable infrastructure such as the message queue uses dynamic modules with factories (`message-queue.module-factory.ts`, `module-definition.ts`), so the driver (BullMQ or sync) is chosen from config. Default provider scope is singleton. Request scope is expensive, so per-workspace context is usually passed explicitly or resolved through caches rather than through request-scoped providers. I'd also mention guards (`engine/guards`), decorators for the current workspace and user, and how `explorer` classes discover `@Processor` handlers.

**Q5. GraphQL N+1: how do you avoid it?**
N+1 happens when a list resolver triggers one query per row for a relation. The classic fix is DataLoader: collect the ids in one tick, issue one `WHERE id IN (...)` query, and cache per request. Twenty has an `engine/dataloaders` module (its factories load field and index metadata connections). For record relations, the query runner fetches nested relations per level in batches. I'd confirm the exact mechanism by reading `graphql-query-runner` rather than guessing. On my side of the API I avoid N+1 by design: ingest looks up all keys with one `in` filter per batch, and the Guest 360 page is one nested query, not 30 calls.

**Q6. Where do jobs run, and what does BullMQ give you?**
Twenty has a message-queue core module with drivers (`bullmq.driver.ts`, `sync.driver.ts`) and a separate `queue-worker` entry point, so web and worker scale independently. BullMQ on Redis provides retries with backoff, delays, rate limiters, and job ids that deduplicate. The driver tests include fairness and limiter specs, which matters when there are many tenants, because one noisy workspace shouldn't starve the others. For my app, the visible surface is `enqueueJobs` with `jobId`, `delayMs`, `limiter` and `retryLimit`.

**Q7. How do the permissions of a logic function work?**
By default the client acts as the person who triggered the run, intersected with the app's role, so a user can never exceed their own rights through my app. Crons, install hooks and unauthenticated webhooks have nobody behind them, so they run as the app role. `runAs: 'application'` forces the app role. My role is least-privilege: no destroy, and only the objects it needs.

### Data and correctness

**Q8. How do you make sync idempotent?**
Every input carries a natural key. Visits use `sha256(source|outlet|billNo)`, feedback uses `externalFeedbackId`, and loyalty uses `externalAccountId` plus `occurredAt`. Writes are "find by key, then create or skip". Duplicates return 2xx, so senders stop retrying. Event triggers use the stable `eventId` and a KV marker before doing side effects such as creating tasks. The race (two imports of the same file at once) needs a database-level guard, which is a unique constraint on the key. Without it, I'd claim keys in KV first. Idempotency and ordering are separate problems: for ordering I compare event timestamps and never apply an older update over a newer one.

**Q9. At-least-once vs exactly-once?**
Queues and webhooks are at-least-once. Exactly-once *effects* come from idempotent handlers: a dedup key plus a conditional write. Queue job ids help only while the job is retained, so they're a debounce, not a guarantee. The guarantee lives in the data.

**Q10. How would you handle a 100k-row import?**
Stream the CSV, batch 200 rows per call, and have the server-side function page itself with `enqueueJobs` and a cursor so no single run nears its timeout. Rate-limit with a `limiter`. Use `batchMode` on record events so 100k inserts don't fan out into 100k enrichment jobs. Debounce enrichment by guest and hour. Report progress per batch so a failure resumes from the last cursor.

**Q11. Why a custom Guest object and not the standard Person?**
Consumer volume and PII. Guests are high-volume and mostly never become business contacts, so mixing them into Person clutters sales views and permissions. A dedicated object keeps consent, hashed phone matching and uninstall clean. Twenty's marketplace guidance prefers reusing native objects, so I treat this as a decision to revisit. Extending Person is one `defineField` away if a brand wants it.

### AI

**Q12. How do you control AI cost?**
Six levers. (1) Right model per job: Haiku 5.5 for high-volume tagging, Sonnet 5.5 only when a user asks. (2) Skip unchanged inputs with a hash. (3) Debounce bursts with job ids. (4) A daily token budget per workspace in KV, which stops jobs when it runs out. (5) Low effort and small `max_tokens` for tagging. (6) Batch API for nightly backfills at half price. At list prices, tagging is a fraction of a cent per guest (§9.4 of the PRD). I'd still measure from `usage` in logs instead of trusting estimates.

**Q13. How do you stop the model from doing something wrong?**
Structured outputs with a strict schema and enums for segment and action. Validate again in code. Hard business rules run after the model: no marketing actions without consent, and a recent low rating forces a recovery call. Low confidence is shown as such. Nothing goes to guests automatically, because staff act on suggestions. An eval set gates changes.

**Q14. What about PII?**
The prompt builder only lets listed fields through. The guest is identified by a hashed reference. There are no phone numbers or emails, and comments are regex-scrubbed. The first name is sent only with consent. Logs hold token counts, never prompt bodies, and Twenty redacts secret variables in logs. The README states what leaves the workspace and where it goes, which the marketplace review requires.

**Q15. Why call Claude directly instead of Twenty's built-in `ai.generate`?**
`ai.generate` is simpler and bills Twenty credits, but it uses the workspace's configured model. I want specific models per job and a strict JSON schema. I keep a small `LlmPort` interface, so switching to `ai.generate` is one adapter if a self-hosting brand prefers it.

### NestJS and general backend

**Q16. How would you test this?**
Pure logic in `lib/` gets unit tests with vitest: the phone normaliser, hashing, prompt builder and output guard. The integration test installs the app on `twenty local start --test` (port 2021), imports the sample twice, and asserts the counts. The webhook tests cover a bad signature, a replay and an out-of-order event. The AI tests use a mocked client for refusal, invalid JSON and budget exhaustion. The eval set runs against the real model.

**Q17. How would you design the trigger system if you were building Twenty's server?**
On a write, emit a domain event after commit (outbox-style, so there's no event for a rolled-back write). Fan out to subscribers through the queue. Filter by object, action, watched fields and a condition before enqueueing, to save work. Batch per actor. Give each event a stable id for consumer idempotency. Isolate tenants fairly in the queue. Twenty's docs describe exactly these features (`watchedFieldUniversalIdentifiers`, `condition`, `batchMode` grouped by actor, a stable `eventId`), and I'd read `workspace-event-emitter` to see how commit timing is handled.

**Q18. What would you change for production?**
A unique constraint or upsert for ingest keys. Batch API backfills. An ADR on workflow vs logic function for T2. OpenTelemetry-style metrics on ingest lag and AI spend. A real POS connector instead of CSV. A marketplace listing with a privacy section and screenshots.

## 6. Quick facts to have ready

| Topic | Fact |
|---|---|
| Twenty | ~62k GitHub stars, NestJS + Postgres + GraphQL + React, AGPLv3 core, MIT app toolkit |
| Scaffold | `npm install -g twenty` → `twenty app init <name>` (`create-twenty-app` is retired) |
| Local stack | `twenty local start` (port 2020) and `twenty local start --test` (port 2021) |
| Sync | `twenty app dev` (watch), `twenty app plan` / `twenty app apply` (one-shot, `--create` first time) |
| Run a function | `twenty app exec --name <fn>`; logs: `twenty app logs` |
| Publish | `twenty app publish --private --remote <name>` (tarball) or npm with the `twenty-app` keyword + marketplace review |
| Triggers | `httpRouteTriggerSettings`, `cronTriggerSettings`, `eventTriggerSettings` (`on: 'recordEvent'`), `serverRouteTriggerSettings`, `toolTriggerSettings`, `workflowActionTriggerSettings` |
| Jobs | `enqueueJobs` / `getJobs` from `twenty-sdk/logic-function`: up to 200 jobs per call, `jobId` deduplicates while retained |
| State | `kv.get/set/delete` (Postgres-backed, scope `WORKSPACE` or `SERVER`) |
| Claude | `claude-haiku-5-5` ($0.10 / $0.50 per MTok), `claude-sonnet-5-5` ($2 / $10 per MTok) |

## 7. Questions to ask them

- How do you isolate tenants: schema per tenant, row-level, or database per tenant? What made you choose it?
- How do you handle idempotency for inbound webhooks and integrations?
- What do queue fairness and backpressure look like across tenants?
- How do you ship AI features: evals, cost caps, PII handling?

## 8. Study map: Twenty server (`packages/twenty-server/src`)

Read these in order. I checked that each path exists on `main` (December 2026). Descriptions marked *(verify)* are my reading of the name and structure. Confirm them by opening the files.

| # | Path | Why read it | What to be able to explain |
|---|---|---|---|
| 1 | `main.ts`, `app.module.ts`, `queue-worker/queue-worker.ts` | Two entry points: HTTP API and worker | How the same codebase boots as web vs worker |
| 2 | `engine/workspace-datasource/workspace-schema.service.ts` + `utils/get-workspace-schema-name.util.ts` | **Schema per workspace** | Create and drop a workspace schema, the DDL lock during upgrades |
| 3 | `engine/metadata-modules/object-metadata`, `field-metadata`, `flat-object-metadata`, `flat-field-metadata` | Metadata is the source of truth | Why there are "flat" entity copies *(verify: cache-friendly denormalised forms)* |
| 4 | `engine/workspace-manager/workspace-migration` | Metadata change → DDL | How a new field becomes a column, and running it across many workspaces |
| 5 | `engine/api/graphql/workspace-schema-builder` (`workspace-graphql-schema.factory.ts`, `graphql-type-generators`) | **GraphQL generated from metadata** | Types, inputs, filters, connections per object |
| 6 | `engine/api/graphql/workspace-resolver-builder`, `workspace-query-runner`, `graphql-query-runner`, `workspace-query-builder` | Resolution pipeline | Where permissions, hooks and nested relation loading happen *(verify)* |
| 7 | `engine/twenty-orm` (`workspace-orm.manager.ts`, `workspace-scoped-repository`, `datasource`) | Twenty's layer over TypeORM | How a repository is bound to a workspace schema |
| 8 | `engine/dataloaders` | DataLoader usage | What is batched there (metadata loaders) vs elsewhere |
| 9 | `engine/workspace-cache`, `engine/core-entity-cache` | Per-workspace caches | Cache invalidation when metadata changes |
| 10 | `engine/workspace-event-emitter` (incl. `database-event-trigger-condition.module.ts`) | **Record events** | How create/update events are emitted and how trigger conditions are evaluated |
| 11 | `engine/core-modules/message-queue` (`drivers/bullmq.driver.ts`, `drivers/fairness`, `message-queue.explorer.ts`, `jobs.module.ts`) | **BullMQ jobs** | Dynamic module with driver choice, processor discovery, fairness and limiter |
| 12 | `engine/core-modules/logic-function` (`logic-function-executor`, `logic-function-drivers`, `logic-function-trigger`, `logic-function-execution-throttle`) | Where my app's code actually runs | Isolation, throttling, trigger dispatch |
| 13 | `engine/core-modules/application` | App install and sync | Manifest → metadata, registration ownership |
| 14 | `engine/core-modules/key-value-pair` | Backs `kv` *(verify)* | Scopes and persistence |
| 15 | `engine/permissions`, `engine/guards`, `engine/metadata-modules/role`, `object-permission`, `row-level-permission-predicate` | Permission model | Role intersection for app tokens, row-level rules |
| 16 | `modules/task`, `modules/person`, `modules/workflow`, `modules/timeline` | Standard objects as "built-in apps" | How standard objects are declared vs app objects |

**How to study:** clone with `--depth 1`, open one row a day, and write a 5-line note per row in `docs/notes/twenty-server.md`. Draw one diagram of a request: `createVisit` mutation → resolver → ORM → Postgres → event → queue → my trigger.

## 9. Red flags to avoid saying

- "I contributed to Twenty." (Not unless a PR is merged.)
- "Twenty uses one database per tenant." (It uses one Postgres *schema* per workspace.)
- "`create-twenty-app` is how you start." (It's retired. Use `twenty app init`.)
- Any number from a past employer that isn't public.

## 10. Demo script (about 6 minutes)

**Before the demo:** `twenty local start`; app applied; outlets seeded (`twenty app exec --name seed-demo`); `ANTHROPIC_API_KEY` set in the app settings; terminal and browser side by side.

1. **(0:30) Data model.** Sidebar shows Guests, Visits, Outlets and Feedback. Open the code for `objects/visit.object.ts` and the relation field pair, and point at the universal identifiers.
2. **(1:00) Import.** Run `node importers/pos-csv/import.mjs data/sample-pos-export.csv` and show `created: 19, skipped_duplicate: 1`. Run it again and show `created: 0`. Say: "That's idempotency."
3. **(1:00) Guest 360.** Open "Aditi Rao". Show the KPIs, the visit timeline and loyalty (sent by `curl` to the loyalty webhook with a valid signature). Send the same `curl` again and show that nothing changes. Send one with a bad signature and show the 401.
4. **(1:00) Low rating.** Use `curl` to send a 2-star feedback for Aditi. Open Tasks and show one task assigned to the Indiranagar manager, with context. Replay the webhook and show there is still one task.
5. **(1:30) AI.** Click **Refresh insight**. Run `twenty app logs` and show the token counts with no PII. The insight card now shows `SERVICE_RECOVERY_CALL` because of the hard rule. Click **Summarise** to show the Sonnet bullets. Switch to a guest without consent and show that marketing actions are suppressed.
6. **(0:30) Close.** Show the `evals/` scores and the README privacy section. Say: "Next steps are a unique constraint on ingest keys and Batch API backfills."

Fallback if live AI fails: a recorded run plus a mocked `LlmPort`.
