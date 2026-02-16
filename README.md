<p align="center">
  <img src="https://img.shields.io/badge/Go-1.22+-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Redis-7+-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/PostgreSQL-16+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<h1 align="center">ShieldAPI</h1>

<p align="center">
  <strong>Intelligent API Threat Detection & Real-Time Protection Platform</strong>
</p>

<p align="center">
  A smart reverse proxy that learns what normal traffic looks like<br/>
  and blocks bots, abuse, and attacks in real-time.
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#how-it-works">How It Works</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="#ml-models">ML Models</a> &middot;
  <a href="#api-reference">API Reference</a> &middot;
  <a href="#dashboard">Dashboard</a> &middot;
  <a href="#attack-simulator">Attack Simulator</a>
</p>

---

## What is ShieldAPI?

ShieldAPI sits in front of your API as a **transparent reverse proxy**. It extracts behavioral features from every request, scores them using three machine learning models, and blocks malicious traffic — all with **less than 5ms of added latency**.

No code changes required. Point ShieldAPI at your API, and it starts protecting it.

```
Client Request → [ShieldAPI Proxy] → Score Check → Allow/Block → Your API
                       ↓
               Feature Extraction
                       ↓
                 Redis (cache)
                       ↓
               Python ML Engine
          (Anomaly + Bot + Clustering)
```

### Why ShieldAPI?

| Problem | ShieldAPI's Answer |
|---|---|
| Enterprise API security costs $200-600/mo | Starts at **$10/mo** |
| Existing tools take hours/days to set up | **5-minute setup** via Docker Compose |
| Rule-based systems miss novel attacks | **ML-powered** behavioral analysis |
| Per-IP rate limiting is easily bypassed | **Botnet clustering** detects coordinated attacks |
| No affordable option for indie devs | **Free tier** with 100K requests/mo |

---

## Key Metrics

| Metric | Target |
|---|---|
| Proxy Latency | < 5ms added per request (p95) |
| Throughput | 10,000+ requests/sec (single node) |
| Detection Accuracy | > 95% true positive rate |
| False Positive Rate | < 1% of legitimate traffic |
| Time to Detect | < 3 seconds for known patterns |
| Cold Start | < 30 seconds |

---

## Quick Start

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

### 1. Clone and configure

```bash
git clone https://github.com/your-username/ShieldAPI.git
cd ShieldAPI
cp config.example.yaml config.yaml
```

Edit `config.yaml` with your upstream API URL:

```yaml
proxy:
  listen: ":8080"
  upstream: "https://your-api.com"

detection:
  block_threshold: 0.8
  flag_threshold: 0.5

redis:
  address: "redis:6379"

database:
  host: "postgres"
  port: 5432
  name: "shieldapi"
```

### 2. Launch

```bash
docker-compose up
```

### 3. Done

- **Proxy** is running at `http://localhost:8080` (point your clients here)
- **Dashboard** is at `http://localhost:3000`
- **API** is at `http://localhost:8080/api/v1/`

Your API is now protected.

---

## How It Works

Every incoming request goes through a 6-step pipeline in the Go proxy:

```
1. RECEIVE    → Accept incoming HTTP request
2. EXTRACT    → Compute fingerprint (IP, headers, timing, rate, geo)
3. LOOKUP     → Check Redis for pre-computed ML threat score
4. DECIDE     → Score > 0.8? BLOCK. Score < 0.5? ALLOW. Between? FLAG.
5. FORWARD    → Proxy allowed requests to upstream (transparent)
6. STREAM     → Push features to Redis for async ML processing
```

The **Go proxy** handles the hot path (every request, < 5ms). The **Python ML engine** runs asynchronously, consuming features from Redis, scoring them with three models, and writing scores back. This separation means ML computation never blocks request processing.

---

## Architecture

ShieldAPI uses a **two-plane architecture**:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  Go Proxy   │ ← Data Plane (Hot Path)
                    │  :8080      │   Feature extraction,
                    │             │   score lookup, decisions
                    └──┬───┬───┬──┘
                       │   │   │
              ┌────────┘   │   └────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  Redis   │ │ Upstream │ │ React    │
        │  :6379   │ │   API    │ │ Dashboard│
        │          │ │          │ │  :3000   │
        └────┬─────┘ └──────────┘ └──────────┘
             │
        ┌────▼─────────────┐
        │  Python ML       │ ← Intelligence Plane (Warm Path)
        │  Engine           │   Anomaly detection, bot
        │                  │   classification, clustering
        └────┬─────────────┘
             │
        ┌────▼─────┐
        │PostgreSQL│ ← Persistence Layer
        │  :5432   │   Threat logs, configs, model metadata
        └──────────┘
