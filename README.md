[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/b0m05Rh2)
# Prometheus + Grafana Lab

This repository contains a ready-to-run monitoring stack (Prometheus, Alertmanager, Grafana),
example exporters, dashboards, and Kubernetes manifests for learning and testing.

## Contents
- docker-compose.yml — run the full stack locally with Docker Compose
- prometheus/ — Prometheus configuration, rules
- alertmanager/ — Alertmanager configuration
- grafana/ — provisioning & example dashboards
- app/python-exporter/ — simple Python app that exposes Prometheus metrics
- k8s/ — Kubernetes manifests (optional)
- scripts/ — helper scripts for load testing and automation
- TUTORIAL.md — student-facing Prometheus and Grafana tutorial using this lab

## Quickstart (Docker Compose)
1. Install Docker & Docker Compose.
2. From repo root:
```bash
docker-compose up -d
```
3. Visit:
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000 (admin/admin)
- Alertmanager: http://localhost:9093

## Architecture

This monitoring stack consists of several services working together, orchestrated by Docker Compose:

- **Prometheus**: The core of the stack. It scrapes and stores time-series data from various exporters. It is configured to scrape metrics from `node-exporter`, the custom `python-app`, and the `blackbox-exporter`.
- **Grafana**: Used for visualizing the data stored in Prometheus. It is pre-configured with Prometheus as a data source and a default dashboard for Node Exporter metrics.
- **Alertmanager**: Handles alerts sent by Prometheus. It takes care of deduplicating, grouping, and routing them to the correct receiver, such as Slack.
- **Node Exporter**: Exposes a wide variety of hardware- and kernel-related metrics from the host machine.
- **Python App**: A simple custom application that exposes its own Prometheus metrics (e.g., requests total, temperature, latency) on port 8000.
- **Blackbox Exporter**: Used for black-box probing of endpoints over HTTP, HTTPS, DNS, TCP, and ICMP. It is configured to probe the `python-app` to ensure it is running and responding correctly.

## PromQL Queries

Here are some example PromQL queries you can run in the [Prometheus UI](http://localhost:9090) to explore the metrics being collected:

- **Check if all scrape targets are up:**
  ```promql
  up
  ```

- **Get the total requests from the custom Python app:**
  ```promql
  app_requests_total
  ```

- **Calculate the 95th percentile latency for the Python app over the last 5 minutes:**
  ```promql
  histogram_quantile(0.95, sum(rate(app_latency_seconds_bucket[5m])) by (le))
  ```

- **Get the available memory on the host machine (from Node Exporter):**
  ```promql
  node_memory_MemAvailable_bytes
  ```

- **Check the success of the Blackbox probe on the Python app:**
  ```promql
  probe_success
  ```

## Alerts Logic

The alerting logic is defined in two main places:

1.  **Prometheus (`prometheus/alert_rules.yml`):** This file defines the conditions under which an alert should be triggered. For example, an `InstanceDown` alert is configured to fire if any scrape target is down for more than one minute.

    ```yaml
    - alert: InstanceDown
      expr: up == 0
      for: 1m
      labels:
        severity: "critical"
      annotations:
        summary: "Instance {{ $labels.instance }} down"
    ```

2.  **Alertmanager (`alertmanager/alertmanager.yml`):** This file defines how to handle the alerts fired by Prometheus. It includes routing logic to send alerts to different receivers based on their labels (e.g., `severity`). In this project, it is configured to route alerts to different Slack channels (`#critical`, `#warning`, etc.) based on the alert's severity. The final destination is a Slack webhook URL provided via an environment variable.

## License
MIT
