# Monitoring Task: Prometheus + Grafana + Node Exporter

Installed natively on an Ubuntu 24.04 VM (Oracle VirtualBox).

- Node Exporter (port 9100) exposes host metrics.
- Prometheus (port 9090) scrapes Node Exporter and itself (`prometheus.yml`).
- Grafana (port 3000) uses Prometheus as its data source and shows the Node Exporter Full dashboard (ID 1860) plus a custom CPU panel.

Files: `prometheus.yml`, `prometheus.service`, `node_exporter.service`.

Output screenshots: see `Monitoring Task Screenshot.docx` in this repo.
