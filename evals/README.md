# evals/ (planned, M4)

A small golden set that checks the AI enrichment before any prompt or model change ships.

- `golden-guests.jsonl`: 30 synthetic guests (the PII-minimised input format from `docs/PRD.md` §9.2), each with a hand-labelled `expectedSegment` and `expectedNextBestAction`. It includes edge cases: no consent, a recent 2-star rating, a single visit, a lapsed regular, and mixed-language comments ("khana thanda tha").
- `run.mjs`: calls the same prompt builder and output guard the app uses, then prints:
  - segment accuracy (target ≥ 80%)
  - next-best-action agreement (target ≥ 75%)
  - schema validity (target 100%)
  - hard-rule violations (target 0)
  - total tokens and estimated cost (stops at `EVAL_MAX_USD`)
- `results/` (git-ignored): one JSON report per run.

Running the evals costs real API money. With Haiku 5.5 at $0.10 / $0.50 per million tokens, one full run should cost well under $0.05. Check `EVAL_MAX_USD` first anyway.
