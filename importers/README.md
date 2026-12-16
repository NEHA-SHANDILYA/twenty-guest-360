# importers/ (planned)

Scripts that run **outside** Twenty and push data into the app's routes. These are stubs until M2.

| Path | Purpose | Status |
|---|---|---|
| `pos-csv/import.mjs` | Read a POS CSV (format: `../data/sample-pos-export.csv`), normalise phones to E.164, compute `sourceRecordKey = sha256(source\|outlet_code\|bill_no)`, POST batches of 200 to `/s/guest360/ingest/visits` | Planned (M2) |
| `webhooks/contracts.md` | Payload and signing contracts for `medusa-loyalty-ledger` and `formbricks-feedback-intelligence` | Planned (M2) |
| `webhooks/send-sample.mjs` | Signs (HMAC-SHA256 over the raw body, header `x-guest360-signature`) and sends sample events | Planned (M2) |

## Expected result for the sample file

| | Count |
|---|---|
| CSV rows | 20 |
| Visits created (first import) | 19 (bill `A1049` at `BLR-IND-01` appears twice) |
| Guests created | 10 (Aditi Rao's phone appears in four formats and must match one guest) |
| Visits created (second import) | 0 |

## Draft webhook envelopes (to be finalised in M2)

```json
{ "id": "evt_01J...", "type": "loyalty.account.updated", "occurredAt": "2026-12-14T10:00:00Z",
  "data": { "externalAccountId": "la_123", "phone": "+919000010001", "programName": "Masala Rewards",
            "tier": "SILVER", "pointsBalance": 820, "lifetimePoints": 2140, "pointsExpiringAt": "2026-12-26T00:00:00Z" } }
```

```json
{ "id": "evt_01J...", "type": "feedback.submitted", "occurredAt": "2026-12-02T22:10:00Z",
  "data": { "externalFeedbackId": "fb_987", "phone": "+919000010001", "outletCode": "BLR-IND-01",
            "billNo": "A1049", "rating": 2, "comment": "Food came cold", "channel": "SMS_LINK" } }
```

The phone number is used only for matching inside the app. It is hashed into `phoneKey` and never sent to the LLM.
