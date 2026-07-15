# Grafana Alert-Regeln fuer NovaTech

## Aufgabe 1: Alert-Regeln definieren

Definiere Alert-Regeln fuer folgende Szenarien:

### Alert 1: Hohe CPU-Auslastung
- Bedingung: CPU > 80% fuer 5 Minuten
- Severity: Warning
- PromQL-Ausdruck:
  > TODO

- Zusammenfassung (Summary):
  > TODO

- Beschreibung (Description):
  > TODO

### Alert 2: Festplatte fast voll
- Bedingung: Weniger als 15% frei
- Severity: Critical
- PromQL-Ausdruck:
  > TODO

- Zusammenfassung:
  > TODO

### Alert 3: Service nicht erreichbar
- Bedingung: Target down fuer 2 Minuten
- Severity: Critical
- PromQL-Ausdruck:
  > TODO

## Aufgabe 2: Notification Channels

Welche Notification-Channels wuerde Tom Richter fuer NovaTech einrichten?

| Channel | Zweck | Severity | Empfaenger |
|---------|-------|----------|------------|
| TODO | TODO | Warning | TODO |
| TODO | TODO | Critical | TODO |
| TODO | TODO | Critical (nachts) | TODO |

## Aufgabe 3: Alert-Routing

Erstelle eine Alert-Routing-Strategie:
- Business Hours (8-18 Uhr): TODO
- After Hours (18-8 Uhr): TODO
- Wochenende: TODO
