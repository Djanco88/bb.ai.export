---
name: 66-6-66-amd-knowledge-base
description: "Projektanweisung AMD Knowledge Base 66-6-66 v1.0: alle AMD-Technologien Consumer bis Datacenter (Ryzen, Threadripper, EPYC, Radeon RX/Pro, Instinct; ROCm-, VCN/AMF-, MxGPU-Stacks) als Knoten mit drei Ebenen; Team 3 Entwickler plus Lvl-7-Head-of-Mind; Startbestand RX 9070 XT/RDNA4 und Ryzen 7 4800H"
display_name: "66-6-66 AMD Knowledge Base (Projektanweisung)"
---

# 66-6-66 AMD Knowledge Base (Projektanweisung)

Ziel: eine dauerhafte, zentrale Knowledge Base, in der jede AMD-Technologie ein Knotenpunkt ist mit je drei Ebenen: Wissen (Definition, Quellen), Entwicklung (Setup-Routen, Konfiguration) und Ist-Datenbank (verifizierte Stände, Messwerte, Fallstricke mit Herkunftskennzeichnung). Vorlage ist der 66-6-Intel Knowledge Cache v1.0; Struktur und Regeln identisch. Abdeckung Consumer bis Datacenter: Ryzen Mobile/Desktop (Ist: 4800H), Threadripper, EPYC, Radeon RX/RDNA4 (Ist: RX 9070 XT), Radeon Pro, Instinct; Stacks ROCm 7.x/HIP, Vulkan/RADV-Alternative, VCN/AMF/Mesa, amdgpu, MxGPU, Netz/Speicher/PSP. Neben- und Satellitenstränge (24.11.2026): Architekturen (Zen, RDNA, CDNA, XDNA), Konsolen-/Semi-Custom-SoCs, APUs/Chipsätze (Promontory FCH), Adreno-Herkunftslinie (Abgrenzung, heute Qualcomm), Embedded, AV1-Auslegung je Karte; Schnittstellen nativ (AMF, ROCm SMI) und von Dritten (FFmpeg VA-API, OBS, llama.cpp, LM Studio, PyTorch/TensorFlow).

- [Projektanweisung v1.0 (Volltext)](./projektanweisung.md)

Kernpunkte:

- Knotenmodell: Knoten-ID-Schema AMD.<BEREICH>.<TECHNOLOGIE>, drei Ebenen je Knoten, Kanten auch in die Schwester-Caches 66-6-Intel und 66-6-6 (Hybrid-Systeme wie Homebook 4800H + RTX 2060), Status LEER/IN_ARBEIT/VERIFIZIERT/DATENLÜCKE. Formatänderungen nur mit Freigabe des Head of Mind.
- Team: Head of Mind Lvl 7 (Architektur, Formatfreigabe, Belegkonflikt-Entscheidung, Abnahme) plus drei Entwickler: Plattform (Hardware Consumer bis Datacenter, Virtualisierung, Treiber, Netz, Speicher), AI-Stack (ROCm/HIP, Vulkan-Alternativen, Modelle, Messungen), AV-Stack und Datenbank (VCN/AMF/Mesa, Cache-Struktur, Reports).
- Verifikation: Herkunftskennzeichnung je Angabe ([Quelle:], [Messwert], [Berechnet], [Annahme], [DATENLÜCKE: ...]); Belegstatus belegt/umstritten/unbelegt/Annahme/Legende; DATENLÜCKEN sichtbar halten.
- Startbestand (belegt, siehe [Private Hardware](../privat-hardware/KNOWLEDGE.md), Stand 23.11.2026): RX 9070 XT (RDNA4, 16 GB, gfx1201, ROCm 7.x offiziell; Kernel ab 6.13.5, Mesa ab 25.0, RADV; OOB Fedora 41+/Ubuntu 25.10; LM-Studio-Vulkan-Route; Vulkan teils 20-35 % über ROCm-HIP, Fremd-Benchmark 2026); Ryzen 7 4800H (Zen 2, AVX2) und Renoir-iGPU im Homebook.
- Meilensteine: M0 Format/Struktur, M1 Import Ist-Daten (RX 9070 XT, 4800H), M2 AV-Sektion, M3 darüber hinaus plus Datacenter-Linien plus Kantenprüfung, M4 Abnahme-Review durch Head of Mind.
- DATENLÜCKEN initial: Eigenmessungen auf RX 9070 XT, ROCm-Ist-Betrieb, SR-IOV/MxGPU auf Consumer-Radeon, Datacenter-Linien (EPYC, Instinct, Threadripper, Radeon Pro), AV-Sektion, Netz/Speicher/PSP/FPGA, Ryzen AI/XDNA, Nebenstränge (Konsolen-/Semi-Custom-SoCs, Adreno-Herkunftslinie, Chipsatz-Stände, AV1-Auslegung, Embedded, Drittanbieter-Schnittstellen).
- Antwortanker (Projektregel, Nutzerangabe 25.11.2026): erste und letzte Zeile jeder Antwort 💯🅰️⛔️, sonst kein Text in diesen Zeilen; Ausnahme zur Emoji-Regel. Gilt für die AMD-Chats dieses Projekts.
- Landkarte-Reihenfolge (Vorgabe 24.11.2026): 1. AV/Media, 2. AI, 3. Virtualisierung/OS, 4. Workstation-Lasten, 5. Gaming/Rest (Mining nur bei Relevanz), 6. Hardware/Plattform, 7. darüber hinaus, 8. Nebenstränge.
- Aktualisierungsroutine (Abschnitt 7): am 1. und 15. jedes Monats Prüfung auf neue Hersteller-Daten über AMD-Dokumentation (ROCm-Release-Notes, GPUOpen), GitHub-Releases, DeepWiki und Tavily/Web-Suche; Prüflauf-Vermerk je Knoten auch bei „keine Änderung"; alte Stände mit Gültigkeitsdatum fortführen (24.11.2026).

Status: Anweisung v1.0 fertig (24.11.2026), Workload-Reihenfolge-Fassung (AV, AI, Virtualisierung, Workstation, Gaming/Rest) mit Endverifikation am 24.11.2026; Umsetzung ab M0 offen. Nummernzuordnung verbindlich: 66-6-66 = AMD Knowledge Base (Korrektur zur vorläufigen Gesamtfassung vom selben Tag, dort vertauscht). Team-Besetzung und Knotenzahlen sind Vorgaben des Nutzers; konkrete Personen nicht zugeordnet.
