# ferm-falsified-bundles

Reproducible intermediate research bundles documenting verified falsifications, code-level boundary failures, methodological confounds, and exact in-real-life (IRL) verification tests.

Every bundle leads with what broke, exact failure counts and mechanisms, executable local reproduction commands (Python 3 standard library only, zero external dependencies), and the open physical or empirical test required to settle any surviving partial claim.

## Bundle Index

| Bundle | Status | Exact Failure / Finding | Repro Command | Open IRL Test |
|---|---|---|---|---|
| [01 — Literal-Zero, NaN, and Compiler Boundary Seams](bundles/01_literal_zero_boundary_seams/BUNDLE.md) | `PARTIAL_WITH_IRL_TEST` | `NaN` poisoned Benjamini-Hochberg False Discovery Rate (BH-FDR) Timsort (certifying `p=0.90`); `alpha=0` raised `ZeroDivisionError`; `p_prior=0` surprisal evicted `100%` of real `1%` tails; `x == 0` / `x != 0` hashed identically (`25df7d148802e07e`); Cyrillic homoglyphs dropped Jaccard `1.0 -> 0.0455`; hardlinks bypassed sealed-dir denylists; `11/12` blind auditors rejected manual literal-zero sentinel checklist in favor of `< 1 s` CI unit fixtures. | `python3 -B -m unittest discover -s bundles/01_literal_zero_boundary_seams -p 'test_*.py' -v` | Fuzz an independent CI pipeline with `{NaN, -0.0, 0, False, "", [], \x00, U+2800, homoglyphs, hardlinks}` and measure defects/hour vs. manual review checklists. |
| [02 — Healthcare & FDAAA-801 Policy Verification Suite](bundles/02_healthcare_fdaaa801_policy_checkstrip/BUNDLE.md) | `PARTIAL_WITH_IRL_TEST` | Blind audit revoked `CLASS_0` badges on Centers for Medicare & Medicaid Services (CMS) Medical Loss Ratio (MLR) difference-in-differences (DiD) (circular secondary markdown SHA-256, zero raw CSV execution) and ClinicalTrials.gov v2 (`n = 480` convenience sample had South Asia 95% CI `-18.4 pp` to `+11.7 pp`, API `LastUpdatePostDate` collider, and Multiregional Clinical Trial (MRCT) duplication); Probable, Verifiable, Falsifiable (PVF) protocol `PVF-TH-CTV2` rejected for `28k–73k` sample-size collapse, site-vs-National Clinical Trial (NCT) mismatch, and 8 missing 42 CFR Part 11 exemptions. | `python3 -B -m unittest discover -s bundles/02_healthcare_fdaaa801_policy_checkstrip -p 'test_*.py' -v` | Run redesigned two-cohort NCT-level two one-sided tests (TOST) protocol on a frozen full-corpus ClinicalTrials.gov v2 / Aggregate Analysis of ClinicalTrials.gov (AACT) snapshot with explicit 42 CFR § 11.22/11.44 Applicable Clinical Trial (ACT) & delay-certification filters plus WHO ICTRP/CTRI/PACTR linkage. |
| [03 — Radio-Frequency (RF) Bench Verification Suite](bundles/03_rf_bench_checkstrip/BUNDLE.md) | `PARTIAL_WITH_IRL_TEST` | Isolates five RF bench false-positive traps: dummy-load/pad low standing wave ratio (SWR) vs. radiation efficiency, analyzer internal intermodulation distortion (IMD)/overload vs. device under test (DUT) spurs, low-noise amplifier (LNA)-first nonlinear blocker overload, scalar vs. complex choke `S21`, and `47 CFR § 97.307(d)/(e)` `30 MHz` / `25 W` / `225 MHz` boundaries. | `python3 -B -m unittest discover -s bundles/03_rf_bench_checkstrip -p 'test_*.py' -v` | Execute the 6 physical bench protocols (NanoVNA SWR & choke S21, RTL-SDR `A-B-B-A` overload, tinySA 2-step external pad check, passive LTE cross-pol, licensed Part 97 dummy-load harmonic screen). |
| [04 — Speculative Key-Value (KV) Rollback Critique](bundles/04_speculative_kv_rollback_critique/BUNDLE.md) | `FALSIFIED` | Proxy-only out-of-order (OoO)-to-LLM paper received blind **Strong Reject**: zero live LLM-agent runs, analytic CPU model substituting for GPU KV residency power, `2x` jitter (`29.77–58.66 ns`) on the Zen 3 constant-time control, no causal link from x86 store-to-load index (STLI) / store-to-load forwarding (STLF) to paged KV allocators, and tautological hypotheses inside zero-`sorryAx` Lean 4 proofs. | Review protocol & 4 isolation conditions in [BUNDLE.md](bundles/04_speculative_kv_rollback_critique/BUNDLE.md) | Run PVF protocols `PVF-T1..T3` on live vLLM/SGLang with NVIDIA Management Library (NVML) integrated Joules + CUDA-event latency (negative predictive value `PVN <= 0.15` gating, `>= 0.5%` noise 2-bit decay vs. TTL, and shared-radix vs. tenant-isolated copy-on-write (CoW) rollback time to first token (TTFT)). |
| [05 — Bi-Implication, Cadence, and Stack Falsifications](bundles/05_biimplication_cadence_and_stack_falsifications/BUNDLE.md) | `FALSIFIED` | `7/9` whiteboard `A <=> B` locks split (`M9 = XOR-A`); `4/4` gate/cadence/telemetry/composition twins failed (`100%` adversarial fabricated-claim exploit gate pass, `0/400` confident-wrong telemetry recall, blind bandits lost to fixed `r = 8`); ProbSAT `77.5%` beat Glucose4 `0%` on large random 3-SAT (`n = 600–800`); Benjamini-Yekutieli False Discovery Rate (BY-FDR), naive `1x`/`3x` split, and raw exact-hash/Jaccard Good-Turing dedup killed; staggering reverses sign (`+57.52 pp` deficit) when inflow correlation `rho > 0.324`. | Review exact failure bounds in [BUNDLE.md](bundles/05_biimplication_cadence_and_stack_falsifications/BUNDLE.md) | Verify sequential likelihood-ratio (LR) e-value Benjamini-Hochberg (eBH) + Lazy-Confirm (`l3m`), boilerplate-stripped Good-Turing coverage on real bug trackers, `rho* ≈ 0.324` sync-vs-stagger crossover on real arrival traces, and Institutional Review Board (IRB)-governed audit-log vs. fieldnote delta. |

## Quickstart: Run All Executable Tests

Requires Python 3.10+ (standard library only, zero `pip install`):

```sh
python3 -B -m unittest discover -s bundles -p 'test_*.py' -v
```

## Epistemic Scope

- Every executable deterministic boundary verifier and unit test states its exact domain and fails closed on out-of-domain inputs (`NaN`, `Inf`, `bool == int`, `\x00`, invalid frequencies/probabilities).
- `certifies_zero_unknowns: false` across all bundles: passing local unit tests verifies deterministic code invariants and boundary math only; physical, statutory, and GPU claims require executing the listed IRL tests.

## License

MIT — see [LICENSE](LICENSE).
