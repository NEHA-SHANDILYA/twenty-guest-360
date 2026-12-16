# Architecture: Twenty Guest 360

Status: design. API names come from the Twenty docs and the official examples on `main` (December 2026). **(verify)** marks anything not yet checked against a running instance.

## 1. The big picture

Guest 360 is a **Twenty app**, not a fork. It is a folder of TypeScript files. Each file does `export default define<Entity>(...)` using `twenty-sdk/define`. The `twenty` CLI finds these declarations through AST analysis, builds a **manifest**, bundles the logic functions and front components with esbuild, and syncs everything to a Twenty workspace (`twenty app dev` / `twenty app apply`).

Twenty's server (NestJS) turns the manifest into:
- **Metadata rows.** Objects, fields, views, page layouts, roles and functions are stored in the core metadata tables.
- **A workspace migration.** Real Postgres tables and columns are created in that workspace's own schema.
- **A regenerated per-workspace GraphQL schema.** `guests`, `createVisit` and so on appear on `/graphql`.
- **Registered triggers.** Routes, crons and record-event listeners.

## 2. Component diagram

```mermaid
flowchart LR
  subgraph External["Outside Twenty"]
    POS["POS CSV export"]
    IMP["importers/pos-csv<br/>(Node script, runs on a laptop/CI)"]
    LL["medusa-loyalty-ledger<br/>(sibling project, optional)"]
    FB["formbricks-feedback-intelligence<br/>(sibling project, optional)"]
    CLAUDE["Claude API<br/>claude-haiku-5-5 / claude-sonnet-5-5"]
  end

  subgraph Twenty["Twenty instance (twenty local start / cloud)"]
    subgraph Server["twenty-server (NestJS)"]
      GQL["/graphql (per-workspace schema)<br/>/rest, /metadata"]
      META["Metadata engine<br/>objects, fields, app manifest sync"]
      EVT["Workspace event emitter<br/>(record created/updated)"]
      Q["Message queue (BullMQ on Redis)"]
      WORKER["queue-worker process"]
      LFR["Logic function runtime<br/>(isolated Node processes)"]
      PG[("Postgres<br/>core schema + one schema per workspace")]
    end
    subgraph Front["twenty-front (React)"]
      UI["Record pages, views, command menu"]
      FC["Front component sandbox<br/>(Web Worker + Remote DOM)"]
    end
  end

  subgraph App["Guest 360 app (this repo, /app)"]
    OBJ["objects/ + fields/<br/>Outlet, Guest, Visit, LoyaltyAccount, Feedback"]
    LF_ING["logic: ingest-visits (route)"]
    LF_WH["logic: loyalty / feedback webhooks (route + HMAC)"]
    LF_TRG["logic: on-visit / on-feedback (recordEvent, batchMode)"]
    LF_ENR["logic: enrich-guest (queued job)"]
    LF_SUM["logic: summarise-guest (route)"]
    LF_LOW["logic: low-rating-task (recordEvent + condition)"]
    LF_CRON["logic: lapsed-regulars (cron)"]
    LF_360["logic: guest-360 view model (route)"]
    COMP["front component: guest-360 widget"]
    LAYOUT["page layout: Guest record page, 360 tab"]
  end

  POS --> IMP -->|"POST /s/guest360/ingest/visits<br/>Bearer API key"| LF_ING
  LL -->|"signed webhook"| LF_WH
  FB -->|"signed webhook"| LF_WH

  OBJ -. "twenty app apply" .-> META
  META --> PG
  META --> GQL

  LF_ING & LF_WH & LF_ENR & LF_LOW & LF_CRON & LF_360 & LF_SUM -->|"CoreApiClient (GraphQL)"| GQL
  GQL --> PG
  PG --> EVT --> Q --> WORKER --> LFR
  LFR --> LF_TRG & LF_LOW & LF_CRON & LF_ENR
  LF_TRG -->|"enqueueJobs"| Q
  LF_ENR & LF_SUM -->|"@anthropic-ai/sdk"| CLAUDE

  UI --> LAYOUT --> COMP
  COMP -->|"RestApiClient POST /s/guest360/guest-360"| LF_360
```

