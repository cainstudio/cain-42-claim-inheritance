# Claim

> A verified improvement, inherited by the next search, produces better results than starting over at an equal budget.

**Why it matters.** This is the claim the whole RSI programme rests on. If inheritance only buys a warm start that a cold search catches up with, the word 'recursive' is decoration.

## What would falsify it

A cold search at the same total evaluation budget matching or beating the inherited search on a held-out family, in both salts.

## Supporting sealed bundles

- PRS-1 (`prs-pure-rsi-genesis-2026-11-29`): the first level of inheritance is real and replicated, but the random-generalisation control is the finding — the gain is extra candidates, not their structure.
- SYNTH-1 / SYNTH-2: a synthesised operator beats the declared improver; SYNTH-2's budget sweep shows the inheritance advantage is a **window** (large at B=2, parity from B=4).
- META-1: a process selected from the lineage's own measurements beats a hand-written constant, and the plateau is published.
- OEL-1 / OEL-1R: exchanging a macro completes a capability neither lineage can invent alone; the ceiling reproduces on a fresh salt.
- IOP-1 / IOP-2 / ORG-1 / ORG-2: five-process inheritance, meta-generations and cross-domain transfer.

## Contradicting or limiting sealed bundles

These are kept in the same repository on purpose. A claim that hides its counter-evidence is marketing, not evidence.

- `xlt-cross-lineage-transfer-2026-11-30` — cross-lineage transfer measured **negative**; apparent per-world headroom was not transferable.
- `clt-cross-lineage-transfer-2026-11-30`, `clt-2-open-world-cross-lineage-2026-12-01` — lineage transfer is fragile outside the near-transfer regime.
- `ceil1-nonrecursive-control-ceiling-2026-12-01` — a non-recursive control can reach the same ceiling on some families.
- `synth2-inheritance-budget-2026-11-29` — above a small budget a cold search is as good.
- `iop2-meta-research-2026-11-29` — a third meta-generation changed nothing; the improvement process plateaued.

## What this does not prove

It does not show unbounded or compounding self-improvement, nor transfer to an external benchmark. The families are constructed; the candidate grammars are operator-declared; no external reviewer has signed.

## How to check one bundle

```bash
python3 verify_all.py <bundle-name>     # full verifier for one bundle
```

Every bundle's `*_RUN_REPORT.json` (or equivalent) carries its own verdict and limits. The verdict shown in `INDEX.md` is copied as-is; it is never upgraded.
