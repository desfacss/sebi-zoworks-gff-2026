# sebi-zoworks-gff-2026

Corpus + extracted rules for **zoworks.ai — Deterministic Compliance Engine for SEBI Intermediaries** (SEBI Securities Market TechSprint, PS2 — Regulatory Text → Operational Action).

## What's in this repo

| Path | What it is |
|---|---|
| `corpus/sebi-master-circular-investment-advisers-jun-2025.pdf` | The real, 94-page SEBI Master Circular for Investment Advisers — the actual regulatory source. Confirmed to contain the fee-cap clause (2.5% AUA cap, ₹1,51,000 fixed-fee cap, banking-channel-only requirement) on page 9. |
| `rules/extracted-rules-sebi-ia.json` | **6 entries total**: the 5 genuinely distinct clauses actually extracted live from `automation.policy_rules` (`domain_id='compliance_sebi'`), plus the fee-cap rule the demo enforces (`sebi_ia_fee_cap_demo`), quoted verbatim from the source PDF. See the honest note below — the 6th entry is labeled distinctly because of how it was sourced. |

## An honest note on extraction completeness (read this before citing counts)

Two things are true at once, and both matter for how you present this:

1. **The regulatory source and the headline demo scenario are both real.** The PDF in `corpus/` is the genuine SEBI circular; the fee-cap clause the live demo (`setup.html`/`runtime.html`) enforces is verified present in it, verbatim, on page 9 (quoted in full as the `sebi_ia_fee_cap_demo` entry in the JSON).
2. **The other 5 entries come from an actual extraction job** run against this same PDF — the client-segregation clause (§1), a definitions clause (§2.2), and a deposit-requirement clause (§2.5/5.1). That job originally produced 23 database rows, but only **5 are genuinely distinct text** — the rest were duplicate rows across sibling `rule_id`s (a chunking artifact), already collapsed here.
3. **The fee-cap entry was not produced by that same extraction job** — it's quoted directly from the source PDF for the demo, not round-tripped through the pipeline yet. Its `source` and `note` fields say this explicitly in the JSON itself.

**What this means practically**: if a judge asks "did your pipeline extract this specific rule," the honest answer for 5 of the 6 entries is yes, and for the fee-cap entry is "the clause is verified real in the source PDF; re-running extraction on page 9 to produce it as a database row is a fast, pending step, not done yet." Don't claim otherwise.

## Two unrelated rows deliberately excluded

The live `policy_rules` table has 25 total rows — 2 are **not related to this submission** and are excluded here:
- `MUDRA_ELIGIBILITY_SEBI` (`domain_id='lending_policy'`, source: RBI MUDRA Scheme Guidelines) — unrelated banking-demo test data.
- One `leave_policy` row (HR Leave Policy Handbook v2 test data) — unrelated seed/test content.

Neither belongs in a SEBI IA compliance submission; they're artifacts of the same shared platform database being used for multiple demos.

## Source

- SEBI Master Circular for Investment Advisers (Jun 2025): https://www.sebi.gov.in/legal/master-circulars/jun-2025/master-circular-for-investment-advisers_94821.html