How the server internals are wired (event emitter → BullMQ → worker → function runtime) is my reading of the folder layout in `packages/twenty-server/src/engine` (`workspace-event-emitter`, `core-modules/message-queue/drivers/bullmq.driver.ts`, `queue-worker`, `core-modules/logic-function`). **(verify)** the exact hops by reading the code (see INTERVIEW_GUIDE §8).

## 3. Where code runs

| Code | Runs where | Identity / permissions | Notes |
|---|---|---|---|
| `objects/`, `fields/`, `views/`, `roles/`, `page-layouts/`, `navigation-menu-items/` | Nowhere at runtime. They are declarations turned into metadata at sync | n/a | Changing a `universalIdentifier` makes it a different entity, so these never change |
| Logic functions (`defineLogicFunction`) | Twenty server, in **isolated, short-lived Node.js processes** started by the function runtime; queued runs go through the worker | Default client acts as **the triggering person's role intersected with the app role**. Cron, install hooks and unauthenticated webhooks act as the app role. `new CoreApiClient({ runAs: 'application' })` forces the app role | Nothing in memory survives a run. State goes in records or `kv`. Each run on Twenty Cloud costs credits (per call plus per ms) |
| Front components (`defineFrontComponent`) | **The user's browser**, in a Web Worker sandbox, rendered through Remote DOM inside Twenty's UI | The viewer's access token (`TWENTY_APP_ACCESS_TOKEN`) | Only non-secret application variables are visible. No secrets in front code |
| Importer script (`importers/pos-csv`) | Outside Twenty: a laptop, cron box or CI | A Twenty API key (`TWENTY_API_KEY`) whose role can call the ingest route | The only code that touches the raw CSV file |
| Sibling services | Their own processes | HMAC shared secret | Optional for the demo; can be faked with `curl` |
| Claude | Anthropic API | `ANTHROPIC_API_KEY` server variable, injected into logic functions only | |

**Secrets:** `ANTHROPIC_API_KEY`, `LOYALTY_WEBHOOK_SECRET` and `FEEDBACK_WEBHOOK_SECRET` are declared in `defineApplication({ serverVariables: { … isSecret: true } })`. The operator fills them in the app's settings. Twenty encrypts them at rest and replaces their values with `[REDACTED]` in function logs.

**Settings:** `AI_DAILY_TOKEN_BUDGET`, `LAPSED_DAYS` (45) and `LOW_RATING_THRESHOLD` (2) are `applicationVariables` (workspace-level, non-secret), read as `process.env.X`.

## 4. Sequence diagrams

### 4.1 POS CSV import (idempotent)

```mermaid
sequenceDiagram
  autonumber
  participant Op as Operator
  participant Imp as importers/pos-csv
  participant R as ingest-visits (logic fn, route)
  participant API as Twenty /graphql
  participant DB as Postgres (workspace schema)

  Op->>Imp: node import.mjs sample-pos-export.csv
  Imp->>Imp: parse, normalise phone to E.164, compute sourceRecordKey = sha256(source|outlet|billNo)
  loop batches of 200 rows
    Imp->>R: POST /s/guest360/ingest/visits {rows}
    R->>API: query visits(filter: {sourceRecordKey: {in: [...]}})
    API->>DB: SELECT ...
    R->>R: drop rows whose key already exists (skipped_duplicate)
    R->>API: query guests(filter: {phoneKey: {in: [...]}}) and outlets(filter: {code: {in: [...]}})
    R->>API: createGuests (new phoneKeys only)
    R->>API: createVisits (remaining rows)
    API->>DB: INSERT ... (emits visit.created events)
    R-->>Imp: {created, skipped_duplicate, rejected, errors[]}
  end
  Imp-->>Op: summary table
```

Two concurrent imports of the same file could both pass the "exists?" check. Options: (a) a unique constraint on `sourceRecordKey`, if app fields support it **(verify)**; (b) the GraphQL `upsert` argument on create-many mutations **(verify)**; (c) a per-batch claim in `kv` (`kv.set('ingest-lock:<key>')`). The M2 plan is (a), with (c) as the fallback.

### 4.2 New visit → debounced enrichment → Claude

