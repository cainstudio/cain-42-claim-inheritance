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
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 27 of 28 PASS, 0 FAIL, 0 PARTIAL, 1 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `meta-meta-recursive-improvement-2026-11-29` | UNSUPPORTED | verifier_imports_withheld_code:cain |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

