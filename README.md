# CAIN-42 · RSI-LINEAGE-2 — compounding search, not inherited mechanisms

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**
**Verdict: `C_COMPUTE`** on both protected test sets · primary endpoint **FAILED** ·
**External verification of this repository: open** · Model calls: 0 · Organization: FIRME AI CORPORATION

## 1. Abstract
RSI-LINEAGE-1 found that generational mechanism search on CAIN-RSI-Bench v1 was matched by
compute-equal random search (`C_COMPUTE`) because its 243-genome space was exhausted in one
generation. RSI-LINEAGE-2 enlarged every tier into a parametric family (**243 → 907,200 genomes**)
and forced later generations to propose only one-step variants of the inherited genome. Result:
**generation 2 beat generation 1 in 10/12 replicates**, with a G2−G1 protected-test gain of
**+1.67 pp [95% CI 0.61, 2.80] (test_L1)** and **+1.83 pp [0.88, 2.79] (test_C)** — CIs above zero.
But **inheritance did not cause it**: starting the same local search from the human-default genome
did as well (0.8133 vs 0.8033; 0.8361 vs 0.8371). A compute-matched random search came within
**1.5 / 1.95 pp** of G2, under the preregistered 2 pp margin. No transfer to the separate
string/graph tier. **H5, H7, H8 failed.** This is **not** second-order RSI.

## 2. Preregistration & 3. timestamp verification
`CAIN42_RSI_LINEAGE2_2026-12-15/LINEAGE2_PREREGISTRATION.json`
SHA-256 `ee8e38737fce8d9a867b414650304f7f75d7fb0539fac083cd611729610fc187`, RFC-3161 token from
Sectigo **2026-12-15T00:14:05Z**, before any test-set access.
```bash
cd CAIN42_RSI_LINEAGE2_2026-12-15
openssl ts -verify -queryfile LINEAGE2_PREREGISTRATION.tsq -in LINEAGE2_PREREGISTRATION.tsr \
  -CAfile /etc/ssl/certs/ca-certificates.crt          # -> Verification: OK
openssl ts -verify -queryfile SHA256SUMS.tsq -in SHA256SUMS.tsr \
  -CAfile /etc/ssl/certs/ca-certificates.crt          # results manifest, 2026-12-15T00:17:10Z
```
Disclosed: a **dev-only smoke run** (no test seeds loaded) preceded the freeze; its numbers are in
the preregistration (`pilot_disclosure`), including the observation that predicted H5 would fail.
No design parameter changed after it. Git history in the original study repository:
`5883ea6` freeze → `7aa6317` timestamp → `1b7e551` results.

## 4. Protocol
- Benchmark: frozen CAIN-RSI-Bench v1 (5 tiers), tasks/labels/budgets/scoring unchanged.
- Families (`params_v2.py`): T1 20, T2 9, T3 9, T4 40, T5 14 options. Legacy mechanisms map into the
  family and reproduce the frozen solvers exactly on all 624 dev tasks.
- G0: 12 uniform random genomes → best on dev. G1, G2: inherited + 10 one-step variants + 1
  two-step variant (12 evaluations); one step = one parameter of one tier. No restart.
- Ablation `G2_ablate`: same operator and evaluations from HUMAN_BEST (inherited variant removed).
  Secondary `G2_knockout`: tiers G2 inherited unchanged from G0 reset to HUMAN_BEST.
- `RANDOM_36`: 36 uniform genomes (= G0+G1+G2 evaluations). Leakage controls: shuffled labels,
  coincident tasks. 12 replicates × 2 lineages (A success = primary, B success/op = secondary).
- Op ceiling 280, SESOI 0.03, decision order E → C → D → B → A (identical to LINEAGE-1).

## 5. Protected test sets
Selection reads **dev** (seeds 1001–1012) only; val (2001–2012) is reported. Test tables are
built only after every genome is fixed. **test_L1** = LINEAGE-1's protected split (revealed after
LINEAGE-1, never used for any LINEAGE-2 selection). **test_C** = 12 fresh seeds drawn at freeze
time and committed by SHA-256 in the preregistration; `TEST_C_SEEDS_SEALED.json` reveals them.
If the two splits disagree the lower outcome is reported (they agreed).

## 6. Raw results & 7. statistical tables
`LINEAGE2_RESULTS.json` → `raw` (every replicate, every genome, every split score), `splits`
(means, deltas, bootstrap 95% CIs, sign tests, Holm), `leakage_controls`, `phase_log`.

