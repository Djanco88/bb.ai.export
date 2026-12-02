---
name: knoten
description: "Knotenverzeichnis des 66-6-Intel Knowledge Cache: je Intel-Technologie eine Knotendatei mit drei Ebenen (Wissen, Entwicklung, Ist-Datenbank), Kanten und Status; AI-Sektion am 25.11.2026 aus intel-arc-openvino-ai importiert"
---

# Knotenverzeichnis 66-6-Intel Knowledge Cache

Knotenform nach Projektanweisung v1.0, Abschnitt 2 (knoten_id, drei Ebenen, Kanten, Status). Erster M1-Teilschritt am 25.11.2026 mit Nutzerfreigabe: Import der AI-Sektion (OpenVINO-Familie, llama.cpp, INT4-Modelle) aus dem Startbestand [intel-arc-openvino-ai](../intel-arc-openvino-ai/KNOWLEDGE.md). Herkunftskennzeichnungen je Angabe unverändert aus den Quelldateien übernommen ([Ist-Daten](../intel-arc-openvino-ai/ist-daten.md), Stand 11.11.2026; [Recherche-Zwischenstand](../intel-arc-openvino-ai/ist-daten-extra.md), Stand 18.11.2026). Zeitgleich per DeepWiki geprüft am 25.11.2026 (openvinotoolkit/openvino, huggingface/optimum-intel, ggml-org/llama.cpp): Wissens-/Entwicklungsebenen von Base, Toolkit, Optimum-CLI und llama.cpp belegt; damit sind die initialen DATENLÜCKEN zu den Versions- und Einsatzständen dieser Komponenten teilweise geschlossen, konkrete Optimum-CLI-Version und eigene Einsatzstände bleiben DATENLÜCKE. Am 25.11.2026 erweitert (Nutzerfreigabe, alles Projektbezogene): Sektion Virtualisierung/OS (SR-IOV, Proxmox VE 9.2, Podman/Quadlet, compute-runtime/Level Zero), Sektion Hardware/Plattform (Arc Pro B60, Core Ultra 7 270K Plus), M2-Beginn der AV-Sektion (QuickSync, oneVPL, Media Driver, definitionell sichtbare DATENLÜCKEN) sowie Ökosystem-Knoten aus der GitHub-Organisationsübersicht openvinotoolkit und der OpenVINO-Integrations-Doku 2025.4 (beides Abruf 25.11.2026). Projektbezug Rack/IHK: Ist-Basis ist der Startbestand intel-arc-openvino-ai (konsolidiert aus ihk-rack-projekt, rocky10-2-test2-vm, av-rack-webuo-vm, Projektdokumenten OPENvino); die AV-Rack-Scripte bleiben dort als Belegbasis, der Cache verzichtet auf eine Zweitkopie.

