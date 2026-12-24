# Changelog – Domain SSO

## [1.2.0] – 2026-12-24

### Neu

- Widget für info_center ab 3.0: wird im Info Center isoliert dargestellt (Shadow DOM) und nutzt dessen Bausteine. Eine Zeile führt in denselben Bereich der anderen Domain (Website bzw. Backend), das Symbol daneben in den jeweils anderen. Mit info_center 2.x bleibt alles wie bisher.

## [1.1.1] – 2026-12-23

### Behoben

- Anmeldung über die Domains bricht nicht mehr ab, wenn die Website im Wartungsmodus ist (z. B. upkeep oder maintenance). Das Ticket wurde bisher erst nach dem Wartungs-AddOn eingelöst, das stattdessen die Wartungsseite auslieferte; angemeldete Redakteure landeten dort statt im Backend. Jetzt wird das Ticket vorher eingelöst.

## [1.1.0] – 2026-10-03

### Neu

- Widget **Domains** für das AddOn info_center (nur wenn installiert): im Backend und Frontend zwischen den Domains wechseln – Website oder Backend –, mit Anzeige, wo man bereits angemeldet ist

## [1.0.0] –

### Neu

- Backend-Anmeldung auf allen YRewrite-Domains einer Installation teilen (Einmal-Tickets, Top-Level-Weiterleitungen)
- Gemeinsames Abmelden über alle Domains, stilles Wiederherstellen abgelaufener Domain-Sitzungen
- Einstellungen (Domains, Ticket-Gültigkeit, HTTPS-Pflicht) und Übersicht der eigenen Sitzungen
