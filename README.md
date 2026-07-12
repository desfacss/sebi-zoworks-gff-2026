# sebi-zoworks-gff-2026

Corpus + extracted rules for **zoworks.ai — Deterministic Compliance Engine for SEBI Intermediaries** (SEBI Securities Market TechSprint, PS2 — Regulatory Text → Operational Action).

## What's in this repo

| Path | What it is |
|---|---|
| `corpus/sebi-master-circular-investment-advisers-jun-2025.pdf` | The real, 94-page SEBI Master Circular for Investment Advisers — the actual regulatory source used for extraction. Confirmed to contain the fee-cap clause (2.5% AUA cap, ₹1,51,000 fixed-fee cap, banking-channel-only requirement) on page 9. |
| `rules/extracted-rules-sebi-ia.json` | 23 rows, exported live from `automation.policy_rules` (`domain_id='compliance_sebi'`) in the zoworks.ai platform database — the actual output of the Cognitive Interface extraction stage against this PDF. |
| `rules/extracted-rules-sebi-ia-deduplicated.json` | The same data collapsed to its **5 genuinely distinct clauses** (see honest note below) — the cleaner reference if you want to read what was actually extracted, not how many rows exist. |

## An honest note on extraction completeness (read this before citing counts)

Two things are true at once, and both matter for how you present this:

1. **The regulatory source and the headline demo scenario are both real.** The PDF in `corpus/` is the genuine SEBI circular; the fee-cap clause the live demo (`setup.html`/`runtime.html`) enforces is verified present in it, verbatim, on page 9.
2. **The extraction run captured in `rules/` is a partial, earlier pass** — it covers the client-segregation clause (§1), a definitions clause (§2.2), and a deposit-requirement clause (§2.5/5.1), but **does not yet include the fee-cap clause itself**. The 23 rows also collapse to only **5 truly distinct clauses** — the same text is duplicated across sibling `rule_id`s (`_0` through `_6`, `_7` etc.), which looks like a chunking artifact in that extraction run, not 23 independently-extracted rules.

**What this means practically**: the demo's fee-cap enforcement (Scenario A, the hero of both the pitch deck and the live click-through demo) is real regulation, correctly modeled, and matches the actual clause text — but it was authored directly rather than round-tripped through this specific extraction job. If a judge inspects this repo's `rules/` JSON expecting to find the fee-cap rule already extracted, they won't — yet. **Before submission, either**:
- Re-run the Cognitive Interface extraction against page 9 specifically so the fee-cap clause lands in `policy_rules` for real, and re-export this file — this is the more defensible option and shouldn't take long since the pipeline and PDF are both already working; or
- Keep this repo as the honest "extraction sample" evidence (proves the pipeline runs on the real corpus) and be ready to say exactly what's above if asked — don't claim the fee-cap rule came from this exact JSON.

## Two rows deliberately excluded

The live `policy_rules` table has 25 total rows, not 23 — the other 2 are **not related to this submission** and are excluded from both JSON files here:
- `MUDRA_ELIGIBILITY_SEBI` (`domain_id='lending_policy'`, source: RBI MUDRA Scheme Guidelines) — unrelated banking-demo test data.
- One `leave_policy` row (HR Leave Policy Handbook v2 test data) — unrelated seed/test content.

Neither belongs in a SEBI IA compliance submission; they're artifacts of the same shared platform database being used for multiple demos.

## Source

- SEBI Master Circular for Investment Advisers (Jun 2025): https://www.sebi.gov.in/legal/master-circulars/jun-2025/master-circular-for-investment-advisers_94821.html
