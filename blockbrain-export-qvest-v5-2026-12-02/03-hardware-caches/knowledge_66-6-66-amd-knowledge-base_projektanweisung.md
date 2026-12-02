# Projektanweisung AMD Knowledge Base (66-6-66)

Version 1.0, Stand 24.11.2026, Workload-Reihenfolge-Fassung. Verbindlich für jede Recherche, Entwicklung und Dokumentation im Projekt. Vorlage: Projektanweisung 66-6-Intel Knowledge Cache v1.0; Struktur, Knotenmodell, Verifikationsregeln, Teamlogik und Meilensteinfolge identisch, Landkarte und Startbestand AMD-spezifisch. Abdeckung Consumer bis Datacenter inklusive Neben- und Satellitensträngen; Landkarte in fester Workload-Reihenfolge: AV, AI, Virtualisierung, Workstation-Lasten, Gaming und Rest (Vorgabe des Nutzers, 24.11.2026). Nummernzuordnung verbindlich: 66-6-6 = NVIDIA Knowledge Hub, 66-6-66 = AMD Knowledge Base (Korrektur zur vorläufigen Gesamtfassung vom selben Tag, dort vertauscht).

## 1. Ziel und Geltungsbereich

Dauerhafte, zentrale Knowledge Base; jede AMD-Technologie ist ein Knoten mit drei Ebenen:

1. Wissen: Definition, Einordnung, offizielle Quellen, externe Referenzen.
2. Entwicklung: Setup-Routen, Abhängigkeiten, Befehle, Konfiguration, Skripte.
3. Ist-Datenbank: verifizierte Versionsstände, Messwerte, Fallstricke, offene Punkte, je mit Herkunftskennzeichnung.

Abdeckung: Workload-Kontexte in fester Reihenfolge, AV (VCN, AMF, Mesa), AI (ROCm, Vulkan-Alternative), Virtualisierung, Workstation-Lasten, Gaming und Rest (Mining nur bei nachweislicher Relevanz), auf Basis aller AMD-Hardware-Linien Consumer bis Datacenter (Ryzen Mobile/Desktop, Threadripper, EPYC, Radeon RX, Radeon Pro, Instinct) samt Software-Ausführung (Treiber, Runtimes, SDKs, Container) sowie Themen darüber hinaus und Nebenstränge. Gilt für alle Projektchats, das Knowledge-Topic und optional ein Projekt-Repo.

## 2. Knotenmodell

Knoten ist genau eine AMD-Technologie. Je Knotendatei:

- knoten_id: AMD.<BEREICH>.<TECHNOLOGIE>, z. B. AMD.GPU.RX-9070-XT, AMD.GPU.INSTINCT-MI, AMD.CPU.RYZEN-7-4800H, AMD.CPU.EPYC, AMD.SW.ROCM, AMD.AV.VCN-AMF, AMD.VIRT.MxGPU.
- Drei Ebenen Wissen/Entwicklung/Ist-Daten: Definition, Kategorie, offizielle Quelle; Installationsroute, Abhängigkeiten, Befehle, Konfiguration, Einrichtungs-Fallstricke; Versionsstände, Messwerte (Datum, Umgebung, Verfahren), Betriebsfallstricke, Herkunft je Angabe.
- Kanten: Abhängigkeitslisten, auch herstellerübergreifend in die Schwester-Caches (z. B. RYZEN-7-4800H → RTX-2060-TURING in 66-6-6; RX-9070-XT → RADV → VULKAN-LLM → QUADLET; RX-9070-XT → CORE-I7-12700K für den Host in 66-6-Intel).
- Status: LEER, IN_ARBEIT, VERIFIZIERT, DATENLÜCKE. Kein Knoten ohne Status. Format- und Strukturänderungen nur mit Freigabe des Head of Mind.

## 3. Technologie-Landkarte (Start-Sektionen)

