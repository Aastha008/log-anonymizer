# Log Anonymizer

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)

> **Enterprise-grade PII detection, masking, and deterministic redaction for raw application logs.** Available as a high-throughput CLI tool and a lightweight REST sidecar service.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Problem Statement & Target Audience](#problem-statement--target-audience)
- [Key Features](#key-features)
- [Architecture & System Design](#architecture--system-design)
- [Technology Stack](#technology-stack)
- [Installation & Virtual Environment Setup](#installation--virtual-environment-setup)
- [Environment Variables Configuration](#environment-variables-configuration)
- [Usage Guide](#usage-guide)
  - [Command Line Interface (CLI)](#command-line-interface-cli)
  - [REST API Sidecar](#rest-api-sidecar)
- [Automated Testing](#automated-testing)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [License](#license)

---

## 🔍 Overview

**Log Anonymizer** is a dual-interface developer tool (CLI + REST API) designed to intercept raw log lines and strip or hash sensitive data before it reaches external observability platforms, third-party support desks, or analytics data lakes. 

Backed by high-throughput pattern matching engine and an SQLite persistence vault, Log Anonymizer provides format-preserving, deterministic redaction with reversible debugging capabilities.

---

## 🚨 Problem Statement & Target Audience

### The Problem
Modern distributed systems produce billions of log lines daily. Engineering teams frequently leak sensitive information into raw logs during debugging or standard application runtime:
- **Personally Identifiable Information (PII)**: Emails, Social Security Numbers (SSN), Credit Card numbers, IPv4/IPv6 addresses.
- **Credentials & Tokens**: JWTs, AWS Access Keys, Bearer Tokens, API Secret Keys.

Forwarding unredacted logs to vendor dashboards (Datadog, Splunk, Sumo Logic) or sharing log dumps with third-party partners creates severe compliance violations under **GDPR**, **HIPAA**, **PCI-DSS**, and **SOC 2**.

### Target Audience
- **DevOps & Platform Engineers**: Securing log collection pipelines (Fluentd, Logstash, Vector).
- **Site Reliability Engineers (SREs)**: Safely extracting production log samples for local troubleshooting.
- **Security & Compliance Teams**: Enforcing zero-trust log storage and data loss prevention (DLP).
- **Backend Developers**: Preventing local token/credential leaks during test runs and integration pipelines.

---

## ✨ Key Features

- **High-Throughput PII & Secret Detection**:
  Built-in regex detection engine backed by Pydantic validation rules. Instantly identifies and sanitizes:
  - Email Addresses
  - Social Security Numbers (SSN)
  - Credit Card Numbers (Luhn-compliant detection patterns)
  - IPv4 & IPv6 Addresses
  - JSON Web Tokens (JWT)
  - AWS Access Key IDs (`AKIA...`) and Secret Access Keys

- **Deterministic & Format-Preserving Masking Strategies**:
  - `FULL_REDACTION`: Replaces sensitive tokens with clean structural indicators (e.g., `[REDACTED_EMAIL]`).
  - `PARTIAL_MASK`: Preserves surrounding context for debugging (e.g., `user****@domain.com` or `4111-XXXX-XXXX-1111`).
  - `HMAC_HASH`: Generates consistent, salted HMAC hashes (`[HASH:a3f91b...]`) allowing developers to trace user actions across log flows without revealing raw identity.

- **SQLite Key-Value Reversible Vault**:
  Stores salt-hashed lookup mappings in a local SQLite database (`vault.db`), enabling authorized administrators to reverse hashes back to original tokens when investigating critical production incidents.

- **Interactive Rich CLI**:
  - **Live Stream Piping**: Intercept live stdout streams via UNIX pipes (`tail -f app.log | log-anonymizer`).
  - **Batch File Processing**: Recursively process entire directories of historical log files.
  - **Terminal Diff View**: Side-by-side terminal rendering comparing raw input lines against anonymized outputs.

- **FastAPI HTTP Sidecar Service**:
  Exposes low-latency HTTP endpoints (`/sanitize`, `/vault/lookup`) for integration into HTTP syslog forwarders, Kubernetes sidecars, or CI/CD test artifact collectors.

---

## 🏗️ Architecture & System Design

```
                     +-----------------------------------+
                     |           Input Stream            |
                     |  (CLI Stdin / Batch File / HTTP)  |
                     +-----------------+-----------------+
                                       |
                                       v
                     +-----------------+-----------------+
                     |   PII Detection & Pattern Engine  |
                     |   (src/core.py + Pydantic Rules)  |
                     +-----------------+-----------------+
                                       |
                   +-------------------+-------------------+
                   |                   |                   |
                   v                   v                   v
           [FULL_REDACTION]     [PARTIAL_MASK]        [HMAC_HASH]
                   |                   |                   |
                   +-------------------+-------------------+
                                       |
                                       v
                     +-----------------+-----------------+
                     |   SQLite Persistence Vault Manager |
                     |             (vault.db)            |
                     +-----------------+-----------------+
                                       |
                                       v
                     +-----------------+-----------------+
                     |           Output Stream           |
                     | (Stdout / Clean Log / JSON Res)  |
                     +-----------------------------------+
```

### Module Overview

| Module File | Purpose |
| :--- | :--- |
| `src/models.py` | Pydantic domain schemas for PII patterns, masking strategies, vault records, and API request/response payloads. |
| `src/core.py` | PII Detection Engine, Masking strategies (`FULL_REDACTION`, `PARTIAL_MASK`, `HMAC_HASH`), SQLite Vault persistence manager, and streaming pipeline execution logic. |
| `src/api.py` | FastAPI router and application endpoints for real-time log line sanitization sidecar service and vault lookups. |
| `src/main.py` | Typer CLI application entrypoint supporting stdin streaming, batch file processing, terminal diff views, and Uvicorn HTTP server execution. |

---

## 🛠️ Technology Stack

- **Language**: Python 3.10+
- **CLI Framework**: Typer, Rich
- **Data Validation & Schemas**: Pydantic v2
- **REST Framework**: FastAPI, Uvicorn
- **Storage / Persistence**: SQLite3 (Standard Library)
- **Testing**: pytest, pytest-cov, HTTPX

---

## 📦 Installation & Virtual Environment Setup

### Prerequisites
- Python 3.10 or higher installed on your system.

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-org/log-anonymizer.git
   cd log-anonymizer
   ```

2. **Create and activate a virtual environment:**
   ```bash
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate

   # On Windows
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## ⚙️ Environment Variables Configuration

Copy the sample environment file to create your local `.env` setup:

```bash
cp .env.example .env
```

### Environment Configuration Options

```env
# Application Runtime Options
LOG_LEVEL=INFO

# Vault Storage Configuration
VAULT_DB_PATH=vault.db
HMAC_SALT_KEY=super-secret-salt-key-change-in-production

# FastAPI Server Options
FASTAPI_HOST=127.0.0.1
FASTAPI_PORT=8000
```

---

## 🚀 Usage Guide

### Command Line Interface (CLI)

The application provides an intuitive interactive CLI powered by Typer and Rich.

```bash
python -m src.main --help
```

#### 1. Live Piping / Stdin Streaming
Pipe active log streams directly into `log-anonymizer`:

```bash
cat sample.log | python -m src.main stream
```
*Or with live log files:*
```bash
tail -f /var/log/nginx/access.log | python -m src.main stream --strategy HMAC_HASH
```

#### 2. Terminal Diff Preview
Compare original and sanitized lines in a rich side-by-side terminal diff view:

```bash
python -m src.main diff sample.log
```

#### 3. Batch Directory Processing
Anonymize a folder containing multiple `.log` or `.txt` files:

```bash
python -m src.main batch --input ./raw_logs --output ./sanitized_logs --strategy PARTIAL_MASK
```

#### 4. Launch the Sidecar API Server
Start the embedded FastAPI sidecar server via CLI:

```bash
python -m src.main serve --host 127.0.0.1 --port 8000
```

---

### REST API Sidecar

Once running via `python -m src.main serve`, access interactive API documentation at `http://127.0.0.1:8000/docs`.

#### Endpoints Summary

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service health check status. |
| `POST` | `/sanitize` | Accepts log lines and returns anonymized payloads. |
| `POST` | `/vault/lookup` | Resolves a salted HMAC hash back to raw original value (Requires authorization). |

#### API Request Examples

##### 1. Sanitize Log Payload
```bash
curl -X 'POST' \
  'http://127.0.0.1:8000/sanitize' \
  -H 'Content-Type: application/json' \
  -d '{
    "text": "User john.doe@example.com logged in from 192.168.1.50 with AWS Key AKIAIOSFODNN7EXAMPLE",
    "strategy": "HMAC_HASH"
  }'
```

**Response:**
```json
{
  "sanitized_text": "User [HASH:e2c8a1...] logged in from [HASH:9b3f4c...] with AWS Key [HASH:7a1d2e...]",
  "detected_count": 3,
  "entities": [
    {"type": "EMAIL", "masking_strategy": "HMAC_HASH"},
    {"type": "IP_ADDRESS", "masking_strategy": "HMAC_HASH"},
    {"type": "AWS_KEY", "masking_strategy": "HMAC_HASH"}
  ]
}
```

##### 2. Vault Reverse Lookup
```bash
curl -X 'POST' \
  'http://127.0.0.1:8000/vault/lookup' \
  -H 'Content-Type: application/json' \
  -d '{
    "hash_value": "e2c8a1..."
  }'
```

**Response:**
```json
{
  "found": true,
  "original_value": "john.doe@example.com",
  "entity_type": "EMAIL"
}
```

---

## 🧪 Automated Testing

Log Anonymizer includes test suites covering core regex detection models, masking strategies, database vault functionality, and FastAPI endpoints.

### Execute All Tests
```bash
pytest
```

### Test Coverage Report
```bash
pytest --cov=src --cov-report=term-missing
```

### Execute Specific Test Modules
```bash
# Test Core Detection & Engine Logic
pytest tests/test_core.py

# Test API Endpoints
pytest tests/test_api.py
```

---

## 📁 Project Structure

```
log-anonymizer/
├── .env.example            # Environment default configuration template
├── .gitignore              # standard git ignore patterns
├── requirements.txt        # Production & development dependencies
├── src/
│   ├── __init__.py         # Package initializer
│   ├── api.py              # FastAPI sidecar application & endpoints
│   ├── core.py             # Detection engine, strategies, vault database manager
│   ├── main.py             # Typer CLI application entrypoint
│   └── models.py           # Pydantic schemas & data transfer objects
└── tests/
    ├── __init__.py         # Test package initializer
    ├── test_api.py         # End-to-end API integration tests
    └── test_core.py        # Core Engine unit & unit detection tests
```

---

## 🗺️ Roadmap / Future Enhancements

- [ ] **Custom Regex Plugin Loader**: Support user-defined YAML regex rules for proprietary enterprise tokens.
- [ ] **Distributed Hash Vault**: Redis / HashiCorp Vault storage backend options for multi-node sidecar deployments.
- [ ] **Kafka Stream Connector**: Native consumer/producer plugin for real-time Kafka topic anonymization.
- [ ] **Presidio Backend Integration**: Fallback integration option with Microsoft Presidio for NLP-based PII detection.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.