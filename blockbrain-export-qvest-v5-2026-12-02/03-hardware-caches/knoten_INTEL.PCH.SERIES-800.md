# Knoten INTEL.PCH.SERIES-800 (Intel 800er-Chipsatzfamilie: VT-d, vPro, ECC, ACS)

knoten_id: INTEL.PCH.SERIES-800
Kategorie: Hardware/Plattform, Chipsatzfamilie (H810, B860, Z890, Q870, W880)
Status: IN_ARBEIT (VT-d/vPro/ECC-Lage belegt am 26.11.2026; ACS-Einzelpruefung je Board und AMT-Abnahme offen: DATENLÜCKE)

Herkunft der Angaben: importiert am 26.11.2026 aus dem Board-Projekt-Chat (global #011, SR-IOV/IOMMU-Klaerung); Basis Intel-Chipsatz-Spezifikationsseiten und Intel-CPU-Spezifikationsseite SKU 245692, Abruf 26.11.2026, plus praktischer Rack-Betrieb.

## Ebene 1: Wissen

- VT-d (IOMMU): 800er-Plattform verfuegbar; die laufende Rack-Konfiguration (B860-Host, 270K Plus) weist VT-d im Betrieb aus (VF-Zuweisung konfiguriert). [Quelle: Intel-Spezifikationsseiten W880/B860/H810, Abruf 26.11.2026; Spaltenzuordnung der Vergleichstabellen im Seitenextrakt nicht eindeutig aufgeloest, deshalb qualitativ; Betriebsbeleg Projekt]
- vPro/AMT: vPro-Zeile nur auf der W880-Chipsatzseite vorhanden (vPro Eligibility ja), B860- und H810-Seiten ohne vPro-Zeile; AMT 19 damit nur auf W880-Klasse (z. B. BCM RX880W, W880M WS) mit vPro-faehiger CPU nutzbar. CPU-seitig: Core Ultra 7 270K Plus mit vPro Eligibility ja. [Quelle: Intel-Chipsatz-Seiten und Intel-CPU-Spezifikationsseite SKU 245692, Abruf 26.11.2026, Konfidenz HIGH fuer W880/CPU, MEDIUM fuer Consumer-Negativ]
- ECC: echt nur W880-Klasse (ECC-UDIMM); B860/H810/Z890-Boards non-ECC. [Quelle: Projektwissen Phase 3 Klarstellung 26.11.2026, Intel spec]
- ACS: Consumer-PCH-Root-Ports ohne ACS, IOMMU-Gruppen daher bei Chipsatz-Geraeten unsauber moeglich; GPU am CPU-x16 sowie VF-Zuweisung am selben PF sind davon unberuehrt. [Annahme aus allgemeiner Lage plus Projektbewertung 26.11.2026; Einzelnachweis je Board offen]

## Ebene 2: Entwicklung

- IOMMU-Gruppen-Prueflauf vor jeder Zweitkarten-Entscheidung am Chipsatz-Slot oder vor der MCIO1-Route des W880M WS: pvebash/lspci, IOMMU-Gruppen-Inspektion, Passthrough-Test. pcie_acs_override nur als bewusstes Risiko, nicht als Standardroute. [Projektbewertung 26.11.2026]
- BIOS-Verifizierung je bewertetem Board: VT-d-Schalter, SR-IOV-VF-Freigabe, ACS-Optionen, Bifurcation-x8/x8; fuer den RX880W in die offene Rosch-Anfrage aufgenommen. [Projektbewertung 26.11.2026]
- Onboard-NICs der 800er-Boardklasse (i210, RTL8125, RTL8126, Killer E5000B) ohne SR-IOV-VFs; SR-IOV im Netzwerkpfad erst X550/X710-Klasse (X550 abgekuendigt zurueckgestellt). [Annahme aus Controllerklassen; Datenblattverifikation offen: DATENLÜCKE]
- Ergaenzung 02.12.2026 (Import Chat Y #024): Datenluecke SR-IOV-Netzwerkpfad geschlossen. X550 SR-IOV bis 64 VFs/Port belegt (Produktbrief), X550-Datenblatt enthaelt PCI-SIG-SR-IOV-Sektion; direkter Nachfolger E610 (X550-Derivat, Launch Februar 2025, laut Intel-Spezifikationsseite fuer PCI-SIG SR-IOV geeignet); E810 bis 256 VFs (2-Port-Karte 128 VFs/Port). Details und Quellen siehe Knoten INTEL.NETZ.ETHERNET-NICS. Die Annahme zu i210/RTL8125/RTL8126 bleibt bestehen. [Quelle: Intel-Produktbriefe und -Datenblaetter, Intel-Spezifikationsseiten, Abruf 01./02.12.2026]

## Ebene 3: Ist-Datenbank

- Betriebsbeleg Rack: VF-Zuweisung der B60 laut Config fix (VF1 an vm1-win11-obs mit 4 GiB-Quota, VF2 an vm2-alma mit Rest) auf B860-Host unter Proxmox VE 9.2, Kernel 7.0; IOMMU im BIOS aktiv. [Quelle: Projektwissen Phase 3 #009.38, Rack-Config; Runtime-Messung der VFs bleibt DATENLÜCKE]
- Ledger der Chipsatz-Seitenabrufe 26.11.2026: W880 (VT-d-Zeilen ja, vPro ja), B860 und H810 (VT-d-Funktionszeile vorhanden, ohne vPro-Zeile). [Quelle: intel.de-Chipsatz-Spezifikationsseiten, Abruf 26.11.2026]

## Kanten

- INTEL.BOARD.MATX-1851-MARKT (Marktklassen nach Chipsatz)
- INTEL.CPU.CORE-ULTRA-270K-PLUS (vPro/CPU-Seite des Gespaans)
- INTEL.VIRT.SR-IOV (VF-Zuweisung und IOMMU-Gruppenlage)
- INTEL.VIRT.PROXMOX-VE (IOMMU/VF-Betrieb)
