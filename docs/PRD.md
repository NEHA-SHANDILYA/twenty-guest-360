# PRD: Twenty Guest 360

| | |
|---|---|
| Author | Neha Shandilya |
| Status | Draft, design phase |
| Last updated | 2026-12-17 |
| Target platform | Twenty app platform (`twenty` CLI 2.7x, `twenty-sdk`, `twenty-client-sdk`) |

Items marked **(verify)** are assumptions I have not yet confirmed against the Twenty source or a running instance. M0 exists to close them.

---

## 1. Problem

A multi-outlet restaurant brand usually runs three separate systems:

- **POS**: bills, items, amounts, outlet, time.
- **Loyalty**: points, tiers, redemptions.
- **Feedback**: star ratings and comments after a meal.

Each system knows the guest only by a phone number. Nobody can open one screen and answer "Who is this guest, how are they doing with us, and what should we do next?" Low ratings get lost in a dashboard, and regulars who stop coming go unnoticed until weeks later.

General-purpose CRMs (Twenty included) are built around companies, people and deals. They have no concept of a visit, an outlet or a points balance.

## 2. Solution in one line

A Twenty app that adds a restaurant data model, a Guest 360 record page, Claude-powered guest segments and next-best-actions, and service-recovery automation, all installed into a normal Twenty workspace.

## 3. Personas

**P1. Riya, Brand CRM Manager (head office)**
- Owns retention for 10 to 60 outlets.
- Needs segments to target ("lapsed regulars in Pune", "high spenders with a recent bad rating"), and needs to trust where they came from.
- Success for Riya means a few clicks from a segment to an action, and clear reasons behind every AI suggestion.

**P2. Arjun, Outlet Manager (one outlet)**
- Runs a single outlet and is on the floor most of the day, mostly on a phone.
- Needs to hear about a bad experience the same day, with enough context (regular or first-timer? what did they order?) to make a good recovery call.
- Success for Arjun means one task per real problem with the context inside it, and no duplicate tasks.

Secondary: **the data/IT person** who connects the POS export and the loyalty and feedback webhooks. They need retry-safe imports and clear errors.

## 4. Goals and non-goals

### Goals
1. Model guests, visits, outlets, loyalty and feedback as first-class Twenty objects.
2. Show each guest on one page with history, value, loyalty and sentiment.
3. Use Claude to produce **structured** segments, tags and a next-best-action, with a reason and a confidence value.
4. Turn low ratings into owned, assigned tasks automatically.
5. Make imports and webhooks idempotent: replaying any input changes nothing.
6. Ship as an installable Twenty app with no fork of Twenty.

### Non-goals (v1)
- Running loyalty itself (earning or burning points). The app mirrors balances from the loyalty system of record.
- Sending campaigns (SMS, WhatsApp, email). The app produces segments and tasks only.
- Real-time POS integration. v1 uses CSV batches, with webhooks only for loyalty and feedback.
- Multi-currency. All amounts are INR in v1.
- Marketplace listing. A private (tarball) deploy is enough. A public listing is a stretch goal.

## 5. Licensing

**Why this app can be MIT while Twenty is AGPLv3.** Three things combine:

1. **The toolkit itself is MIT.** The root `LICENSE` says that certain packages are MIT instead of AGPLv3: "the application development toolkit (the twenty CLI, twenty-sdk, twenty-client-sdk, create-twenty-app, twenty-shared), the twenty-ui component library, and the applications under packages/twenty-apps". I checked the `LICENSE` files and `package.json` licence fields for `twenty-sdk`, `twenty-client-sdk`, `twenty-shared`, `twenty-ui`, `twenty-cli` and `create-twenty-app`. All say MIT. The official examples (for example `hello-world/package.json`) are also `"license": "MIT"`.
2. **The "Twenty Application Exception"** is an additional permission under AGPLv3 section 7. It defines **Application Interfaces** as the REST and GraphQL APIs and webhooks, the app manifest and config formats, logic functions run by the function runtime, front components rendered by the component renderer, and the published SDKs. It defines an **Application** as a work that "interacts with Twenty through the Application Interfaces and ... does not otherwise incorporate or modify the source code of Twenty". Developing, conveying or hosting such an Application "does not, by itself, cause the Application to be governed by the AGPLv3". Clause 3 adds that bundling the app with repository libraries through the **official build tooling** does not spread AGPL to the app either.
3. **The limits.** The exception "does not apply to Twenty itself". If I modify Twenty, my modified version is fully AGPLv3, including section 13 (offer the source to network users). It also grants no trademark rights.

