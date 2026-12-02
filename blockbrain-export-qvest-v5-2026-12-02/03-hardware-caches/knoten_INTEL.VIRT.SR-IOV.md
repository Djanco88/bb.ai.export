# Knoten INTEL.VIRT.SR-IOV (SR-IOV/VF auf Intel Arc)

knoten_id: INTEL.VIRT.SR-IOV
Kategorie: Virtualisierung/OS, GPU-Sharing
Status: IN_ARBEIT (Konfigurationsroute dokumentiert; Umsetzung und Messung auf der Rack-VM offen: DATENLÜCKE)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Single Root I/O Virtualization: eine physische GPU (PF) stellt mehrere Virtual Functions (VF) bereit; Projektentscheidung Okt. 2026: SR-IOV statt exklusivem GPU-Passthrough, da zwei VMs die GPU gleichzeitig nutzen. SR-IOV-Aktivierung ueber Intel-Arc-Pro-Treiber 32.0.101.8314 (Februar 2026); community-seitig bis zu 7 VFs je Karte. [Quelle: Wissensordner ihk-rack-projekt]

## Ebene 2: Entwicklung

- GRUB: intel_iommu=on iommu=pt pcie_acs_override=downstream. [Quelle: Projektdokument "ihk projekt genai.docx"]
- VFs persistent per systemd-oneshot (echo 7 > /sys/class/drm/card0/device/sriov_numvfs); tatsaechliche VF-Anzahl board-/firmwareabhaengig (Berichte: 6, 7 oder 24), pruefen mit sriov_totalvfs. [Quelle: Projektdokument "ihk projekt genai.docx"; VF-Anzahl-Angaben LOW_CONFIDENCE]
- udev-Regel 99-intel-arc-pm.rules (vendor 0x8086, device 0xe211, power/control=on). [Quelle: Projektdokument "ihk projekt genai.docx"]
- VF-Zuweisung: qm set <VMID> -hostpciN 03:00.x,pcie=1; pcie=1 zwingend. PF muss auf xe-Treiber bleiben, niemals vfio-pci binden, sonst verschwinden die VFs. VFs per Resource Mapping (BDF) anlegen. [Quelle: Projektdokument "ihk projekt genai.docx"]
- Asymmetrische VRAM-Quotas ueber sriov_admin (Sysfs-Schnittstelle, pro-VF-VRAM-Quotas fuer Kernel 7.0 dokumentiert); Fallback gleichmaessige Verteilung. VF-BAR-Groesse (xe.vram_bar_size) ausreichend dimensionieren. [Quelle: Wissensordner ihk-rack-projekt]
- Firmware ist Voraussetzung (SR-IOV erscheint erst nach Firmware-Update; Routen siehe Knoten INTEL.GPU.ARC-PRO-B60). In-Tree-xe-SR-IOV fuer B50/B60 ab Kernel 6.17, sonst DKMS: PVE 9.2 (Kernel 7.0) erfuellt es, Alma 10.3 (6.12) nicht ohne DKMS (Freeze-Konflikt). [Quelle: Level1techs, Abruf 17.11.2026, Konfidenz MEDIUM]

## Ebene 3: Ist-Datenbank

- VF-Plan (final): PF beim Host mit ca. 1 GB VRAM-Reserve; VF 4 GB an Windows-11-Pro-VM; VF mit Rest ca. 19 GB an AlmaLinux-10.2-VM (VC-4 + KI). Fallback gleichmaessige Verteilung (2 VFs, je ca. 11,5 GB). Bekanntes Fehlerbild: compute-runtime/Level Zero meldet teils PF-Groesse statt VF-Partition. [Quelle: Wissensordner ihk-rack-projekt]
- VF-Anzahl-Streuung in der Praxis: Berichte 2 bis 24 VFs je Karte, verbindlich allein sriov_totalvfs; B50-Dokumentationsfall Rückschritt 12 auf 2. [Quelle: Intel Community, Abruf 17.11.2026, Konfidenz MEDIUM]
- Offene Pruefungen: Firmwarestand und Kartenhersteller der eigenen B60 mit igsc abfragen; sriov_totalvfs der eigenen Karte messen; VF-GPU-Erkennungstest (available_devices) auf der Rack-VM entscheidet Pfad A/B. [DATENLÜCKE: P3-Hypothese Hauptprojekt]
- Ergänzung 26.11.2026 (Import Board-Projekt-Chat #011): IOMMU-Kontext des VF-Betriebs geklärt. VT-d auf dem B860-Host im Betrieb aktiv (VF1/VF2-Zuweisung laut Config fix auf vm1-win11-obs und vm2-alma), Consumer-Chipsatz ist damit für den VF-Pfad kein Hindernis; ACS fehlt auf Consumer-PCH-Root-Ports und betrifft nur Chipsatz-Slots und künftige Zweitkarten dort, nicht die B60 am CPU-x16 (VFs teilen die Gruppe am selben PF); AMT/vPro nur auf W880-Klasse, Onboard-NICs i210/RTL8125/RTL8126 ohne SR-IOV-VFs (Annahme aus Controllerklasse). [Quelle: Projektwissen Phase 3, SR-IOV-IOMMU-Klärung 26.11.2026, intern; Chipsatz-/CPU-Spezifikationsseiten Intel, Abruf 26.11.2026]

## Kanten

- INTEL.GPU.ARC-PRO-B60 (Zielgerät)
- INTEL.VIRT.PROXMOX-VE (Host, IOMMU-Pflicht ausgenommen per Kernel 7.0 ab Werk)
- INTEL.SW.COMPUTE-RUNTIME (Treiberkette xe + compute-runtime im Gast)
- INTEL.SW.OPENVINO-GENAI (Pfad A) / INTEL.SW.LLAMA-CPP (Pfad B), Entscheidung ueber available_devices
- INTEL.CPU.CORE-ULTRA-270K-PLUS (ARL-iGPU-Variante, experimentell)
- INTEL.NETZ.ETHERNET-NICS (SR-IOV im Netzwerkpfad statt GPU, Kante seit 02.12.2026)
