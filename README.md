# Grafana Observability Stack

![Observability Stack](images/Grafana-Observability-Stack.png)

This project provides a complete **observability stack** for **monitoring**, **logging**, and **tracing** using industry-standard tools. It is powered by Docker and managed through **Docker Compose** profiles, giving you the flexibility to spin up only the components you need for your environment.

---

## 📖 Overview

This project delivers a robust, self-hosted observability platform that enables you to collect, analyze, and visualize system data in one place. It integrates best-in-class, open-source tools to cover the full spectrum of observability:

* **Metrics** — Collected and stored with **Prometheus** for time-series analysis.
* **Logs** — Aggregated and managed with **Loki**.
* **Traces** — Captured through **Tempo** for distributed tracing.
* **Dashboards & Alerts** — Centralized in **Grafana** and **Alertmanager**.
* **Traffic Routing** — Orchestrated by **Traefik**.

---

## 📁 Project Structure

```bash
Grafana-Observability-Stack
├── alertmanager
│   └── alertmanager.yml
├── blackbox
│   └── blackbox-exporter.yml
├── docker-compose.yml
├── grafana
│   ├── dashboards
│   │   ├── BlackboxPingTest.json
│   │   ├── dashboard.yml
│   │   ├── DockerContainerMonitor.json
│   │   ├── GrafanaMetrics.json
│   │   ├── NodeExporterFull.json
│   │   ├── Prometheus2.0Stats.json
│   │   └── Traefik2Dashboard.json
│   └── datasources
│       └── datasource.yml
├── images
│   └── Grafana-Observability-Stack.png
├── loki
│   └── loki.yml
├── prometheus
│   ├── alerts
│   │   ├── BlackBox.rules
│   │   ├── Cadvisor.rules
│   │   ├── Node_Exporter.rules
│   │   ├── Prometheus.rules
│   │   └── Traefik.rules
│   └── prometheus.yml
├── promtail
│   └── promtail.yml
├── README.md
├── tempo
│   └── tempo.yml
└── traefik-core
    └── docker-compose.yml
```

---

## 📦 Prerequisites

Before getting started, make sure the following are installed and configured on your system:

