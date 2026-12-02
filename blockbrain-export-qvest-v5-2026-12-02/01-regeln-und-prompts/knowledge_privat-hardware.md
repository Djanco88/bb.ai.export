---
name: privat-hardware
description: "Eigener Laptop ASUS TUF A15 (Ryzen 7 4800H, RTX 2060, 32 GB, Win 11); Gaming-PC eines Freundes (i7-12700K, RX 9070 XT); Arbeits-Rack mit Endkonfig 02.12.2026 (270K Plus, B860M LiveMixer, B60 Creator, CI-03B, Advan GM 850W); Präferenzen (Kyocera, kein Epson); teils unverifiziert"
display_name: "Private Hardware"
---

# Private Hardware

Übernommen am 11.11.2026 aus dem Legacy-Import (Chat-Migration, ursprünglich memories/technology.md und memories/user-preferences.md); Nutzerangaben, teils unverifiziert.

Hinweis zur Abgrenzung: Ob dieses Setup mit dem Rack-Projekt bei Qvest identisch ist, ist ungeklärt (dort wird "bisher 2x 32 GB 6400" dokumentiert, hier 2×16 GB DDR5-5600; hier "owns", dort Bereitstellung aus dem Zentrallager Köln). Beide Angaben bleiben unverbügt nebeneinander stehen; nicht zusammenführen.

Klarstellung vom 14.11.2026 (Nutzerangabe): Das 3-HE-Rack dient der Arbeit, nicht dem Privatbereich. Hardware-Planungen für "Privat" erfolgen separat und ohne Bezug auf dieses Rack.

