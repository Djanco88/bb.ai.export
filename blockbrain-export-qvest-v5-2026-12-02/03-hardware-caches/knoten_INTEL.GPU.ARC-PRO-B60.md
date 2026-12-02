# Knoten INTEL.GPU.ARC-PRO-B60 (Intel Arc Pro B60)

knoten_id: INTEL.GPU.ARC-PRO-B60
Kategorie: Hardware/Plattform, GPU (Workstation, Battlemage)
Status: IN_ARBEIT (Design verortet; Rack-Betrieb nicht umgesetzt, eigene Messwerte: DATENLÜCKE)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Intel Arc Pro B60: Workstation-GPU auf Battlemage, Chip BMG-G21, 24 GB GDDR6, PCIe 5.0 x8, 456 GB/s, 197 TOPS INT8, TBP 120-200 W. Projektzweck: ausschließlich KI-Aufgaben (OpenVINO/vLLM). [Quelle: Wissensordner ihk-rack-projekt]

## Ebene 2: Entwicklung

- Kernel-Bindung: B60 (E211, Xe2/Battlemage) ist xe-KMD-Gerät, Full-Support-Richtwert Kernel 6.15, Initial-Support-Spalte laut Intel-Referenz leer. [Quelle:dgpu-docs.intel.com/xe-driver-gpus.html, Abruf 17.11.2026, Konfidenz HIGH]
- E211-Rückport im EL10-Kernel: CONFIG_DRM_XE=m im Red-Hat-Konfigurationsbaum (OS-BUILD-Patch Januar 2025); INTEL_BMG_G21_IDS enthält 0xE202, E209, E20B, E20C, E20D, E210, E211, E212, E216 (dazu E220-E223), nachgewiesen im CS10-Quellbaum am Tag kernel-6.12.0-211.el10 und am Tag kernel-6.12.0-264.el10; reiner Upstream 6.12 kennt die IDs nicht. Endgültige Formalität: Bindung am Gerät in P5/T1 (lspci -k, modinfo xe). [Quellen: mail-archive.com-Kernelliste, CS10-Gitlab pciids.h, blog.anantshri.info, Abruf 17.11.2026, Konfidenz HIGH]
- Reifevorbehalt: BMG-Reifungsarbeiten (inkl. SR-IOV-Groundwork) laut Community-Blog erst in Kernel 6.17 [LOW_CONFIDENCE, Einzelquelle idfs.ai]. compute-runtime/level-zero gegen B60 auf EL10 bleibt P6-Prüfung.
- Treiberpaket für die Gast-VM: intel-gpu-tools, intel-media-driver, intel-compute-runtime, level-zero (Alma 10.2). [Quelle: Projektdokument "ihk projekt genai.docx"]

## Ebene 3: Ist-Datenbank

- Im Rack-Design (Ist/Ziel Qvest): KI-GPU neben dem Host Core Ultra 7 270K Plus; VF-Plan: PF beim Host mit ca. 1 GB VRAM-Reserve, VF 4 GB an Windows-11-Pro-VM, VF mit Rest ca. 19 GB an AlmaLinux-10.2-VM (VC-4 + KI); Fallback gleichmäßige Verteilung (2 VFs, je ca. 11,5 GB). [Quelle: Wissensordner ihk-rack-projekt]
- Treiberstände: Arc Pro Workstation-Treiber 32.0.101.8976, Q3.26, 25.09.2026, laut Release Notes spezifisch für Arc Pro B60 und B50; allgemeines Arc-Paket 32.0.101.9175 (4. Nov. 2026) listet Arc Pro B60/65/70. [Quellen: downloadmirror.intel.com, intel.de, deskmodder.de, Abruf 17.11.2026, Konfidenz HIGH]
- SR-IOV-Firmware ist der Schalter (SR-IOV erscheint erst nach Firmware-Update): Routen Windows-Arc-Pro-Treiber 32.0.101.8314 (Feb. 2026, bis 7 VFs, Update während Installation, danach auch unter Linux sichtbar), igsc (ASRock B60 Passive, 13.02.2026), LVFS (ASRock B60, 24 VFs gemeldet). [Quellen: Intel Community und Level1techs, Abruf 17.11.2026, Konfidenz MEDIUM]
- VF-Anzahl firmware- und vendorabhängig, Berichte 2 bis 24 VFs je Karte (B50-Fall: Rückschritt 12 auf 2); verbindlich allein sriov_totalvfs am Gerät. [Quelle: Intel Community B50-VF-Thread, Abruf 17.11.2026, Konfidenz MEDIUM]
- Vendor-Varianten: veraltete Behauptung "Sparkle ohne SR-IOV" (Dez. 2025) durch spätere Praxis überholt (4 Sparkle B60 mit 24/28 VFs auf PVE 9.2 nach Firmware-Update); Negativfall bleibt Zycoo-B60 ohne SR-IOV trotz Firmware-Update (Reddit, undatiert). Kartenhersteller vor jeder SR-IOV-Aussage prüfen. [Quellen: Level1techs, Reddit, Abruf 17.11.2026, Konfidenz LOW-MEDIUM]
- Offen: Firmwarestand und Kartenhersteller der eigenen B60 am Gerät mit igsc abfragen; sriov_totalvfs messen. [DATENLÜCKE: P3-Hypothese, Hauptprojekt]

## Kanten

- INTEL.VIRT.SR-IOV (VF-Betrieb, s. dort)
- INTEL.SW.COMPUTE-RUNTIME (compute-runtime/level-zero)
- INTEL.VIRT.PROXMOX-VE (Host, qm set -hostpci)
- INTEL.SW.OPENVINO-OVMS / INTEL.SW.OPENVINO-GENAI / INTEL.SW.LLAMA-CPP (Zielstack der KI-Lasten)
- INTEL.CPU.CORE-ULTRA-270K-PLUS (System des Rack-Hosts)
