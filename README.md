# IoT Microservices Infrastructure (Docker Compose)

Данный проект демонстрирует инфраструктуру для набора **независимых core-сервисов**, работающих в IoT-контексте и интегрирующихся с **ThingsBoard**.  
Инфраструктура собрана с использованием **Docker Compose** и ориентирована на портфолио DevOps / Backend-разработчика.

---

## 🧱 Архитектура

Проект состоит из нескольких **core-сервисов**, каждый из которых:

- работает **полностью независимо** от других сервисов
- подключается напрямую к **ThingsBoard**
- имеет собственные:
  - конфигурации
  - логи
  - healthcheck
- мониторится через **Prometheus**

Связи между core-сервисами отсутствуют — это осознанное архитектурное решение.
Core Service → ThingsBoard
↓
Prometheus → Grafana

---

## ⚙️ Core Services

| Сервис | Описание |
| ------------- | ---------- |
| `poc-radio` | PoC-сервис для работы с радиоданными |
| `vds` | API-сервис для обработки данных |
| `citypoint` | Сервис агрегации и бизнес-логики |
| `wialon` | Интеграционный сервис |

### Ключевые свойства core-сервисов

- Stateless-подход
- Логи пишутся в отдельные Docker volumes
- Graceful shutdown (`stop_grace_period`)
- L7 healthcheck через HTTP (`/health`)
- Ограничения ресурсов (`cpu`, `memory`)

---

## 📊 Monitoring & Observability

### Prometheus

- Каждый core-сервис экспортирует метрики
- Prometheus собирает метрики напрямую с сервисов
- Scrape-конфигурация вынесена отдельно

### Grafana

- Используется для визуализации метрик
- Datasource провиженится автоматически
- Секреты вынесены в `.env` файл

Monitoring-стек запускается **отдельным профилем**.

---

## 🧩 Docker Compose Profiles

Используется `profiles` для изоляции окружений:

| Profile | Назначение |
 | ------ | ----------- |
| *(default)* | Только core-сервисы |
| `monitoring` | Prometheus + Grafana |

### Примеры запуска

#### Запуск core-сервисов

```bash
docker compose up -d
```

#### Запуск core-сервисов с мониторингом

```bash
docker compose --profile monitoring up -d
```