## Rack und Komponenten (Nutzerangaben)
- Owns an Inter-Tech 3U-30255 3-HE-Rack with ASUS PRIME B860M-A-CSM (CSM variant) mainboard, which allows 2x 10Gbit + 1x1Gbit networking. Uses an Intel Core Ultra 7 270K Plus CPU (Nutzerangabe 23.11.2026: 270k+, sonst wie vorher; zuvor Core Ultra 7 265K, zuvor Ultra 5 225) with virtualization. Has an Intel Arc Pro B60 GPU (24GB) with a radial fan as outtake, used only for AI tasks (vLLM + OpenVINO) and has priority. Originally planned rack setup: Alma host + VC-4 + 4K VLC stream + Ubuntu AI VM with GPU passthrough. Considers iGPU passthrough if driver support is better.
- Inter Tech case uses 120mm intake fans at 1500 RPM and two 60mm outtake fans at 3200 RPM.
- Currently has 2×16GB DDR5-5600 RAM for host + 1 VM (AI) and uses 2×2TB NVMe (Lexar M7 Gen4) SSDs for host, VMs, and AI models. Hardware remains unchanged per finale_komponenten1.pdf.
- Uses a Thermalright SI-100 Black CPU cooler. Previously used a Thermalright AXP90-X53 Black low-profile CPU cooler for 3U and 2× Thermalright TL-B6B (60mm) case fans for additional GPU/housing cooling.
- System power consumption is approximately 350W (65W CPU + 200W GPU + rest). Uses a Power Zone 1000W power supply (previously 650W, which was sufficient for continuous load).
- Product IMB-1317 has the B860 chip.
- Korrektur 01.12.26 (Chat Z / #025): Die ASUS-Techspec des PRIME B860M-A-CSM weist nur 1x Realtek 2.5Gb Ethernet aus, ebenso das TUF GAMING B860M-PLUS. Die ältere Nutzerangabe "2x 10Gbit + 1x1Gbit" fürs PRIME B860M-A-CSM widerspricht der Hersteller-Spec und bleibt nur als unverifizierte Nutzerangabe stehen; beide Board-Bewerber bieten laut ASUS identisches LAN (1x 2.5G).
- Nutzerentscheidung 01.12.26 (Chat Z / #025): Rack-Mainboard wird ein ASRock B860M LiveMixer. Slot-Topologie laut ASRock: 1x Blazing M.2 Gen5 x4 (M2_1, CPU-seitig), 2x Hyper M.2 Gen4 x4 (M2_2/M2_3, Chipsatz). Board liefert M.2-Kuehlkoerper, SSDs ohne eigenen Heatsink kaufen. Planung dahinter: Gen5-Slot als Host-Laufwerk, die beiden Gen4-Slots als ZFS-Mirror. (Ueberholt 02.12.2026, Chat Z: Dreiplattenplan gestrichen, final 2-Platten-Spiegel, siehe Update unten.)

## Update 01.12.2026 (Nutzerangabe, unverifiziert): Gehäuse- und Kühler-Wechsel geplant
- Nutzer plant als neue Nutzerentscheidung (Chat X / #023, 01.12.2026): Gehäuse Chieftec The Cube CI-03B statt Inter-Tech 3U-30255; Kühler Scythe Mugen 6 Dual Fan Black Edition statt Thermalright SI-100 Black. Die alten Zeilen oben bleiben als bisheriger Ist-Stand stehen; die Planung löst sie ab.
- Chieftec The Cube CI-03B (Herstellerangaben, verifiziert 01.12.2026): mATX/Mini-ITX-Cube, 265x335x385 mm, zwei Kammern (Mainboard um 90 Grad gedreht, Netzteil und HDD-Käfig darunter), CPU-Kühler bis 160 mm, ATX-Netzteil bis 160 mm Länge, GPU bis 335 mm, 2x 3,5 Zoll plus 2x 2,5 Zoll, vorinstallierter 200-mm-PWM-Frontlüfter (HDB), Heckplatz fuer einen 120-mm-Luefter, Deckel 2x 120 mm oder 1x 200 mm bzw. 240-mm-Radiator, Mesh-Einsatz an der Seite fuer GPU-Luft.
- Scythe Mugen 6 Dual Fan Black Edition SCMG-6000DBE (verifiziert 01.12.2026): 154 mm hoch, Intel LGA 1851/1700/115x/1200/2011/2066 offiziell, 2x Wonder Tornado 120 mm (300-2000 rpm, PWM, ca. 26 mm dick). Plan des Nutzers: Kuehler nur mit einem Luefter, der zweite Wonder Tornado wandert als Heck-Abluftluefter ins CI-03B. Fuer den auf 125 W gedeckelten 270K Plus reicht Single-Fan nach Testlage (Hardware-Helden: Einzelventilator schwaecher bei niedrigen Drehzahlen).
- PSU-Konsequenz (berechnet aus belegten Daten 01.12.2026): Seasonic Prime TX-650 ist 170 mm tief und passt nicht ins CI-03B (Limit 160 mm); Seasonic Focus PX-650 Platinum ist 140 mm tief und passt. Titanium-Praeferenz kollidiert mit dem Gehaeuse, Prime PX ebenfalls 170 mm. Airflow aendert sich vom alten 3U-Modell (120er-Intake plus 2x60er-Outtake) auf 200er-Intake plus 120er-Heck-Outtake plus B60-Radialabluft.
- Nutzerentscheidung 01.12.2026 (Chat X / #023): Netzteil wird Montech Century II 850W (ATX 3.1, 80+ Gold, Cybenetics Platinum, vollmodular, 12V-2x6 nativ, 135-mm-FDB-Luefter mit Zero-RPM, 10 Jahre Garantie, ca. 95 Euro). Korrektur 02.12.2026 (Chat Z, Geizhals-Datenblatt): Das Century II 850 misst 150 x 86 x 140 mm, die fruehere Angabe 160 mm Tiefe war falsch (160 mm gelten fuer GEX850/Power Zone 2; 135 mm ist der Luefter). Deckt den dokumentierten Zweikartenfall 605 W ab. ersetzt am 02.12.2026 durch Fortron Advan GM 850W (siehe Update unten). Alternativ-Checks gegen Prime Fanless TX-700 (170 mm, passt nicht) und Pure Power 13 M (Gold, 160 mm) sind in Chat X eroertert.

## Update 02.12.2026 (Chat Z / #025): Speicherplan final, Netzteilwechsel Advan GM, Kaefigausbau, Aufstellungskonzept

- SSD-Entscheidung (final): Dreiplattenplan (Gen5-Host plus 2x Gen4-Spiegel) gestrichen. Final 2x Crucial P510 2TB als ZFS-Spiegel, eine Platte im Gen5-Blazing-Slot (CPU), eine im Gen4-Hyper-Slot (Chipsatz), bewusst ueber verschiedene Slot-Gruppen verteilt. P510: PCIe 5.0, TLC, ohne DRAM-Cache, 1.200 TBW. Ausschlussgruende der Mitbewerber: KC3000 2TB teurer ohne Vorteil gegenueber P510, Lexar NM790/E100-Serie nur 100 TBW, Crucial P310 QLC und 440 TBW, T710/T705 als Spiegel zu teuer.
- Netzteil-Entscheidung (ersetzt Century II 850W): Fortron Advan GM 850W (FSP). Dauerhafte Gruende: Eco-Semi-Fanless-Schalter, Luefter aus unter 40 Prozent Last = 340 W DC, das Alltagsband des Systems (250 bis 300 W) bleibt darunter, Luefter im Alltag aus (Lautlosigkeit plus kein Staubzug durchs Netzteil); 140 x 150 x 86 mm passt mit Kaefig ins CI-03B (Limit 160 mm); ATX 3.1, nativer 12V-2x6, vollmodular, 105-Grad-Japan-Bulk-Kondensator, 10 Jahre Garantie, FSP-Eigenplattform. Montech Century II 850W bleibt Fallback: Nulllauf-Schwelle nicht dokumentiert, Cybenetics-Messung 89,8 Prozent Effizienz und 26,89 dBA, 140 mm tief.
- Abgelehnte Netzteil-Bewerber mit Dauergruenden: Cougar Hydro GT PRO 850 (Luefterlos nur bis 30 Prozent = 255 W, genau im Alltagsband; 7 Jahre Garantie, teilmodular, ATX 3.0), Cougar GEX PRO 850 (kein Nulllauf laut Cybenetics, 18,98 dBA; Garantiedauer offen), Cougar GR850 (kein Nulllauf, 29,43 dBA im Mittel, 5 Jahre), Cougar GEX850 / 31GE085001P01 (ATX 2.4, kein 12V-2x6, 160 mm, 5 Jahre), DeepCool PN750M (kein Nulllauf, 35,4 dBA; dafuer 140 mm, ATX 3.1, 10 Jahre), ASRock PRO-850G (3 Jahre, festverdrahtet), Seasonic Prime Fanless TX-700 (170 mm, nur ohne Kaefig; Vollpassiv-Risiko bei Dauerlast im bedaempften Gehaeuse; ATX 2.4 reicht anschlussseitig, da B60 Creator nur 1x 8-Pin braucht), be quiet! Power Zone 2 850W (semi-passiv, Platinum, aber 160 mm Grenzfall und teuerster).
- CI-03B-Kaefigausbau: Der 3,5-Zoll-Kaefig sitzt vorne unten vor dem Netzteilbereich (schraubmontiert, per Produktbild bestaetigt) und wird ausgebaut (reinr M.2-Bau). Damit verlaengert sich der Netzteilraum ueber die offiziellen 160 mm hinaus; Freimass vor Ort messen, inklusive Biegeradius fuer modulare Kabelstecker.
- Lastprofil (Rechenbasis, Chat Z #025.20): 270K Plus PL1 125 W (Nutzerdeckel), PL2 bis 250 W; B60 Creator 200 W TBP, 1x 8-Pin, kein 12V-2x6 noetig; System DC gedeckelt ca. 380 W, Worst Case ohne Deckel kurzzeitig ca. 505 W; Alltag LLM: Idle 60 bis 90 W, Burst 250 bis 300 W. GPU-Charakteristik: Batch-1-Dekodierung ist speicherbandbreitengebunden (B60: 456 GB/s aus 192 Bit und 19 Gbps), SR-IOV-Desktop- und Mediastreaming geringe Last; Prompt-Verarbeitung langer Kontexte und Continuous Batching koennen die B60 kurzzeitig hoch auslasten. Rationale fuer Semi-Passiv: Alltagsprofil bleibt unter der 340-W-Schwelle, Luefter aus heisst lautlos und staubarm am Netzteilpfad.
- Aufstellungskonzept (Planung 02.12.2026): Cube am Boden, oben mit Stange gegen Rack/Wand arretiert (Kippsicherung); Q-SYS Core Nano daneben geplant (QSC-Spec: 286,5 x 220 x 43,7 mm, 1,6 kg, 40 W typisch, 110 BTU/h, 0-50 Grad, rein netzwerkbasierend, 64x64). Alternative Silent-Variante fuer Arbeitsplatz-PC analysiert: Inter-Tech H-606 (190 x 405 x 390 mm, bedaempfter Mini-Tower, kein 19-Zoll-Gehaeuse; Netzteil-Spec max 150 mm; Staubfilter nur am Netzteilboden, Front und Seitenschlitze ungefiltert; Airflow laut Test schwach) liegend auf Rackwanne: 190 mm Liegehoehe = 4,3 HE (IEC 60297, 44,45 mm je HE), aufrecht 9,1 HE; Liegeseite so waehlen, dass die geschlossene bedaempfte Wand unten liegt und der Top-Flow-Kuehler (Dark Rock TF 2, 134 mm) senkrecht nach oben zeigt. Netzteile ueber 150 mm (z. B. Power Zone 2 mit 160 mm) im H-606 nur nach Kaefigausbau und Nachmessung.
- Artefakt (02.12.2026): Canvas PSU-Vergleich 850W: Sechser-Vergleich Century II / Advan GM / Power Zone 2 / GEX PRO / GEX850 / GR850 mit Cybenetics-Messwerten, OEM-Plattformen und Quellentabelle. Tagespreise dort sind Stand 02.12.2026.

## Endkonfig Rack-Bestellung (Nutzerentscheidung 02.12.2026, Chat X / #023.17, bestätigt per Rückfrage)

- Verbindliche Bestellliste: (1) Chieftec The Cube CI-03B, (2) Scythe Mugen 6 Dual Fan Black Edition, (3) Intel Core Ultra 7 270K Plus, (4) Crucial Pro 2x 32 GB DDR5-6400 (64-GB-Linie), (5) ASRock Arc Pro B60 Creator 24 GB GDDR6, (6) 2x Crucial P510 2TB als ZFS-Spiegel, (7) ASRock B860M LiveMixer WiFi, (8) Fortron/FSP Advan GM 850W. Die Nutzerliste nannte urspruenglich nur 1x P510; per Rueckfrage am 02.12.2026 bestätigt: 2x Spiegel, wie in Chat Z entschieden.
- Kompatibilitaetspruefung 02.12.2026 (verifiziert): LiveMixer mATX, LGA1851, 4x DDR5 bis 8666+ (OC), CUDIMM-faehig, 3x M.2 (1x Blazing Gen5 CPU, 2x Hyper Gen4 Chipsatz), 1x 2.5G LAN, TB4 onboard (ASRock-Produktseite); DDR5-6400 ist native Angabe des 270K Plus (Intel-Spec); Arc Pro B60 Creator: 2-Slot-Blower, 1x 8-Pin, kein 12V-2x6 noetig, PCIe 5.0 (ASRock, E-Tec); CI-03B-Grenzen eingehalten: Kuehler 154 von 160 mm, Netzteil 140 von 160 mm (zusaetzlich Kaefigausbau), GPU 2-Slot weit unter 335 mm.
- "Mini-ATX" in der Nutzerliste ist Tippfehler fuer Mini-ITX (CI-03B unterstuetzt mATX und Mini-ITX).
- Boardwechsel-Notiz: LiveMixer ersetzt das Ist-Board ASUS Prime B860M-A-CSM (Chat-Z-Entscheidung); CSM-BIOS-Kontinuitaet entfaellt, LAN liegt bei 1x 2.5G (Realtek, mainline-r8169), reicht fuer das Netzmodell mit vmbr0 als einzigem Uplink. BIOS-Stand bei Lieferung pruefen (Arrow Lake auf B860 out-of-box angenommen).
- Der Chat X wurde am 02.12.2026 auf Nutzerwunsch geloescht; die Beratungsverlaeufe (Betriebsarten, RAM-Analyse, iGPU/NPU-Routen, PSU-Vergleiche mit Montech-Entscheidung, Argus-NIC-SR-IOV) sind im Themenblock Chat X der phase3-stack-diversifikation/chatverlaeufe.md gesichert.

## Präferenzen (Nutzerangaben)
- Interested in DSP manufacturers in the lower to mid price range.
- Prefers using VC-4 via CPU to free up the iGPU for streaming.
- Prefers a GUI for managing Ubuntu and Alma VMs under Proxmox, including setup for vLLM, OpenVINO, and AI installations. Decided to use Ubuntu Studio for the VM to utilize the Arc B60 for OBS if needed. Wants to use it to start a second model in parallel or install additional things. [Hinweis: Im Qvest-Rack-Projekt wurde Ubuntu Studio am 26.10.2026 gestrichen; ob das für dieses Setup ebenfalls gilt, ist offen.]
- Owns a Poco X7 Pro smartphone.
- Bevorzugt Kyocera für Multifunktionsgeräte.
- Does not want Epson due to concerns about malware in drivers [unverifizierte Befürchtung des Nutzers].
- Prefers phone accessories that maintain fingerprint sensor functionality.
- Prefers product pages to be error-free (e.g., no chip mislabeling like IMB-1317).

## Eigener privater Rechner: ASUS TUF Gaming A15 (23.11.2026, Hardwarereport des Nutzers)

- Nutzerangabe 23.11.2026: Das ist der eigene "Homebook"-Rechner, privat (im Unterschied zum Gaming-PC des Freundes und zum Arbeits-Rack). Hardwaredaten wortgetreu aus Nutzer-Report, nicht selbst verifiziert.
- Laptop ASUS TUF Gaming A15 FA506IV, Mainboard FA506IV, BIOS FA506IV.320 (06/2022), Chipsatz AMD Promontory/Bixby FCH.
- CPU AMD Ryzen 7 4800H (Renoir, Zen 2, 8 Kerne), 32 GB DDR4-3200/PC25600 (2 x 16 GB Mushkin MRA4S320NNNF16G, laut Report mit 1597 MHz, 22-22-22-52).
- Grafik hybrid: NVIDIA GeForce RTX 2060 mit 6 GB GDDR6 (Turing, TU106) plus AMD Radeon (Renoir) iGPU.
- Speicher: 2 x 1 TB NVMe (WD Blue SN570, WDC WDS100T2B0C-00PXH0).
- Netz: Realtek RTL8168/8111 GbE, Intel Wi-Fi 6E AX210.
- OS zum Zeitpunkt 23.11.2026: Windows 11 Pro Build 26200.9974.
- Linux-Verifikate relevant für diesen Rechner (23.11.2026): Turing bleibt im 580-Zweig und CUDA 13 supportet, raus sind Maxwell, Pascal und Volta (NVIDIA/CUDA-Release-Notes). CUDA offiziell auf Ubuntu-, Fedora- und RHEL-Wegen (Wissensbasis-Matrix). 6 GB VRAM tragen 7B bis 8B int4 voll im VRAM (bandbreitenbasierte Annahme), Ryzen 4800H ist x86-64-v3-fähig (Zen 2, AVX2).

## Gaming-PC eines Freundes (Nutzerangabe 23.11.2026)

- Klarstellung vom 23.11.2026 (Nutzerangabe): Der Rechner gehört einem Freund, nicht dem Nutzer.
- Hardware: Intel Core i7-12700K, 64 GB RAM, AMD Radeon RX 9070 XT (RDNA4, 16 GB VRAM). Nutzerangabe, unverifiziert.
- Zweck: Gaming als Hauptzweck, lokale KI-Inferenz nebenbei.
- Bewerber und Empfehlung (Stufe-7-Solo, gekürzte Expertentabelle, Stand 23.11.2026): CachyOS erste Wahl (Note 2, v3-Repos nutzen AVX2 des 12700K), Alternativen Nobara (2-3, wartungsärmer, Einzelmaintainer-Risiko), Arch (1, maximale Kontrolle), Bazzite (2, unantastbarer Sofa-PC). Ausgeschlossen aus RDNA4-Gründen: LTS-Konservative (Debian, Mint-Stamm, MX, LMDE), Manjaro-Verzögerung, Garuda am Chaotic-AUR-Restrisiko, SteamOS am Lizenzgeräte-Korsett.
- RDNA4-Stack-Fakten (belegt, Quellenpass 23.11.2026): Kernel ab 6.13.5, aktuelle linux-firmware, Mesa ab 25.0, RADV als Referenztreiber, OOB-Stände laut AMD auf Fedora 41+ und Ubuntu 25.10.
- KI-Route (Empfehlung): LM Studio per AppImage mit Vulkan-Runtime; Vulkan über RADV liegt bei LLM-Inferenz auf der 9070 XT teils 20 bis 35 Prozent über ROCm-HIP (Benchmarks 2026, belegt); ROCm 7.x nennt die Karte offiziell als gfx1201 (belegt). Größenordnungen: 64 GB RAM für 12B bis 32B int4, 16 GB VRAM für 7B bis 14B int4 (bandbreitenbasierte Annahme, keine Messung).
- Artefakte (23.11.2026): Canvas Distributionsvergleich Erweiterung (37 Systeme, 15 Spalten, Zellstatus) und Canvas Expertenurteil (gekürzte Bewerberfassung mit vier Zeilen).