**What this means for the project.**
- Guest 360 uses only `twenty-sdk`, `twenty-client-sdk`, `twenty-ui`, the GraphQL and REST APIs, and the `twenty` CLI build. It qualifies as an Application, so MIT is allowed.
- Do not copy code from `packages/twenty-server` or `packages/twenty-front` into this repo. Reading it to learn is fine.
- Do not call the app "Twenty" or use the Twenty logo as the app's own brand. "Guest 360 for Twenty" is descriptive use (verify against `.github/TRADEMARK.md` before any listing).
- `@anthropic-ai/sdk` is MIT. Any added runtime dependency must have a permissive licence.

I am not a lawyer. This is an engineering reading of the licence text on `main` as of 2026-12-17.

## 6. Functional requirements

### Data model and setup
- **FR-1** The app declares five custom objects, `Outlet`, `Guest`, `Visit`, `LoyaltyAccount` and `Feedback`, using `defineObject`, plus relation fields using `defineField` with `FieldType.RELATION`.
- **FR-2** The app ships list views (`defineView`) and sidebar entries (`defineNavigationMenuItem`) for Guests, Visits, Outlets and Feedback.
- **FR-3** The app declares a least-privilege role (`defineRole`), set as `defaultRoleUniversalIdentifier` in `defineApplication`. The role covers read and write on its own objects, create on `task` and `taskTarget`, and read on `workspaceMember`. It has no destroy rights.
- **FR-4** Every entity has a hard-coded, stable `universalIdentifier` (UUID v4) that never changes after first release.

### Ingestion
- **FR-5** POS CSV import: a local script reads a CSV in the format of `data/sample-pos-export.csv` and sends batches to an authenticated app route (`httpRouteTriggerSettings`, `isAuthRequired: true`).
- **FR-6** Guest matching uses a normalised phone number (E.164, `+91` default) as the primary key and email as the secondary key. A guest is created on first sight.
- **FR-7** Every `Visit` has a `sourceRecordKey` = `sha256(source | outletCode | billNo)`. If a visit with that key already exists, the row is skipped and counted as a duplicate. Re-importing the same file creates nothing new.
- **FR-8** The import response reports `created`, `updated`, `skipped_duplicate` and `rejected` counts, plus row-level errors (bad phone number, unknown outlet code, unparseable date).
- **FR-9** Loyalty webhook endpoint (`/s/guest360/webhooks/loyalty`) accepts `loyalty.account.updated` events from `medusa-loyalty-ledger`. It verifies an HMAC-SHA256 signature using a server variable secret and upserts `LoyaltyAccount` by `externalAccountId`. An event older than the stored `lastEventAt` is ignored, so out-of-order delivery cannot roll the balance back.
- **FR-10** Feedback webhook endpoint (`/s/guest360/webhooks/feedback`) accepts `feedback.submitted` events from `formbricks-feedback-intelligence`. It upserts `Feedback` by `externalFeedbackId` and links the guest, outlet and, where possible, the visit.
- **FR-11** All webhook handlers return 2xx on duplicates (so the sender stops retrying) and 4xx on bad signatures or bad payloads.

### Guest 360 view
- **FR-12** The `Guest` record page (`definePageLayout`, type `RECORD_PAGE`) has a **360** tab that holds a front component widget, plus the standard Fields tab.
- **FR-13** The 360 widget shows a profile header, KPIs, a visit timeline, loyalty, feedback and AI insight (spec in §8).
- **FR-14** A command menu item (`defineCommandMenuItem`, `availabilityType: 'RECORD_SELECTION'` on Guest) labelled **Refresh insight** re-runs enrichment for the selected guests.