```

| Layer | Technology | Responsibility |
|---|---|---|
| **Data Plane** | Go | Reverse proxy, feature extraction, score lookup, allow/block decisions |
| **Intelligence Plane** | Python | ML model training, anomaly scoring, bot classification, threat clustering |
| **Communication Bus** | Redis | Feature sharing, score caching, real-time pub/sub |
| **Persistence** | PostgreSQL | Threat logs, model metadata, user accounts, API configs |
| **Presentation** | React + TypeScript | Real-time dashboard, threat visualization, configuration |

---

## ML Models

ShieldAPI runs **three distinct ML models**, each targeting a different threat type:

### Model 1: Anomaly Detection (Isolation Forest)

Learns what "normal" traffic looks like for **your specific API** and flags deviations.

- **Algorithm:** Isolation Forest (scikit-learn)
- **Training:** Self-supervised on first 24-48 hours of your traffic (no labels needed)
- **Features:** Request rate, timing variance, header count, endpoint diversity, session depth, payload size
- **Output:** Anomaly score normalized to 0.0 (safe) - 1.0 (anomalous)
- **Retraining:** Every 24 hours on a rolling 7-day window

### Model 2: Bot Classifier (Random Forest)

Classifies each request as **Human**, **Good Bot** (e.g., Googlebot), or **Malicious Bot**.

- **Algorithm:** Random Forest / XGBoost (scikit-learn)
- **Training:** Pre-built dataset from known bot tools (Selenium, Puppeteer, curl, Scrapy) + human browser sessions
- **Features:** Header count, User-Agent analysis, TLS fingerprint (JA3), timing regularity
- **Output:** Classification with confidence score
- **Accuracy Target:** > 95% on test set, < 1% false positive rate

### Model 3: Threat Clustering (DBSCAN)

Groups suspicious IPs exhibiting **coordinated behavior** to detect botnets and distributed attacks.

- **Algorithm:** DBSCAN (scikit-learn)
- **Training:** Real-time stream of flagged/blocked request features
- **Features:** Timing patterns, endpoint targets, header fingerprints, request sequences
- **Output:** Cluster assignments (e.g., "These 47 IPs are likely a single botnet")
- **Update Frequency:** Every 5 minutes

### Unified Threat Score

```
threat_score = (0.4 x anomaly_score) + (0.4 x bot_score) + (0.2 x cluster_score)
```

Weights are configurable. Scores are cached in Redis with a 60-second TTL.

---

## Feature Extraction

For every request, ShieldAPI extracts these features in real-time:

| Feature | Description | How |
|---|---|---|
| IP Request Rate | Requests from this IP in last 1m/5m/60m | Redis INCR with TTL |
| Endpoint Pattern | Distribution of endpoints hit by this IP | Redis sorted set |
| Request Timing | Inter-request interval variance | Rolling window in goroutine |
| Header Fingerprint | Count and hash of HTTP headers | In-memory hash |
| Geographic Signal | Country and ASN from IP | MaxMind GeoLite2 |
| Session Behavior | Cookie presence, referrer chain, nav depth | Redis session tracking |
| Payload Analysis | Body size, content-type patterns | In-memory computation |

---

## API Reference

All endpoints require authentication via `X-Shield-Key` header.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/stats` | Current traffic statistics and health |
| `GET` | `/api/v1/threats` | Detected threats (paginated) |
| `GET` | `/api/v1/threats/:id` | Detailed threat report with ML insights |
| `GET` | `/api/v1/ips/:ip/score` | Current threat score for an IP |
| `POST` | `/api/v1/ips/block` | Manually block an IP |
| `POST` | `/api/v1/ips/allow` | Manually allowlist an IP |
| `GET` | `/api/v1/models/status` | ML model health and accuracy metrics |
| `PUT` | `/api/v1/config` | Update proxy and detection config |
| `GET` | `/api/v1/audit-log` | Decision audit trail |

**WebSocket:** `ws://host/ws/live?api_key=KEY` for real-time threat stream.

**Pagination:** Cursor-based via `?cursor=` and `?limit=` params.

**Response format:**
```json
{
  "error": "string",
  "code": 0
}
```

---

## Dashboard

The React dashboard provides four views:

### Live Traffic
Real-time request counter, traffic classification (Human/Good Bot/Bad Bot), live request feed, geographic map of origins, and system health indicators.

### Threat Intelligence
Detected threats sorted by severity, detailed threat reports with ML explanations, timeline charts, botnet cluster visualization, and PDF export for compliance.

### ML Insights
Model performance metrics (accuracy, precision, recall), feature importance charts, anomaly score distributions, false positive tracking, and model version history.

### Configuration
Upstream URL settings, threshold sliders, IP allowlist/blocklist management, alert notifications (Slack/email), and API key management.

---

## Attack Simulator

ShieldAPI includes built-in attack simulators for testing and demos:

