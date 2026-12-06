# Monitoring & alerting stack

Know about problems **before your users do**. One `docker compose up` gives you metrics, logs, uptime/SSL checks, dashboards and **alerts to Telegram**.

```mermaid
flowchart LR
    subgraph each server
      NE[node-exporter<br/>CPU, RAM, disk]
      CA[cAdvisor<br/>containers]
      PT[Promtail<br/>container logs]
    end
    BB[Blackbox exporter<br/>uptime + SSL] -->|probes| W[Websites]
    NE --> P[Prometheus<br/>metrics + alert rules]
    CA --> P
    BB --> P
    PT --> L[Loki<br/>logs]
    P --> AM[Alertmanager<br/>grouping, inhibition] --> TG[Telegram]
    P --> G[Grafana<br/>dashboards]
    L --> G
```

## What you get

**Alerts (to Telegram, with "resolved" messages):**

| Alert | When |
|---|---|
| ServerDown | server not responding for 2 min |
| WebsiteDown | HTTP check failing for 2 min |
| SslCertificateExpiresSoon | certificate expires in < 14 days |
| DiskAlmostFull | < 10% free space |
| DiskWillFillIn24h | trend says the disk fills up within a day |
| HighCpuLoad | CPU > 90% for 10 min |
| LowMemory | < 10% RAM available |
| ContainerRestarting | container crash-looping |

Noise control: alerts are grouped, repeated at most every 4h, and if a server is down its disk/CPU warnings are suppressed.

**Grafana dashboard (provisioned automatically):** servers up, websites up, SSL days left, CPU, memory, disk, container memory, recent errors from container logs.

## Quick start

```bash
cp .env.example .env    # set Grafana password + Telegram bot token and chat id
docker compose up -d
```

- Grafana: http://localhost:3000 → *Infrastructure → Infrastructure overview*
- Prometheus: http://localhost:9090 (localhost only)
- Alertmanager: http://localhost:9093 (localhost only)

## Adding things to monitor

**Websites** — add URLs to `prometheus/targets/websites.yml`. Picked up automatically.

**Other servers** — run node-exporter there:

```bash
docker run -d --name node-exporter --restart unless-stopped \
  --net host --pid host -v /:/host:ro,rslave \
  prom/node-exporter:v1.8.2 --path.rootfs=/host
```

allow port 9100 **only from the monitoring server** in the firewall, and add the host to `prometheus/targets/nodes.yml`.

## Production notes

- Put Grafana behind Nginx + SSL (see my *docker-production-stack* repo) and close port 3000.
- Prometheus, Loki and Alertmanager listen on `127.0.0.1` only.
- Data retention: 30 days of metrics (`PROMETHEUS_RETENTION`).
- Test alerting: `docker stop` any container on a monitored host or add a non-existent URL to `websites.yml`.