### AI enrichment
- **FR-15** When a `Visit` or `Feedback` is created, the affected guest is queued for tagging (Haiku). The queue is debounced per guest (spec in §9).
- **FR-16** Tagging writes `segment`, `aiTags`, `nextBestAction`, `nbaReason`, `aiConfidence`, `enrichedAt`, `enrichmentModel` and `enrichmentInputHash` to the Guest.
- **FR-17** **Summarise** (Sonnet) runs only when a user asks (command menu or the 360 widget button) and writes `aiSummary`.
- **FR-18** Enrichment is skipped when the input hash has not changed since the last run.
- **FR-19** A workspace-level daily token budget is enforced. Once it is exhausted, enrichment stops and the 360 widget shows "Insight paused: daily AI budget reached".
- **FR-20** Feedback comments get `sentiment` and `topics` from the same Haiku call that tags the guest.

### Triggers and workflows
- **FR-21** **Low rating → task.** When a `Feedback` is created with `rating <= 2`, create one `Task` assigned to the outlet's manager, linked to the guest (spec in §10).
- **FR-22** **Lapsed regulars.** A nightly cron marks guests with 4 or more visits and no visit in 45 days as `segment = LAPSED_REGULAR` and adds them to a "Lapsed regulars" view.
- **FR-23** **VIP welcome-back.** When a Visit is created for a guest in the `VIP` segment, add a timeline note to the guest. (Stretch goal.)

### Operations
- **FR-24** Install hook (`post-install`) seeds nothing by default. A separate `seed-demo` function (run with `twenty app exec --name seed-demo`) loads demo outlets.
- **FR-25** Every function logs a structured line (`fn`, `workspaceId`, `count`, `durationMs`, `tokensIn`, `tokensOut`) that `twenty app logs` can read. Logs never include phone numbers or emails.

## 7. Data model

Notation: `TYPE` refers to the Twenty `FieldType`. Relations use `defineField` with `RelationType.MANY_TO_ONE` on the child and `ONE_TO_MANY` on the parent, as in the official postcard example.

### Outlet
| Field | Type | Notes |
|---|---|---|
| name | TEXT | Label identifier |
| code | TEXT | External key used by POS, e.g. `BLR-IND-01`. Unique (verify that field-level unique is supported for app objects; otherwise enforce in the ingest function) |
| city | TEXT | |
| address | ADDRESS | |
| manager | RELATION → `workspaceMember` (MANY_TO_ONE) | Task assignee. (verify that an app can relate to `workspaceMember`; fallback is a `managerEmail` field (EMAILS) resolved at runtime) |
| visits, feedback | RELATION (ONE_TO_MANY) | Reverse sides |

### Guest
| Field | Type | Notes |
|---|---|---|
| name | FULL_NAME | Label identifier |
| phones | PHONES | Primary phone is the match key |
| emails | EMAILS | |
| phoneKey | TEXT | `sha256(E.164 phone)`. Used for matching and in AI prompts instead of the raw number |
| homeOutlet | RELATION → Outlet (MANY_TO_ONE) | The outlet with the most visits, recomputed on ingest |
| firstVisitAt, lastVisitAt | DATE_TIME | Maintained by the ingest function |
| visitCount | NUMBER | `formula: count(visits)` (verify formula support for app-declared fields) |
| lifetimeSpend | CURRENCY | `formula: sum(visits.billAmount.amountMicros)`, INR (verify) |
| avgRating | NUMBER (float) | Maintained when feedback arrives |
| marketingConsent | BOOLEAN | Default false. The AI never suggests a marketing action when this is false |
| segment | SELECT | `NEW`, `REGULAR`, `VIP`, `AT_RISK`, `LAPSED_REGULAR`, `DETRACTOR`, `UNKNOWN` |
| aiTags | ARRAY | e.g. `weekend-family`, `late-night-delivery`, `veg-preference` |
| nextBestAction | SELECT | See §9.3 |
| nbaReason | TEXT | One sentence, at most 200 characters |
| aiConfidence | NUMBER (float, 0 to 1) | |
| aiSummary | RICH_TEXT | Sonnet output |
| enrichedAt | DATE_TIME | |
| enrichmentModel | TEXT | e.g. `claude-haiku-5-5` |
| enrichmentInputHash | TEXT | Used to skip unchanged inputs |