1. AV/Media: VCN (Video Core Next), Mesa (VA-API), RADV (Vulkan), AMD Advanced Media Framework (AMF), Display/Output.
2. AI: ROCm mit HIP, Vulkan-Runtime-Alternative (RADV), llama.cpp (Vulkan/HIP), LM Studio (Vulkan-Runtime), vLLM Radeon-Weg, Ryzen AI Software (XDNA-NPU), Instinct-Stack.
3. Virtualisierung/OS: amdgpu-Kerneltreiber und linux-firmware, Kernel-/Mesa-Mindeststände (Ist RDNA4: Kernel ab 6.13.5, Mesa ab 25.0), GPU-Passthrough (vfio), MxGPU/SR-IOV (Ist-Stand Consumer-Karten offen), Proxmox VE, Hyper-V, Podman/Quadlet.
4. Workstation-Lasten: Radeon Pro Workstation (PRO-Treiberschema, ISV-Zertifizierungen), HIP-/OpenCL-Rendering-Engines von Drittanbietern; Ist-Daten initial DATENLÜCKE.
5. Gaming und Rest: Radeon-Gaming-Stack (Adrenalin-Treiber, FSR, Anti-Lag, FreeSync/Display), Handheld- und Konsolen-Ableger per Kante zur Semi-Custom-Thematik (Sektion 8), Mining und sonstige Restlasten nur bei nachweislicher Relevanz aufnehmen (sonst LEER); keine Ist-Daten.
6. Hardware/Plattform (Consumer bis Datacenter): Ryzen Mobile APU (Renoir, Ist-Stand: 4800H), Ryzen Desktop, Threadripper/Pro, EPYC (Server), Radeon RX (RDNA; Ist-Stand: RX 9070 XT, gfx1201), Radeon Pro (Workstation), Instinct MI (Datacenter/AI).
7. Darüber hinaus: AMD-Netz (XGBe/Pensando/Everest), Speicher (kein VMD-Äquivalent, StoreMI eingestellt, RAID), USB4 (Thunderbolt bei AMD nicht lizenziert, Abgrenzungsknoten), AMD Secure Processor (PSP), Management, FPGA (Xilinx-Linien).
8. Neben- und Satellitenstränge: Chiparchitekturen als eigenständige Knoten (Zen, RDNA, CDNA, XDNA), Konsolen- und Semi-Custom-SoCs (Spielkonsolen, Handhelds), APUs und Chipsätze (Promontory FCH und Nachfolger), Mobil-Chips der Adreno-Herkunftslinie (aus AMD Imageon hervorgegangen, heute Qualcomm [Quelle: Wikipedia, Artikel Imageon und Adreno, 24.11.2026]; Abgrenzungsknoten), Embedded-Linien (Ryzen Embedded), AV1-Kodier- und -Dekodierauslegung je Karte; Schnittstellen nativ (AMF, ROCm SMI, Display-Bibliotheken) und von Dritten (FFmpeg VA-API, OBS, llama.cpp, LM Studio, PyTorch-/TensorFlow-Anbindungen) als Knoten oder Kanten; Versionen und Ist-Stände initial DATENLÜCKE.

