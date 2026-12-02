# Proxmox-VE-Host: Betriebsmuster (komplett anonymisiert)

Destillat vom 25.11.2026 aus den vollständigen Projektständen 10-11/2026 (Rack-Host). Vollständig anonymisiert: keine IP-Adressen, Netze, Host-, Benutzer- oder Firmennamen. Belegstatus je tragendem Fakt. Vollständige Originale in den Projektwissensordnern (siehe projekt-quellen.md); Intel-Hardwarespezifik (SR-IOV, VF-Quotas) liegt im 66-6-Intel Knowledge Cache.

## Release- und Kernel-Stand

- Proxmox VE 9.2: Debian 13.5, Kernel 7.0 stabiler Standard, QEMU 11.0, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.1, Dynamic Load Balancer; Release 21.05.2026. [belegt: Herstellerforum, Abruf 17.11.2026]
- IOMMU ist ab Kernel 6.8 auch bei Intel ab Werk aktiviert; für PVE 9.2 mit Kernel 7.0 ist kein Kernelparameter nötig. [belegt: PVE-Wiki PCI(e)-Passthrough]

## GPU-Durchreichung

- Zuweisung per qm set <VMID> -hostpciN <BDF>,pcie=1; pcie=1 ist zwingend.
- PF einer SR-IOV-GPU muss am xe-Treiber bleiben, niemals an vfio-pci binden (sonst verschwinden die VFs). VF-Regeln, Quota-Schnittstellen und Firmware-Voraussetzungen: siehe 66-6-Intel Knowledge Cache, Knoten SR-IOV. [projektintern belegt]

## Zwei-Bridge-Netzmuster (flaches Modell, Projektstandard seit 11.11.2026)

- Uplink-Bridge mit physischem Port, Switchport untagged im Firmennetz; interne Bridge portlos (nur Host und VMs).
- Ein flaches internes /16: kein Gateway, kein Routing (ip_forward=0), kein NAT, keine VLANs, keine Trunks, keine getaggten Subinterfaces. VMs erreichen sich direkt per ARP; der Host ist keine Routing-Instanz.
- dhcp2static-Muster: einmalig ein Lease beziehen, Adresse statisch festschreiben (im Uplink-Switch-Modell); Gateway-Abweichungen des Leases nur warnen, verbindlich ist der konfigurierte Wert.
- Zwei IPs auf einer internen NIC statt zweier interner NICs (vermeidet ARP-Flux und asymmetrische Rückwege); DHCP-Reservierung der Uplink-MACs ist Betriebsvoraussetzung; Zielgeräte-Verbindung läuft über die DHCP-Adresse der Uplink-NIC.
- VM-NICs ohne firewall=1-Umwege (kein fwbr), keine Filterung zwischen den VMs auf der internen Bridge. [Netzmodell 11.11.2026, destilliert]

## Host-Firewall

- PVE-Firewall über cluster.fw: policy_in DROP, policy_out ACCEPT; WebUI und SSH nur aus dem Admin-Segment freigeben.
- WebUI-Erreichbarkeit vor dem Verlassen der Konsole von einem anderen Rechner testen (Sperrgefahr bei policy_in DROP).
- Rückbau von Altregeln (alte Ketten, NAT/MASQUERADE, alte Dienste) ist aktive Pflicht des abschließenden Firewall-Scripts und wird als Verifikationskriterium geprüft (inklusive ip_forward-Readback). [Projektstandard 11/2026]

## Storage

- ZFS-Mirror aus exklusiven Daten-NVMe; Boot-Datenträger eigenständig und ausgeschlossen; Pool-Name nicht rpool; ZVOLs per pvesm registrieren; wipe nur mit expliziter Bestätigungsvariable. [Projektstandard]

## Validierung

- iperf3 je NIC/Subnetz getrennt (intern plus Firmennetz); Tests gegen die stabile statische interne Adresse, nie gegen die DHCP-Adresse; SSH-Rückgabecode 255 ist immer FAIL, kein SKIP.
- GPU-Nachweis per VF-Bindung und Quota-Readback; Reboot-Test als Abschlusskriterium (Dienste enabled, Quotas korrekt). [Abnahmekriterien 11/2026, destilliert]

## Paketpflege

- Bei GPU-Virtualisierungsbetrieb Kernel- und Firmware-Pakete einfrieren (apt-mark hold inklusive Firmware); Update-Kette planen statt blind. [Projektstandard 11/2026]