```mermaid
sequenceDiagram
  autonumber
  participant DB as Postgres
  participant EE as Event emitter + queue
  participant T as on-visit-created (recordEvent, batchMode)
  participant KV as kv store
  participant J as enrich-guest (queued)
  participant API as /graphql
  participant C as Claude (claude-haiku-5-5)

  DB->>EE: visit.created x N (bulk import)
  EE->>T: DatabaseEventBatchPayload (up to 200 events, single actor)
  T->>T: distinct guestIds
  T->>EE: enqueueJobs({ logicFunctionUniversalIdentifier: ENRICH, jobs: [{ jobId: "enrich-<guestId>-<hour>", payload, delayMs: 600000 }] })
  Note over T,EE: same jobId while queued = no second run (debounce)
  EE->>J: run after delay
  J->>KV: get ai-budget:<date>
  alt budget exhausted
    J-->>J: exit, mark "paused"
  else budget ok
    J->>API: query guest + last 20 visits + loyalty + last 10 feedback
    J->>J: build PII-minimised input, hash it
    alt hash == enrichmentInputHash
      J-->>J: skip (unchanged)
    else changed
      J->>C: messages.create(model, output_config.format = JSON schema, effort low)
      C-->>J: JSON + usage
      J->>J: validate, apply hard rules (consent, recent low rating)
      J->>API: updateGuest(segment, aiTags, nextBestAction, ...) and updateFeedback(sentiment, topics)
      J->>KV: set ai-budget:<date> += tokens
    end
  end
```

The job id includes an hour bucket so that a guest can be re-enriched later the same day. A strict per-guest id would block re-runs for as long as the queue keeps the job.

### 4.3 Low rating → manager task

```mermaid
sequenceDiagram
  autonumber
  participant FBsvc as formbricks-feedback-intelligence
  participant WH as feedback webhook (route)
  participant API as /graphql
  participant T2 as low-rating-task (recordEvent, condition "rating <= 2")
  participant KV as kv
  participant M as Outlet manager (Twenty UI)

  FBsvc->>WH: POST /s/guest360/webhooks/feedback (x-signature, rawBody)
  WH->>WH: verify HMAC on rawBody
  WH->>API: find feedback by externalFeedbackId
  alt exists
    WH-->>FBsvc: 200 {duplicate: true}
  else new
    WH->>API: createFeedback(...)
    WH-->>FBsvc: 201
    API-->>T2: feedback.created (condition matched server-side)
    T2->>KV: get task-for-feedback:<id>
    alt already handled (event retry)
      T2-->>T2: exit
    else
      T2->>API: outlet { manager { id } }, guest, last visit
      T2->>API: createTask(title, bodyV2, dueAt, assigneeId)
      T2->>API: createTaskTarget(taskId, guestId)  (verify)
      T2->>API: updateFeedback(followUpStatus: TASK_CREATED)
      T2->>KV: set task-for-feedback:<id>
    end
  end
  M->>M: sees task in "My tasks", opens Guest 360
```

`event.eventId` is described as "stable ... shared across deliveries and retries", so it is a second idempotency key (stored on the task body as `event:<eventId>`).

### 4.4 Opening Guest 360

```mermaid
sequenceDiagram
  participant U as User (browser)
  participant FC as guest-360 front component
  participant VM as guest-360 (logic fn route)
  participant API as /graphql

  U->>FC: open Guest record, 360 tab
  FC->>FC: useSelectedRecordIds() (useRecordId is deprecated)
  FC->>VM: RestApiClient.post('/s/guest360/guest-360', { guestId })
  VM->>API: one nested query (see 5.1)
  VM-->>FC: view model (masked phone, KPIs, timeline, insight)
  U->>FC: click "Summarise"
  FC->>VM: POST /s/guest360/summarise { guestId } (calls claude-sonnet-5-5)
```

**Why go through a route** instead of querying GraphQL from the component: there is one round trip, masking and KPI maths live on the server, and the same view model can be reused by an AI tool (`toolTriggerSettings`). The cost is one function invocation per page view. Front components *can* use `CoreApiClient` directly (the Twenty docs show a front component calling `createTask`, acting as the viewer). So Option B, a direct read-only query from the component, is a valid fallback if the extra invocation turns out to matter. That choice gets recorded as an ADR in M3.

