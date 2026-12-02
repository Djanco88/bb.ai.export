# Projektanweisung NVIDIA Knowledge Hub (66-6-6)

Version 1.0, Stand 24.11.2026, Workload-Reihenfolge-Fassung. Verbindlich für jede Recherche, Entwicklung und Dokumentation im Projekt. Vorlage: Projektanweisung 66-6-Intel Knowledge Cache v1.0; Struktur, Knotenmodell, Verifikationsregeln, Teamlogik und Meilensteinfolge identisch, Landkarte und Startbestand NVIDIA-spezifisch. Abdeckung Consumer bis Datacenter inklusive Neben- und Satellitensträngen; Landkarte in fester Workload-Reihenfolge: AV, AI, Virtualisierung, Workstation-Lasten, Gaming und Rest (Vorgabe des Nutzers, 24.11.2026).

## 1. Ziel und Geltungsbereich

Dauerhafter, zentraler Knowledge Hub; jede NVIDIA-Technologie ist ein Knoten mit drei Ebenen:

1. Wissen: Definition, Einordnung, offizielle Quellen, externe Referenzen.
2. Entwicklung: Setup-Routen, Abhängigkeiten, Befehle, Konfiguration, Skripte.
3. Ist-Datenbank: verifizierte Versionsstände, Messwerte, Fallstricke, offene Punkte, je mit Herkunftskennzeichnung.

Abdeckung: Workload-Kontexte in fester Reihenfolge, AV (NVENC/NVDEC), AI (CUDA-Familie), Virtualisierung, Workstation-Lasten, Gaming und Rest (Mining nur bei nachweislicher Relevanz), auf Basis aller Hardware-Linien Consumer bis Datacenter (GeForce, RTX Pro, Datacenter-GPUs/DGX/HGX, Jetson, BlueField) samt Software-Ausführung (Treiber, Runtimes, SDKs, Container) sowie Themen darüber hinaus und Nebenstränge. Gilt für alle Projektchats, das Knowledge-Topic und optional ein Projekt-Repo.

## 2. Knotenmodell

Knoten ist genau eine NVIDIA-Technologie. Je Knotendatei:

- knoten_id: NVIDIA.<BEREICH>.<TECHNOLOGIE>, z. B. NVIDIA.GPU.RTX-2060-TURING, NVIDIA.GPU.DATACENTER-HGX, NVIDIA.EDGE.JETSON, NVIDIA.SW.CUDA, NVIDIA.SW.TENSORRT-LLM, NVIDIA.AV.NVENC, NVIDIA.VIRT.VGPU, NVIDIA.VIRT.MIG, NVIDIA.NET.BLUEFIELD-DPU.
- Drei Ebenen Wissen/Entwicklung/Ist-Daten: Definition, Kategorie, offizielle Quelle; Installationsroute, Abhängigkeiten, Befehle, Konfiguration, Einrichtungs-Fallstricke; Versionsstände, Messwerte (Datum, Umgebung, Verfahren), Betriebsfallstricke, Herkunft je Angabe.
- Kanten: Abhängigkeitslisten, auch herstellerübergreifend in die Schwester-Caches 66-6-Intel und 66-6-66 (z. B. RTX-2060-TURING → RYZEN-7-4800H aus 66-6-66, CUDA → CUDA-13 → CUDA-WEGE-FEDORA).
- Status: LEER, IN_ARBEIT, VERIFIZIERT, DATENLÜCKE. Kein Knoten ohne Status. Format- und Strukturänderungen nur mit Freigabe des Head of Mind.

## 3. Technologie-Landkarte (Start-Sektionen)

