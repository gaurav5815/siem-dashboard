````markdown
# ███████╗██╗███████╗███╗   ███╗
# ██╔════╝██║██╔════╝████╗ ████║
# ███████╗██║█████╗  ██╔████╔██║
# ╚════██║██║██╔══╝  ██║╚██╔╝██║
# ███████║██║███████╗██║ ╚═╝ ██║
# ╚══════╝╚═╝╚══════╝╚═╝     ╚═╝

# 🚨 SIEM Dashboard (Security Information & Event Management)

> Full-stack **SIEM Dashboard** with real-time log ingestion, correlation engine, and MITRE ATT&CK-based attack simulation.

---

## 📌 Project Overview

This project is a **real-time cybersecurity monitoring platform** that simulates enterprise-grade SIEM capabilities. It collects logs, correlates events, detects suspicious behavior, and visualizes security threats using modern web technologies.

---

## ⚡ Features

### 🔍 Real-Time Log Processing
- Continuous log ingestion system
- Event parsing and normalization
- High-speed processing using Redis Streams

### 🧠 Correlation Engine
Supports 3 types of rules:
- **Threshold Rules** → Trigger alerts after N events
- **Sequence Rules** → Detect ordered attack patterns
- **Aggregation Rules** → Combine multiple events into a single alert

---

### 🎯 Attack Simulation Engine
Simulates real-world attacks mapped to **MITRE ATT&CK Framework**:
- Brute Force Attack
- DNS Tunneling (Data Exfiltration)
- Phishing Attack → Command & Control (C2)
- Privilege Escalation + Persistence

---

### 📊 Dashboard & Visualization
- Live event feed (Server-Sent Events)
- Severity distribution charts
- Timeline-based attack visualization
- Top attacker IP tracking

---

### 🧾 Log Viewer
- Paginated log system
- Filter by:
  - Severity
  - Source IP
  - Event type
- Real-time updates

---

### 🚨 Alert Management System
Full alert lifecycle:
- Acknowledge
- Investigate
- Resolve
- Mark as False Positive

---

### 👥 User Management
- Role-Based Access Control (RBAC)
  - Admin
  - Analyst
- Authentication using JWT
- Secure password hashing (Argon2)

---

## 🏗️ Tech Stack

### Backend
- Flask
- MongoEngine
- Redis Streams
- Pydantic
- JWT Authentication
- Gunicorn

### Frontend
- React 19
- TypeScript
- Vite
- TanStack Query
- Zustand
- visx (charts)
- SCSS Modules

### Database
- MongoDB
- Redis

### DevOps
- Docker & Docker Compose
- Just (command runner)

---

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/siem-dashboard.git
cd siem-dashboard
````

---

### 2. Setup Environment Variables

```bash
cp .env.example .env
```

---

### 3. Run with Docker

```bash
docker compose up -d --build
```

---

### 4. Open in Browser

```
http://localhost:8431
```

---

## 📂 Project Structure

```
siem-dashboard/
│
├── backend/          # Flask backend
├── frontend/         # React frontend
├── conf/             # Configuration files
├── assets/           # Images and UI assets
├── learn/            # Learning modules
├── docker-compose.yml
├── dev.compose.yml
└── README.md
```

---

## 📘 Learning Modules

This project includes guided learning:

| Module              | Description                |
| ------------------- | -------------------------- |
| 00 - Overview       | Setup and prerequisites    |
| 01 - Concepts       | Cybersecurity fundamentals |
| 02 - Architecture   | System design              |
| 03 - Implementation | Code walkthrough           |
| 04 - Challenges     | Advanced exercises         |

---

## 🔐 Security Concepts Covered

* SIEM Architecture
* Log Correlation
* Threat Detection
* MITRE ATT&CK Mapping
* Event Aggregation
* Real-Time Monitoring
* Incident Response Workflow

---

## 🎯 Use Cases

* Cybersecurity learning platform
* SOC (Security Operations Center) simulation
* Academic project (B.Tech / M.Tech)
* Portfolio project for placements
* Threat detection system prototype

---

## ⚙️ Useful Commands

If using `just`:

```bash
just
```

Install `just`:

```bash
curl -sSf https://just.systems/install.sh | bash -s -- --to ~/.local/bin
```

---
## 📜 License

Licensed under **AGPL v3.0**

---

## ⭐ Future Enhancements

* AI-based anomaly detection
* Integration with real threat feeds
* Webhook integrations (Slack, Email alerts)
* Advanced threat hunting queries
* Kubernetes deployment

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork and submit PRs.

---

## 💡 Final Note

This project demonstrates **real-world cybersecurity engineering skills**, combining backend systems, frontend visualization, and threat intelligence concepts into a single platform.


## 👨‍💻 Author

**Gaurav Kumar**  
B.Tech Cybersecurity Student  
NIIT University  

---