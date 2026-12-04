# Claim dossier — can an improvement process improve itself?

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Claim under test:** A verified improvement, inherited by the next search, produces better results than starting over at an equal budget.

This is the claim the whole RSI programme rests on. If inheritance only buys a warm start that a cold search catches up with, the word 'recursive' is decoration.

This is a **claim dossier**, not a theme folder: the bundles that support the claim and the bundles that limit or contradict it are published together, each with its signed `MANIFEST`, `MERKLE_ROOT.txt` and standalone verifier.

- **Falsifier:** A cold search at the same total evaluation budget matching or beating the inherited search on a held-out family, in both salts.
- **What it does not prove:** It does not show unbounded or compounding self-improvement, nor transfer to an external benchmark. The families are constructed; the candidate grammars are operator-declared; no external reviewer has signed.

Read [CLAIM.md](CLAIM.md) for the support/contradiction split, then [INDEX.md](INDEX.md) for all 28 sealed bundles and [SEAL_INDEX.json](SEAL_INDEX.json) for the seals.

## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-claim-inheritance && cd cain-42-claim-inheritance
pip install cryptography
python3 verify_all.py          # hashes + Merkle roots + fast verifiers + a random sample
python3 verify_all.py --full   # every bundle verifier
```

The verifier imports no CAIN code and never modifies the repository. External reviewer attestations: **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
