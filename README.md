# Infrastructure Monitoring & Alerting Stack

A self-hosted monitoring stack built with Prometheus, Grafana, Node Exporter, and Alertmanager using Docker Compose on WSL/Ubuntu.

## Stack

| Component | Port | Role |
|---|---|---|
| Node Exporter | 9100 | Scrapes system metrics (CPU, RAM, disk, network) |
| Prometheus | 9090 | Stores metrics and evaluates alert rules |
| Grafana | 3000 | Visualises metrics on a live dashboard |
| Alertmanager | 9093 | Receives and manages fired alerts |

## Features

- Live system metrics dashboard (Node Exporter Full - Grafana ID 1860)
- CPU alert rule fires when usage exceeds 20% for 1 continuous minute
- Full alerting pipeline: Node Exporter → Prometheus → Alertmanager
- Grafana data persists across restarts via Docker volume

## How to Run

cd monitoring-stack
docker-compose up -d
docker-compose ps

Open in browser:
- Prometheus: http://localhost:9090/targets
- Grafana: http://localhost:3000 (admin / admin123)
- Alertmanager: http://localhost:9093

## Trigger the CPU Alert

stress-ng --cpu 4 --timeout 180s &

Wait 60-90 seconds, then check http://localhost:9090/alerts

## Environment

- WSL (Ubuntu) on Windows
- Docker (docker-compose)
