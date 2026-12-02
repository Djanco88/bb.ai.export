# Barco CTRL API – verifizierte Referenz

Quellen: vom Nutzer bereitgestellte Originaldokumente von Barco, Stand November 2026: APIs Quick Start Guide R591984 (v02), Configure-API-Spezifikation R591987 (rev 06, API-Version 1.5.0), Maintain-API-Spezifikation R591991 (OpenAPI-JSON, rev 05 laut Dateiname, API-Version 1.4.0), Release Notes R591983 (rev 26, Release 1.17.0, 01.10.2026); ergänzend Barco-Produktseiten, Barco KB 15501 und Features & Specifications R591954 (rev 27).

## Grundlagen

- REST über HTTPS mit JSON-kodierten Anfrage- und Antwortkörpern; Endpunkte, Parameter und Datenmodelle in OpenAPI-Beschreibungen; Authentifizierung und Autorisierung über OIDC (OAuth 2.0) mit JWT-Zugriffstoken.
- Drei getrennte APIs: Configure API (R591987), Operate API (R591986), Maintain API (R591991).
- Voraussetzung: laufende On-Prem-Installation mit abgeschlossenem Einrichtungsassistenten; Client-Rechner (Windows/Linux/macOS) mit Zugriff auf den Server über Port 443; für die Beispiele curl ab Version 8.3.0.

## Authentifizierung

- Client-Credentials-Flow für Maschine-zu-Maschine-Anwendungen (Backends, Daemons, CLIs); Barco CTRL agiert als Ressourcenserver, die Anwendung als API-Client; kein Benutzer-Login erforderlich.
- Token-Endpunkt: https://{HOSTNAME}/auth/realms/OCS/protocol/openid-connect/token mit grant_type=client_credentials, client_id und client_secret.
- Token-Antwort: access_token (JWT), expires_in 600 (zehn Minuten Gültigkeit), token_type Bearer; kein Refresh-Token, da der Client jederzeit mit den Credentials ein neues Token holen kann.
- Jede Anfrage trägt das Token im Header Authorization: Bearer; ohne gültiges Token antwortet der Server mit 401 Unauthorized.
- API-Client-Anlage über CTRLsystem: Settings > API > Add, Assistent, Credentials kopieren (Administrator Manual R591969, Abschnitt 7.10). Rollen: Admin (Systemkonfiguration lesen/ändern) und Operator (steuert, welche Inhalte auf Bildschirmen erscheinen); beide kombinierbar, aber Least Privilege empfohlen.
- Pro Anwendung genau ein dedizierter API-Client mit sprechendem Namen; API-Clients erscheinen im Berechtigungsdialog im Benutzer-Tab mit Präfix "Service-Account-", Rechtevergabe identisch zu Benutzern (Barco KB 15501; gilt für die Software sowie SAS-050, SAN-050, SAS-500, NGS-D440).
- Single-Page-Anwendungen im Browser können Credentials nicht sicher speichern; SPAs sprechen über ein eigenes Backend mit den Barco-CTRL-APIs, das die Credentials serverseitig verwahrt.

## Endpunkte (verifiziert aus Spezifikation und QSG)

- Operate API v3: /api/operate/v3/version (Versionsabfrage, ohne Token erreichbar), /api/operate/v3/sources (Quellen lesen, Beispiel für autorisierten Aufruf).
- Configure API 1.5.0, Server-Pfad /api/configure/v1: /version, /sources (GET Liste, POST neu), /sources/{sourceId} (GET, PUT ersetzen, DELETE löschen), /camera-templates (GET), /system/encryption/public-key (GET öffentlicher Verschlüsselungsschlüssel).
- Quelltypen der Configure API 1.5.0: Camera, BarcoEncoder, RDP, VNC, Web; Klassen Common und Personal. Web-Quellen (personal und common) sind über die Configure API anlegbar (Release 1.17.0).
- Feld externalReference verknüpft Quellen mit externen Systemen (Korrelation); Passwörter für RDP-, VNC- und Kameraquellen werden vor Übertragung mit dem öffentlichen Schlüssel des Systems verschlüsselt.
- Maintain API 1.4.0, Server-Pfad /api/maintain/v1 (OpenAPI 3.0.3, verifiziert aus R591991-JSON): 20 Operationen in 12 Tag-Gruppen (Certificates, Clients, Groups, LDAP, RealmSettings, Roles, Security, System, Users, Version, Compliance Settings, Devices); ausschließlich GET außer einem Schreibendpunkt PATCH /system/security. Endpunkte: /version (ohne Auth erreichbar), /iam/settings/password-policy, /iam/settings/brute-force, /iam/users, /iam/groups, /iam/roles, /iam/clients, /iam/clients/{id}, /iam/federation/ldap, /iam/federation/ldap/{id}, /certificates/public, /certificates/trust-store, /certificates/trust-store/{id}, /system/status, /system, /system/security (GET und PATCH), /audit/settings, /logserver/settings, /devices.
- Maintain API – Lizenz-gate (Compliance Reporting, laut R591954 Lizenz-ID OCS_LIC.CTRL.COMPLIANCE.REP): /iam/settings/password-policy, /iam/settings/brute-force, /iam/federation/ldap (Liste), /audit/settings sowie bei /devices die embed-Optionen listeningPorts und multicastIPs. Nicht lizenzpflichtig: /logserver/settings, LDAP-Konfiguration nach ID, alle Nutzer-/Rollen-/Gruppen-/Client-/Zertifikats-/Statusabfragen.
- Maintain API – Datenmodelle: Nutzer mit bruteForceStatus (Fehllogins, temporäre Sperrungen, letzter Fehlerzeitpunkt), Clients mit lastSecretRotationTimestamp, Geräte mit Netzwerkdaten (Interfaces, Listening Ports, Multicast-IPs, statische Routen), Systemstatus mit Cluster-/Node-Informationen. Paginierung über pageToken/maxPageSize (Default 25), Zusatzdaten über embed[]-Parameter. Fehlermodell: ErrorResponseDTO mit statusCode/error/message (401/403/404/500).
- Maintain API – Auth: Security-Schemata oauth2 (clientCredentials, Scope openid, Token-URL /auth/realms/OCS/protocol/openid-connect/token) und bearer (JWT).