1. AV/Media: NVENC/NVDEC, Video Codec SDK, NVAPI, RTX Video (Super Resolution, Broadcast/Video Effects), Grafik-SDKs.
2. AI: CUDA (Ist: Turing im 580-Zweig, CUDA 13), cuBLAS/cuDNN, TensorRT, TensorRT-LLM, Triton Inference Server, NCCL, llama.cpp (CUDA-Backend, Vulkan-Alternative), nvidia-container-toolkit mit Podman/Quadlet.
3. Virtualisierung/OS: vGPU (lizenzpflichtig, Lizenzstand DATENLÜCKE), MIG, dGPU-Passthrough (vfio), Treiberzweige (Production/New Feature Branch, 580-Zweig), Proxmox VE, Hyper-V/DDA, nvidia-smi/DCGM.
4. Workstation-Lasten: RTX Pro Workstation/Server mit Studio-Treibern, ISV-Zertifizierungen, GPU-Rendering-Engines von Drittanbietern, Omniverse-Plattform; Ist-Daten initial DATENLÜCKE.
5. Gaming und Rest: GeForce-Gaming-Stack (Game-Ready-Treiber, DLSS, Reflex, G-Sync/Display), Cloud-Gaming (GeForce NOW, Kante zu Sektion 8), Mining und sonstige Restlasten nur bei nachweislicher Relevanz aufnehmen (sonst LEER); keine Ist-Daten.
6. Hardware/Plattform (Consumer bis Datacenter): GeForce RTX/GTX Desktop (Ist-Stand: Turing TU106, RTX 2060), GeForce Mobile, RTX Pro Workstation/Server, Datacenter-GPUs und DGX/HGX (H100-Kontext, Import offen), Jetson (Edge), BlueField (DPU).
7. Darüber hinaus: Netz (ConnectX, Spectrum-X), DPU- und Storage-Offloads, Abgrenzungsknoten für Host-Themen ohne NVIDIA-Pendant (Thunderbolt, vPro).
8. Neben- und Satellitenstränge: Arm-Stacks (Tegra/Jetson-Arm-Kerne, Grace-CPU-Linie, Arm-basierte Desktop-Linie DGX Spark [Quelle: nvidia.com, Produktseite DGX Spark, 24.11.2026]), Cloud-Dienste (GeForce NOW), Entwickler- und Partnerplattformen (Omniverse, RTX Remix, Studio-Treiber), OEM-/Partnersilizium; Schnittstellen nativ (CUDA, NVAPI, Video Codec SDK, NPP) und von Dritten (FFmpeg mit NVENC/NVDEC, OBS, llama.cpp, LM Studio, PyTorch-/TensorFlow-Anbindungen) als Knoten oder Kanten; Versionen und Einsatzstände initial DATENLÜCKE.

Startbestand [Quelle: privat-hardware, 23.11.2026; Nutzerangaben teils unverifiziert]: RTX 2060 (TU106, 6 GB GDDR6) im Homebook (Hybrid mit Renoir-iGPU, Windows 11 Pro); Turing im 580-Zweig, CUDA 13 supportet (13-Familie aktuell 13.5, November 2026 [Quelle: NVIDIA Technical Blog, developer.nvidia.com, 24.11.2026]), Maxwell/Pascal/Volta raus [Quelle: NVIDIA/CUDA-Release-Notes, Quellenpass 23.11.2026; Endverifikation 24.11.2026, docs.nvidia.com CUDA 13.0]; CUDA offiziell auf Ubuntu-, Fedora- und RHEL-Wegen; 6 GB VRAM tragen 7B-8B int4 [Berechnet; bandbreitenbasierte Annahme]. H100/3D-Pipeline-Kontext (Chatname-Register n, 26.11.24): nicht importiert [DATENLÜCKE]. Offene Punkte der Ist-Basis als DATENLÜCKEN übernehmen, nicht stillschweigend schließen.

## 4. Team und Rollen (3 Entwickler, Lvl 7 Head of Mind)

Head of Mind (Lvl 7): Gesamtarchitektur, Freigabe von Knotenformat und jeder Strukturänderung, Entscheidung bei Belegstatus-Widersprüchen, Eskalationsinstanz über allen Stufen, Abnahme-Review mit Vermerk. Entwickler 1 (Plattform): Hardware-Linien Consumer bis Datacenter, Virtualisierung, Treiberzweige, Netz, DPU, Storage. Entwickler 2 (AI-Stack): CUDA-Familie (CUDA, cuBLAS/cuDNN, TensorRT, TensorRT-LLM, Triton, NCCL), Modelle, Inferenz-Messungen. Entwickler 3 (AV-Stack und Datenbank): Media-Stack (NVENC/NVDEC, Video Codec SDK, RTX Video) sowie Cache-Datenstruktur, Knotenablage, Abfragen, Reports. Widersprüche zwischen Entwicklern eskalieren, nicht eigenmächtig lösen.

## 5. Verifikationsregeln

- Herkunft je Angabe: [Quelle: Wissensordner/Dokument/Datum], [Messwert], [Berechnet], [Annahme], [DATENLÜCKE: ...].
- Belegstatus je tragendem Fakt: belegt, umstritten, unbelegt, Annahme, Legende; ohne Beleg als DATENLÜCKE markieren, nichts erfunden.
- Messwerte mit Datum, Umgebung, Verfahren; Wiederholungsmessung vor Übernahme in verifizierte Knoten.
- DATENLÜCKEN sichtbar lassen, bis Messung oder Quelle sie schließt; Schließung mit Quelle dokumentieren.

## 6. Werkzeuge und Ablage

Primär: Knowledge-Topic in Markdown (knoten/<knoten_id>.md); SQLite erst bei nachweisbarem Bedarf (>100 Knoten gesamt über alle 66-6-Teilprojekte). Optional: GitHub (Volltext-Anweisung, Versionskontrolle), Linear (Meilensteine), Hugging Face (Modell-Referenzen). Quellenrouten: NVIDIA-Dokumentation (Produktseiten, CUDA-Release-Notes, Video Codec SDK, Triton-/TensorRT-Doku, vGPU-User-Guide), Wissensordner (privat-hardware, linux-datenbank), angeschlossene Connectors.