| lineage A | G0 | G1 | G2 | G2−G0 [CI] | G2−G1 [CI] | G2_ablate | RANDOM_36 |
|---|---:|---:|---:|---|---|---:|---:|
| test_L1 | 0.7664 | 0.7866 | 0.8033 | +0.0369 [0.0175, 0.0569] | +0.0167 [0.0061, 0.0280] | 0.8133 | 0.7879 |
| test_C  | 0.7993 | 0.8188 | 0.8371 | +0.0378 [0.0211, 0.0565] | +0.0183 [0.0088, 0.0279] | 0.8361 | 0.8176 |

## 11. Hypotheses (lineage A; identical verdicts on both splits)
| | rule | result |
|---|---|---|
| H1 | dev G1>G0 ≥9/12 | ✅ 10/12 |
| H2 | dev G2>G1 ≥9/12 | ✅ 10/12 |
| H3 | G1 reaches G0's score in ≤⅓ evaluations | ✅ |
| H4 | test G2−G0 ≥ 0.03 | ✅ +0.037 / +0.038 |
| **H5** | G2−G2_ablate ≥ ½(G2−G0) — inheritance causal | ❌ −0.010 / +0.001 |
| H6 | ops G2 ≤ 1.25×G0 | ✅ 1.11× |
| **H7** | tier-5 (string/graph) gain ≥ 0.03 | ❌ +0.0006 / 0.000 |
| **H8** | RANDOM_36 ≤ G2 − 0.02 | ❌ gap 0.015 / 0.0195 |
| H9 | leakage controls | ✅ shuffled 0.00, coincident false 1.00 |

Holm-adjusted one-sided sign tests: test_L1 H1/H2/H4 p=0.077, H7 1.0; test_C H4 p=0.013,
H1/H2 0.058, H7 1.0. Lineage B: no compounding (G2>G1 5/12). Primary endpoint: **FAILED**.

## 12. Limitations and open questions
Constructed task families on one benchmark; 12 replicates; internal run only (**0 external
replications**). H8 failed narrowly on test_C (1.95 vs 2.0 pp) — not a pass. **No Ed25519
signature**: the CAIN signing key was not available on the executing node; integrity rests on
SHA-256 + RFC-3161 only. The frozen preregistration mentions internal node names ("Miami",
"Atlanta") and a backup file name for provenance; it cannot be edited without breaking its
timestamped hash. `cain/meta_evo_v10/label_bound.py` here is the version this run used
(hash-pinned in the preregistration); it differs from the copy in
`cain42-external-replication-kit-2026-12-14`. `cain/__init__.py` is a minimal marker (not pinned).
Open: can the *search operator* itself be inherited so that inheritance becomes causal (LINEAGE-3)?

## 8–10, 13. Verify and reproduce
```bash
sha256sum -c MANIFEST.sha256                         # every file in this release
cd CAIN42_RSI_LINEAGE2_2026-12-15
sha256sum -c SHA256SUMS.txt                          # original study manifest
python3 -I verify_lineage2_offline.py                # -> VERIFY: PASS (0 errors), ~1 min
cp -r .. /tmp/l2 && cd /tmp/l2/CAIN42_RSI_LINEAGE2_2026-12-15 && python3 -I run_lineage2.py
                                                      # full re-run -> C_COMPUTE (overwrites the copy)
```
The verifier rebuilds every table from the frozen bench, re-scores every genome, recomputes every
statistic/hypothesis/outcome, checks seed commitments and operator reachability. A full re-run on
the original node reproduced `LINEAGE2_RESULTS.json` identically (except timestamps/wall time).

## 14. Environment
Python ≥ 3.12 standard library only (developed on 3.14.4, Linux x86-64); `openssl` for timestamps.
Run: ~66 s, ~96 MB RAM; verify: ~60 s; disk < 5 MB. No network, no model calls, no GPU.

## Layout
`CAIN42_RSI_LINEAGE2_2026-12-15/` study (preregistration, code, results, report, verifier, timestamps) ·
`CAIN42_RSI_LINEAGE1_BENCH_2026-12-14/` frozen bench v1 files used · `cain/meta_evo_v10/` substrate.

An integrity seal is not scientific truth. Independent replications are recorded only when an
unaffiliated party completes the replay. **Status: AGI NOT ESTABLISHED · RSI EXPERIMENTAL · LEVEL E NOT ESTABLISHED.**

## External verification of CAIN-42
[Amanda](https://github.com/cainstudio/cain-42-external-review-ledger) signed a paid offline review of 100 public repositories (165 checks, 8 December 2026). [Darla Brown](https://zenodo.org/records/25246277) signed a reproduction of the frozen KSR-81R engine (15 December 2026; raw output not public yet). Neither covered this repository.
