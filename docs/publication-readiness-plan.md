# Publication Readiness Plan

This plan describes how the **Intelligent Hybrid RF-OWC 6G Network** project can evolve from a synthetic simulator into a stronger research artifact.

## 1. Possible paper framing

Potential title:

> Interpretable AI-Assisted Orchestration for Hybrid RF and Optical Wireless Communication in Synthetic 6G Network Scenarios

Core contribution:

- A reproducible synthetic RF/OWC simulation workflow.
- Transparent orchestration policies for RF-only, OWC-preferred, latency-aware, energy-aware, and adaptive hybrid scheduling.
- Evaluation of throughput, latency, reliability, energy, blockage, mobility, and service satisfaction.
- A decision-rationale layer for inspectable link selection.
- A clear independent-simulator boundary that avoids deployment overclaiming.

## 2. Candidate research questions

| ID | Question |
|---|---|
| RQ1 | When does a hybrid RF/OWC policy outperform RF-only and OWC-preferred baselines? |
| RQ2 | How sensitive is OWC utilization to blockage and beam-alignment error? |
| RQ3 | Can an interpretable adaptive policy balance throughput, latency, reliability, and energy? |
| RQ4 | Which application classes benefit most from hybrid RF/OWC orchestration? |
| RQ5 | What information should be logged for reproducible network-orchestration experiments? |

## 3. Experiments to add

- Repeated-seed policy comparison.
- Blockage-rate sensitivity sweep.
- Mobility-speed sensitivity sweep.
- Application-class stress test for XR, IoT, emergency, and industrial traffic.
- Energy-aware versus latency-aware trade-off analysis.
- Ablation study removing prediction, photonic proxy, or mobility features.

## 4. Stronger validation path

Before making stronger claims, the project should add:

- Literature-grounded RF and OWC channel assumptions.
- Realistic indoor/outdoor blockage scenarios.
- Benchmark comparison against established network simulators where possible.
- Hardware-informed optical wireless parameters.
- Security and resilience threat modeling.
- Statistical confidence intervals across repeated runs.

## 5. Reporting rules

A publication-style report should clearly state:

- The data are synthetic.
- The adaptive policy is a research baseline.
- The photonic-efficiency term is a proxy.
- Results do not represent operator-network performance.
- Deployment would require measurement campaigns, regulatory review, hardware validation, and security engineering.