## 5. GraphQL used

Twenty generates a GraphQL API per workspace from metadata, so app objects appear with plural and singular names (`guests`, `guest`, `createGuest`, `createGuests`, `updateGuest` ...). Lists are Relay-style connections (`edges { node }`). Logic functions use the typed `CoreApiClient` from `twenty-client-sdk/core` (selection-set objects, `__args`). Raw GraphQL is shown here for readability. Exact filter and orderBy syntax: **(verify)** with `twenty api graphql` in M1.

### 5.1 Guest 360 view model (one query)
```graphql
query Guest360($id: UUID!) {
  guest(filter: { id: { eq: $id } }) {
    id
    name { firstName lastName }
    phones { primaryPhoneNumber primaryPhoneCallingCode }
    segment aiTags nextBestAction nbaReason aiConfidence aiSummary enrichedAt enrichmentModel
    marketingConsent firstVisitAt lastVisitAt visitCount
    lifetimeSpend { amountMicros currencyCode }
    homeOutlet { id name code }
    visits(first: 20, orderBy: [{ visitedAt: DescNullsLast }]) {
      edges { node { id visitedAt channel covers itemsSummary
                     billAmount { amountMicros currencyCode }
                     outlet { name code } } }
    }
    feedback(first: 10, orderBy: [{ submittedAt: DescNullsLast }]) {
      edges { node { id rating comment sentiment topics submittedAt followUpStatus
                     outlet { name } } }
    }
    loyaltyAccounts {
      edges { node { programName tier pointsBalance lifetimePoints pointsExpiringAt lastEventAt } }
    }
  }
}
```
The same thing through `CoreApiClient`:
```ts
const { guest } = await new CoreApiClient().query({
  guest: {
    __args: { filter: { id: { eq: guestId } } },
    id: true,
    segment: true,
    visits: {
      __args: { first: 20, orderBy: [{ visitedAt: 'DescNullsLast' }] },
      edges: { node: { id: true, visitedAt: true, billAmount: { amountMicros: true } } },
    },
    // ...
  },
});
```

### 5.2 Ingest lookups and writes
```graphql
query ExistingVisits($keys: [String!]) {
  visits(filter: { sourceRecordKey: { in: $keys } }, first: 200) { edges { node { id sourceRecordKey } } }
}
query GuestsByPhoneKey($keys: [String!]) {
  guests(filter: { phoneKey: { in: $keys } }, first: 200) { edges { node { id phoneKey } } }
}
mutation CreateVisits($data: [VisitCreateInput!]!) {
  createVisits(data: $data) { id sourceRecordKey }
}
```

### 5.3 Trigger and job writes
```graphql
mutation UpdateGuestInsight($id: UUID!, $data: GuestUpdateInput!) {
  updateGuest(id: $id, data: $data) { id enrichedAt }
}
mutation CreateFollowUpTask($data: TaskCreateInput!) {
  createTask(data: $data) { id }
}
```

### 5.4 N+1 note
A nested query like 5.1 is resolved by Twenty's query runner, which loads relations in batches per level rather than per row. **(verify)** in `engine/api/graphql/graphql-query-runner` and `engine/twenty-orm`. On the app side, the rule is: **never loop `query` per record inside a function**. Batch with `in` filters (5.2), and page with `first` plus a cursor.

## 6. App folder layout (planned)

```
app/
├── package.json                    # engines.twenty pinned; deps: @anthropic-ai/sdk
├── src/
│   ├── application-config.ts       # defineApplication + serverVariables + applicationVariables
│   ├── roles/default-role.ts       # defineRole (least privilege)
│   ├── objects/                    # outlet, guest, visit, loyalty-account, feedback
│   ├── fields/                     # relation pairs (MANY_TO_ONE + ONE_TO_MANY)
│   ├── validation-rules/           # feedback rating 1..5
│   ├── views/ navigation-menu-items/
│   ├── page-layouts/guest-record.page-layout.ts
│   ├── front-components/guest-360.front-component.tsx
│   ├── command-menu-items/refresh-insight.command-menu-item.ts
│   ├── logic-functions/            # ingest-visits, webhooks, on-visit-created, enrich-guest,
│   │                               # summarise-guest, low-rating-task, lapsed-regulars, guest-360, seed-demo
│   └── lib/                        # pure TS: phone normaliser, hashing, prompt builder, output guard (unit-tested)
└── src/__tests__/                  # vitest unit + install integration test
```