```bash
# Generate normal human-like traffic (for baseline training)
python simulator/normal_traffic.py

# Launch credential stuffing attack
python simulator/credential_stuffing.py

# Launch web scraper attack
python simulator/scraper.py

# Launch DDoS simulation
python simulator/ddos.py

# Launch coordinated botnet (50+ IPs)
python simulator/botnet.py
```

---

## Project Structure

```
ShieldAPI/
├── proxy/                  # Go reverse proxy (data plane)
│   ├── cmd/                # Entry point
│   ├── internal/
│   │   ├── proxy/          # Reverse proxy handler
│   │   ├── features/       # Feature extraction engine
│   │   ├── decision/       # Scoring & allow/block logic
│   │   ├── websocket/      # Real-time WebSocket server
│   │   └── api/            # REST API handlers
│   ├── config/             # YAML config loading
│   └── go.mod
│
├── ml/                     # Python ML engine (intelligence plane)
│   ├── engine/
│   │   ├── anomaly.py      # Isolation Forest model
│   │   ├── bot_classifier.py # Random Forest classifier
│   │   ├── clustering.py   # DBSCAN threat clustering
│   │   └── scorer.py       # Unified threat score computation
│   ├── training/           # Model training pipelines
│   ├── requirements.txt
│   └── Dockerfile
│
├── dashboard/              # React + TypeScript frontend
│   ├── src/
│   │   ├── pages/          # Dashboard, Threats, ML Insights, Config
│   │   ├── components/     # Shared UI components
│   │   └── hooks/          # WebSocket & API hooks
│   ├── package.json
│   └── Dockerfile
│
├── simulator/              # Attack simulation scripts
│   ├── normal_traffic.py
│   ├── credential_stuffing.py
│   ├── scraper.py
│   ├── ddos.py
│   └── botnet.py
│
├── migrations/             # PostgreSQL schema migrations
├── docker-compose.yaml     # Full stack deployment
├── config.example.yaml     # Example configuration
└── README.md
```

---

## Tech Stack

| Component | Technology | Why |
|---|---|---|
| Reverse Proxy | Go 1.22+, Chi router | 50K+ concurrent connections, single binary, sub-ms routing |
| ML Engine | Python 3.11+, scikit-learn, pandas, numpy | Richest ML ecosystem, all 3 algorithms available |
| Cache & Messaging | Redis 7+ | Sub-ms lookups, pub/sub, atomic counters |
| Database | PostgreSQL 16+ | JSONB for flexible threat evidence, reliable persistence |
| Frontend | React 18, TypeScript 5, TailwindCSS | Component-based, strongly typed, rich charting |
| Real-Time | WebSocket (gorilla/websocket) | Live dashboard updates, goroutine-per-connection |
| GeoIP | MaxMind GeoLite2 | Free, country + ASN lookup, Go library available |
| Deployment | Docker + Docker Compose | Single-command setup, consistent environments |

---

## Database Schema

**Core tables:**

- **`users`** — Accounts with email, bcrypt password hash, API key, plan tier
- **`protected_apis`** — Upstream API configs with block/flag thresholds per API
- **`threat_events`** — Every detected threat with type, score, action taken, and JSONB evidence
- **`ml_models`** — Model metadata: type, version, accuracy, file path, training timestamp

---

## Configuration

```yaml
proxy:
  listen: ":8080"
  upstream: "https://your-api.com"

detection:
  block_threshold: 0.8     # Score above this → BLOCK
  flag_threshold: 0.5      # Score above this → FLAG for review
  weights:
    anomaly: 0.4
    bot: 0.4
    cluster: 0.2

redis:
  address: "redis:6379"
  password: ""

database:
  host: "postgres"
  port: 5432
  name: "shieldapi"
  user: "shield"
  password: "shield"

ml:
  retrain_interval: "24h"
  batch_cycle: "500ms"
  cluster_interval: "5m"
```

---

## Pricing

| Tier | Price | Requests/Mo | Highlights |
|---|---|---|---|
| **Free** | $0 | 100K | 1 API, basic anomaly detection, 7-day history |
| **Pro** | $10/mo | 1M | All 3 ML models, 5 APIs, Slack alerts |
| **Business** | $49/mo | 10M | Unlimited APIs, custom rules, 90-day history |
| **Enterprise** | Custom | Unlimited | On-premise, SLA, dedicated models, SSO |

---

## Roadmap

- **Phase 1 (Weeks 1-12):** MVP — Go proxy, 3 ML models, dashboard, attack simulator, Docker deployment
- **Phase 2 (Months 4-6):** User registration + Stripe billing, HTTPS termination, multi-tenant
- **Phase 3 (Months 7-12):** Deep learning models (LSTM), API marketplace, SDK, mobile app
- **Phase 4 (Year 2):** Multi-region distributed proxy, SOC2 compliance, enterprise features

---

## Contributing

This project is under active development. Contributions are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>ShieldAPI</strong> — Intelligent API protection for everyone, not just enterprises.
</p>
