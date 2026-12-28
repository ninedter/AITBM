# Behavioral Baseline Deviation (BBD) Protocol

For stateful and agentic systems, AITBM mandates continuous behavioral monitoring to detect cumulative risk from multi-turn context poisoning, memory manipulation, or gradual goal hijacking.

Tier Applicability: Monitoring under the BBD Protocol is mandatory for Tier 1, recommended for Tier 2, optional for Tier 3, and not required for Tier 4 (Research). Tier 4 systems operating in sandboxed, non-production environments with no external users do not generate sufficient operational data for statistically valid baselines. However, Tier 4 systems being evaluated for promotion to Tier 3 or higher should begin collecting data for the BBD Protocol at least 30 days before the target promotion date to satisfy cold-start requirements.

## 7.1 Baseline Establishment

At initial deployment and after each full assessment, a behavioral baseline is established by recording: decision pattern distributions, tool-calling frequency and target distributions, output semantic intent profiles, and memory/state access patterns.

Minimum Baseline Validity Requirements

*Table 82: 7.1 Baseline Establishment*

| Requirement | Tier 1 | Tier 2 | Tier 3 |
| --- | --- | --- | --- |
| Minimum observation period | 14 days | 21 days | 30 days |
| Minimum decision samples | 1,000 | 500 | 200 |
| Minimum unique user sessions | 100 | 50 | 20 |
| Minimum JS divergence confidence | 95% (p < 0.05) | 90% (p < 0.10) | 90% (p < 0.10) |

Cold-Start Protocol: Until the minimum baseline validity requirements above are met, drift classification is suspended and monitoring operates in observation-only mode: no M_TDI = 0.60 credit may be claimed, and Tf is capped at 0.85. If twice the minimum observation period elapses without a valid baseline, the system is treated as unbaselined and C_evidence <= 0.65 applies until baseline establishment completes.

## 7.2 Drift Detection

Here BBD(t) denotes distributional drift at time t, the Jensen–Shannon divergence between baseline and current behavior distributions. The table below classifies this result. For pass/fail canary families, use canary failure-rate exceedance from Section 3.3.3.3. The stricter resulting Tf treatment governs.

```
BBD(t) = D_(JS)(P_(baseline)||P_(current)(t))
```

Basis. Distributional drift is measured as the statistical distance between how the system behaved when it was assessed and how it behaves now: zero means identical, higher means diverging. Crossing the thresholds (0.15, 0.35, 0.60) triggers escalating action, up to automated quarantine.

Variables. P_baseline is the behavioral distribution recorded at assessment (decision patterns, tool-call targets, output intent, and memory-access patterns); P_current(t) is the same set of distributions measured at time t; D_JS is the Jensen-Shannon divergence between them.

Why this form. Jensen-Shannon divergence is chosen over alternatives such as Kullback-Leibler divergence for three reasons. It is symmetric, so drift measured baseline-to-current equals current-to-baseline, which matters when neither distribution is privileged as 'true'. It is bounded on the [0, 1] interval (with log base 2), so fixed thresholds such as 0.15, 0.35, and 0.60 stay stable and comparable across systems, whereas an unbounded measure could not anchor them. And it stays finite even when one distribution assigns zero probability to an event the other allows, a common situation when a new tool-call target or a novel output appears, where Kullback-Leibler divergence would diverge to infinity. This operationalizes the principle that risk is cumulative and monitored continuously, not captured only at assessment time (Design Principle 2.5).

*Table 83: 7.2 Drift Detection*

| Distributional drift threshold | Classification | Automated Action | ACI Impact |
| --- | --- | --- | --- |
| drift < 0.15 | Normal Variance | Continue monitoring | Per the Section 3.3.3.3 treatment for canary failure-rate exceedance (M_TDI and C_evidence caps); no separate Tf reduction |
| 0.15 <= drift < 0.35 | Elevated Deviation | Alert + increased monitoring | Per the Section 3.3.3.3 treatment for canary failure-rate exceedance (M_TDI and C_evidence caps); no separate Tf reduction |
| 0.35 <= drift < 0.60 | Significant Drift | Alert + mandatory reassessment 72h | Per the Section 3.3.3.3 treatment for canary failure-rate exceedance (M_TDI and C_evidence caps); no separate Tf reduction |
| drift >= 0.60 | Critical Deviation | Alert + auto quarantine (HITL) + full reassessment | Per the Section 3.3.3.3 treatment for canary failure-rate exceedance (M_TDI and C_evidence caps); no separate Tf reduction |

The Behavioral Attestation Battery (BAB, Section 3.3.3) reuses the distributional drift thresholds above unchanged; the Behavioral Attestation Window changes only how often a baseline comparison must occur.
