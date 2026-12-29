System Architecture: Qubic Hybrid AI Cybersecurity (AigarthShield)


1. Overview & Vision

AigarthShield is an open-source, decentralized, hybrid AI threat-hunting and autonomous defense framework built on the Qubic Network.
It solves the latency, gas-fee overhead, and single-vendor lock-in of traditional Security Operations Centers (SOC) by combining:
1. Feeless Layer-1 Telemetry & Settlement: Sub-second target-tick transactions on Qubic for zero-fee anomaly reporting and automated bounty escrow.
2. Modular Outsourced Computation: A vendor-agnostic Bridge Worker architecture allowing any external AI model (Python ML, Bittensor subnets, local LLMs, YARA engines) to analyze threats in Phase 1.
3. Autonomous Evolutionary Defense (Phase 2): Continuous distillation of verified threat datasets into ternary neural networks (Aigarth Intelligent Tissue Units) evolved cumulatively via Anthill (Ant Colony Mining) directly on Qubic CPU miners.

2. High-Level System Topology

Show Code
Download diagram SVG

3. Core Architectural Layers


Layer 1: Edge Ingestion & Enforcement SDK (edge-agent/)

• Technology: Rust + C (eBPF / XDP).
• Responsibility: Captures anomalous syscalls, memory injections, and network flow statistics (NetFlow) at the kernel level with <2% CPU overhead.
• Zero-PII Sanitization: Strips all sensitive payloads, customer data, and internal IPs locally, converting events into a standardized 256-byte binary feature vector (CanonicalTelemetry).
• Local Enforcement: Maintains an in-memory Bloom filter of quorum-verified Indicators of Compromise (IoCs) for instant blocking without chain round-trips.

Layer 2: Qubic On-Chain Orchestrator (contracts/AigarthShield.h)

• Technology: Bare-metal C++ using Qubic Programming Interface (QPI).
• Constraints: Strictly static memory allocation within StateData (no dynamic pointers, no external libraries).
• Responsibilities:
	• Manages ThreatJob lifecycles and locks $QUBIC bounties.
	• Emits quorum-authorized Outsourced Computation tasks.
	• Consumes consensus verdicts via Oracle Machines (FinalizeThreatIntel).
	• Distributes protocol fees between the contract's executionFeeReserve (for burn operations) and the 676 IPO Shareholders.

Layer 3: Vendor-Agnostic Bridge Worker (bridge-worker/)

• Technology: Rust (tokio async runtime) + gRPC/HTTP + WebAssembly.
• Design Pattern: Plugin Adapter Architecture. The core worker handles Qubic RPC polling, artifact fetching (IPFS/S3), and Oracle reporting, while delegating AI inference to external or local plugins via the ThreatAnalyzer interface.
• Ensemble Consensus: Aggregates verdicts from multiple configured plugins using weighted voting and normalizes outcomes into ternary labels (+1 Threat, 0 Uncertain, -1 Benign).

Layer 4: Shadow Evolution Pipeline (aigarth-evolution/)

• Phase 1 (Bootstrap): Relies on external AI plugins via the Bridge Worker to classify real-world anomalies and build a cryptographically verified, public Ternary Threat Dataset.
• Phase 2 (Autonomy): Once dataset batches reach threshold size, Qubic miners execute Anthill (Ant Colony Mining) fitness evaluations to evolve lightweight Aigarth ternary neural networks (-1, 0, +1). Traffic gradually shifts from external bridges to native on-chain CPU inference.

4. Canonical Data Contract (schemas/)

All components communicate using a strict binary schema (FlatBuffers) to guarantee cross-language compatibility (C++, Rust, Python, Go):

Field