### Visit
| Field | Type | Notes |
|---|---|---|
| name | TEXT | Label, e.g. `BLR-IND-01 · #A1023`. Required as the label identifier |
| guest | RELATION → Guest (MANY_TO_ONE, onDelete SET_NULL) | |
| outlet | RELATION → Outlet (MANY_TO_ONE) | |
| visitedAt | DATE_TIME | |
| billNo | TEXT | |
| billAmount | CURRENCY | INR, `amountMicros` |
| channel | SELECT | `DINE_IN`, `TAKEAWAY`, `DELIVERY` |
| covers | NUMBER (int) | Party size |
| itemsSummary | TEXT | Semicolon-separated item names from POS |
| paymentMode | SELECT | `UPI`, `CARD`, `CASH`, `WALLET` |
| source | SELECT | `POS_CSV`, `WEBHOOK`, `MANUAL` |
| sourceRecordKey | TEXT | Idempotency key (FR-7) |

### LoyaltyAccount
| Field | Type | Notes |
|---|---|---|
| name | TEXT | Label, e.g. program name and tier |
| guest | RELATION → Guest (MANY_TO_ONE) | One account per guest per program, enforced in code |
| externalAccountId | TEXT | Key in the loyalty system |
| programName | TEXT | |
| tier | SELECT | `BASE`, `SILVER`, `GOLD`, `PLATINUM` |
| pointsBalance | NUMBER (int) | Mirrored, never computed here |
| lifetimePoints | NUMBER (int) | |
| pointsExpiringAt | DATE_TIME | Nullable |
| lastEventAt | DATE_TIME | Guard against out-of-order updates (FR-9) |
| sourceSystem | TEXT | e.g. `medusa-loyalty-ledger` |

### Feedback
| Field | Type | Notes |
|---|---|---|
| name | TEXT | Label, e.g. `★2 · BLR-IND-01 · 2026-12-02` |
| guest | RELATION → Guest (MANY_TO_ONE) | |
| outlet | RELATION → Outlet (MANY_TO_ONE) | |
| visit | RELATION → Visit (MANY_TO_ONE) | Nullable |
| rating | NUMBER (int 1 to 5) | Plus a `defineValidationRule` for 1 to 5. (Twenty has a `RATING` type, but its stored values are enum-like. Verify before choosing it) |
| comment | TEXT | |
| submittedAt | DATE_TIME | |
| channel | SELECT | `QR`, `SMS_LINK`, `WHATSAPP`, `IN_APP` |
| externalFeedbackId | TEXT | Idempotency key |
| sentiment | SELECT | `POSITIVE`, `NEUTRAL`, `NEGATIVE`, set by AI |
| topics | ARRAY | e.g. `wait-time`, `food-temperature`, `staff`, set by AI |
| followUpStatus | SELECT | `NONE`, `TASK_CREATED`, `RESOLVED` |

### Relations summary
```
Outlet 1──* Visit *──1 Guest 1──* Feedback *──1 Outlet
                 Guest 1──* LoyaltyAccount
          Visit 1──* Feedback (optional)
Outlet *──1 workspaceMember (manager)          (verify)
Task ──(taskTarget)── Guest                    (verify that taskTarget can point at app objects)
```

### Design decision: custom `Guest` vs extending `Person`
Twenty's marketplace review asks apps to "reuse native objects ... where appropriate". Extending the standard `Person` (with `defineField` on `STANDARD_OBJECT_UNIVERSAL_IDENTIFIERS.person`) would be the native choice. I chose a custom `Guest` for v1 because:
- Restaurant guests are consumers at high volume, and most never become business contacts. Mixing them into `Person` would clutter sales views.
- Uninstalling the app removes `Guest` cleanly. Fields added to `Person` would also be removed, but the person rows themselves would stay behind.
- PII rules (consent, hashed phone) are easier to reason about on a dedicated object.

I will revisit this before any marketplace submission. The trade-off is a good interview topic.

## 8. Guest 360 view spec

**Placement:** the `Guest` record page has a **360** tab, set as the first tab (`definePageLayout` → tab → widget `type: 'FRONT_COMPONENT'`). The front component declares `widgetAvailability: { pageLayoutType: PageLayoutType.RECORD_PAGE, objectUniversalIdentifiers: [GUEST_UID] }`.

