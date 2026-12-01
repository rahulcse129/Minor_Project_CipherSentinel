# CipherSentinel

**An end-to-end encrypted messaging platform with a custom handshake protocol, a security-event data pipeline, and an AI-based threat detector.**

CipherSentinel is a course project that ties together four subjects in one system:

| Subject | What it contributes |
|---|---|
| **Computer Networking** | Custom framed wire protocol over TCP, handshake state machine, flow metrics, simulated network lab |
| **Security** | E2EE, PKI, authentication, attack and defense lab, threat model, tamper-evident audit log |
| **Data Engineering** | Event streaming, data lake, batch and stream jobs, data quality checks, dashboards |
| **AI / ML** | Intrusion and anomaly detection on metadata, evaluation, serving, drift monitoring |

The messaging system generates real security and network data. The pipeline processes it. The model detects attacks in it.

> **Privacy by design:** messages are end-to-end encrypted, so the server never sees content. All analytics and models run on **metadata only** (timing, sizes, counts, failure reasons, IPs).

---

## Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [Handshake Protocol](#handshake-protocol)
- [Wire Format](#wire-format)
- [Attack and Defense Lab](#attack-and-defense-lab)
- [Data Engineering Layer](#data-engineering-layer)
- [AI Threat Detection](#ai-threat-detection)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Evaluation and Results](#evaluation-and-results)
- [Roadmap](#roadmap)
- [Threat Model](#threat-model)
- [References](#references)
- [License](#license)

---

## Architecture

```
Clients <-> E2EE Messaging Server (handshake, relay, CA, auth)
                 |
                 | emits metadata events (no message content)
                 v
          Kafka topics: handshake_events, auth_events, flow_stats, audit_log
                 |
        +--------+---------+
        v                  v
 Stream processing     Raw storage (data lake, Parquet)
 (windowed features)          |
        |                     v
        |            Batch jobs (Airflow): clean, aggregate, label
        |                     |
        v                     v
  Online scoring  <-- Model training + registry (MLflow)
        |
        v
 Alerts, dashboards, automatic responses (block IP, force re-auth)
```

---

## Features

### Messaging and security
- Custom authenticated handshake built from **standard primitives** (no homemade crypto)
- Ephemeral key exchange (X25519) for **forward secrecy**
- Signatures (Ed25519 or ECDSA) over the full handshake transcript
- Per-direction keys derived with HKDF
- AES-256-GCM (or ChaCha20-Poly1305) with counter-based nonces and sequence numbers
- End-to-end encryption: the server relays ciphertext only
- User accounts with Argon2-hashed passwords, rate limiting, and lockout
- Small internal CA issuing X.509 certificates, with expiry and revocation (CRL)
- Tamper-evident audit log using a hash chain
- Hardened server: connection caps, timeouts, maximum message size, strict parsing

### Data and AI
- Kafka event streaming with schema-registered Avro or Protobuf events
- Bronze / silver / gold data lake in partitioned Parquet
- Orchestrated batch pipelines with data quality gates
- Windowed streaming features (failed logins per IP per minute, handshake rate, bytes per flow)
- Detector comparison: rule baseline vs. Random Forest vs. Isolation Forest
- Explainability with SHAP, experiment tracking with MLflow
- Real-time scoring loop with alerts and automatic response

---

## Handshake Protocol

A simplified, TLS 1.3 / Noise-inspired design:

1. **ClientHello**: client ephemeral public key + random nonce + supported versions and ciphers
2. **ServerHello**: server ephemeral public key + nonce + certificate + signature over the transcript so far
3. **Key derivation**: both sides compute the DH shared secret, then run HKDF over the secret and both nonces to get separate client-to-server and server-to-client keys
4. **ClientFinished**: client sends a signature or MAC over the full transcript, encrypted under the new keys
5. **Encrypted messaging**: every message is AEAD-encrypted with a counter-based nonce and sequence number

Signing the whole transcript (including the negotiated version and cipher list) prevents downgrade attacks. Ephemeral keys mean a stolen long-term key cannot decrypt past sessions.

---

## Wire Format

All messages are length-prefixed to handle TCP framing.

```
+---------+---------+----------+-----------+-----------------+--------+
| Version | Type    | Length   | Seq No.   | Ciphertext      | Tag    |
| 1 byte  | 1 byte  | 4 bytes  | 8 bytes   | variable        | 16 B   |
+---------+---------+----------+-----------+-----------------+--------+
```

- **Type:** handshake, data, key update, close, error
- The header is authenticated as AEAD associated data
- The parser rejects oversized lengths, unknown types, and out-of-window sequence numbers

> Adjust the field sizes above to match your final implementation.

---

## Attack and Defense Lab

Each attack is demonstrated against a deliberately weakened build, then shown failing against the hardened one.

| Attack | Defense |
|---|---|
| Man-in-the-middle on unauthenticated DH | Signed transcript and certificate validation |
| Replay | Sequence numbers and a nonce window |
| Downgrade | Signing the negotiated version and cipher list |
| Brute-force login | Argon2, rate limits, lockout |
| Message tampering | AEAD authentication tag |
| Nonce reuse in GCM | Counter-based nonces |
| SYN flood / connection exhaustion | Timeouts, connection caps, simplified handshake cookies |
| Malformed packets / oversized length fields | Strict parser, fuzzing evidence |
| Stolen long-term key | Forward secrecy |
| ARP spoofing (LAN) | Content stays protected; redirection itself is out of scope and documented |

Evidence tools: Wireshark, Nmap, SpotBugs / SonarQube / OWASP Dependency-Check, and a fuzzer against the packet parser.

---

## Data Engineering Layer

| Topic | Implementation |
|---|---|
| Ingestion | Server and clients publish events to Kafka (or Redpanda) |
| Schema management | Schema registry with versioned, backward-compatible events |
| Stream processing | Windowed features via Flink, Spark Structured Streaming, or Kafka Streams |
| Data lake | Bronze (raw), silver (cleaned), gold (features and aggregates) in Parquet |
| Batch processing | Daily aggregates, labeling, and training-set builds |
| Orchestration | Airflow or Dagster DAGs with retries and backfills |
| Storage | PostgreSQL (users, certs), ClickHouse or TimescaleDB (time series), object storage (lake) |
| Data quality | Great Expectations or Soda checks that fail the pipeline on bad data |
| Reliability | Idempotent consumers, deduplication, late-event handling, dead-letter queue |
| Lineage | Raw data to feature table to model tracking, IP anonymization and retention |
| Dashboards | Grafana or Superset for login failures, handshake latency, attack timelines, alerts |

---

## AI Threat Detection

**Goal:** detect attacks on the system from the metadata it generates.

**Data**
- Lab-generated traffic: normal simulated users plus scripted attacks (port scans, SYN floods, brute force, replay, malformed packets), labeled automatically
- Public benchmarks for supplementary evaluation: CIC-IDS2017, UNSW-NB15, NSL-KDD

**Models compared**
- Rule/threshold baseline
- Random Forest, XGBoost, logistic regression (supervised)
- Isolation Forest, autoencoder, one-class SVM (anomaly detection)

**Methodology**
- Time-based or attack-run-based splits to avoid leakage
- Class imbalance handling (class weights, SMOTE, anomaly-based training)
- Metrics: precision, recall, F1, PR-AUC, and **false positive rate**
- SHAP explanations and comparison against the rule baseline

**MLOps**
- MLflow tracking and model registry
- Shared feature code between training and serving
- Serving via ONNX Runtime in Java or a FastAPI service
- Drift monitoring and retraining triggers
- Measured detection delay from attack start to alert

**AI security experiments**
- Adversarial evasion (slow or spread-out attacks) and hardening
- Data poisoning impact on the detector

---

## Tech Stack

| Layer | Tools |
|---|---|
| Core | Java, Netty or Spring Boot, JCA / BouncyCastle |
| Streaming | Kafka, Flink / Spark / Kafka Streams |
| Orchestration | Airflow or Dagster |
| Storage | PostgreSQL, ClickHouse, Parquet |
| ML | Python, scikit-learn, XGBoost, PyTorch, MLflow, ONNX |
| Observability | Prometheus, Grafana |
| Infra | Docker Compose (optionally Kubernetes) |

---

## Repository Structure

```
ciphersentinel/
├── messaging/            # Java: server, client, handshake, wire protocol, CA
├── attacks/              # Attack scripts and traffic generators
├── pipeline/
│   ├── schemas/          # Avro / Protobuf event definitions
│   ├── streaming/        # Stream processing jobs
│   ├── batch/            # Batch jobs and Airflow DAGs
│   └── quality/          # Data quality checks
├── ml/
│   ├── features/         # Shared feature engineering
│   ├── training/         # Notebooks and training scripts
│   └── serving/          # ONNX / FastAPI scoring service
├── dashboards/           # Grafana / Superset definitions
├── docs/                 # Protocol spec, threat model, diagrams, report
├── docker-compose.yml
└── README.md
```

> Update this tree to match your actual layout.

---

## Getting Started

### Prerequisites
- JDK 17+
- Docker and Docker Compose
- Python 3.10+ (for ML components)

### Run the lab

```bash
git clone https://github.com/<your-username>/ciphersentinel.git
cd ciphersentinel

# Start Kafka, databases, dashboards, server, CA
docker compose up -d

# Build and run the messaging client
cd messaging
./gradlew build
./gradlew run --args="--server localhost:9443"
```

### Run an attack demo

```bash
# Example: brute-force login against the target
python attacks/bruteforce.py --target localhost:9443 --rate 50
```

### Train the detector

```bash
cd ml
pip install -r requirements.txt
python training/train.py --config configs/baseline.yaml
```

> Commands are placeholders. Replace them with your real build and run steps.

---

## Evaluation and Results

Results will be added as experiments complete.

| Metric | Value |
|---|---|
| Handshake latency (avg) | _TBD_ |
| Throughput vs. plain TCP | _TBD_ |
| Pipeline throughput (events/sec) | _TBD_ |
| Detector recall (SYN flood / brute force) | _TBD_ |
| Detector false positive rate | _TBD_ |
| Detection delay (attack start to alert) | _TBD_ |

---

## Roadmap

- [ ] Framed TCP chat and handshake with encrypted messages
- [ ] Authentication, accounts, and CA
- [ ] Attack demos and event emission to Kafka
- [ ] Stream and batch pipeline with a data lake
- [ ] Data quality checks, dashboards, and orchestration
- [ ] Feature engineering, labeling, and baseline models
- [ ] Model comparison, explainability, and serving
- [ ] Real-time detection loop with alerts and automatic response
- [ ] Adversarial tests, benchmarks, threat model, and final report

**Stretch goals:** key ratcheting (Double Ratchet style), session resumption, group chat, federated learning demo, Kubernetes deployment.

---

## Threat Model

The full STRIDE analysis lives in [`docs/threat-model.md`](docs/threat-model.md).

**In scope:** network attackers (passive and active), malicious clients, brute-force and DoS attempts, stolen long-term keys.

**Out of scope:** endpoint compromise, traffic-analysis and metadata leakage beyond what is documented, and side-channel attacks.

---

## References

- [RFC 8446: TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446)
- [The Noise Protocol Framework](https://noiseprotocol.org/)
- Signal: X3DH and Double Ratchet specifications
- CIC-IDS2017, UNSW-NB15, NSL-KDD intrusion detection datasets
- Stanford CS144: Introduction to Computer Networking

---

## Disclaimer

This is an **educational project**. It has not been independently audited and should not be used to protect real-world sensitive communications.

## License

Released under the MIT License. See [`LICENSE`](LICENSE) for details.

## Authors

- _Your Name_ ([@your-github](https://github.com/your-github))
- _Teammates, if any_

Course: _Computer Networking, Your University, Semester/Year_
