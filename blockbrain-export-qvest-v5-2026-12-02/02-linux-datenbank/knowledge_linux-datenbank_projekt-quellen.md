# Projektquellen: Wo die Vollstände liegen

Stand 25.11.2026. Regel (Nutzerentscheidung 20.11.2026): Die Linux-Datenbank speichert nur anonymisierte Ergebnisse, Messwerte und Wege; vollständige Projektstände mit internen IPs, Host- und Benutzernamen sowie Firmennamen bleiben in den Projektwissensordnern. Diese Datei mappt die Linux-Domänen auf die Vollbestände; es wird nichts doppelt kopiert. Zugriff vor der Antwort: erst hier schauen, welcher Ordner den Vollstand hält. Exportregel (25.11.2026): Diese Karte ist internes Routing mit Verweisen auf nicht-anonymisierte Ordner, sie gehört nicht zum anonymisierten Exportbestand und verlässt die Knowledge nicht.

## Domänen-Karte

- Rocky Linux 10.2, Test-VM, VC-4- und KI-Parallelbetrieb, Quadlet-Bootfestigkeit im Detail, IP-/Portplan: [Rocky 10.2 Test2-VM](../rocky10-2-test2-vm/KNOWLEDGE.md). Vollstand mit Konfigurationen, Diensten und Fallstricken je Messung; die anonymisierten Kernbefunde liegen hier in ki-inferenz-server.md.
- AlmaLinux 10.2 Webuo-VM (Workbook), OVMS-Deployment, Ursachenanalyse Permission-denied, VC-4-Deployment-Plan: [Webuo-VM](../av-rack-webuo-vm/KNOWLEDGE.md) mit Projektstand-Datei.
- Installations-Scripte des AV-Racks (16-Dateien-Paket avrack.conf bis 90-integration-verify, Netzmodell, Arbeitsregeln, Abnahmekriterien, DATENLÜCKEN-Register, Extraktions-Startprompt): [AV-Rack-Scripte](../av-rack-scripte/KNOWLEDGE.md) mit Projektanweisung v1.3. Betriebsform-Regeln (Quadlet, Linger, Idempotenz, tee-Logs) gelten für alle Scriptprojekte; die destillierten Linux-Befunde stehen hier.
- Proxmox VE 9.2 als Rack-Host, SR-IOV-Plan und VF-Quota-Frage (sriov_admin gegen debugfs, umstritten, Querverweise 25.11.2026), GPU-Entscheidung, Messreihen, Phase-3-KI-Plan, IHK-Antrags- und Zeitplanung: [Rack- und IHK-Projekt](../ihk-rack-projekt/KNOWLEDGE.md) mit Projektstand, Rahmenkontext und Firmennetz-Datei.
- Intel-Technologie-Knoten mit Herkunftskennzeichnung (SR-IOV, Proxmox VE, Podman/Quadlet, compute-runtime/Level Zero, Arc Pro B60, Core Ultra 7 270K Plus, OpenVINO-Familie, llama.cpp): [66-6-Intel Knowledge Cache](../66-6-intel-knowledge-cache/KNOWLEDGE.md), [Knotenverzeichnis](../66-6-intel-knowledge-cache/knoten/KNOWLEDGE.md). Der Cache pflegt die Intel-Sicht mit Kanten und Status; Linux-Betriebsdetail der VMs bleibt in den Projektordnern.
- AV-Rack-Scripte-Verwandte Nachbarordner als Kontext: Webuo-VM (Skript-Vorlage des 10-ovms-webui-Rocky-7b.sh) und Rocky-Test2-VM (Erprobung); beide oben genannt.

## Abgrenzung der Linux-Datenbank selbst

- distributionen.md: Distributionsfakten (Supportfristen, GPU-/KI-Matrizen), Stand 20./23.11.2026, mit Verifikationsmethodik.
- ki-inferenz-server.md: anonymisierte Berufsergebnisse zu OVMS, Quadlet, SR-IOV-Skizze, llama.cpp, Messwerten.
- chatverlaeufe.md: Chronologie der Linux-Gespräche, Entscheidungen, Artefakt-Stände, Anonymisierungsregel.
- startprompts-redaktionsrunde.md: wiederverwendbare Startprompts für Vergleichsrunden.

Pflegehinweis: Neue Projektwissensordner mit Linux-Bezug hier eine Zeile ergänzen; Domänen-Inhalte nicht in die Linux-Datenbank kopieren, sondern anonymisiert destillieren und hierher verweisen.

## Archivplan (festgehalten 25.11.2026)

- Die Linux-Relevanz der Quellordner Rocky 10.2 Test2-VM, Webuo-VM und AV-Rack-Scripte ist seit dem 25.11.2026 vollständig destilliert und komplett anonymisiert in diesem Ordner abgelegt: ki-inferenz-server.md (OVMS, Quadlet, SR-IOV-Skizze, Messwerte), el10-vm-betrieb.md (VC-4, kernel-ml, firewalld, Ressourcen), proxmox-host-linux.md (Host-Betriebsmuster), script-engineering.md (Script-Regeln). Diese drei Quellordner können deshalb spätestens Anfang 2027 archiviert werden.
- Archivierung bedeutet Entfernen aus der aktiven Basis; sie erfolgt erst im jeweiligen Jahr nach ausdrücklicher Bestätigung je Ordner im dann laufenden Chat. Bis dahin bleiben die Vollbestände unverändert.
- Rack- und IHK-Projekt: Archivierung frühestens nach Abschluss der IHK-Prüfung; Antrag-, Zeitplan- und Prüfungsverlauf sind bis zur Nachprüfung abruflösungsrelevant; Proxmox- und SR-IOV-Kernwissen ist zusätzlich im Intel-Knowledge-Cache-Knotenverbund gesichert.
- 66-6-Intel Knowledge Cache: bleibt dauerhaft aktiv (Projektanweisung mit Aktualisierungsroutine am 1. und 15. jedes Monats); kein Archivkandidat.