**Data load:** one call to the app route `/s/guest360/guest-360` with `{ guestId }`, made with `RestApiClient` from `twenty-client-sdk/rest`. The logic function runs one `CoreApiClient` query with nested relations (see ARCHITECTURE §5) and returns a view model. Target: p95 under 800 ms for a guest with 200 visits.

**Layout (top to bottom):**
1. **Header:** name, segment chip, tags, home outlet, consent badge. Phone is masked as `+91 ••••• •4321`.
2. **KPI row:** visits, lifetime spend (₹), average bill, average rating, days since last visit, loyalty tier and points.
3. **Insight card:** next-best-action, its reason, a confidence bar, "Updated 3h ago · claude-haiku-5-5", and buttons **Refresh** and **Summarise** (Sonnet). If the summary exists, it appears below as 3 to 5 bullets.
4. **Visit timeline:** last 20 visits with date, outlet, channel, amount and items. Visits with linked feedback show the stars inline.
5. **Feedback list:** last 10 entries with rating, sentiment, topics, comment, and a link to the follow-up task if one exists.
6. **Loyalty panel:** one row per account with tier, balance, lifetime points, expiry, and last sync time.

**Empty and error states:** no visits shows "No visits imported yet". AI budget exhausted shows the FR-19 message. A failed load shows a retry button and an error code. Never show a blank widget.

**UI kit:** `twenty-ui` components (`Section`, typography, chips) and `useTheme`, as the marketplace review asks.

## 9. AI enrichment spec

### 9.1 Models and when each runs
| Job | Model | Trigger | Effort | Max output |
|---|---|---|---|---|
| Tag + segment + NBA + feedback sentiment | `claude-haiku-5-5` | Debounced on Visit or Feedback create, and the nightly cron for stale guests | `low` | 600 tokens |
| Guest summary | `claude-sonnet-5-5` | User clicks Summarise / Refresh insight | `medium` | 1,200 tokens |

Calls go straight to the Claude Messages API from a logic function using `@anthropic-ai/sdk`, with the key in the server variable `ANTHROPIC_API_KEY`. Twenty also offers `ai.generate` (from `twenty-sdk/logic-function`). It uses the workspace's configured model and bills Twenty credits, but it does not let me pin a specific Claude model (verify). I will keep a thin `LlmPort` interface so that either backend can be swapped in.

### 9.2 Input (built server-side, PII-minimised)
```jsonc
{
  "guestRef": "g_7f3a…",              // phoneKey prefix, never the phone or email
  "firstName": "Aditi",                // first name only; never sent if consent is false (see 9.5)
  "marketingConsent": true,
  "stats": { "visits": 9, "spendInr": 14250, "avgBillInr": 1583,
             "daysSinceLast": 12, "avgRating": 3.8, "channels": {"DINE_IN": 6, "DELIVERY": 3} },
  "recentVisits": [ { "date": "2026-12-02", "outlet": "BLR-IND-01", "channel": "DINE_IN",
                      "amountInr": 1840, "covers": 4, "items": ["Paneer Tikka", "Dal Makhani"] } ],
  "loyalty": { "tier": "SILVER", "points": 820, "expiringPoints": 200, "expiresInDays": 9 },
  "recentFeedback": [ { "date": "2026-12-02", "rating": 2, "comment": "Food came cold" } ],
  "allowedActions": ["THANK_YOU_NOTE", "SERVICE_RECOVERY_CALL", "WIN_BACK_OFFER", "POINTS_EXPIRY_NUDGE",
                     "TIER_UPGRADE_NUDGE", "INVITE_TO_REVIEW", "NO_ACTION"]
}
```
The input is capped at the last 20 visits and the last 10 feedback entries. Feedback comments are truncated to 500 characters, and phone numbers and emails inside comments are replaced with `[redacted]` before sending.

