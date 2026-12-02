# Knoten INTEL.BOARD.MATX-1851-MARKT (Mainboard-Markt mATX Sockel 1851)

knoten_id: INTEL.BOARD.MATX-1851-MARKT
Kategorie: Hardware/Plattform, Mainboards LGA 1851
Status: IN_ARBEIT (Marktsnapshot 26.11.2026 importiert; Preise tagesabhängig, Folgebewertungen und B2B-Daten offen: DATENLÜCKE)

Herkunft der Angaben: importiert am 26.11.2026 aus dem Board-Projekt-Chat (global #011), Belegbasis Projektwissen Phase-3-Stack-Diversifikation und die Redaktionsartikel-Canvases board-duell-w880, board-duell-nachschub, board-marktumfrage-1851; Hersteller- und Preisportalangaben mit Abrufdatum.

## Ebene 1: Wissen

Marktstruktur Micro-ATX auf Sockel 1851 in fünf Klassen: H810 (Einsteiger), B860 (Mainstream), Z890 (Enthusiast), W880 (Workstation), Q870/W880-industriell (Military Class). Kernbefund: Kein Consumer-mATX-Board mit H810, B860 oder Z890 besitzt einen zweiten CPU-verbundenen x16/x8-Slot, sekundaerre PCIe-Slots haengen bei allen am Chipsatz (elektrisch x1 bis x4); natives CPU x8/x8 fuer zwei volle Karten existiert nur im Industrie- und Workstational-Segment. [Quelle: Geizhals-Spezifikationen der Einzelboards plus idealo-Marktliste, Abruf 26.11.2026, Konfidenz HIGH; Rechenweg aus den verdrahteten Slotbildern]

## Ebene 2: Entwicklung

- Bewertungskriterien fuer Rack-Projekt: Kernkriterium CPU x8/x8 (zweite Arc Pro B65/B70), Format mATX, serieller Header, 2.5G-LAN genuegt (vmbr0 einziger Uplink, vmbr1 portlos, flach 10.10.0.0/16), ECC nur W880-Klasse echt, WLAN/RGB ohne Rack-Rolle. [Quelle: Projektanweisung AV-Rack-Scripte v1.3, Projektwissen Phase 3]
- Kandidaten Consumer (Elektrik zweiter Slots): Gigabyte B860M Eagle V2 (x4, serieller Header, 2x DDR5 bis 128 GB), ASRock B860M Pro RS (offener x4, 3x M.2, VRM 10+1+1+1+1 50A), ASUS Prime B860M-A-CSM (x4, CSM-Programm, serieller Header, VRM 7+1+1+1+1 80A), Gigabyte B860M DS3H WIFI6E (3x x1), MSI B860M Gaming Plus WIFI (x4 laut Geizhals, Datenblatt schweigt; TB4-Typ-C onboard, Killer E5000B 5G), ASUS Prime Z890M-Plus WIFI (1x x4 plus 2x x1, Wi-Fi 7 MT7925), Gigabyte Z890M Aorus Elite WIFI7 ICE (x4, USB4-Typ-C 40 Gb/s onboard). [Quelle: Geizhals-Produktseiten, Abruf 26.11.2026]
- Workstation/Industrie: BCM RX880W (W880, mATX, Slot 1 Gen5 x16/x8, Slot 3 Gen5 x8, 2x 2.5GbE, TB4, ECC-UDIMM bis 192 GB, Verkauf nur B2B ueber Rosch, Bifurcation-BIOS ungeprueft, AMT 19 mit vPro-faehiger CPU nutzbar); ASRock Rack W880M WS (W880, DDR5 ECC/non-ECC UDIMM bis 64 GB je Riegel, SLOT6 PCIe 5.0 x16/x8 teilt Bahnen mit MCIO1 PCIe 5.0 x8, SLOT4 PCIe 5.0 x4, MCIO2 2x PCIe 4.0 x4, 2x 1GbE Intel i210, 8x SATA, ATX- oder 12V-DC-In, 125-W-Angabe unklar); Portwell RUBY-D814-Q870 (Industrie-ATX, dual PCIe x16 mit ein x16 oder zwei x8 Modi, 2x 2.5GbE plus 1 GbE); Portwell WADE-8214-Q870 (Mini-ITX, Gen5 x16). [Quelle: Projektwissen Phase 3 #009.35; ASRock-Rack-Produktseite und Portwell-Produktseiten, Abruf 26.11.2026]
- Treiberflanke Onboard-NICs: RTL8126 (Killer E5000B) am Mainline-r8169 mit Firmware rtl8126a-3 aus linux-firmware, kein Out-of-Tree-Treiber auf Proxmox-9-Kerneln; RTL8125 mainline-routiniert. [Quelle: Projektwissen Phase 3 #009.34, Kernel-Paket-Testlogs]

## Ebene 3: Ist-Datenbank

- Tagespreise (Geizhals-Update 26.11.2026 je 07:13 Uhr, Ausnahme ASUS 06:14, MSI 06:12): ASUS Prime Z890M-Plus WIFI 189,00 (22 Angebote); Gigabyte Z890M Aorus Elite WIFI7 ICE 224,97 (37); Gigabyte B860M Eagle V2 99,90 (33); ASRock B860M Pro RS WiFi 131,64 (28); ASUS Prime B860M-A-CSM 140,09 (44); Gigabyte B860M DS3H WIFI6E 150,90 (37); MSI B860M Gaming Plus WIFI 159,74 (13); idealo-Liste: ASRock H810M-H 55,90, MSI PRO H810M-E 109,79, ASRock B860M Pro RS non-WiFi 108,06, B860M Aorus Elite WiFi6E ICE 168,51. [Quelle: Geizhals/idealo, Abruf 26.11.2026, tagesabhaengig]
- Projektentscheidungen: Kaufgrund fuer einen Boardwechsel null, Ist-Board (Prime B860M-A-CSM) bleibt; Projekt-mATX der Redaktionsumfrage (10 Stimmen) bleibt BCM RX880W; Sequenz: erst IHK-Messungen, dann B65-Entscheidung, dann Boardfrage W880. [Quelle: Projektwissen Phase 3, Evaluationsstand 26.11.2026]
- [DATENLÜCKE: MCIO1-Riser-Route des W880M WS einschliesslich BIOS-Freigabe; RX880W-B2B-Preis und Lieferzeit (Rosch-Anfrage offen, um BIOS-Staende VT-d/ACS/SR-IOV-VF/Bifurcation erweitert); elektrische Breite des B860M-Aorus-Elite-Zweitslots; 125-W-Angabe des W880M WS ob TDP-Limit; Bauform des Rack-Boot-Datentraegers]

## Kanten

- INTEL.CPU.CORE-ULTRA-270K-PLUS (Plattform-CPU, vPro/ECC/Kriterien)
- INTEL.PCH.SERIES-800 (Chipsatzfaehigkeiten der Klassen)
- INTEL.VIRT.SR-IOV (VF-Bandbreitebedarf begruendet x8/x8-Kriterium)
- INTEL.GPU.ARC-PRO-B60 und geplante B65 (Zweitkarte als Kernfall)
