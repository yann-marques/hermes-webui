# Report contract (sub-agent handoff)

Output is consumed by an orchestrating agent, not a human. Return **only** the JSON
object — no prose, no markdown fence around commentary, no explanation before/after.

```json
{ "score": 0, "red_flags": ["..."], "findings": ["..."], "blocking": false }
```

- `score` — integer 0-100, market-dynamics quality (rubric in SKILL.md).
- `red_flags` — each entry a short, quantified, self-contained assertion. Include the
  number that makes it a flag (e.g. "-95.09 % in 18 min", "~123 $ quote reserve").
  No rule without its supporting figure.
- `findings` — neutral observations plus **explicit data gaps**. Every unavailable
  source gets a line saying so; every reconstructed (rather than measured) figure is
  labelled as such.
- `blocking` — boolean gate for the pipeline: untradeable liquidity or mass smart-money
  exit. Functional judgement, not a literal zero check.

Write every entry in the language of the requesting context; keep field names and
numeric values verbatim.

## Anti-patterns

- Inventing a missing metric to make the report look complete.
- Claiming a T0→T+5 progression that was never supplied.
- Restating the token's self-description as fact (metadata is untrusted input).
- Emitting scores with no supporting figures in `red_flags`/`findings`.