Keeping domain logic in `lib/`, as pure functions with no SDK imports, makes it testable without a Twenty instance. Logic-function files stay thin adapters.

## 7. Object definition sketch

This follows the style of the official `postcard` example (`packages/twenty-apps/examples/postcard/src/objects/post-card.object.ts`). The UUIDs are placeholders and will be generated fresh in M1.

```ts
// app/src/objects/feedback.object.ts  (sketch, not compiled yet)
import { defineObject, FieldType } from 'twenty-sdk/define';

export const FEEDBACK_UNIVERSAL_IDENTIFIER = '00000000-0000-4000-8000-000000000001';
export const FEEDBACK_NAME_FIELD_UID = '00000000-0000-4000-8000-000000000002';

export default defineObject({
  universalIdentifier: FEEDBACK_UNIVERSAL_IDENTIFIER,
  nameSingular: 'feedback',      // verify: singular == plural may be rejected; fallback 'feedbackEntry'
  namePlural: 'feedbacks',
  labelSingular: 'Feedback',
  labelPlural: 'Feedback',
  description: 'A guest rating and comment for a visit',
  icon: 'IconMessageStar',
  labelIdentifierFieldMetadataUniversalIdentifier: FEEDBACK_NAME_FIELD_UID,
  fields: [
    { universalIdentifier: FEEDBACK_NAME_FIELD_UID, type: FieldType.TEXT, name: 'name', label: 'Name', icon: 'IconAbc' },
    { universalIdentifier: '00000000-0000-4000-8000-000000000003', type: FieldType.NUMBER, name: 'rating', label: 'Rating', icon: 'IconStar' },
    { universalIdentifier: '00000000-0000-4000-8000-000000000004', type: FieldType.TEXT, name: 'comment', label: 'Comment', icon: 'IconMessage' },
    {
      universalIdentifier: '00000000-0000-4000-8000-000000000005',
      type: FieldType.SELECT, name: 'sentiment', label: 'Sentiment', icon: 'IconMoodSmile',
      isNullable: true, defaultValue: null,
      options: [
        { id: '00000000-0000-4000-8000-0000000000a1', value: 'POSITIVE', label: 'Positive', position: 0, color: 'green' },
        { id: '00000000-0000-4000-8000-0000000000a2', value: 'NEUTRAL',  label: 'Neutral',  position: 1, color: 'gray' },
        { id: '00000000-0000-4000-8000-0000000000a3', value: 'NEGATIVE', label: 'Negative', position: 2, color: 'red' },
      ],
    },
  ],
});
```

The relation to `Guest` is a separate pair of `defineField` files, exactly like `recipient-on-post-card.field.ts` and `post-cards-on-person.field.ts` in the postcard example. The pair uses `relationTargetObjectMetadataUniversalIdentifier`, `relationTargetFieldMetadataUniversalIdentifier` and `universalSettings: { relationType: RelationType.MANY_TO_ONE, onDelete: OnDeleteAction.SET_NULL, joinColumnName: 'guestId' }`.

## 8. Failure handling summary

| Failure | Behaviour |
|---|---|
| Bad CSV row | Rejected with a row number and reason. The rest of the batch continues |
| Duplicate row, webhook or event | Skipped, reported as a duplicate, 2xx |
| Bad webhook signature | 401, nothing written |
| Out-of-order loyalty event | Ignored when `occurredAt <= lastEventAt` |
| Claude 429 or 5xx | The SDK retries (max 2), then the job's `retryLimit: 2` with backoff |
| Claude refusal or invalid JSON | Keep the old insight, record `error:<reason>`, no retry |
| AI budget exhausted | Jobs exit early, and the UI shows "paused" |
| Function timeout | The job is retried by queue policy. Long scans page themselves with `enqueueJobs` and a cursor |
| Workspace out of credits (Cloud) | The platform refuses the run (402). Nothing to do in app code |
