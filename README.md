# 🛡️ Threat Intelligence Platform

> Threat feed aggregator with DevSecOps CI/CD, Prometheus/Grafana observability, and AWS cloud security monitoring.

[![CI/CD](https://github.com/Sejalthakur17/Threat-Intel-Platform/actions/workflows/deploy.yml/badge.svg)](https://github.com/Sejalthakur17/Threat-Intel-Platform/actions/workflows/deploy.yml)
![Status](https://img.shields.io/badge/status-stopped%20to%20save%20cost-lightgrey)
![IOCs](https://img.shields.io/badge/IOCs-17%2C000%2B-red)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Project status

The EC2 instance is **stopped to save AWS cost**, so the live demo, Grafana dashboard and API endpoints are currently offline. The screenshots below were taken while the stack was running. The full stack can be started again on request, or redeployed from the Terraform and Ansible code in this repo.

The deploy job of the CI/CD pipeline is switched off while the instance is stopped. It only runs when the repository variable `DEPLOY_ENABLED` is set to `true`, so pushes still run the security checks and the image build and scan.

**🔌 API:** `GET /api/check?ip=1.2.3.4`

---

### Threat Dashboard
![Dashboard](Screenshots/dashboard.png)

### Grafana Observability
![Grafana](Screenshots/grafana.png)

### DevSecOps Pipeline — All Gates Green
![Pipeline](Screenshots/pipeline.png)

### IP/Domain Threat Lookup
![API Check](Screenshots/api.png)

---

## What It Does

Aggregates **Indicators of Compromise (IOCs)** from free public threat feeds and exposes a searchable dashboard and REST API to check whether an IP, domain, or URL is known-malicious.

| Source | Type | Coverage |
|---|---|---|
| [Feodo Tracker](https://feodotracker.abuse.ch) | Botnet C2 IPs | Active botnet C2 infrastructure |
| [abuse.ch URLhaus](https://urlhaus.abuse.ch) | Malicious URLs | Live malware distribution URLs |
| [AlienVault OTX](https://otx.alienvault.com) | Mixed IOCs | Ransomware hashes, threat actor campaigns |

While the instance is running, feeds sync automatically every 6 hours via cron and the IOC count grows over time.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub (main branch)                      │
│                                                              │
│   git push → GitHub Actions DevSecOps Pipeline              │
│                                                              │
│   ┌──────────────────────────────────────────────────┐      │
│   │  Security Gates (50s)                            │      │
│   │  ├── Checkov   — Terraform IaC scan              │      │
│   │  │              20 checks passing                │      │
│   │  └── GitLeaks  — Secret detection               │      │
│   └──────────────────┬───────────────────────────────┘      │
│                      ↓ gates pass                            │
│   ┌──────────────────────────────────────────────────┐      │
│   │  Build & Scan Image (38s)                        │      │
│   │  ├── Docker multi-stage build                    │      │
│   │  └── Trivy — container CVE scan                  │      │
│   └──────────────────┬───────────────────────────────┘      │
│                      ↓                                       │
│   ┌──────────────────────────────────────────────────┐      │
│   │  Deploy to EC2 (34s)                             │      │
│   │  ├── SSH → docker compose up --build             │      │
│   │  └── Health check → /health must return 200      │      │
│   └──────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                         │
                         ▼
         ┌───────────────────────────────┐
         │   AWS EC2 t3.micro            │  ← Terraform provisioned
         │   ap-south-1 (Mumbai)         │  ← Ansible configured
         │   Elastic IP                  │
         │                               │
         │  ┌─────────────────────────┐  │
         │  │  Flask App (Gunicorn)   │  │  :5000 (public)
         │  │  REST API + Dashboard   │  │
         │  └───────────┬─────────────┘  │
         │              │                │
         │  ┌───────────▼─────────────┐  │
         │  │  PostgreSQL 15          │  │  IOC storage + dedup
         │  └─────────────────────────┘  │
         │  ┌─────────────────────────┐  │
         │  │  Redis 7                │  │  1hr TTL cache
         │  └─────────────────────────┘  │
         │  ┌─────────────────────────┐  │
         │  │  Prometheus             │  │  :9090 (admin IP only)
         │  └─────────────────────────┘  │
         │  ┌─────────────────────────┐  │
         │  │  Grafana                │  │  :3000 (admin IP only)
         │  └─────────────────────────┘  │
         │  ┌─────────────────────────┐  │
         │  │  Node Exporter          │  │  system metrics
         │  └─────────────────────────┘  │
         └───────────────────────────────┘
                    │
         AWS Account-level security
         └── CloudTrail   — API activity logging
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Application** | Python 3.11, Flask, Gunicorn (2 workers) |
| **Database** | PostgreSQL 15 — IOC storage, deduplication |
| **Cache** | Redis 7 — 1-hour TTL on indicator lookups |
| **Infrastructure** | AWS EC2 t3.micro, VPC, Security Groups, Elastic IP |
| **IaC** | Terraform — VPC, EC2, IAM role, SG, EIP |
| **Configuration** | Ansible — Docker, app deploy, UFW, systemd |
| **Containers** | Docker, Docker Compose (6 services) |
| **CI/CD** | GitHub Actions |
| **Security Checks** | Checkov, GitLeaks, Trivy |
| **Monitoring** | Prometheus, Grafana, Node Exporter |
| **Cloud Security** | CloudTrail |
| **SIEM** | Wazuh — 6 custom rules, MITRE ATT&CK mapped |

---

## DevSecOps Pipeline

Every push to `main` runs these checks before deployment. Checkov and GitLeaks fail the build on findings. Trivy reports image vulnerabilities but does not block the pipeline:

```
git push origin main
        │
        ▼
┌─────────────────────────────────────────┐
│  1. Checkov — Terraform IaC scan        │
│     20 checks PASSED                    │
│     6 documented exceptions            │
│     Fails on any new misconfiguration   │
├─────────────────────────────────────────┤
│  2. GitLeaks — Secret detection         │
│     Scans entire git history            │
│     Fails if any credential committed  │
└──────────────────┬──────────────────────┘
                   │ both pass
                   ▼
┌─────────────────────────────────────────┐
│  3. Docker multi-stage build            │
│     python:3.11-slim, non-root user    │
├─────────────────────────────────────────┤
│  4. Trivy — Container CVE scan          │
│     Reports CRITICAL vulnerabilities   │
│     (report only, does not block)      │
└──────────────────┬──────────────────────┘
                   │ passes
                   ▼
┌─────────────────────────────────────────┐
│  Deploy to EC2                          │
│  docker compose up -d --build           │
│  Health check: GET /health → 200        │
│  (runs only if DEPLOY_ENABLED = true)   │
└─────────────────────────────────────────┘
```

### Checkov IaC Security Results

```
Passed checks: 20
Failed checks: 0  (6 intentional exceptions — docs/checkov-exceptions.md)

Remediations applied:
✓ IMDSv2 enforced (http_tokens = required)  — prevents SSRF credential theft
✓ IAM role attached to EC2 instance         — least privilege access
✓ Default VPC security group restricted      — defense in depth
✓ All security group rules have descriptions — audit clarity
✓ EBS volume encrypted at rest              — data protection
✓ No hard-coded credentials in user_data    — secret hygiene
```

---

## REST API

Replace `<EC2-IP>` with the address of your running instance.

```bash
# Check an IP address
curl "http://<EC2-IP>:5000/api/check?ip=185.220.101.1"

# Check a domain
curl "http://<EC2-IP>:5000/api/check?domain=evil-domain.com"

# Check a URL
curl "http://<EC2-IP>:5000/api/check?url=http://bad.site/malware.exe"

# Feed statistics
curl "http://<EC2-IP>:5000/api/stats"

# Health check
curl "http://<EC2-IP>:5000/health"

# Prometheus metrics
curl "http://<EC2-IP>:5000/metrics"
```

**Response — malicious indicator:**
```json
{
  "indicator": "185.220.101.1",
  "malicious": true,
  "hits": 1,
  "max_confidence": 90,
  "sources": [
    {
      "source": "feodo",
      "threat_type": "Emotet",
      "confidence": 90,
      "last_seen": "2026-08-17 07:24:59",
      "tags": ["botnet", "c2"]
    }
  ],
  "checked_at": "2026-08-22T09:00:00.000000"
}
```

**Response — clean indicator:**
```json
{
  "indicator": "8.8.8.8",
  "malicious": false,
  "hits": 0,
  "checked_at": "2026-08-22T09:00:00.000000"
}
```

---

## Wazuh Detection Rules — MITRE ATT&CK Mapped

6 custom detection rules in `wazuh/custom-rules.xml`:

| Rule ID | Description | MITRE TTP | Severity |
|---|---|---|---|
| 100001 | SSH brute force — 5 failures in 2 min | T1110.001 | High (10) |
| 100002 | Root SSH login detected | T1078.003 | Critical (12) |
| 100003 | Cron file modified — persistence attempt | T1053.003 | Medium (8) |
| 100004 | Docker socket accessed — container escape risk | T1611 | High (9) |
| 100005 | App 5xx error spike — 20+ errors in 60s | — | Medium (6) |
| 100006 | Outbound connection to known C2 | T1071 | Critical (14) |

---

## Grafana Dashboard

8 monitoring panels:

| Panel | Metric |
|---|---|
| Total IOCs in DB | `threat_iocs_total` |
| API Checks (total) | `threat_api_checks_total` |
| Threats Detected | `threat_detections_total` |
| HTTP Requests / min | `rate(app_requests_total[1m]) * 60` |
| Request Rate | `rate(app_requests_total[5m])` |
| Request Latency p95 | `histogram_quantile(0.95, ...)` |
| CPU Usage % | `node_cpu_seconds_total` |
| Memory Usage | `node_memory_MemTotal_bytes` |

---

## Project Structure

```
threat-intel-platform/
├── app/
│   ├── app.py                   # Flask — feeds, API, Prometheus metrics
│   ├── requirements.txt
│   ├── Dockerfile               # Multi-stage build, non-root user
│   └── templates/
│       └── index.html           # Dashboard — shield favicon, live badge
├── terraform/
│   ├── main.tf                  # VPC, EC2, IAM, SG, EIP — Checkov hardened
│   └── variables.tf
├── ansible/
│   ├── deploy.yml               # Full deployment playbook
│   └── inventory.ini
├── prometheus/
│   └── prometheus.yml           # Scrape config for 3 targets
├── grafana/
│   ├── dashboards/              # Pre-built dashboard JSON
│   └── datasources/             # Prometheus datasource
├── wazuh/
│   └── custom-rules.xml         # 6 MITRE ATT&CK mapped detection rules
├── docs/
│   ├── checkov-exceptions.md    # Documented IaC exceptions with justification
│   └── deployment-guide.md      # Step-by-step deployment guide
├── Screenshots/                 # Project screenshots
├── .github/workflows/
│   └── deploy.yml               # DevSecOps CI/CD pipeline
├── .gitleaks.toml               # Secret detection config
└── docker-compose.yml           # 6-container stack
```

---

## Run Locally

```bash
git clone https://github.com/Sejalthakur17/Threat-Intel-Platform.git
cd Threat-Intel-Platform

# Create environment file
cp .env.example .env
# Edit .env — set DB_PASS, GRAFANA_PASS, OTX_API_KEY

# Start all 6 services
docker compose up --build

# App:      http://localhost:5000
# Grafana:  http://localhost:3000
# Metrics:  http://localhost:5000/metrics
```

---

## Deploy to AWS

Full guide: [docs/deployment-guide.md](docs/deployment-guide.md)

```bash
# 1. Generate SSH key
ssh-keygen -t ed25519 -f ~/.ssh/threat-intel

# 2. Provision infrastructure
cd terraform
cp terraform.tfvars.example terraform.tfvars
terraform init && terraform apply

# 3. Deploy application
cd ../ansible
ansible-playbook -i inventory.ini deploy.yml
```

---

## AWS Cost

This stack is not free to leave running. Check current AWS pricing, because what you pay depends on your account's free tier or credits.

| Resource | Cost note |
|---|---|
| EC2 t3.micro | Billed per hour while running, unless free tier or credits cover it |
| EBS 20GB gp2 | Billed while the volume exists, including when the instance is stopped |
| Elastic IP / public IPv4 | AWS charges for public IPv4 addresses, including when attached |

To avoid ongoing cost, stop the instance, or run `terraform destroy` when the stack is not needed.

---

## Security Notes

- The SSH source range is set by the `my_ip` Terraform variable. Restrict it to your own IP rather than `0.0.0.0/0` for any real deployment
- Prometheus (9090) and Grafana (3000) are limited to the admin IP in the security group
- IMDSv2 enforced — prevents SSRF attacks stealing EC2 credentials
- All EBS volumes encrypted at rest
- Non-root user inside Docker container
- Secrets managed via GitHub Actions secrets — never committed to code
- Git history scanned on every push via GitLeaks
- Documented IaC exceptions: [docs/checkov-exceptions.md](docs/checkov-exceptions.md)

---

## Author

**Sejal Thakur** — Cloud Security & DevOps Engineer  
[LinkedIn](https://www.linkedin.com/in/sejalthakurr/) · [GitHub](https://github.com/Sejalthakur17) · [Portfolio](https://sejalthakur17.github.io/portfolio/)

---

*Threat data sourced from abuse.ch, Feodo Tracker, and AlienVault OTX. For research and educational purposes.*