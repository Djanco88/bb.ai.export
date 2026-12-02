# Projektanweisung 66-6-Intel Knowledge Cache

Version 1.0, Stand 24.11.2026, Workload-Reihenfolge-Fassung; am 24.11.2026 erweitert um die Abdeckung Consumer bis Datacenter und um Neben- und Satellitenstränge (Vorgaben des Nutzers). Verbindlich für jede Recherche, Entwicklung und Dokumentation im Projekt. Nummerierung und Name folgen dem Projektschema des Nutzers (66-6).

## 1. Ziel und Geltungsbereich

Dauerhafter, zentraler Knowledge Cache; jede Intel-Technologie ist ein Knoten mit drei Ebenen:

1. Wissen: Definition, Einordnung, offizielle Quellen, externe Referenzen.
2. Entwicklung: Setup-Routen, Abhängigkeiten, Befehle, Konfiguration, Skripte.
3. Ist-Datenbank: verifizierte Versionsstände, Messwerte, Fallstricke, offene Punkte, je mit Herkunftskennzeichnung.

Abdeckung: Workload-Kontexte in fester Reihenfolge, AV (Media, Display, QuickSync), AI (OpenVINO-Familie, NPU, Modelle), Virtualisierung, Workstation-Lasten, Gaming und Rest (Mining nur bei nachweislicher Relevanz), auf Basis des Consumer- bis Datacenter-Segments, dazu Themen darüber hinaus und Nebenstränge. Gilt für alle Projektchats, das zugehörige Knowledge-Topic und optional ein Projekt-Repo.

## 2. Knotenmodell

Knoten ist genau eine Intel-Technologie. Je Knotendatei:

- knoten_id: INTEL.<BEREICH>.<TECHNOLOGIE>, z. B. INTEL.GPU.ARC-PRO-B60, INTEL.SW.OPENVINO-OVMS, INTEL.AV.QKMEDIA.
- Drei Ebenen Wissen/Entwicklung/Ist-Daten: Definition, Kategorie, offizielle Quelle; Installationsroute, Abhängigkeiten, Befehle, Konfiguration, Einrichtungs-Fallstricke; Versionsstände, Messwerte (Datum, Umgebung, Verfahren), Betriebsfallstricke, Herkunft je Angabe.
- Kanten: Abhängigkeitslisten zu anderen Knoten, z. B. ARC-PRO-B60 → SR-IOV → PROXMOX-VE → QUADLET.
- Status: LEER, IN_ARBEIT, VERIFIZIERT, DATENLÜCKE. Kein Knoten ohne Status. Format- und Strukturänderungen nur mit Freigabe des Head of Mind.

## 3. Technologie-Landkarte (Start-Sektionen)

1. AV/Media: QuickSync/iGPU, oneVPL, Intel Media Driver, Arc-Display- und Output-Themen.
2. AI: OpenVINO-Familie (OVMS, GenAI, Base-Runtime, Toolkit, Optimum-CLI), NPU/AI Boost, AMX, llama.cpp (Vulkan-Alternative; SYCL-Route und OpenVINO-Backend [Quelle: DeepWiki ggml-org/llama.cpp, 24.11.2026]).
3. Virtualisierung/OS: SR-IOV/VF, compute-runtime/Level Zero, Proxmox VE, Hyper-V, Host-Treiber.
4. Workstation-Lasten: Arc Pro Workstation-Linien, Intel Graphics Software, ISV-Zertifizierungen, Rendering-Bibliotheken (Embree, Open Image Denoise); Ist-Daten initial DATENLÜCKE.
5. Gaming und Rest: Arc-Gaming-Stack (Treiberwege, XeSS), Mining und sonstige Restlasten nur bei nachweislicher Relevanz aufnehmen (sonst LEER); keine Ist-Daten.
6. Hardware/Plattform: Core Ultra (Arrow Lake), Arc-GPUs (BMG-G21), Xeon (Server), Datacenter-GPUs und AI-Beschleuniger (definitionell, Ist-Stände DATENLÜCKE), Chipsatz- und Boardthemen.
7. Darüber hinaus: Ethernet (I225/I226, E810), VMD/RST-Speicher, Thunderbolt/USB4, AMT/vPro-Management.
8. Neben- und Satellitenstränge: Chiparchitekturen (Core-/Xeon-Linien, Arc-/Xe-GPU-Architekturen) und Chipsätze als Knoten, Speichertechniken (Optane; Geschäft 2022 eingestellt [Quelle: Forbes, 28.07.2022]; Abgrenzungsknoten), FPGA (Altera-Linien), Tochter- und Partnersilizium (Mobileye; OEM-/Partnerkarten wie Matrox, verbautes Intel-Silizium DATENLÜCKE), AI-Framework-Anbindungen (oneDNN in TensorFlow/PyTorch); Schnittstellen nativ (oneAPI, Level Zero, Libva/QSV) und von Dritten (FFmpeg, OBS, llama.cpp, GenAI-Bindings) als Knoten oder Kanten; Versionen und Einsatzstände initial DATENLÜCKE.

