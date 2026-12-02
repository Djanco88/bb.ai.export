# Knoten INTEL.NETZ.ETHERNET-NICS (Intel Ethernet Controller: Linie und SR-IOV-Faehigkeit)

knoten_id: INTEL.NETZ.ETHERNET-NICS
Kategorie: Darueber hinaus/Netz, Server-NIC-Controller (82599, i350, X540, X550, E610, X710/XXV710, E810, E830)
Status: IN_ARBEIT (Controller-Linie und SR-IOV-Zahlen belegt am 02.12.2026; VF-Zahlen E610/XXV710/E830, PCIe-Generation E810, Treiberzuordnung: DATENLÜCKE bzw. Annahme)

Herkunft der Angaben: importiert am 02.12.2026 aus Chat Y global #024 (Intertech Argus SR-IOV Faehigkeit; Chat danach auf Nutzerwunsch geloescht). Belegbasis: Intel-Produktbriefe und Datenblaetter (X520, X540, X550, i350, E610, XXV710, E810-SR-IOV-Config-Guides), Intel-Spezifikationsseiten (X550-T2, E610-XT2, X550-Produktbrief), Intel Newsroom Februar 2025, ServeTheHome, OSDev-Wiki, Geizhals/heise-Preisvergleiche, Inter-Tech-Produktseiten; Abrufe 01./02.12.2026.

## Ebene 1: Wissen

- Kupfer-Linie: X540 (Dual 10GBASE-T) → X550 (Launch Q1 2016; 10/5/2,5/1 GbE plus 100 Mbit; RJ45; PCIe 3.0 x4 laut Intel-Spezifikation "8,0 GT/s, x4 Lane"; NBASE-T-Support nur unter Linux; Cat6 bis 55 m, Cat6A bis 100 m) → E610 (direkter X550-Nachfolger, E610-Datenblatt: "The E610 is a derivative of the X550"; Launch Februar 2025; 10/5/2,5/1 GbE; PCIe 4.0 x4; laut Intel-Spezifikationsseite "Geeignet fuer PCI-SIG SR-IOV"; Adapter E610-XT2/XT4, Controller E610-XAT2/XAT). [Quelle: Intel-Spezifikationsseiten X550-T2 (SKU 88209) und E610-XT2 (SKU 237052), E610-Datenblatt Rev 1.1, Intel Newsroom 02/2025, alle Abruf 02.12.2026]
- Server-Fiber-Linie: 82599 (X520-Plattform; SFP+; 1/10 GbE; PCIe 2.0 x8; End of Life) → X710 (10G, SFP+, Fortville) / XXV710 (25G, SFP28, abwaertskompatibel 1/10 GbE; PCIe 3.0 x8) → E810 (800-Serie, 25 bis 100 GbE, SFP28/QSFP28) → E830 (Launch Februar 2025; bis 200GbE auf PCIe 5.0; treiberkompatibel zu E810; erstes Modell E830-XXVDA2 als Dual-25G-Karte). [Quelle: Intel X520- und XXV710-Produktbriefe, OSDev-Wiki 82599, ServeTheHome E830/E610-Artikel, Intel Newsroom, alle Abruf 01./02.12.2026]
- SR-IOV-Zahlen: 82599 bis 64 VFs/Port; X550 bis 64 VFs/Port; i350 unterstuetzt SR-IOV Rev 1.1, 8 VFs/Port (berechnet: 24 VF-MSI-X-Vektoren pro Port geteilt durch 3 Vektoren je VF); E810 bis 256 VFs gesamt, gleichmaessig auf die Ports verteilt: 4-Port-Karte 64 VFs/Port, 2-Port-Karte 128 VFs/Port. [Quelle: Intel X520-Produktbrief (64 VFs/Port), X550-Produktbrief (64 VFs/Port), i350-Datenblatt (SR-IOV Rev 1.1 plus Vektorrechnung), E810-SR-IOV-Config-Guide Windows Server 2019 (256 VFs, 4-Port 64/Port, 2-Port 128/Port); i350-Zahl: Berechnet; alle Abruf 01./02.12.2026]
- VF-Zahlen fuer E610, XXV710 und E830: in den geprueften Quellen keine Zahl gefunden. [DATENLÜCKE]
- PCIe-Generation der E810: in den geprueften Quellen keine Angabe. [DATENLÜCKE]

## Ebene 2: Entwicklung

- SR-IOV-NIC-Betrieb generell: SR-IOV-Freigabe im BIOS/UEFI und IOMMU/VT-d im Hypervisor aktivieren (Mechanik analog Knoten INTEL.VIRT.SR-IOV, dort GPU-seitig); VF-Erzeugung unter Linux ueber sysfs-Parameter sriov_numvfs, Deaktivieren durch Schreiben von 0; VFs mit niedriger Device-Nummer gehoeren zu PF 0 (Port 0). [Quelle: Intel E810 SR-IOV Config Guides RHEL/SLES/Windows Server 2019, Abruf 02.12.2026]
- Treiberzuordnung igb (i350), ixgbe (82599, X540, X550), ice (E810): [Annahme, in dieser Pruefung nicht eigens belegt].

## Ebene 3: Ist-Datenbank

- Marktsnapshot 02.12.2026 (Geizhals/heise-Momentaufnahmen, koennen veraltet sein): Inter-Tech Argus ST-7211/ST-7211A (Intel 82599, 1x SFP+, PCIe 2.0 x8, SR-IOV in Spezifikation gefuehrt) ab 56,85 Euro (Preisstand 02.11.2026); Intel X550-T2 ab 124,90 Euro (Preisstand 30.10.2026); Intel X710-T2L (2x RJ45, 100 Mbit bis 10 GbE inkl. 2,5/5 GbE, PCIe 3.0 x8) ab 253,00 Euro (Preisstand 06.11.2026). [Quelle: Geizhals/heise, Abruf 01.12.2026]
- Inter-Tech Argus-Linie (Dritthersteller mit Intel-Chipsaetzen): ST-7211/ST-7211A (82599), LR-9802BF-2SFP+ (82599), ST-7214 (X540), LR-9712 (i350) alle SR-IOV-faehig; Ausnahme ST-7267 mit Marvell AQC107: SR-IOV-Faehigkeit unbelegt. [Quelle: Inter-Tech-Produktseiten, Geizhals-Spezifikationen, Chipsatz-Datenblaetter, Abruf 01./02.12.2026; ST-7267-SR-IOV: unbelegt]
- Bewertung fuer Rack-Planung: aktuelle Kupferroute E610 statt X550; hoechste SR-IOV-Dichte E810 (128 VFs/Port auf 2-Port-Karte); X550-Kupferpfad war in INTEL.PCH.SERIES-800 zurueckgestellt, Datenluecke SR-IOV-Netzwerkpfad damit geschlossen. [Bewertung 02.12.2026, Chat Y #024]

## Kanten

- INTEL.VIRT.SR-IOV (VF-Mechanik und IOMMU-Pflicht, Gegenkante seit 02.12.2026)
- INTEL.PCH.SERIES-800 (Onboard-NIC-Kontext der 800er-Boards, Datenluecke Netzwerkpfad geschlossen)
- INTEL.VIRT.PROXMOX-VE (VF-Zuweisung im Hypervisor)
- INTEL.BOARD.MATX-1851-MARKT (Beschaffungskontext Mainboard/Onboard-NIC)