* **Docker** — [Install Docker Engine](https://docs.docker.com/engine/install/). 
* **Docker Compose** — [Install Docker Compose](https://docs.docker.com/compose/install/) (included with Docker Desktop).
* **Environment file** — Update the `.env` file located in the project root with the required environment variables:

```bash
# Services image tag
PROMETHEUS_IMAGE_TAG=v3.5.0
GRAFANA_IMAGE_TAG=11.5
ALERTMANAGER_IMAGE_TAG=v0.28.1
PUSHGATEWAY_IMAGE_TAG=v1.11.1
CADVISOR_IMAGE_TAG=v0.52.0
BLACKBOX_EXPORTER_IMAGE_TAG=v0.27.0
NODE_EXPORTER_IMAGE_TAG=v1.9.1
LOKI_IMAGE_TAG=3.5
PROMTAIL_IMAGE_TAG=3.5
MEMCACHED_IMAGE_TAG=1.6.39
TEMPO_IMAGE_TAG=2.8.2
K6_TRACING_IMAGE_TAG=v0.0.7

# Domain address
DOMAIN_ADDRESS=observability.byparsa.dev
PROMETHEUS_SUB=metrics
GRAFANA_SUB=grafana
ALERTMANAGER_SUB=alerts
PUSHGATEWAY_SUB=pushgw
LOKI_SUB=loki

# Grafana Auth
GRAFANA_USERNAME=<GRAFANA_ADMIN_USERNAME>
GRAFANA_PASSWORD=<GRAFANA_ADMIN_PASSWORD>
GRAFANA_INSTALL_PLUGINS=grafana-clock-panel,marcusolsson-json-datasource

# Server Name
HOSTNAME=observability

# set restart policy
RESTART_POLICY=on-failure
```

```bash
# Traefik image tag
TRAEFIK_IMAGE_TAG=v3.5.1

# Domain address
DOMAIN_ADDRESS=observability.byparsa.dev
TRAEFIK_SUB=web

# ACME variables
ACME_EMAIL=parsa.hosseinzadeh.78@gmail.com

# Hostname
HOSTNAME=observability

# set restart policy
RESTART_POLICY=on-failure

#  web auth information.
#  how to generate password:
#  echo <TRAEFIK_WEB_PASSWROD> | htpasswd -s -n -i DevOps
WEB_AUTH_USER=DevOps
WEB_AUTH_PASS="<TRAEFIK_WEB_PASSWROD_ENCRIPT>"
```

> ℹ️ **Note:** In the Traefik core configuration (defined in your `.env` file),  
> the `WEB_AUTH_PASS` variable must be set to a **SHA1** or **BCrypt** hash for basic authentication.  
> You can generate this hash using tools like `htpasswd` or an online password hash generator.

---

## 🚀 Getting Started

This stack leverages **Docker Compose** profiles to give you fine-grained control over which services to run. Profiles let you selectively enable groups of services, reducing resource usage and making development more efficient.

### 🧩 Understanding Profiles

In `docker-compose.yml`, each service is assigned one or more profiles. When you run `docker compose up`, you specify which profiles to activate. Any service **without** a `profiles` key is always enabled by default.

The following profiles are defined in this stack:

  - **`observability`** — Core umbrella profile for a complete observability stack: _Prometheus, Grafana, Alertmanager, Pushgateway, cAdvisor, Blackbox Exporter, Node Exporter, Loki, Promtail, Tempo._
  - **`monitoring`** — Metric collection stack: _Prometheus, Grafana, Alertmanager, Pushgateway, cAdvisor, Blackbox Exporter, Node Exporter._
  - **`logging`** — Centralized log collection with _Grafana, Loki, Promtail._
  - **`visualizations`** — Visualization layer powered by **Grafana**.
  - **`alerting`** — Alert management with **Alertmanager**.
  - **`tracing`** — Distributed tracing components: _Tempo, Memcached, k6-tracing._
  - **`tracing-load`** — Load generation specifically for **k6 tracing tests**.

### ▶️ Running Specific Profiles

To launch only a subset of services, use the `--profile` flag:

```Bash
docker compose --profile <profile_name> up -d
```

You can also activate multiple profiles at once:

```Bash
docker compose --profile <profile_name_1> --profile <profile_name_2> up -d
```

- **Start the core monitoring stack** (Prometheus, Grafana, Alertmanager, Exporters):

  ```Bash
  docker compose --profile monitoring up -d
  ```

- **Start the logging stack** (Loki, Promtail, Grafana):

  ```Bash
  docker compose --profile logging up -d
  ```

- **Start the tracing stack** (Tempo, Memcached, k6-tracing):

  ```Bash
  docker compose --profile tracing up -d
  ```

### 🌐 Running the Full Stack

To bring up all services defined in `docker-compose.yml`, including Traefik for external access:

```Bash
docker compose --profile observability up -d
```
> ℹ️ **Note:** The `observability` profile starts most of the core components.  
> For full functionality, you also need **Traefik (traefik-core)**, which serves as a reverse proxy and enables external access to all dashboards and services.


### ⏹️ Stopping the Stack

- **Stop and remove everything** (containers, networks, and volumes — ⚠️ removes data):

  ```Bash
  docker compose down -v
  ```

- **Stop only running containers** (volumes and data remain intact):

  ```Bash
  docker compose down
  ```

---

## ⚙️ Core Components & Their Roles

This stack is built from best-in-class open-source projects. Each component plays a specific role in monitoring, logging, tracing, or routing.

### Traefik

A modern **edge router** (reverse proxy and load balancer) that integrates directly with Docker. It automatically discovers services and routes external HTTP/HTTPS traffic based on labels in `docker-compose.yml`.

  - **Provides:** Ingress for Grafana, Prometheus, Loki, Alertmanager, Pushgateway.
  - **Features:** Automated HTTPS (Let’s Encrypt / ACME), basic authentication for dashboards.

### Prometheus

A **metrics and monitoring system** that scrapes targets at defined intervals, stores data as time-series, and triggers alerts via rules.

  - **Provides:** Time-series storage and queries (PromQL).
  - **Collects from:** Node Exporter, cAdvisor, Blackbox Exporter, Pushgateway, Traefik, Grafana, Tempo (via remote write).

### Grafana

An open-source **visualization and analytics platform** for metrics, logs, and traces.

  - **Provides:** Interactive dashboards for Prometheus, Loki, and Tempo.
  - **Integrates with:** Prometheus (metrics), Loki (logs), Tempo (traces).

### Alertmanager

Manages alerts sent by Prometheus, handling deduplication, grouping, and routing to notification systems like Slack or email.

  - **Provides:** Centralized alerting and notification.
  - **Integrates with:** Prometheus (alert source).

### Pushgateway

Allows **short-lived jobs** to expose metrics by pushing them to Prometheus, which then scrapes them.

  - **Provides:** Metrics ingestion for batch/ephemeral jobs.

### Exporters

Lightweight agents that expose metrics in a Prometheus-compatible format:

  - **cAdvisor** — Container resource usage and performance metrics.
  - **Node Exporter** — Host-level metrics (CPU, memory, disk I/O, network).
  - **Blackbox Exporter** — Probes endpoints (HTTP, DNS, TCP, ICMP) for uptime and response time.

### Loki & Promtail

A **log aggregation system** (Loki) with a lightweight log collector (Promtail). Loki indexes metadata instead of full log content for efficiency.

  - **Loki provides:** Centralized log storage and querying with LogQL.
  - **Promtail provides:** Log scraping from host files and Docker containers, forwarding to Loki.

### Tempo & k6-tracing

A **distributed tracing backend** (Tempo) with load generation support (k6-tracing).

  - **Tempo provides:** Storage and querying for traces (OpenTelemetry, Jaeger, Zipkin); generates service graph metrics for Prometheus.
  - **k6-tracing provides:** Test traffic and synthetic traces for validating Tempo ingestion.

### Memcached

A **distributed caching system** used by Tempo (and optionally Loki) to speed up queries by storing frequently accessed data in memory.

---

## 🛠️ Troubleshooting

### 🔌 Connection Errors  
- Check running containers: `docker ps`  
- View logs: `docker logs <container>`  
- Verify ports & networks in `docker-compose.yml`  
- Ensure clients (e.g., k6-tracing) target **`tempo:9200`** (set in `tempo.yml`)  

### 📊 Grafana: Prometheus Not Found
- Open **Connections → Data sources**  
- Confirm data source named **prometheus**  
- URL must be `http://prometheus:9090`  
- Click **Save & Test** 

### 🚫 Volume Permission Denied
- Fix ownership:  
  ```bash
  sudo chown -R <user>:<group> ./prometheus ./loki ./tempo ./grafana
  ```
- For debugging only:
  ```bash
  chmod -R 777 ./prometheus ./loki ./tempo ./grafana
  ```

### 🌍 Traefik ACME Issues
- Check Traefik logs for ACME errors
- Use a valid `ACME_EMAIL`
- Ensure `DOMAIN_ADDRESS` + subdomains point to the host

---

## 👤 Author

**Parsa Hosseinzadeh**  
Linux Administrator & Security Enthusiast  
GitHub: [hosseinzadeh-parsa](https://github.com/hosseinzadeh-parsa)