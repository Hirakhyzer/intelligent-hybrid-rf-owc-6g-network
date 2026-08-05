# Reproducibility Playbook

This playbook defines how to run, document, and report experiments from the **Intelligent Hybrid RF-OWC 6G Network** simulator.

## 1. Minimum run record

Every experiment should record:

| Field | Example |
|---|---|
| Run name | `adaptive_hybrid_seed_42_users_96` |
| Dataset type | synthetic 6G users, applications, mobility, and channel traces |
| Number of users | `96` |
| Time steps | `144` |
| Random seed | `42` |
| RF model | current synthetic RF channel module and commit |
| OWC model | current synthetic OWC blockage and line-of-sight module |
| Policy set | RF-only, OWC-preferred, latency-aware, energy-aware, adaptive hybrid |
| Photonic proxy | enabled/disabled and formula version |
| Metrics | throughput, latency, reliability, energy, utilization, handover, service satisfaction |
| Output directory | `outputs/` |
| Boundary statement | synthetic simulator only, not real operator-network performance |

## 2. Recommended command

```bash
python scripts/run_synthetic_rf_owc_lab.py --users 96 --time-steps 144 --seed 42
```

## 3. Evidence bundle

A complete run should include:

```text
outputs/results/synthetic_users.csv
outputs/results/synthetic_infrastructure.csv
outputs/results/synthetic_network_traces.csv
outputs/results/synthetic_link_states.csv
outputs/results/synthetic_predictions.csv
outputs/results/synthetic_link_decisions.csv
outputs/results/synthetic_policy_comparison.csv
outputs/results/synthetic_application_quality.csv
outputs/results/synthetic_mobility_blockage_summary.csv
outputs/results/synthetic_rf_owc_6g_summary.json
outputs/reports/synthetic_rf_owc_6g_report.md
outputs/audit/rf_owc_6g_audit_log.jsonl
outputs/figures/
```

## 4. Interpretation rules

- Report RF-only, OWC-preferred, and adaptive-hybrid baselines together.
- Do not claim 6G deployment readiness from synthetic traces.
- Report both throughput and latency; high throughput alone is not sufficient.
- Report reliability and handover behavior for mobility-heavy scenarios.
- State whether blockage prediction, energy-aware scheduling, or photonic proxy fields were enabled.
- Preserve the hash-chained audit log when sharing results.

## 5. Checklist before sharing results

- [ ] Seed and configuration recorded.
- [ ] Synthetic-data boundary stated clearly.
- [ ] RF and OWC assumptions documented.
- [ ] Policy comparison table included.
- [ ] Mobility and blockage results included.
- [ ] Energy and reliability trade-offs reported.
- [ ] No real telecom deployment claim is made.
