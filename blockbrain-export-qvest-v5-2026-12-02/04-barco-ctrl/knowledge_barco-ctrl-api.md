---
name: barco-ctrl-api
description: "Barco CTRL APIs (Configure, Operate, Maintain) für Kontrollraum-Integrationen: Authentifizierung, Endpunkte, Versionen, Betriebsregeln, Release-Neuerungen und Barco-Dokumentnummern; Grundlage für den Fachbericht zum Thema"
display_name: "Barco CTRL API"
---

# Barco CTRL API

Dauerhafter Wissensspeicher zu den Programmierschnittstellen der Barco-CTRL-Kontrollraumplattform. Aufbauend auf den vom Nutzer bereitgestellten Originaldokumenten von Barco (Stand November 2026). API-Details: [api-referenz.md](api-referenz.md) – Fachbericht-Ziele und Script-Standard: [bericht-und-scripte.md](bericht-und-scripte.md)

Kurzprofil:

- Drei APIs: Configure (Konfiguration), Operate (Bedienung), Maintain (Compliance); REST über HTTPS, JSON, OpenAPI; Authentifizierung über OIDC/OAuth 2.0 mit JWT-Zugriffstoken (Client-Credentials-Flow).
- Configure API in Version 1.5.0 (Server-Pfad /api/configure/v1), Operate API in Version 3 (/api/operate/v3).
- Release 1.17.0 (01.10.2026): Web-Quellen per Configure API anlegbar, Quell-Rahmen und geteilte Kompositionen per Operate API.

Bezugsprojekt: Fachbericht "Die Barco-CTRL-API" als Canvas (barco-ctrl-api-fachbericht). Wichtigste Korrektur gegenüber älterer Sekundärliteratur: Web-Quellen werden in der Configure API inzwischen unterstützt (API 1.5.0 / Release 1.17.0).
