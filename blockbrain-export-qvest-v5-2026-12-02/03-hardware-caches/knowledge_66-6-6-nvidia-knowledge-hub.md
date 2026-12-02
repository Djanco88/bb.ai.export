---
name: 66-6-6-nvidia-knowledge-hub
description: "Projektanweisung NVIDIA Knowledge Hub 66-6-6 v1.0: alle NVIDIA-Technologien Consumer bis Datacenter (GeForce, RTX Pro, DGX/HGX, Jetson, BlueField; CUDA-, TensorRT-, NVENC-, vGPU-Stacks) als Knoten mit drei Ebenen; Team 3 Entwickler plus Lvl-7-Head-of-Mind; Startbestand RTX 2060/Turing"
display_name: "66-6-6 NVIDIA Knowledge Hub (Projektanweisung)"
---

# 66-6-6 NVIDIA Knowledge Hub (Projektanweisung)

Ziel: ein dauerhafter Hub, in dem jede NVIDIA-Technologie ein Knotenpunkt ist mit je drei Ebenen: Wissen (Definition, Quellen), Entwicklung (Setup-Routen, Konfiguration) und Ist-Datenbank (verifizierte Stände, Messwerte, Fallstricke mit Herkunftskennzeichnung). Vorlage ist der 66-6-Intel Knowledge Cache v1.0; Struktur und Regeln identisch. Abdeckung Consumer bis Datacenter: GeForce (Ist-Stand RTX 2060/Turing), RTX Pro, DGX/HGX, Jetson, BlueField; Stacks CUDA 13/TensorRT/Triton, NVENC/NVDEC, vGPU/MIG, Treiberzweige, ConnectX. Neben- und Satellitenstränge (24.11.2026): Arm-Stacks (Grace, DGX Spark), Cloud (GeForce NOW), Omniverse/RTX Remix/Studio-Treiber, OEM-/Partnersilizium; Schnittstellen nativ (CUDA, NVAPI, Video Codec SDK, NPP) und von Dritten (FFmpeg NVENC/NVDEC, OBS, llama.cpp, LM Studio, PyTorch/TensorFlow).

- [Projektanweisung v1.0 (Volltext)](./projektanweisung.md)

Kernpunkte:

- Knotenmodell: Knoten-ID-Schema NVIDIA.<BEREICH>.<TECHNOLOGIE>, drei Ebenen je Knoten, Kanten auch in die Schwester-Caches 66-6-Intel und 66-6-66, Status LEER/IN_ARBEIT/VERIFIZIERT/DATENLÜCKE. Formatänderungen nur mit Freigabe des Head of Mind.
- Team: Head of Mind Lvl 7 (Architektur, Formatfreigabe, Belegkonflikt-Entscheidung, Abnahme) plus drei Entwickler: Plattform (Hardware Consumer bis Datacenter, Virtualisierung, Treiber, Netz, DPU), AI-Stack (CUDA-Familie, Modelle, Messungen), AV-Stack und Datenbank (NVENC/NVDEC, Cache-Struktur, Reports).
- Verifikation: Herkunftskennzeichnung je Angabe ([Quelle:], [Messwert], [Berechnet], [Annahme], [DATENLÜCKE: ...]); Belegstatus belegt/umstritten/unbelegt/Annahme/Legende; DATENLÜCKEN sichtbar halten.
- Startbestand (belegt, siehe [Private Hardware](../privat-hardware/KNOWLEDGE.md), Stand 23.11.2026): GeForce RTX 2060 (TU106, 6 GB) im Homebook (Hybrid mit Renoir-iGPU, Windows 11 Pro); Turing im 580-Zweig, CUDA 13 supportet, Maxwell/Pascal/Volta raus; CUDA offiziell auf Ubuntu-, Fedora- und RHEL-Wegen; 7B-8B int4 im VRAM (bandbreitenbasierte Annahme).
- Meilensteine: M0 Format/Struktur, M1 Import Ist-Daten (RTX 2060, H100-Kontext), M2 AV-Sektion, M3 darüber hinaus plus Datacenter-/Edge-Linien plus Kantenprüfung, M4 Abnahme-Review durch Head of Mind.
- DATENLÜCKEN initial: vGPU-/MIG-Ist-Betrieb und Lizenzstand, TensorRT/Triton-Versionen, RTX-2060-Linux-Installation und Messwerte, H100-Import (Chat n), Jetson/BlueField, Netz, AV-Sektion, Nebenstränge (DGX Spark, GeForce NOW, Omniverse, Grace-/Arm-Linie, OEM-/Partnersilizium, Drittanbieter-Schnittstellen).
- Antwortanker (Projektregel, Nutzerangabe 25.11.2026): erste und letzte Zeile jeder Antwort ♻️✅💚, sonst kein Text in diesen Zeilen; Ausnahme zur Emoji-Regel. Gilt für die NVIDIA-Chats dieses Projekts.
- Landkarte-Reihenfolge (Vorgabe 24.11.2026): 1. AV/Media, 2. AI, 3. Virtualisierung/OS, 4. Workstation-Lasten, 5. Gaming/Rest (Mining nur bei Relevanz), 6. Hardware/Plattform, 7. darüber hinaus, 8. Nebenstränge.
- Aktualisierungsroutine (Abschnitt 7): am 1. und 15. jedes Monats Prüfung auf neue Hersteller-Daten über NVIDIA-Dokumentation, GitHub-Releases, DeepWiki und Tavily/Web-Suche; Prüflauf-Vermerk je Knoten auch bei „keine Änderung"; alte Stände mit Gültigkeitsdatum fortführen (24.11.2026).

Status: Anweisung v1.0 fertig (24.11.2026), Workload-Reihenfolge-Fassung (AV, AI, Virtualisierung, Workstation, Gaming/Rest) mit Endverifikation am 24.11.2026; Umsetzung ab M0 offen. Nummernzuordnung verbindlich: 66-6-6 = NVIDIA Knowledge Hub (Korrektur zur vorläufigen Gesamtfassung vom selben Tag, dort vertauscht).
