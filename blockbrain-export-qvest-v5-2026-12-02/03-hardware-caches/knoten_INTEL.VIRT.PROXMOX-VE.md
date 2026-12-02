# Knoten INTEL.VIRT.PROXMOX-VE (Proxmox VE 9.2, Host des Rack-Projekts)

knoten_id: INTEL.VIRT.PROXMOX-VE
Kategorie: Virtualisierung/OS, Hypervisor (Host)
Status: VERIFIZIERT (Projektentscheidung und Releasedaten belegt; Rack-Gesamtbetrieb nicht abgenommen)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Rack-Host: Proxmox VE 9.2 (Debian 13.5, Linux-Kernel 7.0 als stabiler Standard). Release-Daten PVE 9.2: Debian 13.5 Trixie, Kernel 7.0, QEMU 11.0, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.1, Dynamic Load Balancer, Release 21. Mai 2026. [Quelle: forum.proxmox.com Release-Ankündigung, Abruf 17.11.2026, Konfidenz HIGH]

## Ebene 2: Entwicklung

- PVE-IOMMU: ab Kernel 6.8 auch bei Intel ab Werk aktiviert (PVE-Wiki PCI(e)-Passthrough); für PVE 9.2 mit Kernel 7.0 kein Kernelparameter nötig. [Quelle: pve.proxmox.com/wiki/PCI(e)_Passthrough, Abruf 17.11.2026, Konfidenz HIGH]
- GPU-Durchreichung an VMs per qm set <VMID> -hostpciN <BDF>,pcie=1 (Regeln siehe Knoten INTEL.VIRT.SR-IOV). [Quelle: Projektdokument "ihk projekt genai.docx"]
- Gegenstück Host-Variante AlmaLinux 10.3 bare-metal (KVM/KDE, geprüfte Alternative): Kernel 6.12.0-264.16.1.el10_3, libvirt 12.5.0, QEMU-KVM 10.1.0-28, Cockpit 366.1.1, Mesa 26.1.1, Podman 6.1.1, containers-common 6.1, CRB ab Werk aktiviert, SPICE reaktiviert. [Quelle: wiki.almalinux.org 10.3 Release Notes, Abruf 17.11.2026, Konfidenz HIGH]
- EL10-IOMMU-Kontrast: CONFIG_INTEL_IOMMU=y, CONFIG_INTEL_IOMMU_DEFAULT_ON nicht gesetzt; Intel-IOMMU ab Werk aus, für Passthrough intel_iommu=on setzen. [Quelle: CS10-Kernel-Konfiguration, Red Hat Docs, Abruf 17.11.2026, Konfidenz HIGH]
- Matrixkriterien Host-Vergleich: Kernel 6.12 vs. 7.0; QEMU 10.1 vs. 11.0; IOMMU aus vs. ein; cockpit-machines/virsh (Kontext Alma) vs. qm/Web-UI; KDE 6.7.5 via EPEL vs. KDE 6.3.5 via Debian-Archive; kein Cluster/HA/DLB/vzdump vs. vorhanden; Passthrough libvirt-XML vs. qm set -hostpci. Für SR-IOV-Hypothese: In-Tree-xe-SR-IOV ab Kernel 6.17, PVE 9.2 erfüllt es, Alma 10.3 nicht ohne DKMS. Beide erfüllen die QEMU-10.1-Anforderung der ARL-iGPU-Durchreichung. [Quelle: ist-daten-extra 1.6, Abruf 17.11.2026]

## Ebene 3: Ist-Datenbank

- Projektentscheidung: PVE 9.2 ist festgelegt (Projektanweisung ihk-ki-doku Block 6); Host-Wechsel wäre dokumentierte Abweichung, Scripte 10 und 20 wären komplett neu zu schreiben. Windows-VM nicht Bestandteil des IHK-Projekts. [Bewertung 17.11.2026]
- Rack-Ist: Host-Plattform mit Core Ultra 7 270K Plus, 64 GB RAM; Arc Pro B60 als KI-GPU. [Quelle: Wissensordner ihk-rack-projekt, Stand Okt/Nov 2026]

## Kanten

- INTEL.CPU.CORE-ULTRA-270K-PLUS (Host-CPU)
- INTEL.GPU.ARC-PRO-B60 (PF beim Host, VF-Vergabe)
- INTEL.VIRT.SR-IOV (VF-Mechanik auf dem Host)
- INTEL.SW.PODMAN-QUADLET (Container-Betrieb in den VMs unter PVE)
- AlmaLinux 10.2/10.3 und Rocky Linux 10.2 (Gäste; keine eigenen Knoten, Ist-Daten in intel-arc-openvino-ai)
