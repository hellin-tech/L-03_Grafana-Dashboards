# L-03: Grafana Dashboards und Alerting

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new)

## NovaTech Szenario

Lisa Bergmann fordert: "Rohe Metriken in Prometheus reichen nicht — wir brauchen Dashboards, die jeder im Team versteht, und Alerts, die uns nachts wecken, bevor Kunden betroffen sind."

## Lernziele

- Grafana mit Prometheus als Datasource aufsetzen
- Dashboards mit verschiedenen Panel-Typen erstellen
- Dashboard Provisioning via YAML und JSON konfigurieren
- Alert-Regeln mit Notification Channels definieren

## Aufgaben

1. `aufgaben/docker-compose.yml` — Full Monitoring Stack
2. `aufgaben/provisioning/` — Datasource und Dashboard Provisioning (TODOs)
3. `aufgaben/alert_rules.md` — Alert-Regeln definieren

## Starten

```bash
cd aufgaben
docker compose up -d
# Grafana: http://localhost:3000 (admin/novatech)
# Prometheus: http://localhost:9090
```
