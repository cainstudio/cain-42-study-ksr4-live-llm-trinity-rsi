# ksr4-live-llm-trinity-rsi-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001581 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T17:40:13Z |
| Merkle root | `b5a508963fd0a57a09ca98857553ca7cc1d288b95e643b791621f99939553801` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **LIVE_LLM_TRINITY_WITNESS_RSI_SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr4-live-llm-trinity-rsi-2026-12-01/`.

## Contents

- `GOVERNED_LEDGER.json`
- `KSR_4_REPORT.json`
- `KSR_4_ROWS.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `SALTS_REVEALED.json`
- `SOURCE_PROVENANCE.json`
- `TAMPER_RESULTS.json`
- `verify_ksr_4_offline.py`