### 9.3 Output JSON schema (tagging)
The schema is enforced with structured outputs (`output_config.format` with a JSON schema). The response is also validated again in code before anything is written.
```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["segment", "tags", "nextBestAction", "reason", "confidence", "feedback"],
  "properties": {
    "segment": { "enum": ["NEW", "REGULAR", "VIP", "AT_RISK", "LAPSED_REGULAR", "DETRACTOR", "UNKNOWN"] },
    "tags": { "type": "array", "maxItems": 6, "items": { "type": "string", "pattern": "^[a-z0-9-]{2,30}$" } },
    "nextBestAction": { "enum": ["THANK_YOU_NOTE", "SERVICE_RECOVERY_CALL", "WIN_BACK_OFFER",
                                  "POINTS_EXPIRY_NUDGE", "TIER_UPGRADE_NUDGE", "INVITE_TO_REVIEW", "NO_ACTION"] },
    "reason": { "type": "string", "maxLength": 200 },
    "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "feedback": {
      "type": "array",
      "items": {
        "type": "object", "additionalProperties": false,
        "required": ["index", "sentiment", "topics"],
        "properties": {
          "index": { "type": "integer" },
          "sentiment": { "enum": ["POSITIVE", "NEUTRAL", "NEGATIVE"] },
          "topics": { "type": "array", "maxItems": 4, "items": { "type": "string" } }
        }
      }
    }
  }
}
```
**Hard rules applied in code after the model responds** (the model cannot override them):
- If `marketingConsent` is false, `WIN_BACK_OFFER`, `POINTS_EXPIRY_NUDGE` and `TIER_UPGRADE_NUDGE` become `NO_ACTION`.
- A rating of 2 or lower in the last 14 days forces `SERVICE_RECOVERY_CALL`, regardless of the model.
- If `confidence < 0.5`, the segment is stored but the NBA is shown as "Low confidence" in the UI.

**Summary output** (Sonnet) is `{ "bullets": string[3..5], "watchOut": string | null }`, each bullet at most 160 characters.

### 9.4 Cost limits
Prices from Anthropic's published list (checked 2026-12-17; prices change, so re-check before quoting):
- Haiku 5.5: $0.10 per million input tokens and $0.50 per million output tokens (for prompts up to 100K tokens).
- Sonnet 5.5: $2 per million input tokens and $10 per million output tokens.

| Job | Est. tokens (in / out) | Est. cost per call |
|---|---|---|
| Tagging (Haiku) | ~1,800 / ~350 (output includes thinking) | ~$0.0004 |
| Summary (Sonnet) | ~2,500 / ~600 | ~$0.011 |

