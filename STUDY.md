# e251-costseq-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000201 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T11:10:33Z |
| Merkle root | `1cd24bd7bfaec080ee55308c28910c36c331b9335fcb4434e1ab521c738b0d80` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 34 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e251-costseq-2026-11-25/`.

## Contents

- `E251_ACCEPTANCE_REGISTRY.json`
- `E251_DEVIATIONS.json`
- `E251_EXTERNAL_REVIEW_STATUS.json`
- `E251_FINAL_REPORT.md`
- `E251_LIMITATIONS.md`
- `E251_MANIFEST.json`
- `E251_NEXT_RESEARCH_PLAN.md`
- `E251_OMEGA_SEAL.json`
- `E251_PREREGISTRATION.json`
- `E251_PREREGISTRATION_FREEZE.json`
- `E251_PUBLIC_SUMMARY.md`
- `E251_RUN_REPORT.json`
- `E251_SALT_REVEALED.json`
- `E251_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/best.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `checkpoints/gen1/best.json`
- `checkpoints/gen1/candidates.json`
- `checkpoints/gen1/chain.json`
- `checkpoints/gen1/scores.json`
- `checkpoints/gen2/best.json`
- `checkpoints/gen2/candidates.json`
- `checkpoints/gen2/chain.json`
- `checkpoints/gen2/scores.json`
- `checkpoints/gen3/best.json`
- `checkpoints/gen3/candidates.json`
- `checkpoints/gen3/chain.json`
- `checkpoints/gen3/scores.json`
- `verify_e251_offline.py`
