# Knoten INTEL.SW.OPENVINO-BASE (OpenVINO Base-Runtime)

knoten_id: INTEL.SW.OPENVINO-BASE
Kategorie: AI, Inferenz-Runtime
Status: IN_ARBEIT (Wissensebene per DeepWiki belegt 25.11.2026; eigener Einsatzstand im Projekt: DATENLÜCKE)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); DeepWiki-Prüfung 25.11.2026 gesondert gekennzeichnet.

## Ebene 1: Wissen

OpenVINO Runtime ist die Inferenz-Basis des OpenVINO Toolkit: C++-Bibliotheken mit C- und Python-Bindings, eine gemeinsame API für Inferenz, Plugins für Geräte und weitere Ausführungsfähigkeiten. Runtime und Toolkit sind keine Konkurrenzprodukte; das PyPI-Paket enthält Runtime, OpenVINO Model Converter (ovc) und Benchmark Tool (benchmark_app). [Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026]

## Ebene 2: Entwicklung

[DATENLÜCKE: keine eigene Setup-Route im Projekt dokumentiert. Indirekt enthalten im OVMS-Server-Image (nutzt OpenVINO Runtime 2026.4.1) und als Abhängigkeit des GenAI-Pakets.]

## Ebene 3: Ist-Datenbank

- Dokumentierter Release-Stand: OpenVINO 2026.4 vom 16.09.2026; die Installationsseite listet 2026.4.1 (Development) und 2025.4.1 (Maintenance) als unterstützt; 2026.4 ist ausdrücklich kein LTS-Release. Repo-Header-Makro nennt 2026.5.1, dies ist eine Code-Versionsangabe ohne Datumsbeleg und widerspricht den Release Notes [Versionskonflikt, Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026].
- Indirekter Projektnachweis: OVMS v2026.4.1 nutzt OpenVINO Runtime 2026.4.1. [Quelle: OVMS-Release Notes v2026.4.1, Abruf 17.11.2026, Konfidenz HIGH]
- Kein eigener Installations- oder Einsatzstand im Projekt. [DATENLÜCKE: anfangs in der Ist-Datenbasis als komplett offen geführt; Wissensebene seit 25.11.2026 belegt]

## Kanten

- INTEL.SW.OPENVINO-OVMS (OVMS nutzt die Runtime)
- INTEL.SW.OPENVINO-GENAI (baut auf der Runtime auf)
- INTEL.SW.OPENVINO-TOOLKIT (Toolkit umfasst die Runtime)
- INTEL.SW.LLM-MODELLE-INT4 (Modelle laufen auf der Runtime)
- INTEL.GPU.ARC-PRO-B60 (Zielgerät GPU/VF; Knoten noch nicht angelegt)