For a brand with 20,000 active guests, about 30,000 tagging runs a month costs roughly $12. 1,000 summaries cost roughly $11. That is low, but there are still guard rails:
- **Daily budget per workspace:** `AI_DAILY_TOKEN_BUDGET` (default 2M tokens), counted in the app's KV store (`kv` from `twenty-sdk/logic-function`) under `ai-budget:<yyyy-mm-dd>`. Exceeding it stops all AI jobs until UTC midnight (FR-19).
- **Debounce:** enqueue with `jobId: enrich-<guestId>-<inputHash>` and `delayMs: 10 min`, so a burst of 5 visits leads to one call.
- **Skip unchanged:** FR-18 input hash.
- **Prompt caching:** the system prompt and allowed-actions list form a stable prefix (verify that it meets Haiku's minimum cacheable length; if not, skip caching).
- **Nightly backfill** runs through the Message Batches API (50% cheaper) when more than 500 guests are stale. (Stretch goal.)
- **Rate:** `enqueueJobs` with a `limiter` (for example 30 runs per minute) to stay under the API rate limit.

### 9.5 PII and safety
- Phone numbers and emails are never sent to Claude. The guest is identified by `guestRef` (a hashed prefix). The first name is sent only when `marketingConsent` is true. Otherwise the input carries no name at all.
- Comments are scrubbed with a regex for phone numbers and emails before sending.
- No prompt or response bodies appear in logs, only token counts and the hash.
- `stop_reason` is checked before parsing. On `refusal` or invalid JSON, the guest keeps its previous enrichment, `enrichmentModel` is set to `error:<reason>`, and no retry loop starts.
- For Sonnet 5.5 calls, enable the server-side refusal fallback (`fallbacks: "default"` with beta `server-side-fallback-2026-07-01`). Haiku 5.5 has no server-side fallback, so a refusal is just recorded.
- The marketplace "Privacy" checklist asks for this, so the README will state what data leaves the workspace (minimised guest stats and redacted comments), where it goes (Anthropic API), and how long Anthropic keeps it (per its API data policy; link it).
- Outputs are suggestions for staff. Nothing is sent to guests automatically.

### 9.6 Quality checks
`evals/` holds 30 hand-labelled synthetic guests. M4 is done when segment accuracy is at least 80%, NBA agreement is at least 75%, schema validity is 100%, and the hard rules are never violated.

## 10. Triggers and workflows

| # | Name | Mechanism | Details |
|---|---|---|---|
| T1 | Enrich on new data | Logic function with `eventTriggerSettings: { on: 'recordEvent', objectUniversalIdentifier: VISIT_UID, action: 'created', batchMode: true }` (and the same for Feedback) | Collects distinct guest ids from `batch.events`, then calls `enqueueJobs` to the enrich function with debounced job ids |
| T2 | Low rating → task | Logic function with `eventTriggerSettings: { on: 'recordEvent', objectUniversalIdentifier: FEEDBACK_UID, action: 'created', condition: 'rating <= 2' }` | Loads the outlet and its manager, creates a `Task` (title "Call back {firstName}: ★{rating} at {outlet}", body includes the last visit and the comment, due in 24h, assignee is the manager) and a `taskTarget` linking it to the Guest (verify). Sets `followUpStatus = TASK_CREATED`. Idempotent on `event.eventId`: the task body contains `feedback:{id}`, and a KV marker `task-for-feedback:{id}` is checked first |
| T3 | Lapsed regulars | Logic function with `cronTriggerSettings: { pattern: '30 2 * * *', spreadMs: 3600000 }` (02:30 + spread) | Pages through guests with `visitCount >= 4` and `lastVisitAt < now-45d`, using `enqueueJobs` to call itself with a cursor. Sets segment, then queues enrichment |
| T4 | Refresh insight | `defineCommandMenuItem` → headless front component → `RestApiClient.post('/s/guest360/enrich', { guestIds })` | Runs as the clicking user (their role intersected with the app role) |
| T5 | Ingest routes | `httpRouteTriggerSettings` (`/guest360/ingest/visits`, `/guest360/webhooks/loyalty`, `/guest360/webhooks/feedback`) | Visit ingest needs auth. Webhooks use `isAuthRequired: false` plus HMAC, reading the signature header through `forwardedRequestHeaders` |

**Why T2 is a logic function and not a `defineWorkflow`:** Twenty recommends shipping a native workflow when built-in steps can do the job, because users can then inspect and duplicate it. A `DATABASE_EVENT` trigger with a `filter`, a `FIND_RECORDS` step for the outlet, and a `CREATE_RECORD` step for the task might be enough. **M3 spike:** try the workflow version first. If the assignee and task-target wiring work through `{{…}}` variables, ship the workflow. Otherwise keep the logic function. Either way, the result goes in an ADR.

**Retry defaults (from Twenty docs):** database-event runs retry 3 times, cron 10 times, `enqueueJobs` 0 unless set. Enrich jobs set `retryLimit: 2` with backoff. A failed-for-good job is recorded and does not retry forever.

## 11. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Idempotency.** Replaying any CSV, webhook or event produces no duplicates (tested in CI by importing the sample twice) |
| NFR-2 | **Ingest throughput.** 10,000 CSV rows in under 5 minutes on a local instance (batches of 200 rows per route call) |
| NFR-3 | **Guest 360 latency.** p95 under 800 ms for the view-model route (the AI calls are async and excluded) |
| NFR-4 | **Function limits.** Each run stays within its `timeoutSeconds` (ingest 30s, enrich 60s, trigger 10s). Long work is paged through `enqueueJobs` |
| NFR-5 | **Least privilege.** The app role can never destroy records, and never reads objects it doesn't need |
| NFR-6 | **PII.** No raw phone or email in logs or LLM prompts (unit-tested on the prompt builder) |
| NFR-7 | **Compatibility.** `engines.twenty` is declared in `package.json`, and CI runs against the pinned version |
| NFR-8 | **Testability.** Unit tests (vitest) for the normaliser, hashing, prompt builder and output guard. An integration test installs the app on `twenty local start --test` (port 2021) |
| NFR-9 | **Cost.** AI spend per workspace is capped (§9.4) and visible in logs |
| NFR-10 | **Uninstall.** `twenty app uninstall` leaves no orphan data outside app-owned objects (KV entries excepted, verify cleanup) |

## 12. Success metrics

**Demo and portfolio metrics (measurable now):**
- From a clean machine to a working Guest 360 page with sample data in 15 minutes or less, following the README.
- Importing the sample CSV twice gives the same record counts (20 rows, including one deliberate duplicate, gives 19 visits).
- Eval set: segment accuracy at least 80%, NBA agreement at least 75%, schema validity 100%.
- Tagging cost per guest under $0.001, measured from `usage` in logs.

**Product metrics (what a real brand would track):**
- Median time from a low rating to the manager's first action (target: same day).
- Share of low ratings with a follow-up task (target: 100%).
- Win-back rate: share of `LAPSED_REGULAR` guests who visit within 30 days of an action.
- Acceptance rate: share of AI next-best-actions that staff act on.

## 13. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Twenty app platform changes quickly (`create-twenty-app` was already retired; the trigger setting `databaseEventTriggerSettings` is deprecated in favour of `eventTriggerSettings`) | High | Medium | Pin `twenty-sdk` and `engines.twenty`, re-check docs every milestone, keep entity files small |
| App relations to standard objects (`workspaceMember`, `taskTarget`) behave differently than assumed | Medium | Medium | M0/M3 spikes. Fallbacks: manager email field, and a task link in the body |
| Formula fields not available for app objects | Medium | Low | Maintain `visitCount` and `lifetimeSpend` in the ingest function |
| LLM output is wrong or overconfident | Medium | Medium | Strict schema, code-level hard rules, confidence display, eval set |
| PII leakage to the LLM | Low | High | Prompt builder that only allows listed fields, unit tests, redaction |
| Cost runaway from an event storm (bulk import fires thousands of events) | Medium | Medium | `batchMode`, debounced job ids, daily budget, limiter |
| Licence misunderstanding | Low | High | §5. Never copy server code. Read TRADEMARK.md before naming |
| Scope creep (campaign sending, real POS APIs) | High | Medium | Non-goals list. Stretch goals only after M5 |

## 14. Milestones

| Milestone | Scope | Acceptance criteria |
|---|---|---|
| **M0 Foundations** (week 1) | Local Twenty, app scaffold, close the open questions | `twenty local start` runs. `twenty app init` scaffold committed. `twenty app apply --create` installs a placeholder object. `twenty doctor` passes. Spike notes in `docs/adr/0001-platform-spikes.md` answer: field uniqueness, formula fields on app objects, relation to `workspaceMember`, `taskTarget` on app objects, whether `ai.generate` can pick a model, and the exact GraphQL filter/orderBy syntax for app objects (`twenty api graphql`) |
| **M1 Data model** (week 2) | 5 objects, relations, views, nav, role, demo seed | `twenty app plan` shows a clean diff. All objects are visible in the sidebar. `seed-demo` creates 4 outlets. The role has no destroy rights. Unit tests for the phone normaliser pass |
| **M2 Ingestion** (weeks 3–4) | POS CSV importer + ingest route, loyalty and feedback webhooks with HMAC | Importing `sample-pos-export.csv` gives 19 visits and the expected guest count. A second import creates 0 records. A webhook with a bad signature gets 401. A replayed webhook gets 200 with no change. An out-of-order loyalty event is ignored |
| **M3 Triggers + Guest 360 view** (weeks 5–6) | T2 low-rating task, T3 lapsed cron, 360 page layout + front component | A 2-star feedback creates exactly 1 task for the right manager, even if the event is replayed. Running the cron manually (`twenty app exec`) marks the expected lapsed guests. The 360 tab renders all six sections with sample data, and the view-model route p95 is under 800 ms locally |
| **M4 AI enrichment** (weeks 7–8) | Haiku tagging, Sonnet summary, budget, PII guard, evals | Eval targets in §9.6 are met. Logs show token counts and no PII. The budget stop works (tested with a tiny budget). An unchanged guest is skipped. Refusal and invalid-JSON paths are tested with mocks |
| **M5 Hardening + release** (weeks 9–10) | CI, integration test, docs, demo video, private publish | CI is green (lint, typecheck, unit, integration against `twenty local start --test`). `twenty app publish --private --remote <name>` succeeds. A 3-minute demo video is recorded. README has a privacy section. Optional: npm publish with the `twenty-app` keyword |