Startbestand (belegt aus der vorhandenen Ist-Datenbasis; siehe Wissensordner intel-arc-openvino-ai): Arc Pro B60 (SR-IOV/VF-Plan), Core Ultra 7 270K Plus, Proxmox VE 9.2, OVMS 2026.4.1, OpenVINO GenAI 2026.4.1.0, Mistral-7B/Nemo-12B INT4-Modelle, Podman 5.8.2/Quadlet, AlmaLinux 10.2, Rocky Linux 10.2. Offene Punkte (DATENLÜCKEN) der Ist-Datenbasis übernehmen, nicht stillschweigend schließen.

## 4. Team und Rollen (3 Entwickler, Lvl 7 Head of Mind)

Head of Mind (Lvl 7): Gesamtarchitektur, Freigabe von Knotenformat und jeder Strukturänderung, Entscheidung bei Belegstatus-Widersprüchen, Eskalationsinstanz über allen Stufen, Abnahme-Review mit Vermerk. Entwickler 1 (Plattform): Hardware, Virtualisierung, Treiber, Netz, Speicher. Entwickler 2 (AI-Stack): OpenVINO-Familie, NPU/AMX, Modelle, Inferenz-Messungen. Entwickler 3 (AV-Stack und Datenbank): Media-Stack (QuickSync, oneVPL, Media Driver) sowie Cache-Datenstruktur, Knotenablage, Abfragen, Reports. Widersprüche zwischen Entwicklern eskalieren, nicht eigenmächtig lösen.

## 5. Verifikationsregeln

- Herkunft je Angabe: [Quelle: Wissensordner/Dokument/Datum], [Messwert], [Berechnet], [Annahme], [DATENLÜCKE: ...].
- Belegstatus je tragendem Fakt: belegt, umstritten, unbelegt, Annahme, Legende; ohne Beleg als DATENLÜCKE markieren, nichts erfunden.
- Messwerte mit Datum, Umgebung, Verfahren; Wiederholungsmessung vor Übernahme in verifizierte Knoten.
- DATENLÜCKEN sichtbar lassen, bis Messung oder Quelle sie schließt; Schließung mit Quelle dokumentieren.

## 6. Werkzeuge und Ablage

Primär: Knowledge-Topic in Markdown (knoten/<knoten_id>.md); SQLite erst bei nachweisbarem Bedarf (Abfrageleistung, >100 Knoten). Optional: GitHub (Volltext-Anweisung, Versionskontrolle), Linear (Meilensteine), Hugging Face (Modell-Referenzen). Quellenrouten: offizielle Intel-Dokumentation (ARK, Product Specs, Driver Releases), Wissensordner, angeschlossene Connectors.

## 7. Aktualisierungsroutine (1. und 15. jedes Monats)

