# demo-fireworks-metrics

A local demo that scrapes [Fireworks AI metrics](https://docs.fireworks.ai/deployments/exporting-metrics) via their Prometheus-format endpoint, stores the series locally, and visualizes them in Grafana.

> **Not meant for production.** This is a quick-start demo to explore what the Fireworks Export Metrics API actually exposes.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- A Fireworks AI account with an API key and account ID

## Setup

1. **Edit the Prometheus scrape config** — open `prometheus/prometheus.yml` and replace the two placeholders:

   ```yaml
   metrics_path: 'v1/accounts/YOUR_ACCOUNT_ID/metrics'   # replace YOUR_ACCOUNT_ID
   credentials: "YOUR_API_KEY"                             # replace YOUR_API_KEY
   ```

2. **(Optional) Save your credentials locally** — copy `.env.example` to `.env` for reference (not used by Docker Compose directly):

   ```sh
   cp .env.example .env
   ```

## Run

```sh
docker compose up -d
```

- **Grafana**: http://localhost:3000 (anonymous admin access, no login needed)
- **Prometheus**: http://localhost:9090

Grafana opens directly to the pre-built **Fireworks Metrics** dashboard.

## What You'll See

The dashboard includes panels for every metric the Fireworks API exposes:

| Section | Metrics |
|---|---|
| **Rates** | Request rate, error rate (by HTTP code), prompt token rate (total + cached) |
| **Latencies** | Overall, time-to-first-token, generation per-token, prefill, queue wait — p50/p95/p99 via `histogram_quantile()` |
| **Resource Utilization** | KV cache blocks/slots fraction, concurrent requests, model forward time, prompt cache TTL |
| **Token Distributions** | Prompt tokens per request, generated tokens per request — p50/p95 |

## Teardown

```sh
docker compose down
```

To also delete the stored metric data:

```sh
docker compose down -v
```

## Notes

- Prometheus scrapes every **60s** (matches Fireworks' recommended interval and stays within the 6 req/min rate limit).
- Metric data persists across container restarts via Docker named volumes (`prometheus-data`, `grafana-data`).
- `prometheus/prometheus.yml` is gitignored since it contains your API key.
