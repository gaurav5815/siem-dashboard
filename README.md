# 🛡️ ThreatScope: Advanced SIEM & Threat Intelligence Platform

> **A professional-grade, full-stack Security Information and Event Management (SIEM) dashboard designed for real-time threat detection, automated incident response, and MITRE ATT&CK-based attack simulations.**

---

## 📖 Project Overview

**ThreatScope** is a high-performance cybersecurity monitoring platform that bridges the gap between raw log data and actionable threat intelligence. Built with a modern, high-concurrency architecture, it enables security teams to ingest millions of events, correlate them using sophisticated rules, and visualize complex attack patterns in real-time.

Whether you are simulating a state-sponsored APT via the **Attack Simulation Engine** or monitoring live traffic through the **Global Event Stream**, ThreatScope provides the visibility and automation required for modern SOC operations.

---

## ✨ Key Features

### 🔍 Real-Time Log Ingestion & Normalization
*   **Multi-Source Support**: Built-in normalizers for Firewalls, IDS/IPS, Authentication logs, Endpoint activity, DNS, and Web Proxies.
*   **High-Speed Pipeline**: Utilizes **Redis Streams** for ultra-low latency event distribution.
*   **Automatic Severity Classification**: Intelligent regex-based engine that classifies events from `Info` to `Critical` on arrival.

### 🧠 Advanced Correlation Engine
Detect complex attack patterns using three distinct rule types:
*   **Threshold Rules**: Detect volumetric anomalies (e.g., Brute Force).
*   **Sequence Rules**: Identify multi-stage attack chains (e.g., Recon → Exploit → C2).
*   **Aggregation Rules**: Track cardinality spikes (e.g., Port Scanning across multiple IPs).
*   **MITRE ATT&CK Mapping**: Every rule is mapped to specific tactics and techniques for context-rich alerting.

### 🎯 Automated Attack Simulation
*   **Playbook Execution**: Run realistic attack scenarios including **Phishing with C2**, **Lateral Movement**, and **Data Exfiltration**.
*   **Scenario Runner**: Safely simulate adversary behavior to test your detection rules and incident response playbooks.

### 📊 Professional Security Dashboard
*   **Live Event Feed**: Sub-second updates via Server-Sent Events (SSE).
*   **Visual Analytics**: Severity distribution, attack timelines, and top-attacker tracking.
*   **Alert Lifecycle Management**: Full workflow for acknowledging, investigating, and resolving incidents.

---

## 🏗️ System Architecture

ThreatScope is designed as a modular, decoupled system to ensure scalability and reliability.

### High-Level Data Flow

```mermaid
graph TD
    A[Log Sources / Attack Sim] -->|HTTP POST| B[Flask API]
    B --> C{Normalizer & Classifier}
    C -->|Store| D[(MongoDB)]
    C -->|Publish| E[Redis Streams]
    
    E --> F[Correlation Engine]
    E --> G[SSE Stream Service]
    
    F -->|Match| H{Rule Engine}
    H -->|Fire Alert| I[(MongoDB)]
    H -->|Alert Stream| J[Redis Streams]
    
    J --> K[SSE Alert Service]
    G --> L[React Dashboard]
    K --> L[React Dashboard]
```

### Component Breakdown

| Layer | Responsibility | Technology |
| :--- | :--- | :--- |
| **Frontend** | Real-time visualization & UI State | React 19, TypeScript, Zustand, TanStack Query |
| **Backend** | API, Business Logic & Orchestration | Flask, Pydantic, Gunicorn |
| **Processing** | Log Normalization & Correlation | Python Threading, Redis Streams |
| **Data Store** | Persistent Document Storage | MongoDB 8.0 (MongoEngine) |
| **Caching/Bus** | Real-time Pub/Sub & Rate Limiting | Redis 7 |
| **Proxy** | TLS, Rate Limiting & SSE Passthrough | Nginx |

---

## 💻 Tech Stack

### Backend (The Brain)
*   **Flask**: Lightweight web framework using the Application Factory pattern for testability.
*   **Pydantic**: Strict data validation for all incoming and outgoing payloads.
*   **Redis Streams**: A high-performance message bus for decoupling ingestion from processing.
*   **MongoEngine**: Advanced ODM for MongoDB, providing structured access to semi-structured log data.
*   **Argon2id**: State-of-the-art password hashing with timing-attack protection.

### Frontend (The Eyes)
*   **React 19**: Latest React features for a smooth, responsive UI.
*   **visx**: Low-level visualization primitives for high-performance security charts.
*   **Tailwind CSS**: Utility-first styling for a sleek, dark-themed SaaS aesthetic.
*   **Zustand**: Minimalist state management for real-time log buffers.

---

## 🧠 Core Engines

### 1. The Correlation Engine
The heart of ThreatScope is a multi-threaded daemon that consumes logs from Redis and evaluates them against a rule registry.
*   **Sliding Window Analysis**: Maintains in-memory state for time-bounded event correlation.
*   **Cooldown Management**: Prevents alert fatigue by suppressing duplicate alerts for the same group (e.g., Source IP).
*   **Rule Caching**: Optimized MongoDB access with intelligent TTL-based caching.

### 2. The Normalization Engine
Uses a **Registry Pattern** to transform diverse log formats into a unified schema:
```python
@_register(SourceType.FIREWALL)
def _normalize_firewall(data: dict) -> dict:
    return {
        "action": data.get("action"),
        "protocol": data.get("protocol"),
        "bytes_sent": data.get("bytes_sent", 0),
    }
```

### 3. Scenario Runner
Simulates multi-stage attacks by replaying YAML-defined playbooks. It ensures that your SIEM is effective against:
*   **Initial Access** (Phishing)
*   **Execution** (Malicious PowerShell)
*   **Exfiltration** (DNS Tunneling)

---

## 🔐 Security Architecture

ThreatScope implements a **Defense-in-Depth** strategy:
1.  **Nginx Layer**: Rate limiting (3r/s for auth), request size limits, and security headers (CSP, HSTS).
2.  **API Layer**: JWT-based authentication, Role-Based Access Control (RBAC), and constant-time password verification.
3.  **Application Layer**: Input sanitization via Pydantic and safe MongoDB query construction via MongoEngine.

---

## 🚀 Getting Started

### Prerequisites
*   [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)
*   [Just](https://github.com/casey/just) (optional, but recommended)

### 1. Initialize the Environment
```bash
cp .env.example .env
```

### 2. Launch the Platform
```bash
# Using Just
just up

# Using Docker Compose
docker compose up -d --build
```

### 3. Access the Dashboard
*   **URL**: `http://localhost:8431`
*   **Default Credentials**: Check `.env` (Admin/Password)

---

## 📂 Project Structure

```text
threatscope/
├── backend/            # Flask Application
│   ├── app/
│   │   ├── controllers/# Business logic
│   │   ├── core/       # Auth, decorators, streaming
│   │   ├── engine/     # Correlation & Normalization
│   │   ├── models/     # MongoDB Documents
│   │   └── routes/     # API Endpoints
├── frontend/           # React Application
│   ├── src/
│   │   ├── api/        # Hooks & API client
│   │   ├── components/ # Atomic UI components
│   │   └── core/       # Stores & Types
├── conf/               # Nginx & System configs
├── docker-compose.yml  # Production deployment
└── dev.compose.yml     # Development setup
```

---

## 📜 License & Acknowledgments

Distributed under the **AGPL v3.0 License**.

**Author**: [Your Name/Handle]
*Focusing on building high-performance, open-source security tools.*

---

<div align="center">
  <sub>Built with ❤️ for the Cybersecurity Community</sub>
</div>