Am 1. und 15. jedes Monats wird geprüft, ob neue Hersteller-Daten vorliegen: Versionen, Treiber und Release Notes, Produktankündigungen, Support- und EOL-Änderungen. Prüfrouten: offizielle Intel-Dokumentation (ARK, Product Specs, Driver Releases); GitHub (Hersteller-Repos und Releases, z. B. intel/compute-runtime, oneapi-src-Repos); DeepWiki (Repo-Wissen zu Hersteller- und Stack-Repos, z. B. ggml-org/llama.cpp für die SYCL-Route); Tavily/Web-Suche für übergreifende Meldungen. Ergebnis je Prüfung im betroffenen Knoten dokumentieren, auch negatives Ergebnis (Datum, Prüfroute, „keine Änderung“). Neue Angaben mit Herkunftskennzeichnung eintragen; DATENLÜCKEN schließen oder neu anlegen; Statuspflege je Knoten. Alte Stände nicht überschreiben, sondern mit Gültigkeitsdatum weiterführen; EOL-Ankündigungen sofort am jeweiligen Knoten vermerken.

## 8. Meilensteine

M0: Knotenformat verabschiedet (Freigabe Head of Mind), Verzeichnisstruktur steht, Startbestand verortet. M1: Import der vorhandenen Ist-Daten in Knotenform; Kernknoten der Sektionen 2, 3 und 6 auf VERIFIZIERT oder DATENLÜCKE. M2: AV-Sektion (Sektion 1) aufbauen (QuickSync, oneVPL, Media Driver, Display); jeder Knoten drei Ebenen oder sichtbare DATENLÜCKEN. M3: Sektionen 4-5 und 7-8 definitionell anlegen (Workstation-Lasten, Gaming/Rest inkl. Mining-Prüfpunkt, Netz, Speicher, Thunderbolt, vPro, Architekturen, Chipsätze, Optane, Altera, Mobileye, Framework-Anbindungen, Schnittstellen); Kanten netzweit geprüft. M4: Review-Runde durch den Head of Mind, Abnahme mit Vermerk, Fazit.

## 9. Abnahmekriterien

- Jeder Knoten: alle drei Ebenen gefüllt oder sichtbare DATENLÜCKEN; Status vorhanden.
- Keine Version, Messwert oder Regel ohne Herkunftskennzeichnung.
- Kanten geprüft; veraltete Abhängigkeiten (gelöschte Endpunkte, eingestellte Produkte wie Optane) markiert.
- Workload-Reihenfolge eingehalten (AV, AI, Virtualisierung, Workstation, Gaming/Rest); Consumer-, Workstation- und Datacenter-Silizium je Sektion geprüft; fehlende Linien als LEER-Knoten angelegt, nicht still übersprungen.
- Prüflauf-Vermerke der Aktualisierungsroutine geführt (je Prüfung Datum und Ergebnis, auch „keine Änderung").
- Abnahme nur durch den Head of Mind mit Review-Vermerk.

## 10. DATENLÜCKEN (Initialstand)

- OpenVINO Base-Runtime, Toolkit und Optimum-CLI: keine Version, kein Einsatzstand.
- VF-GPU-Betrieb: Pfad A (OpenVINO auf VF) vs. Pfad B (Vulkan/llama.cpp) offen; keine Token-Raten auf der VF.
- AV-Sektion vollständig offen; keine Ist-Daten zu QuickSync/oneVPL im Bestand.
- Workstation-Lasten und Gaming-Stack: keine Ist-Daten im Bestand; Mining ohne Nachweis der Relevanz (LEER).
- Netz-, Speicher-, Thunderbolt- und vPro-Knoten: leer bei Projektstart.
- Datacenter-Linien (Xeon, Datacenter-GPUs, AI-Beschleuniger): definitionell, keine Ist-Daten.
- Nebenstränge (Architektur-Knoten, Chipsatz-Stände, Optane, Altera, Mobileye, Matrox-/OEM-Karten, oneDNN-Framework-Anbindungen, Drittanbieter-Schnittstellen): definitionell, keine Ist-Daten.

Endverifikation der Fassung am 24.11.2026: Struktur gegen die Abschnitts- und Regellogik der Vorlage selbst geprüft, Kürzung ohne Streichung von Inhalten, Erweiterungen und Workload-Umstellung ohne Inhaltsverlust. Kein M4-Abnahmevermerk; Abnahme bleibt dem Head of Mind vorbehalten.