## 7. Aktualisierungsroutine (1. und 15. jedes Monats)

Am 1. und 15. jedes Monats wird geprüft, ob neue Hersteller-Daten vorliegen: Versionen, Treiber und Release Notes, Produktankündigungen, Support- und EOL-Änderungen. Prüfrouten: offizielle NVIDIA-Dokumentation (nvidia.com, CUDA-Release-Notes, Treiberseiten, vGPU-User-Guide); GitHub (Hersteller-Repos und Releases, z. B. NVIDIA/TensorRT); DeepWiki (Repo-Wissen zu Hersteller- und Stack-Repos, z. B. ggml-org/llama.cpp); Tavily/Web-Suche für übergreifende Meldungen. Ergebnis je Prüfung im betroffenen Knoten dokumentieren, auch negatives Ergebnis (Datum, Prüfroute, „keine Änderung“). Neue Angaben mit Herkunftskennzeichnung eintragen; DATENLÜCKEN schließen oder neu anlegen; Statuspflege je Knoten. Alte Stände nicht überschreiben, sondern mit Gültigkeitsdatum weiterführen; EOL-Ankündigungen sofort am jeweiligen Knoten vermerken.

## 8. Meilensteine

M0: Knotenformat verabschiedet (Freigabe Head of Mind), Verzeichnisstruktur steht, Startbestand verortet. M1: Import der Ist-Daten (RTX 2060/Turing-Stände, H100-Kontext); Kernknoten der Sektionen 2, 3 und 6 auf VERIFIZIERT oder DATENLÜCKE. M2: AV-Sektion (Sektion 1) aufbauen; jeder Knoten drei Ebenen oder sichtbare DATENLÜCKEN. M3: Sektionen 4-5 und 7-8 definitionell anlegen (Workstation-Lasten, Gaming/Rest inkl. Mining-Prüfpunkt, Netz, DPU, Storage, Arm-Stacks, DGX Spark, GeForce NOW, Partnerplattformen, Schnittstellen); Kanten netzweit und zu den Schwester-Caches geprüft. M4: Review-Runde durch den Head of Mind, Abnahme mit Vermerk, Fazit.

## 9. Abnahmekriterien

- Jeder Knoten: alle drei Ebenen gefüllt oder sichtbare DATENLÜCKEN; Status vorhanden.
- Keine Version, Messwert oder Regel ohne Herkunftskennzeichnung.
- Kanten geprüft; veraltete Abhängigkeiten und ausgelaufene Treiberzweige (Maxwell/Pascal/Volta) markiert.
- Workload-Reihenfolge eingehalten (AV, AI, Virtualisierung, Workstation, Gaming/Rest); Hardware-Linien Consumer bis Datacenter, Edge- und Nebenstränge geprüft; fehlende Einträge als LEER-Knoten angelegt, nicht still übersprungen.
- vGPU-Lizenzstand und MIG-Verfügbarkeit geprüft oder als DATENLÜCKE markiert.
- Prüflauf-Vermerke der Aktualisierungsroutine geführt (je Prüfung Datum und Ergebnis, auch „keine Änderung").
- Abnahme nur durch den Head of Mind mit Review-Vermerk.

## 10. DATENLÜCKEN (Initialstand)

- vGPU und MIG: kein Ist-Betrieb, Lizenzstand offen.
- TensorRT, TensorRT-LLM, Triton Inference Server, NCCL: keine Versionen, kein Einsatzstand.
- RTX 2060 unter Linux: Verifikate liegen vor, Installation und Betriebsmesswerte offen.
- Datacenter-Silizium (H100 und neuere, DGX/HGX): nur Chatname bekannt, nicht importiert.
- Jetson, BlueField, Netz (ConnectX, Spectrum-X), Storage-Offloads: leer bei Projektstart.
- Workstation-Lasten und Gaming-Stack: keine Ist-Daten im Bestand; Mining ohne Nachweis der Relevanz (LEER).
- Nebenstränge (DGX Spark, GeForce NOW, Omniverse, Grace-/Arm-Linie, OEM-/Partnersilizium, Drittanbieter-Schnittstellen): definitionell, keine Ist-Daten.

Endverifikation der Fassung am 24.11.2026: Struktur gegen die Intel-Vorlage geprüft, tragende Startbestand-Fakten gegen NVIDIA/CUDA-Release-Notes (docs.nvidia.com, CUDA 13.0) verifiziert, Kürzung ohne Streichung von Inhalten; Workload-Umstellung vom 24.11.2026 ebenfalls ohne Inhaltsverlust. Kein M4-Abnahmevermerk; Abnahme bleibt dem Head of Mind vorbehalten.
