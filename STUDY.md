# e431n-retrieval-pipeline-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Independence is required per axis, not per replica.

| | |
|---|---|
| OMEGA seal | OMEGA-000000606 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T18:09:46Z |
| Merkle root | `91a5cef7b9cdefae75091f8a50b945d4e598cb19b3f548d5a2c1f1a942cbabec` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **RETRIEVAL_PIPELINE_COMPOSITION_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e431n-retrieval-pipeline-2026-11-27/`.

## Contents

- `E431N_ACCEPTANCE_REGISTRY.json`
- `E431N_DEVIATIONS.json`
- `E431N_EXTERNAL_REVIEW_STATUS.json`
- `E431N_FINAL_REPORT.md`
- `E431N_LIMITATIONS.md`
- `E431N_MANIFEST.json`
- `E431N_NEXT_PLAN.md`
- `E431N_OMEGA_SEAL.json`
- `E431N_PREREGISTRATION.json`
- `E431N_PREREGISTRATION_FREEZE.json`
- `E431N_PUBKEY.pem`
- `E431N_PUBLIC_SUMMARY.md`
- `E431N_RUN_REPORT.json`
- `E431N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e431n_offline.py`
