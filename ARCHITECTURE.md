# AigarthShield

## System Architecture: Qubic Hybrid AI Cybersecurity

> **Architecture concept:** Open-source, decentralized hybrid AI threat hunting and autonomous defense on the Qubic Network. Performance figures and security guarantees below are design targets from the source document, not independently validated measurements.

## 1. Overview & Vision

**AigarthShield** is an open-source, decentralized, hybrid AI threat-hunting and autonomous defense framework built on the **Qubic Network**.

The architecture is designed to reduce latency, gas-fee overhead, and single-vendor lock-in associated with traditional Security Operations Centers (SOCs) through:

1. **Feeless Layer-1 Telemetry & Settlement:** Sub-second target-tick transactions on Qubic for zero-fee (**0 QU**) anomaly reporting and automated bounty escrow.
2. **Modular Outsourced Computation:** A vendor-agnostic **Bridge Worker** architecture that allows external AI models, including Python ML, Bittensor subnets, local LLMs, and YARA engines, to analyze threats in Phase 1.
3. **Autonomous Evolutionary Defense (Phase 2):** Continuous distillation of verified threat datasets into ternary neural networks (**Aigarth Intelligent Tissue Units**), evolved cumulatively through **Anthill (Ant Colony Mining)** on Qubic CPU miners.

## 2. High-Level System Topology

The following Mermaid diagram is designed to render natively in GitHub Markdown. It recreates the major components and logical data flows from the Word diagram.

```mermaid
flowchart TB
    subgraph EDGE["LAYER 1: Edge Telemetry & Enforcement (Rust + eBPF)"]
        K["Linux Kernel<br/>(eBPF / XDP)"] --> S["Zero-PII Sanitizer<br/>(256-Byte Vector)"]
        S --> B["Local Bloom<br/>Filter Cache"]
    end

    subgraph CHAIN["LAYER 2: Qubic On-Chain Orchestrator (Bare-Metal C++ / QPI)"]
        O["Oracle Machines<br/>(451+ Computer Quorum)"]
        C["AigarthShield.h<br/>Smart Contract"]
        E["Bounty Escrow<br/>($QUBIC)"]
        T["Outsourced<br/>Computation Trigger"]
        O -->|"Verified verdict and state"| C
        C --> E --> T
    end

    subgraph COMPUTE["LAYER 3: Hybrid Compute & Evolution"]
        W["Open Bridge Worker<br/>(Rust Core + Plugin API)"]
        AI["External AI / Bittensor Subnets<br/>(HTTP / gRPC)"]
        R["Static Rules & Sandbox<br/>(YARA / Wasm)"]
        A["Aigarth Ternary Network + Anthill<br/>CPU Miners"]
        W --> AI
        W --> R
        W --> A
    end

    B -->|"Threat report / sanitized vector"| C
    T -->|"Compute job"| W
    AI -->|"Inference result"| W
    R -->|"Rule verdict"| W
    A -->|"Ternary verdict"| W
    W -->|"Aggregated verdict"| O
    C -->|"Enforcement update"| B
```

> **Diagram note:** Arrows indicate logical interactions, not necessarily direct network connections or finalized Qubic APIs. The source Word diagram labels the Oracle Machines as a 451+ computer quorum; this should be checked against the implementation and current protocol before deployment.

## 3. Core Architectural Layers

| Layer | Module Directory | Primary Stack | Core Responsibilities & Technical Guarantees |
| --- | --- | --- | --- |
| Layer 1: Edge Ingestion & Enforcement | edge-agent/ | Rust + C (eBPF / XDP) | Captures anomalous syscalls, memory injections, and NetFlow stats at the kernel level (<2% CPU overhead). Strips all PII locally into a 256-byte vector (CanonicalTelemetry) and enforces instant blocking via an in-memory Bloom filter. |
| Layer 2: Qubic On-Chain Orchestrator | contracts/ | Bare-Metal C++ (QPI) | Strictly static memory (StateData, zero pointers/dynamic allocation). Manages ThreatJob lifecycles, locks $QUBIC bounties, triggers Outsourced Computation, settles consensus via Oracle Machines, and splits revenue to 676 IPO Shareholders. |
| Layer 3: Vendor-Agnostic Bridge Worker | bridge-worker/ | Rust (Tokio) + gRPC/HTTP + Wasm | Implements the open ThreatAnalyzer plugin interface. Polls Qubic RPC, fetches off-chain artifacts (IPFS/S3), routes inference to external or local AI engines, and aggregates weighted verdicts into ternary labels (+1, 0, -1). |
| Layer 4: Shadow Evolution Pipeline | aigarth-evolution/ | C++ SIMD + Ternary Logic | Phase 1: Curates quorum-verified threat datasets from external plugins. Phase 2: Executes Anthill (Ant Colony Mining) fitness evaluations on Qubic CPU miners to evolve lightweight Aigarth ternary neural networks (-1, 0, +1). |


## 4. Canonical Data Contract (`schemas/`)

All components communicate through a strict binary schema (**FlatBuffers**) intended to support cross-language compatibility across C++, Rust, Python, and Go.


| Field | Type | Size | Description |
| --- | --- | --- | --- |
| job_id | uint64 | 8 Bytes | Unique on-chain job identifier |
| event_type | uint8 | 1 Byte | 1: Syscall/Process, 2: NetFlow, 3: Binary Artifact |
| entropy_score | float32 | 4 Bytes | Shannon entropy indicator (ransomware/packing detection) |
| syscall_sequence | uint16 | 128 Bytes | Sliding window of last 64 kernel syscalls |
| flow_features | float32 | 64 Bytes | Normalized packet size, inter-arrival time, and TCP flags |
| encrypted_cid | bytes32 | 32 Bytes | IPFS/Storage pointer for full sanitized artifact (optional) |


> **Schema implementation note:** The source describes a 256-byte `CanonicalTelemetry` vector. The fields listed above total **237 bytes** (8 + 1 + 4 + 128 + 64 + 32), leaving **19 bytes** unaccounted for. Padding, versioning, optional fields, and exact FlatBuffers serialization must be defined before treating 256 bytes as a fixed wire size.

## 5. Security & Anti-Tampering Guarantees


| Security Mechanism | Target Layer | Protection Guarantee |
| --- | --- | --- |
| LSM Kernel Hooks | edge-agent/ | Prevents unauthorized process termination (SIGKILL) of the telemetry daemon without cryptographic admin signatures. |
| Feeless On-Chain Heartbeat | edge-agent/ + Qubic L1 | Periodically emits 0 QU target-tick transactions as a dead-man's switch; missing ticks trigger automated host isolation. |
| Wallet Pool Rotation | edge-agent/ | Rotates local sub-identities during DDoS or anomaly bursts to bypass Qubic's address activity throttling rules. |
| Shadow Benchmarking | bridge-worker/ | New contributor plugins run at weight = 0.0 initially, scoring accuracy against quorum consensus before receiving reward weights. |


---

### GitHub rendering notes

- Save this content as **`README.md`** at the repository root, or as another file ending in `.md`.
- The architecture diagram uses **Mermaid**, which GitHub renders in Markdown previews.
- Tables use GitHub Flavored Markdown rather than pasted Word/HTML tables.
- GitHub Markdown preserves headings, lists, code formatting, and diagrams, but **does not reproduce Word's page layout, fonts, or exact column widths**.
- Figures such as `<2%` CPU overhead, sub-second target ticks, 0 QU, and the security guarantees are **architecture claims or targets**, not verified benchmarks in this document.

