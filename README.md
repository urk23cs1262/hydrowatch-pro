# 💧 HydroWatch
### AI-Driven Smart Water Infrastructure Monitoring Platform
**Tamil Nadu Water Distribution Network — Production-Ready SaaS**

![HydroWatch](https://img.shields.io/badge/HydroWatch-v1.0.0-38bdf8?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?style=for-the-badge&logo=fastapi)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestrated-326CE5?style=for-the-badge&logo=kubernetes)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana)
![Terraform](https://img.shields.io/badge/Terraform-Azure-7B42BC?style=for-the-badge&logo=terraform)

---

## 🌟 Overview

HydroWatch is a production-grade AI-powered smart water infrastructure monitoring platform built for municipalities and industries to monitor Tamil Nadu's water distribution network in real time.

## For complete steps refer the How to start this app.txt file then you can get clarity

### Key Capabilities
- 🔴 **Real-Time Pipeline Monitoring** — Live sensor data from 12 Tamil Nadu districts
- 🧠 **AI Leak Detection** — Random Forest + Isolation Forest ML models
- 📊 **Interactive Dashboard** — Dark futuristic control center UI
- 🗺️ **Pipeline Map** — Leaflet.js interactive network visualization
- 🚨 **Smart Alerts** — Dashboard, Telegram Bot, Email, Webhook channels
- 📈 **Prometheus Metrics** — Live metrics exported from backend (`/metrics`)
- 📉 **Grafana Dashboard** — Real-time visualization of pipeline data
- 🐳 **DevOps-Ready** — Docker, Kubernetes, GitHub Actions, Terraform (Azure), Ansible

---

## 🗂️ Project Structure

```
hydrowatch/
├── frontend/               # HTML/CSS/JS Dashboard
│   ├── index.html          # Main dashboard page
│   ├── style.css           # Dark futuristic styling
│   └── app.js              # Real-time data + charts
│
├── backend/                # FastAPI REST API
│   ├── main.py             # API routes + Prometheus metrics
│   ├── simulator.py        # Sensor data simulation
│   ├── predictor.py        # AI prediction engine
│   ├── database.py         # PostgreSQL manager
│   ├── alert_service.py    # Multi-channel alerts (Telegram enabled)
│   ├── sms_service.py      # Telegram bot alert sender
│   ├── init.sql            # Database schema
│   ├── requirements.txt    # Python dependencies
│   └── tests/
│       └── test_api.py     # pytest test suite
│
├── ml/
│   ├── train_model.py      # ML model training script
│   ├── models/             # Saved model files (.pkl)
│   └── requirements_ml.txt # Fixed: scikit-learn==1.4.1.post1
│
├── docker/
│   ├── docker-compose.yml  # Full stack orchestration (fixed)
│   ├── Dockerfile.backend  # Backend container
│   ├── Dockerfile.frontend # Nginx frontend container
│   ├── Dockerfile.ml       # ML training container
│   └── nginx.conf          # Nginx reverse proxy config
│
├── kubernetes/
│   ├── namespace.yaml      # K8s namespace
│   └── deployment.yaml     # K8s deployments, services, HPA, Ingress
│
├── terraform/
│   ├── main.tf             # Azure AKS + PostgreSQL infrastructure
│   └── azure/
│       └── main.tf         # Azure ACR + AKS + PostgreSQL (detailed)
│
├── ansible/
│   ├── ansible.cfg         # Ansible configuration
│   ├── deploy.yml          # Deployment playbook
│   ├── teardown.yml        # Teardown playbook
│   └── inventory.ini       # Host inventory
│
├── monitoring/
│   ├── prometheus.yml      # Prometheus scrape config
│   ├── alert_rules.yml     # Prometheus alert rules
│   └── grafana/
│       └── provisioning/
│           ├── dashboards/
│           │   └── hydrowatch.json  # Pre-built Grafana dashboard
│           └── datasources/
│               └── datasources.yml # Prometheus datasource config
│
└── .github/
    └── workflows/
        └── cicd.yml        # GitHub Actions CI/CD pipeline
```

## To make your work easier i have uploaded whole files an Zip file just download and extract it named: hydrowatch.zip

---

## 🚀 Quick Start (Windows — Docker)

### Prerequisites
- Docker Desktop installed and running (Linux containers mode)
- Git or zip extract of this project

### 1. Navigate to project
```cmd
cd hydrowatch
```

### 2. Create missing folder
```cmd
mkdir ml\models
```

### 3. Build all Docker images
```cmd
docker compose -f docker\docker-compose.yml build
```

### 4. Start all containers
```cmd
docker compose -f docker\docker-compose.yml up -d
```

### 5. Check all containers running
```cmd
docker compose -f docker\docker-compose.yml ps
```

### 6. Open in browser
```cmd
start http://localhost:3000
```

---

## 🌐 Service URLs

| Service | URL | Credentials |
|---------|-----|-------------|
| HydroWatch App | http://localhost:3000 | admin / admin123 |
| Backend API Docs | http://localhost:8000/docs | — |
| Prometheus Metrics | http://localhost:8000/metrics | — |
| Prometheus UI | http://localhost:9090 | — |
| Grafana Dashboard | http://localhost:3001 | admin / hydrowatch123 |
| Loki Logs | http://localhost:3100 | — |
| PostgreSQL | localhost:5432 | hydrowatch_user / hydrowatch_pass |

---

## 📈 Prometheus + Grafana Setup

### Metrics exported at `/metrics`
| Metric | Description |
|--------|-------------|
| `hydrowatch_pipeline_count` | Total pipelines monitored |
| `hydrowatch_active_alerts` | Number of active alerts |
| `hydrowatch_avg_pressure_psi` | Average pipeline pressure |
| `hydrowatch_leak_probability` | Average leak probability |
| `hydrowatch_water_loss_lhr` | Estimated water loss L/hr |
| `hydrowatch_pipeline_info` | Per-pipeline info (zone, district) |
| `hydrowatch_pipeline_pressure_psi` | Per-pipeline pressure |
| `hydrowatch_pipeline_flow_rate_lpm` | Per-pipeline flow rate |
| `hydrowatch_api_requests_total` | Total API requests counter |

### Grafana Dashboard Setup
1. Open http://localhost:3001 → login `admin / hydrowatch123`
2. Go to ☰ → Connections → Data Sources → Add Prometheus
3. Set URL: `http://prometheus:9090` → Save & Test
4. Go to ☰ → Dashboards → Import → Upload `monitoring/grafana/provisioning/dashboards/hydrowatch.json`
5. Select Prometheus datasource → Import

### Reset Grafana password (if needed)
```cmd
docker exec -it hydrowatch-grafana grafana-cli admin reset-admin-password hydrowatch123
```

---

## 🚨 Telegram Alert Setup

Alerts are automatically sent to Telegram when leak probability exceeds thresholds.

### Configure in `docker/docker-compose.yml`
```yaml
environment:
  TELEGRAM_BOT_TOKEN: your-bot-token
  TELEGRAM_CHAT_ID:   your-chat-id
```

### Alert severity thresholds
| Probability | Severity | Action |
|-------------|----------|--------|
| ≥ 0.75 | 🔴 CRITICAL | Immediate shutdown |
| 0.40–0.75 | 🟡 WARNING | Inspect in 24h |
| < 0.40 | 🟢 NORMAL | Continue monitoring |

### Test Telegram manually
```cmd
curl "https://api.telegram.org/bot<TOKEN>/sendMessage?chat_id=<CHAT_ID>&text=HydroWatch+Test"
```

---

## 📊 Live Data Sources

| Source | Type | Status |
|--------|------|--------|
| Open-Meteo Weather API | Live weather for 12 TN districts | ✅ Real-time API |
| data.gov.in / TWAD Board | Water supply stats per district | ⚠️ 2023-24 dataset |
| CMWSSB Reservoir Data | Chennai reservoir fill levels | ⚠️ Mar 2025 snapshot |
| Pipeline Sensors | Pressure, flow, leak probability | 🔄 Simulated (no public IoT API) |

---

## 🧠 AI Model Architecture

### Random Forest Classifier
- **Features**: Pressure (PSI), Flow Rate (L/min), Temperature (°C), Vibration Index, Pipeline Age
- **Training Data**: 15,000 synthetic samples based on TWAD Tamil Nadu data
- **Output**: Leak probability (0–1) + severity classification
- **Accuracy**: ~94% AUC-ROC on test set

### Isolation Forest (Anomaly Detection)
- Trained on normal pipeline readings
- Detects unusual sensor combinations
- Complements the supervised classifier

---

## 🗺️ Tamil Nadu Pipeline Network

| Pipeline | Zone | District | Age |
|----------|------|----------|-----|
| P-101 | Chennai Zone A | Chennai | 18 yrs |
| P-102 | Chennai Zone B | Chennai | 22 yrs |
| P-103 | Coimbatore North | Coimbatore | 12 yrs |
| P-104 | Madurai Central | Madurai | 28 yrs |
| P-105 | Tiruchirappalli | Trichy | 15 yrs |
| P-106 | Salem Main | Salem | 10 yrs |
| P-107 | Vellore East | Vellore | 19 yrs |
| P-108 | Tirunelveli South | Tirunelveli | 32 yrs |
| P-109 | Thanjavur Old | Thanjavur | 35 yrs |
| P-110 | Erode West | Erode | 8 yrs |
| P-111 | Thoothukudi Port | Thoothukudi | 20 yrs |
| P-112 | Dindigul Central | Dindigul | 14 yrs |

---

## 🔌 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Authenticate and get JWT |
| GET | `/api/pipelines` | List all pipelines |
| GET | `/api/pipelines/{id}/live` | Live sensor + prediction |
| GET | `/api/pipelines/live/all` | All pipelines live data |
| POST | `/api/predict` | Manual AI prediction |
| GET | `/api/predictions/risk-scores` | Predictive maintenance scores |
| GET | `/api/alerts/active` | Active alert list |
| POST | `/api/alerts/config` | Update thresholds |
| GET | `/api/incidents` | Incident history |
| GET | `/api/dashboard/stats` | Dashboard KPIs |
| GET | `/api/dashboard/timeseries` | Chart data |
| GET | `/api/monitoring/health` | Health check |
| GET | `/api/monitoring/metrics` | System metrics (JSON) |
| GET | `/metrics` | Prometheus metrics endpoint |

---

## 🐳 Docker Commands Reference

```cmd
:: Build all images
docker compose -f docker\docker-compose.yml build

:: Start all containers
docker compose -f docker\docker-compose.yml up -d

:: Check status
docker compose -f docker\docker-compose.yml ps

:: View live logs
docker compose -f docker\docker-compose.yml logs -f

:: View backend logs only
docker compose -f docker\docker-compose.yml logs -f backend

:: Restart single service
docker compose -f docker\docker-compose.yml restart backend

:: Stop everything (keep data)
docker compose -f docker\docker-compose.yml down

:: Stop + delete all data
docker compose -f docker\docker-compose.yml down -v

:: Re-run ML trainer
docker compose -f docker\docker-compose.yml run --rm ml-trainer

:: Shell into backend
docker exec -it hydrowatch-api bash

:: Reset Grafana password
docker exec -it hydrowatch-grafana grafana-cli admin reset-admin-password hydrowatch123
```

---

## ☸️ Kubernetes Deployment

```bash
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/deployment.yaml
kubectl get service -n hydrowatch
# EXTERNAL-IP → your public URL
```

---

## 🏗️ Terraform (Azure)

```bash
cd terraform/azure
terraform init
terraform plan
terraform apply
# Provisions: Resource Group, ACR, AKS cluster, PostgreSQL
```

---

## 🤖 Ansible

```bash
cd ansible
ansible-playbook -i inventory.ini deploy.yml    # deploy
ansible-playbook -i inventory.ini teardown.yml  # teardown
```

---

## 🔧 Environment Variables

```bash
# Backend
DATABASE_URL=postgresql://hydrowatch_user:hydrowatch_pass@db:5432/hydrowatch
SECRET_KEY=hydrowatch-secret-key-2026

# Telegram Alerts
TELEGRAM_BOT_TOKEN=your-bot-token
TELEGRAM_CHAT_ID=your-chat-id
SMS_COOLDOWN_MINUTES=2

# Email Alerts (optional)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_PASSWORD=your-app-password
ALERT_EMAIL=alerts@yourdomain.com

# Webhook (optional)
ALERT_WEBHOOK_URL=https://your-webhook.com/alert
```

---

## 👤 User Roles

| Role | Access |
|------|--------|
| Admin | Full access, settings, user management |
| Engineer | Dashboard, alerts, predictions, incidents |
| Viewer | Dashboard, read-only |

**Default credentials:**
- Admin: `admin / admin123`
- Engineer: `engineer / engineer123`
- Viewer: `viewer / viewer123`

---

## ⚠️ Known Fixes Applied

| Issue | Fix Applied |
|-------|-------------|
| `scikit-learn==1.4.1` not found during build | Changed to `scikit-learn==1.4.1.post1` in `ml/requirements_ml.txt` |
| Frontend crashes — "host not found in upstream backend" | Added `depends_on: backend: condition: service_healthy` in `docker-compose.yml` |
| `version: "3.9"` obsolete warning in docker compose | Removed `version` field from `docker-compose.yml` |
| Telegram alerts never sent | Fixed `telegram_enabled = bool(os.getenv("TELEGRAM_BOT_TOKEN", ""))` in `alert_service.py` |
| `/metrics` returned JSON instead of Prometheus format | Added `prometheus-client` to `requirements.txt` and new `/metrics` endpoint in `main.py` |
| Grafana panels showing "No data" | Added per-pipeline metrics with labels in `main.py` and called `_update_pipeline_metrics()` in endpoint |

---

## 📄 License

MIT License — Built for Tamil Nadu Water Infrastructure Monitoring

---

*HydroWatch — Detect. Protect. Conserve.*