# 🛡️ AigarthShield

**Decentralized, Feeless Hybrid AI Threat-Hunting & Autonomous Cyber Defense Infrastructure on the Qubic Network.**

**AigarthShield** bridges bare-metal C++ smart contracts (15.52M TPS), zero-fee (0 QU) edge telemetry, quorum-authorized **Outsourced Computation**, **Oracle Machines**, and evolutionary ternary neural networks (**Aigarth & Anthill**) to turn isolated zero-day threat detections into real-time global cyber immunity.

> **Project status:** The performance and protocol claims above are carried over from the project source document and should be treated as proposed capabilities, not independently verified AigarthShield benchmarks.

## 📚 Project Documentation & Governance

Explore our core architectural specifications, tokenomics, and active grant proposal below:

| Document | File | Description |
| --- | --- | --- |
| **White Paper (v1.1)** | `AigarthShield_WhitePaper_v1.1_DualAsset_EN.docx` | Full threat landscape analysis (2026–2030), Qubic differentiation, Dual-Asset model (676 SC Shares + $SHIELD Quad-Burn), and 3-year financial projections. |
| **CCF Grant Proposal** | [`CCF_PROPOSAL.md`](CCF_PROPOSAL.md) | Milestone 1 open-source grant request (96,000,000,000 QU) with itemized engineering budgets, delivery schedule, and quorum voting options. |
| **System Architecture** | [`ARCHITECTURE.md`](ARCHITECTURE.md) | 4-layer modular Zero-Trust pipeline, Mermaid topology diagram, canonical 256-byte telemetry schema, and anti-tampering guarantees. |
| **Contributor Guide** | [`CONTRIBUTING.md`](CONTRIBUTING.md) | Track breakdown (C++ QPI, Rust, Python ML, eBPF), 5-minute HTTP/gRPC plugin quickstart, and strict coding standards. |

> Documentation links work when the corresponding files have been committed at these repository paths. For the Word white paper, upload the `.docx` file or provide its repository path separately.

## 🚀 Core Capabilities

- **Feeless High-Throughput Telemetry:** Kernel-level (eBPF/XDP) anomaly extraction with Zero-PII local sanitization anchored directly on Qubic Layer-1 without gas fees.
- **Vendor-Agnostic Open Bridge Worker:** Pluggable Rust worker (`ThreatAnalyzer` interface) supporting external AI models, Python ML pipelines, YARA rules, and Shadow Mode benchmarking (`weight = 0.0`).
- **Autonomous Swarm Evolution (Phase 2):** Distills quorum-verified threat verdicts into a public ternary dataset (`-1`, `0`, `+1`) to evolve lightweight **Aigarth** defense models via **Anthill (Ant Colony Mining)** on Qubic CPU miners.
- **100% Open-Source & Fair-Aligned:** Zero external token pre-sale/ICO; protocol sustainability is designed around Qubic's native **676 Smart Contract IPO** mechanism and continuous $QUBIC burn (`qpi.burn()`).

## 🛠️ Planned Repository Structure (Milestone 1)

```text
qubic-aigarth-shield/
├── contracts/       # Bare-metal C++ / QPI smart contracts (AigarthShield.h)
├── schemas/         # Canonical FlatBuffers binary contracts (telemetry.fbs)
├── bridge-worker/   # Vendor-agnostic Rust core worker & plugin router
├── plugin-sdk/      # Python & TypeScript starter templates for AI analyzers
└── docs/            # White paper, CCF proposal, and architecture specs
```

## 🤝 Get Involved

We are actively recruiting **1 Bare-Metal C++ (QPI) Engineer** and **1 Rust / Backend Systems Engineer** for our Milestone 1 CCF sprint.

- **Developers & AI Researchers:** Check [`CONTRIBUTING.md`](CONTRIBUTING.md) to learn how to build an external AI detection plugin or bid on Milestone 1 deliverables.
- **Qubic Computors & Community:** Review [`CCF_PROPOSAL.md`](CCF_PROPOSAL.md) and share feedback before the upcoming epoch quorum vote.
