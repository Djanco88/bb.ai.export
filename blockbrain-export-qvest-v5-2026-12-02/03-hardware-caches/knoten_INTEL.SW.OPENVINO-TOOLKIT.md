# Knoten INTEL.SW.OPENVINO-TOOLKIT (OpenVINO Toolkit)

knoten_id: INTEL.SW.OPENVINO-TOOLKIT
Kategorie: AI, Entwicklungs-/Konvertierungswerkzeuge
Status: IN_ARBEIT (Wissensebene per DeepWiki belegt 25.11.2026; eigener Einsatzstand im Projekt: DATENLÜCKE)

Herkunft der Angaben: DeepWiki-Prüfung 25.11.2026 aus Anlass des M1-Teilimports (DATENLÜCKE der Projektbasis).

## Ebene 1: Wissen

OpenVINO Toolkit ist die Gesamtdistribution; die Doku nennt als vier Hauptwerkzeuge/Pakete: Base Package, GenAI, Physical AI und Model Server. Enthaltene Entwicklerwerkzeuge laut PyPI-Inhalt: OpenVINO Model Converter (ovc) und Benchmark Tool (benchmark_app) neben der Runtime. [Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026]

## Ebene 2: Entwicklung

- ovc (Model Converter) und benchmark_app sind Bestandteil des Toolkit-/Base-Pakets und damit ohne separate Installation nutzbar. [Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026]
- [DATENLÜCKE: keine eigene Setup-Route, keine Nutzung im Projekt dokumentiert]

## Ebene 3: Ist-Datenbank

- Release-Stand: identisch mit dem Distributionsstand der OpenVINO Runtime, dokumentiert 2026.4 vom 16.09.2026, unterstützt 2026.4.1 (Development) und 2025.4.1 (Maintenance); siehe Knoten INTEL.SW.OPENVINO-BASE inklusive Versionskonflikt zum Repo-Header-Makro 2026.5.1. [Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026]
- Kein eigener Einsatzstand im Projekt. [DATENLÜCKE]

## Kanten

- INTEL.SW.OPENVINO-BASE (Toolkit umfasst die Runtime)
- INTEL.SW.OPTIMUM-CLI (Export-Kette in das OpenVINO-IR-Format des Toolkit-Ökosystems)
- INTEL.SW.LLM-MODELLE-INT4 (Zielstruktur konvertierter Modelle)
