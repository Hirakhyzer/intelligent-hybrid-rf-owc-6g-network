<p align="center">
  <img src="assets/banner.svg" alt="Intelligent Hybrid RF-OWC 6G Network banner" width="100%" />
</p>

<h1 align="center">Intelligent Hybrid RF-OWC 6G Network</h1>

<p align="center">
  <b>A research-grade synthetic 6G network simulator for AI-assisted orchestration across radio-frequency and optical wireless communication links.</b>
</p>

<p align="center">
  <a href="../../actions/workflows/python-checks.yml"><img src="../../actions/workflows/python-checks.yml/badge.svg" alt="Python checks"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-research--prototype-7C3AED?style=for-the-badge" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img alt="6G" src="https://img.shields.io/badge/6G-Hybrid--RF--OWC-06B6D4?style=for-the-badge" />
  <img alt="AI Networking" src="https://img.shields.io/badge/AI--Networking-Adaptive--Orchestration-F59E0B?style=for-the-badge" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" />
</p>

---

## Overview

**Intelligent Hybrid RF-OWC 6G Network** is an independent academic research prototype for studying how future wireless systems can intelligently coordinate **radio-frequency (RF)** and **optical wireless communication (OWC)** links. It uses fictional synthetic users, applications, mobility traces, RF channel states, OWC channel states, blockage events, and photonic-efficiency proxies to compare transparent orchestration policies.

The project focuses on one research question: **can AI-inspired hybrid orchestration improve service quality by balancing throughput, latency, reliability, mobility, blockage risk, handover cost, and energy efficiency?**

It is useful for research and teaching in:

- 6G and beyond wireless network simulation.
- Hybrid RF and optical wireless communication.
- AI-assisted link selection and resource allocation.
- Mobility-aware and blockage-aware networking.
- Cross-layer optimization and edge intelligence.
- Photonic-enabled wireless system modeling.
- Reproducible network-performance evaluation.

> **Independent simulator boundary:** This repository is a synthetic research simulator only. It is not telecom infrastructure control software, spectrum-management software, base-station firmware, deployable network equipment, emergency-routing logic, or certified photonic integrated circuit design software.

<p align="center">
  <img src="assets/network-dashboard.svg" alt="Hybrid RF-OWC 6G dashboard preview" width="92%" />
</p>

---

## Research objective

Can AI-driven orchestration of hybrid RF and optical wireless communication links improve future 6G service delivery by dynamically balancing throughput, latency, reliability, mobility, blockage, beam-steering proxies, and energy efficiency according to application needs?

| Research question | Evidence generated locally |
|---|---|
| When should traffic use RF, OWC, or hybrid routing? | Link decision table and decision-rationale records |
| Which policy best balances throughput, latency, reliability, and energy? | Policy comparison table and service-satisfaction metrics |
| How do blockage and mobility affect optical wireless links? | Mobility and blockage summary with OWC utilization impact |
| Can photonic-efficiency proxies improve scheduling decisions? | Energy-aware and adaptive-hybrid policy comparison |
| Which application classes are hardest to serve? | Application-quality report across synthetic service types |
| Can experiments remain reproducible? | CSV outputs, Markdown report, figures, and hash-chained audit ledger |

---

## Architecture

<p align="center">
  <img src="assets/rf_owc_architecture.svg" alt="Hybrid RF-OWC 6G architecture" width="100%" />
</p>

```mermaid
flowchart LR
  A[Synthetic 6G users and applications] --> B[RF and OWC channel simulation]
  B --> C[Traffic, mobility, and blockage prediction]
  C --> D[AI-inspired hybrid link orchestration]
  D --> E[Resource allocation and beam-steering proxy]
  E --> F[Throughput, latency, reliability, energy metrics]
  F --> G[Reports, figures, and audit ledger]
```

<p align="center">
  <img src="assets/rf-owc-workflow.svg" alt="Responsible RF-OWC research workflow" width="92%" />
</p>

The simulator intentionally starts with transparent baselines before claiming stronger AI behavior. Each scheduling decision should be inspectable through policy rules, input features, and exported rationale.

---

## Core capabilities

| Capability | What it does | Why it matters |
|---|---|---|
| Synthetic 6G trace generation | Creates fictional users, applications, mobility states, and traffic demand | Enables safe experimentation without operator or subscriber data |
| RF channel simulation | Models RF coverage, interference, mobility impact, latency, and throughput proxies | Provides a robust mobility baseline |
| OWC channel simulation | Models line-of-sight score, blockage risk, beam-alignment error, and optical throughput proxies | Captures high-capacity but blockage-sensitive optical links |
| Prediction layer | Produces rolling demand, mobility, and blockage estimates | Supports proactive orchestration instead of reactive switching only |
| Link orchestration | Compares RF-only, OWC-preferred, latency-aware, energy-aware, and adaptive-hybrid policies | Makes policy trade-offs measurable |
| Photonic-efficiency proxy | Adds an interpretable energy-efficiency signal for OWC decisions | Supports photonic-enabled wireless research ideas without overclaiming hardware accuracy |
| QoS evaluation | Measures throughput, latency, reliability, handover rate, utilization, and service satisfaction | Connects network behavior to application requirements |
| Audit logging | Writes reproducible run metadata through a hash-chained ledger | Helps preserve experiment traceability |