Zuwachs am 26.11.2026 (Freigabe durch Nutzeranweisung, Import aus dem Board-Projekt-Chat global #011): zwei neue Knoten INTEL.BOARD.MATX-1851-MARKT (mATX-Markt Sockel 1851 von H810 bis Militärklasse, Marktsnapshot 26.11.2026) und INTEL.PCH.SERIES-800 (VT-d/vPro/ECC/ACS-Lage der 800er-Chipsatzfamilie inklusive SR-IOV-IOMMU-Betriebsbeleg des Racks), dazu Ergänzungen in den Knoten INTEL.CPU.CORE-ULTRA-270K-PLUS und INTEL.VIRT.SR-IOV. Belegbasis: Geizhals/idealo-Abrufe 26.11.2026, Intel-Chipsatz- und CPU-Spezifikationsseiten 26.11.2026, Projektwissen Phase-3-Stack-Diversifikation und die drei Redaktionsartikel-Canvases des Quellchats.

Zuwachs am 02.12.2026 (Freigabe durch Nutzeranweisung, Import aus Chat Y global #024 „Intertech Argus SR-IOV Faehigkeit“; Chat danach auf Nutzerwunsch gelöscht, Ergebnisse hier persistiert): neuer Knoten INTEL.NETZ.ETHERNET-NICS (Intel Ethernet Controller-Linie 82599/i350/X540/X550/E610/X710/XXV710/E810/E830 mit SR-IOV-Zahlen, E610 als direkter X550-Nachfolger, Marktsnapshot mit Argus-ST-7211-, X550-T2- und X710-T2L-Preisen). Damit ist die Netz-Restsektion begonnen, die Datenlücke SR-IOV-Netzwerkpfad im Knoten INTEL.PCH.SERIES-800 geschlossen (Ergänzung dort) und die Kante im Knoten INTEL.VIRT.SR-IOV ergänzt. Offen bleiben in der Netz-Sektion I225/I226 (Onboard 2,5G), VMD/RST-Speicher und Thunderbolt/USB4. Belegbasis: Intel-Produktbriefe und -Datenblätter (X520, X540, X550, i350, E610, XXV710, E810-SR-IOV-Config-Guides), Intel-Spezifikationsseiten, Intel Newsroom Februar 2025, ServeTheHome, OSDev-Wiki, Geizhals/heise, Inter-Tech-Produktseiten; Abrufe 01./02.12.2026.

Statusübersicht:

| knoten_id | Titel | Status | Datei |
| --- | --- | --- | --- |
| INTEL.SW.OPENVINO-OVMS | OpenVINO Model Server | VERIFIZIERT (CPU-Route; GPU/VF: DATENLÜCKE) | [INTEL.SW.OPENVINO-OVMS.md](./INTEL.SW.OPENVINO-OVMS.md) |
| INTEL.SW.OPENVINO-GENAI | OpenVINO GenAI | VERIFIZIERT (CPU-Route; GPU/VF: DATENLÜCKE) | [INTEL.SW.OPENVINO-GENAI.md](./INTEL.SW.OPENVINO-GENAI.md) |
| INTEL.SW.OPENVINO-BASE | OpenVINO Base-Runtime | IN_ARBEIT (eigener Einsatzstand: DATENLÜCKE) | [INTEL.SW.OPENVINO-BASE.md](./INTEL.SW.OPENVINO-BASE.md) |
| INTEL.SW.OPENVINO-TOOLKIT | OpenVINO Toolkit | IN_ARBEIT (eigener Einsatzstand: DATENLÜCKE) | [INTEL.SW.OPENVINO-TOOLKIT.md](./INTEL.SW.OPENVINO-TOOLKIT.md) |
| INTEL.SW.OPTIMUM-CLI | Optimum-CLI | IN_ARBEIT (Version: DATENLÜCKE) | [INTEL.SW.OPTIMUM-CLI.md](./INTEL.SW.OPTIMUM-CLI.md) |
| INTEL.SW.LLAMA-CPP | llama.cpp (Vulkan/SYCL-Alternative) | IN_ARBEIT (keine eigenen Messwerte: DATENLÜCKE) | [INTEL.SW.LLAMA-CPP.md](./INTEL.SW.LLAMA-CPP.md) |
| INTEL.SW.LLM-MODELLE-INT4 | INT4-LLM-Modelle (OpenVINO-IR) | VERIFIZIERT (CPU-Route; GPU/VF: offen) | [INTEL.SW.LLM-MODELLE-INT4.md](./INTEL.SW.LLM-MODELLE-INT4.md) |
| INTEL.SW.OPENVINO-OEKOSYSTEM | OpenVINO-Ökosystem: Repos und Integrationen | VERIFIZIERT (Snapshot 25.11.2026) | [INTEL.SW.OPENVINO-OEKOSYSTEM.md](./INTEL.SW.OPENVINO-OEKOSYSTEM.md) |
| INTEL.GPU.ARC-PRO-B60 | Intel Arc Pro B60 | IN_ARBEIT (Betrieb offen; Messwerte: DATENLÜCKE) | [INTEL.GPU.ARC-PRO-B60.md](./INTEL.GPU.ARC-PRO-B60.md) |
| INTEL.CPU.CORE-ULTRA-270K-PLUS | Core Ultra 7 270K Plus (Host) | IN_ARBEIT (iGPU-Einzelheiten: DATENLÜCKE) | [INTEL.CPU.CORE-ULTRA-270K-PLUS.md](./INTEL.CPU.CORE-ULTRA-270K-PLUS.md) |
| INTEL.VIRT.SR-IOV | SR-IOV/VF auf Intel Arc | IN_ARBEIT (Umsetzung offen: DATENLÜCKE) | [INTEL.VIRT.SR-IOV.md](./INTEL.VIRT.SR-IOV.md) |
| INTEL.VIRT.PROXMOX-VE | Proxmox VE 9.2 (Rack-Host) | VERIFIZIERT | [INTEL.VIRT.PROXMOX-VE.md](./INTEL.VIRT.PROXMOX-VE.md) |
| INTEL.SW.PODMAN-QUADLET | Podman/Quadlet-Betrieb | VERIFIZIERT (nach Reboot 02.11.2026) | [INTEL.SW.PODMAN-QUADLET.md](./INTEL.SW.PODMAN-QUADLET.md) |
| INTEL.SW.COMPUTE-RUNTIME | compute-runtime / Level Zero | DATENLÜCKE (Versionen unprotokolliert) | [INTEL.SW.COMPUTE-RUNTIME.md](./INTEL.SW.COMPUTE-RUNTIME.md) |
| INTEL.AV.QUICKSYNC | QuickSync / QSV (M2-Beginn) | DATENLÜCKE | [INTEL.AV.QUICKSYNC.md](./INTEL.AV.QUICKSYNC.md) |
| INTEL.AV.ONEVPL | oneVPL (M2-Beginn) | DATENLÜCKE | [INTEL.AV.ONEVPL.md](./INTEL.AV.ONEVPL.md) |
| INTEL.AV.MEDIA-DRIVER | Intel Media Driver (M2-Beginn) | DATENLÜCKE | [INTEL.AV.MEDIA-DRIVER.md](./INTEL.AV.MEDIA-DRIVER.md) |
| INTEL.BOARD.MATX-1851-MARKT | Mainboard-Markt mATX Sockel 1851 | IN_ARBEIT (Marktsnapshot 26.11.2026; B2B-Daten offen: DATENLÜCKE) | [INTEL.BOARD.MATX-1851-MARKT.md](./INTEL.BOARD.MATX-1851-MARKT.md) |
| INTEL.PCH.SERIES-800 | 800er-Chipsatzfamilie (VT-d, vPro, ECC, ACS) | IN_ARBEIT (Lage belegt 26.11.2026; ACS-Einzelprüfung offen) | [INTEL.PCH.SERIES-800.md](./INTEL.PCH.SERIES-800.md) |
| INTEL.NETZ.ETHERNET-NICS | Intel Ethernet Controller-Linie (SR-IOV) | IN_ARBEIT (Linie und VF-Zahlen belegt 02.12.2026; E610/XXV710/E830-VF-Zahlen offen) | [INTEL.NETZ.ETHERNET-NICS.md](./INTEL.NETZ.ETHERNET-NICS.md) |

Kantenziele ohne eigene Knotendatei (M1/M2 fortlaufend): INTEL.VIRT.PROXMOX-VE ist angelegt; in der Netz-Sektion ist seit 02.12.2026 der Server-NIC-Teil (E810 und Linie) als Knoten INTEL.NETZ.ETHERNET-NICS angelegt, offen bleiben I225/I226 (Onboard 2,5G), VMD/RST-Speicher, Thunderbolt/USB4; die früher offene AMT/vPro-Management-Lage ist seit 26.11.2026 im Knoten INTEL.PCH.SERIES-800 abgelegt; als Kantenziele bleiben INTEL.GPU.ARC-PRO-B60 und INTEL.VIRT.SR-IOV vermerkt (beide seit 25.11.2026 als Knoten vorhanden). Drittanbieter-Kanten: Open WebUI, Hugging Face, LangChain/LlamaIndex (Ökosystem-Knoten).
