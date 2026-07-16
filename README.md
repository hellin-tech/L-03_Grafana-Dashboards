# L-03: Grafana Dashboards und Alerting

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/hellin-tech/L-03_Grafana-Dashboards?quickstart=1)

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
# Starte den Stack und oeffne anschliessend unten in VS Code den Bereich **Ports**. Klicke beim Port 3000 auf das Globus-Symbol, um Grafana zu oeffnen. (admin/novatech)
# Oeffne unten in VS Code den Bereich **Ports** und klicke beim Port 9090 auf das Globus-Symbol, um Prometheus zu oeffnen.
```