---

## Run today — no real operator data needed

```bash
python scripts/run_synthetic_rf_owc_lab.py
```

Windows quick start:

```bat
cd %USERPROFILE%\intelligent-hybrid-rf-owc-6g-network
git pull

py -m venv .venv
.venv\Scripts\activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python scripts/run_synthetic_rf_owc_lab.py
```

Optional controls:

```bash
python scripts/run_synthetic_rf_owc_lab.py --users 96 --time-steps 144 --seed 42
```

Run tests:

```bash
python -m pytest
```

---

## Generated local outputs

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

outputs/figures/synthetic_service_satisfaction.png
outputs/figures/synthetic_latency_reliability.png
outputs/figures/synthetic_link_utilization.png
outputs/figures/synthetic_mobility_blockage.png
outputs/figures/synthetic_application_quality.png
```

---

## Orchestration policies included

| Policy | Purpose | Expected behavior |
|---|---|---|
| `rf_only` | Coverage and mobility baseline | Reliable fallback with lower peak capacity |
| `owc_preferred` | Optical wireless capacity-first baseline | High throughput when line-of-sight is stable |
| `latency_aware` | Link selection based on latency and reliability conditions | Better for XR, control, and time-sensitive traffic |
| `energy_aware` | Uses OWC when photonic efficiency and blockage conditions are favorable | Studies energy-efficiency trade-offs |
| `adaptive_hybrid` | AI-inspired policy using demand, mobility, blockage, channel quality, and photonic-efficiency proxies | Balances service satisfaction across applications |

---

## What the system evaluates

| Area | Examples |
|---|---|
| RF channel quality | RF interference, mobility impact, RF throughput and latency |
| OWC channel quality | Line-of-sight score, blockage probability, beam-alignment error |
| Prediction | Rolling traffic demand, mobility risk, blockage risk |
| Resource allocation | RF/OWC link selection, served throughput, fairness of resource use |
| Beam steering | Synthetic beam-alignment and steering-load proxy |
| Photonic integration | Synthetic photonic-efficiency gain proxy for OWC decisions |
| Service quality | Throughput, latency, reliability, handover rate, energy cost |
| Transparency | Decision rationale and hash-chained audit records |

---

## Research safeguards

- Synthetic traces only; no real operator, subscriber, device, or geolocation data.
- Transparent policy baselines before stronger AI claims.
- RF and OWC assumptions should be reported with every result.
- Photonic efficiency is a proxy, not a validated photonic circuit model.
- Adaptive scheduling is research logic, not production network control.
- Results should be reported with the independent simulator boundary.

---

## Repository map

```text
src/rfowc6g/
  synthetic.py       # fictional users, applications, mobility, traffic
  channels.py        # RF and OWC channel-state estimation
  prediction.py      # traffic, mobility, and blockage prediction features
  orchestration.py   # RF-only, OWC-preferred, latency, energy, adaptive policies
  metrics.py         # QoS, utilization, handover, energy metrics
  audit.py           # hash-chained audit ledger
  visualization.py   # local figures
  reporting.py       # Markdown experiment report
scripts/
  run_synthetic_rf_owc_lab.py
docs/
  methodology.md
  synthetic_lab.md
  independent_research_boundary.md
  governance-and-ethics.md
  reproducibility-playbook.md
  publication-readiness-plan.md
  report_template.md
tests/
  test_synthetic.py
  test_orchestration.py
  test_metrics.py
  test_pipeline.py
  test_audit.py
```

---

## Documentation

- [`docs/governance-and-ethics.md`](docs/governance-and-ethics.md): responsible-use boundary for RF/OWC simulation work.
- [`docs/reproducibility-playbook.md`](docs/reproducibility-playbook.md): experiment-record checklist and evidence-bundle rules.
- [`docs/publication-readiness-plan.md`](docs/publication-readiness-plan.md): roadmap for turning the simulator into a stronger research artifact.
- [`docs/methodology.md`](docs/methodology.md): simulation and evaluation methodology.
- [`docs/synthetic_lab.md`](docs/synthetic_lab.md): synthetic lab usage and output interpretation.

---

## Future extensions

| Extension | Requirement before claiming results |
|---|---|
| Realistic RF channel model | Literature-based assumptions and parameter documentation |
| Realistic OWC blockage model | Measurement-backed indoor/outdoor blockage assumptions |
| Reinforcement learning scheduler | Transparent baselines, ablation, safety constraints, and replay logs |
| Security-aware orchestration | Threat model for jamming, spoofing, beam hijacking, and control-plane attacks |
| Hardware-informed photonic model | Optical hardware parameters and validation source |
| External simulator comparison | Documented benchmark and reproducible configuration |

---

## Limitations

1. Synthetic traces validate the pipeline but do not prove real-world network performance.
2. The photonic-efficiency term is a transparent proxy, not a validated photonic circuit model.
3. The adaptive scheduler is an interpretable research baseline, not production AI control logic.
4. RF and OWC assumptions are simplified for reproducible experimentation.
5. Real deployments require hardware validation, regulatory review, cybersecurity testing, operator integration, and field measurement campaigns.

## License

Released under the [MIT License](LICENSE). Real operator data, subscriber traces, telecom credentials, and hardware-control logic are not included.