Startbestand [Quelle: privat-hardware, 23.11.2026; Nutzerangaben teils unverifiziert]: RX 9070 XT (RDNA4, 16 GB VRAM) im Gaming-PC eines Freundes (Intel i7-12700K als Host, Kante zu 66-6-Intel, 64 GB RAM); ROCm 7.x nennt die Karte offiziell als gfx1201 [Endverifikation 24.11.2026: amd.com, ROCm-7.2-Release-Notes „ROCm on Radeon and Ryzen for Linux"; ROCm 7.14-Systemvoraussetzungen]. RDNA4-Linux-Stände: Kernel ab 6.13.5, Mesa ab 25.0, RADV als Referenz-Vulkan-Treiber; OOB-Stände laut AMD auf Fedora 41+ und Ubuntu 25.10. KI-Route: LM Studio mit Vulkan-Runtime; Vulkan über RADV liegt bei LLM-Inferenz teils 20-35 Prozent über ROCm-HIP [Quelle: Fremd-Benchmark 2026, keine Eigenmessung]. 64 GB RAM tragen 12B-32B int4 [Berechnet; bandbreitenbasierte Annahme]. Ryzen 7 4800H (Zen 2, AVX2, x86-64-v3) und Renoir-iGPU im Homebook. Offene Punkte der Ist-Basen als DATENLÜCKEN übernehmen, nicht stillschweigend schließen.

## 4. Team und Rollen (3 Entwickler, Lvl 7 Head of Mind)

Head of Mind (Lvl 7): Gesamtarchitektur, Freigabe von Knotenformat und jeder Strukturänderung, Entscheidung bei Belegstatus-Widersprüchen, Eskalationsinstanz über allen Stufen, Abnahme-Review mit Vermerk. Entwickler 1 (Plattform): Hardware-Linien Consumer bis Datacenter, Virtualisierung, Treiber (amdgpu, linux-firmware), Netz, Speicher. Entwickler 2 (AI-Stack): ROCm/HIP, Vulkan-Alternativrouten, Instinct-Stack, Modelle, Inferenz-Messungen. Entwickler 3 (AV-Stack und Datenbank): Media-Stack (VCN, AMF, Mesa VA-API) sowie Cache-Datenstruktur, Knotenablage, Abfragen, Reports. Widersprüche zwischen Entwicklern eskalieren, nicht eigenmächtig lösen.

## 5. Verifikationsregeln

- Herkunft je Angabe: [Quelle: Wissensordner/Dokument/Datum], [Messwert], [Berechnet], [Annahme], [DATENLÜCKE: ...].
- Belegstatus je tragendem Fakt: belegt, umstritten, unbelegt, Annahme, Legende; ohne Beleg als DATENLÜCKE markieren, nichts erfunden.
- Messwerte mit Datum, Umgebung, Verfahren; Wiederholungsmessung vor Übernahme in verifizierte Knoten.
- DATENLÜCKEN sichtbar lassen, bis Messung oder Quelle sie schließt; Schließung mit Quelle dokumentieren.

## 6. Werkzeuge und Ablage

Primär: Knowledge-Topic in Markdown (knoten/<knoten_id>.md); SQLite erst bei nachweisbarem Bedarf (>100 Knoten gesamt über alle 66-6-Teilprojekte). Optional: GitHub (Volltext-Anweisung, Versionskontrolle), Linear (Meilensteine), Hugging Face (Modell-Referenzen). Quellenrouten: AMD-Dokumentation (Produktseiten, ROCm-Dokumentation, GPUOpen, Linux-Treiberseiten), Wissensordner (privat-hardware, linux-datenbank), angeschlossene Connectors.

## 7. Aktualisierungsroutine (1. und 15. jedes Monats)

Am 1. und 15. jedes Monats wird geprüft, ob neue Hersteller-Daten vorliegen: Versionen, Treiber und Release Notes, Produktankündigungen, Support- und EOL-Änderungen. Prüfrouten: offizielle AMD-Dokumentation (amd.com, ROCm-Dokumentation und Release Notes, GPUOpen, Linux-Treiberseiten); GitHub (Hersteller-Repos und Releases, z. B. ROCm-Releases); DeepWiki (Repo-Wissen zu Hersteller- und Stack-Repos, z. B. ggml-org/llama.cpp für Backend-Routen); Tavily/Web-Suche für übergreifende Meldungen. Ergebnis je Prüfung im betroffenen Knoten dokumentieren, auch negatives Ergebnis (Datum, Prüfroute, „keine Änderung“). Neue Angaben mit Herkunftskennzeichnung eintragen; DATENLÜCKEN schließen oder neu anlegen; Statuspflege je Knoten. Alte Stände nicht überschreiben, sondern mit Gültigkeitsdatum weiterführen; EOL-Ankündigungen sofort am jeweiligen Knoten vermerken.

## 8. Meilensteine

M0: Knotenformat verabschiedet (Freigabe Head of Mind), Verzeichnisstruktur steht, Startbestand verortet. M1: Import der Ist-Daten in Knotenform (RX 9070 XT mit RDNA4-Stack, Ryzen 7 4800H-Plattform); Kernknoten der Sektionen 2, 3 und 6 auf VERIFIZIERT oder DATENLÜCKE. M2: AV-Sektion (Sektion 1) aufbauen (VCN, AMF, Mesa VA-API, Display); jeder Knoten drei Ebenen oder sichtbare DATENLÜCKEN. M3: Sektionen 4-5 und 7-8 definitionell anlegen (Workstation-Lasten, Gaming/Rest inkl. Mining-Prüfpunkt, Netz, Speicher, PSP, EPYC, Instinct, Threadripper, Architekturen, Konsolen-/Semi-Custom-SoCs, APUs/Chipsätze, Adreno-Abgrenzung, AV1, Embedded, Schnittstellen); Kanten netzweit und zu den Schwester-Caches geprüft. M4: Review-Runde durch den Head of Mind, Abnahme mit Vermerk, Fazit.

## 9. Abnahmekriterien

- Jeder Knoten: alle drei Ebenen gefüllt oder sichtbare DATENLÜCKEN; Status vorhanden.
- Keine Version, Messwert oder Regel ohne Herkunftskennzeichnung.
- Kanten geprüft; veraltete Abhängigkeiten und eingestellte Produkte (StoreMI) markiert.
- Workload-Reihenfolge eingehalten (AV, AI, Virtualisierung, Workstation, Gaming/Rest); Hardware-Linien Consumer bis Datacenter und Nebenstränge geprüft; fehlende Einträge als LEER-Knoten angelegt, nicht still übersprungen.
- MxGPU/SR-IOV-Verfügbarkeit je Karte geprüft oder als DATENLÜCKE markiert.
- Prüflauf-Vermerke der Aktualisierungsroutine geführt (je Prüfung Datum und Ergebnis, auch „keine Änderung").
- Abnahme nur durch den Head of Mind mit Review-Vermerk.

## 10. DATENLÜCKEN (Initialstand)

- Keine Eigenmessungen auf der RX 9070 XT (Token-Raten offen); Vulkan-über-HIP-Werte nur als Fremd-Benchmark belegt.
- ROCm-Installationsstand auf der RX 9070 XT offen (Empfehlung war der LM-Studio-Vulkan-Weg); kein ROCm-Ist-Betrieb dokumentiert.
- SR-IOV/MxGPU auf Radeon-Consumer-Karten: kein belegbarer Ist-Stand.
- Datacenter-Linien (EPYC, Instinct, Threadripper) und Workstation (Radeon Pro): definitionell, keine Ist-Daten.
- Workstation-Lasten und Gaming-Stack: keine Ist-Daten im Bestand; Mining ohne Nachweis der Relevanz (LEER).
- AV-Sektion (VCN, AMF, Mesa VA-API, Display): keine Ist-Daten.
- Netz-, Speicher-, PSP-/Management- und FPGA-/Xilinx-Knoten: leer bei Projektstart.
- Ryzen AI/XDNA: nur Wissensebene, kein Ist-Einsatz dokumentiert.
- Nebenstränge (Konsolen-/Semi-Custom-SoCs, Adreno-Herkunftslinie, Chipsatz-Stände, AV1-Auslegung je Karte, Embedded, Drittanbieter-Schnittstellen): definitionell, keine Ist-Daten.

Endverifikation der Fassung am 24.11.2026: Struktur gegen die Intel-Vorlage geprüft, tragende Startbestand-Fakten gegen die offizielle ROCm-Dokumentation (rocm.docs.amd.com, 7.x) sowie die RDNA4-Berichtslage (Mesa 25.0, Kernel 6.13.5) verifiziert, Kürzung ohne Streichung von Inhalten; Workload-Umstellung vom 24.11.2026 ebenfalls ohne Inhaltsverlust. Kein M4-Abnahmevermerk; Abnahme bleibt dem Head of Mind vorbehalten.
