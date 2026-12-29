# Contributing to AigarthShield

Thank you for your interest in building open, decentralized cybersecurity infrastructure on the **Qubic Network**! Because this system bridges low-level kernel engineering, bare-metal C++ smart contracts, and modular AI inference, we welcome contributors from all backgrounds.

## 1. Where You Can Contribute

You do **not** need to understand the entire stack to contribute. Pick the track that matches your expertise:

| Contributor Track | Directory | Primary Stack | What You Can Build |
| --- | --- | --- | --- |
| AI & ML Researchers | /plugin-sdk/ | Python, PyTorch, ONNX, Go | New external ThreatAnalyzer plugins (malware classifiers, anomaly detectors, Bittensor/LLM wrappers). |
| Security & Threat Hunters | /rules/ & /edge-agent/ | YARA, C (eBPF), Wasm | High-precision eBPF syscall probes, zero-day YARA rules, and PII sanitization filters. |
| Systems & Bridge Devs | /bridge-worker/ | Rust, gRPC, Docker | Core worker optimizations, IPFS/Arweave storage adapters, and SIEM connectors (Splunk/Elastic). |
| Qubic Core & AI Engineers | /contracts/ & /aigarth-evolution/ | C++ (QPI), SIMD | Smart contract extensions, Oracle parsers, and Aigarth ternary fitness evaluators for Anthill. |

## 2. Quickstart: Building an External AI Plugin (5 Minutes)

You can add a new AI detection engine in **any programming language** without touching Rust or C++ code by implementing the HTTP/gRPC Plugin Contract.

### Step 1: Clone & Start Local Dev Environment

> **Repository URL required:** The original document only provides `https://github.com` rather than the full repository URL. Copy the actual clone URL from your GitHub repository's **Code** menu, then run:

```bash
git clone YOUR_REPOSITORY_CLONE_URL
cd qubic-aigarth-shield
cp bridge-worker/plugins.example.toml bridge-worker/plugins.toml
```

### Step 2: Implement the Analyzer Endpoint

Create an HTTP POST endpoint (`/v1/analyze`) that accepts `CanonicalTelemetry` JSON and returns a `ThreatVerdict`.

**Request payload (`POST /v1/analyze`):**

```json
{
  "job_id": 10492,
  "event_type": 1,
  "entropy_score": 7.89,
  "syscall_sequence": [59, 9, 10, 257],
  "flow_features": [0.12, 0.85, 0.04, 1.0],
  "raw_artifact_bytes": null
}
```

**Expected response (`200 OK`):**

```json
{
  "plugin_name": "my-custom-detector-v1",
  "ternary_label": 1,
  "confidence": 0.92,
  "threat_category": "ransomware-encryption-burst",
  "mitigation_rule": "rule RansomBurst { condition: entropy > 7.8 }"
}
```

**`ternary_label` must strictly be:**

- `1`: Malicious / Threat
- `0`: Uncertain / Abstain
- `-1`: Benign / Safe

### Step 3: Register in Shadow Mode

Add your plugin to `bridge-worker/plugins.toml` with `weight = 0.0` to benchmark accuracy against live test vectors without affecting consensus:

```toml
[[plugins]]
type = "http_webhook"
name = "my-custom-detector-v1"
endpoint = "http://localhost:8000/v1/analyze"
weight = 0.0
timeout_ms = 2000
```

## 3. Coding Standards & Hard Rules

| Module Scope | Rule / Standard | Technical Enforcement & Requirements |
| --- | --- | --- |
| Qubic C++ Contracts (/contracts/) | Zero Pointers & Static Memory | Never use new, malloc, std::vector, or raw pointers (*). Use fixed-size QPI arrays (Array<T, N>) and static StateData. |
| Qubic C++ Contracts (/contracts/) | No External Includes | Contracts must compile cleanly inside the bare-metal Qubic Core binary using only QPI headers. |
| Qubic C++ Contracts (/contracts/) | Deterministic Execution | Floating-point non-determinism is forbidden in contract state transitions; use scaled integers (sint64 / uint64). |
| Edge Telemetry (/edge-agent/) | Strict Zero-PII Policy | Any PR modifying edge-agent must pass automated PII-leakage tests (cargo test --test pii_sanitization). Raw payloads or private IPs must never leave the host. |
| Bridge & Plugins (/bridge-worker/) | Strict Latency Timeouts | All plugins must respond within 2500ms by default. Slow models must implement internal caching or asynchronous batching. |
| Data Schemas (/schemas/) | Backward Compatibility | Never modify existing field IDs in schemas/telemetry.fbs. Only append new fields to preserve compatibility. |

## 4. Pull Request (PR) Process

1. **Fork & Branch:** Create a feature branch from `main` using `feat/plugin-<name>`, `fix/contract-<issue>`, or `perf/ebpf-<component>`.
2. **Run Local Test Suite:** Execute the relevant checks:

   ```bash
   ./scripts/test_qpi_aio.sh
   cargo test --workspace
   pytest plugin-sdk/python-starter/tests/
   ```

   These cover the AIO Qubic Dev Kit, Rust Bridge & Schemas, and Python SDK respectively.
3. **Submit PR:** Include benchmark metrics: latency (ms), false-positive rate on the standard test dataset, and memory footprint.
4. **Code Review:** At least one maintainer from the relevant track must approve before merging.

## 5. Community & Governance

| Governance Area | Policy & Guidelines |
| --- | --- |
| Dataset Governance | All verified ternary datasets generated by the network are published under open licenses to accelerate decentralized AI defense research. |
| Security Disclosures | Do not open public GitHub issues for vulnerabilities in the edge-agent or AigarthShield.h contract. Follow SECURITY.md for encrypted disclosure. |

> **Security reminder:** Do not publish vulnerability details in public issues. Follow [`SECURITY.md`](SECURITY.md) for encrypted disclosure once that policy file is available in the repository.