## On-Box-Ressourcen

- Referenzdokumentation und interaktive UI zum Testen der APIs: https://{HOSTNAME}/doc/api/
- Diagnostics UI: https://{HOSTNAME}/diagnostics/ui (Systemressourcen und Logs während API-Anfragen beobachten; Administrator Manual Abschnitt 7.3).

## Betriebsregeln (aus dem Quick Start Guide)

- API-Aufrufe können den Leitstellenbetrieb stören: Entwicklung und Tests an einer getrennten Instanz (Demo-Kit, Trainingssystem); vor erstmaliger API-Nutzung Backup erstellen (Administrator Manual Abschnitt 7.7).
- In Produktivumgebungen kein Deaktivieren der Server-Zertifikatsprüfung; stattdessen gültiges öffentliches Zertifikat in Barco CTRL installieren (Administrator Manual Abschnitt 7.4.1) und CA-Zertifikate in den Truststore des Integrationsrechners aufnehmen.
- Client-Credentials vertraulich behandeln; bei Kompromittierung erhält ein Angreifer Zugriff auf die Barco-CTRL-Instanz.

## Release 1.17.0 (01.10.2026) – API-relevante Neuerungen

- Configure API: programmatische Erstellung und Konfiguration von Quellen, insbesondere Web-Quellen (personal und common), für Scripting, Automatisierung und Migrationsszenarien.
- Operate API: konfigurierbare visuelle Rahmen an angezeigten Quellen (Farbe als Hex-Wert, Blinkrate, Stil statisch/blinkernd, pro Instanz auf Wand und Desk); geteilte Kompositionen via API, sichtbar für alle Wand-Operatoren, für Nicht-Owner read-only (verschiebbar, nicht editierbar).
- Plattform: Extreme-Fabric-Integration für Multi-Site-Deployments (Lizenz erforderlich, Passkey beim Kunden), konfigurierbare Encoder-MTU (1100 bis 1500 Byte, Standard 1500), Mobotix Mx6/Mx7-Kameravorlagen (H264 und MJPEG, RTSP Unicast/Multicast).
- Hardware: Server SAS-050 und SAS-500, Decoder SAN-050, OPS-110, OPS-210, OPS-220, Gateway SAN-050, Encoder NGS-D440 und NGS-D320.

## Dokumentnummern (Barco-Support, login-geschützt)

Alle Originaldokumente liegen vollständig in der Dokumentbibliothek "Barco CTRL API Bibliothek" (doclib://01a1a163-2d6b-72d0-8ba0-112b0ed2d53c): Maintain-API-JSON, Decoder-Performance-XLSX (R591958), QSG-HTML (R591984) und Configure-API-HTML (R591987) als Originaldateien; die PDFs R591954, R591959, R591966, R591968, R591969 und R591983 als vollständige OCR-Textextrakte (jeweils mit Kennzeichnung "Textextrakt").

- R591984: Barco CTRL APIs Quick Start Guide (v02)
- R591986: Operate API – Spec und Referenz
- R591987: Configure API – Spec und Referenz (rev 06 = API 1.5.0)
- R591991: Maintain API – Referenz (rev 05, API 1.4.0; OpenAPI-JSON vom Nutzer bereitgestellt, liegt in der Bibliothek "Barco CTRL API Bibliothek"; die Redoc-HTML-Ausgabe ist nur ein Viewer derselben Spezifikation)
- R591969: Administrator Manual (Abschnitt 7.3 Diagnostics, 7.4.1 Zertifikate, 7.7 Backup, 7.10 API-Clients)
- R591968: User Guide
- R591983: Release Notes (rev 26 = Release 1.17.0)
- R591966: Network Design Guide; R591954: Features & Specifications; R591959: Camera Interoperability; R591958: Decoder Performance (xlsx, rev 08, 2025-12-17)

## Korrekturen gegenüber älterer Sekundärliteratur (Recherche Stand 25.09.2026)

- Web-Quellen wurden in der Configure API inzwischen aufgenommen (API 1.5.0, Release 1.17.0); die ältere Angabe "Web-Quellen noch nicht unterstützt" bezog sich auf API 1.3.0 und ist veraltet.
- Die Operate API liegt in Version 3 vor; ihre Referenz trägt die Dokumentnummer R591986.
- Token-Endpunkt und -Antwort (expires_in 600, kein Refresh-Token) sind primär aus dem Quick Start Guide belegt.
- Die Maintain API liegt inzwischen in Version 1.4.0 vor; die ältere Angabe 1.3.1 aus controlrooms.at ist veraltet. Die dortigen Beispiele (Passwortrichtlinie, Audit-Einstellungen, offene Ports) sind durch die Spezifikation bestätigt; "offene Ports" bedeutet konkret die embed-Optionen listeningPorts/multicastIPs am Endpunkt /devices (lizenzpflichtig).
- Die Maintain API ist nicht rein lesend: PATCH /system/security setzt System-Sicherheitseigenschaften. Die Produktseiten-Beschreibung ("read the state and configuration") ist damit unvollständig, aber die Spezifikation ist verbindlich.
