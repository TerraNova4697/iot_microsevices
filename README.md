# IoT Microservices Infrastructure (Docker Compose)

This project demonstrates infrastructure for a set of independent core services operating in an IoT context and integrating with ThingsBoard.
The infrastructure is built using Docker Compose.

---

## 🧱 Architecture

The project consists of multiple core services, each of which:

- operates **completely independently** from other services
- connects directly to **ThingsBoard**
- has its own:
  - configuration
  - logs
  - health checks
- is monitored via **Prometheus**

There are no direct links between core services — this is an intentional architectural decision:
Core Service → ThingsBoard
↓
Prometheus → Grafana

---

## ⚙️ Core Services

| Сервис | Описание |
| ------------- | ---------- |
| `poc-radio` | PoC service for working with radiostations data |
| `vds` | Service for fetching videoregistrators data |
| `citypoint` | Service for fetching transport data from CityPoint |
| `wialon` | Service for fetching transport data from Wialon (Gurtam) |

### Ключевые свойства core-сервисов

- stateless design
- logs stored in separate Docker volumes
- graceful shutdown (`stop_grace_period`)
- L7 health checks via HTTP (`/health`)
- resource limits (`cpu`, `memory`)

---

## 📊 Monitoring & Observability

### Prometheus

- each core service exports metrics
- Prometheus collects metrics directly from services
- scrape configuration is isolated

### Grafana

- used for metric visualization
- datasource is provisioned automatically
- secrets are stored in `.env` file

The monitoring stack runs under a **separate profile**.

---

## 🧩 Docker Compose Profiles

 `profiles` are used to isolate environments:

| Profile | Purpose |
 | ------ | ----------- |
| *(default)* | core services only |
| `monitoring` | Prometheus + Grafana |

### Examples

#### Run core services

```bash
docker compose up -d
```

#### Run core services with monitoring

```bash
docker compose --profile monitoring up -d
```
