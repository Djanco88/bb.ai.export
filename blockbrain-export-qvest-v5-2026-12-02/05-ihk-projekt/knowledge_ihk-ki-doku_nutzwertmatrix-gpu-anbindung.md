# Nutzwertmatrix GPU-Anbindung (Fassung 5.5, Stand 19.11.2026)

Quelle: Recherche- und Matrixarbeit im Projektchat (GPU-Anbindung der Intel Arc Pro
B60). Belegte Fakten mit Verweis [Qn] auf das Quellenregister der Recherche-Canvas
xe-b60-passthrough-vertiefung unter /home/user/canvases/xe-b60-passthrough-vertiefung/
(Konfidenzstufen HIGH, MEDIUM, LOW_CONFIDENCE, DATENLÜCKE).

## Struktur (Fassung 5.5)

- Zwei getrennte Gesamtmatrizen nach Architekturzweig, je fünf
  Variantenspalten mit Familien- und OS-Kennung in Klammern.
  Gesamtmatrix 1 Passthrough-Zweig: PT Alma (RHEL), PT Ubuntu (Debian),
  Fallback LXC (Debian), PT Windows (WinNT), PT Arch (Arch).
  Gesamtmatrix 2 SR-IOV-Zweig: SR-IOV Alma (RHEL), SR-IOV Ubuntu (Debian),
  Fallback LXC (Debian), SR-IOV Windows (WinNT), SR-IOV Arch (Arch).
  Windows und Arch sind per Nutzeranweisung vom 19.11.2026 (nach
  zwischenzeitlichen Erweiterungsmatrizen EM1 und EM2) in die Matrizen
  integriert. Eine zweigübergreifende Einer-Matrix existiert nicht; die
  PT/SR-IOV-Trennung der Fassung 5 bleibt erhalten.
- Acht Kriterien, Nummerierung N1 bis N8. Gewichte als Nutzerwerte (Fassung
  5.3, unverändert fortgeführt): G1 2, G2 1, G3 0,5, G4 1, G5 1, G6 3,
  G7 1, G8 2, Gewichtssumme 11,5; bis 5.2 galt Gleichgewichtung je 1
  (Nutzerentscheidung "Variante 1"). Skala ab Fassung 5.4 nach
  Nutzeranweisung: Schulnotenstufen ++ (5, höchster Wert des Vergleiches),
  + (4), o (3), - (2), -- (1; niedrigster Wert, nicht vorhandene Merkmale
  erhalten 1). Maximum je Tabelle 57,5. Umrechnungsregel aus den
  Nutzereingaben der Skala 1 bis 10: ++ (5) für 9 bis 10, + (4) für 7 bis
  8, o (3) für 5 bis 6, - (2) für 3 bis 4, -- (1) für 1 bis 2; der
  halbzahlige Nutzerwert 9,5 zählt zur obersten Stufe ++.
- API-Kompatibilität ist auf Nutzeranweisung vom 19.11.2026 als eigenes
  Kriterium entfallen; der OVMS-REST-Dienst ist in allen Spalten identisch und
  leistet keinen Unterscheidungsbeitrag. Die Schnittstellenanforderung selbst
  bleibt Teil der Inferenz-Stack-Vorgaben.
- Reihenfolge: Inferenzfragen zuerst, Postprojekt-Kriterium ans Ende.

Varianten und Linux-Familien (Fassung 5.5):

- PT Alma, SR-IOV Alma: AlmaLinux, RHEL-Familie (rpm, dnf), binärkompatibel
  zu RHEL 10.
- PT Ubuntu, SR-IOV Ubuntu: Ubuntu, Debian-Familie (deb, apt).
- Fallback LXC: unprivilegierter Container auf dem PVE-9.2-Host,
  Debian-Familie (Debian 13, Kernel 7.0); der Container teilt den
  Host-Kernel.
- PT Arch, SR-IOV Arch: Arch Linux, eigene Familie, Rolling Release
  (pacman). Die Arch-Spalte steht für die Familie; Derivate qualitativ
  geprüft: Manjaro (Rolling, eigene Repos mit verzögerten stabilen Zweigen,
  systemd), EndeavourOS (nah an Arch), CachyOS (CPU-optimierte Pakete und
  eigene Kernel-Varianten), Garuda (Rolling, Zen-Kernel), Artix (ohne
  systemd, damit entfällt das Quadlet-Konzept). Kein Derivat hebt die
  Freeze- oder Secure-Boot-Blocker auf; eigene Spalten entstehen daher
  nicht.
- PT Windows, SR-IOV Windows: keine Linux-Familie, Windows NT mit eigenem
  Treiber- und Paketkosmos (WHQL).

Kriterien (Gewichte ab Fassung 5.3 als Nutzerwerte; Wertangaben im
Kriterientext nennen die Ursprungsskala 1 bis 10 als Herkunftsnachweis):

- N1 Inferenzleistung (Z1), Gewicht 2
- N2 Latenzrisiko VF-Treiber-Overhead, Gewicht 1; ab 5.3 Fallback 10 wegen
  Host-Nähe (kein VM-Zwischenlayer)
- N3 Dauerlaufstabilität (Z2), Gewicht 0,5. Herabsetzung mit doppelter
  Begründung: Zum Entscheidungszeitpunkt (P2) beruhen die N3-Aussagen nur
  auf Community-Berichten (Issue-Tracker, Foren; keine Herstellerquelle)
  und sind für die eigene Umgebung eine Annahme; die Eigenschaft wird erst
  mit T4 in P8 geprüft und dann als Messwert nachgetragen. Hinzu kommt die
  geringe Zahl unabhängiger Berichte. Der Kriteriumsname bleibt
  Dauerlaufstabilität; der Angabezustand (Annahme, Verifikation offen bis
  T4) steht als Herkunftszeichen bei den N3-Aussagen, nicht im
  Kriteriumsnamen. Zellwerte unverändert.
- N4 Netzsicherheit und Isolation (Z3), Gewicht 1; ab 5.2 Nutzerwerte:
  Alma 9,5 (halbzahlig; SELinux enforcing und firewalld standardmäßig auf
  Alma 10, Ubuntu AppArmor; belegt), Ubuntu 7, Fallback 5 wegen Host-Nähe
- N5 Umsetzungsaufwand und Nutzenentfaltung im Prüfungszeitrahmen,
  Gewicht 1 (früher N6; entstanden aus K5 plus K10 per arithmetischem
  Mittel, kaufmännisch gerundet)
- N6 Kernel-Abhängigkeit, Gewicht 3 (früher N7)
- N7 Boot-Integrität und Secure Boot, Gewicht 1 (früher N8); ab 5.3
  Fallback 6 wegen Extraaufwand für den bootfesten Container-Betrieb
- N8 Erweiterbarkeit postprojektlich inklusive Nutzenversatz, Gewicht 2
  (früher N9; K6-Abschlag je ein Punkt auf den SR-IOV-Spalten wegen versetzt
  realisiertem Nutzen; ab 5.2 Fallback 2, Nutzerwert: Erweiterbarkeit im
  Container selbst gering, Ausbau über weiteren LXC, VC-4 und
  GPU-Partitionierung dem Container verschlossen, SR-IOV-Fähigkeit des
  Host-Kernels bereits in N6 bewertet)

## Ergebnisse (gewichtete Summen, Fassung 5.5)

- Passthrough-Zweig: PT Alma 48,0, PT Ubuntu 48,0, Fallback LXC 44,0,
  PT Windows 40,0, PT Arch 37,0.
- SR-IOV-Zweig: Fallback LXC 44,0, SR-IOV Ubuntu 41,5, SR-IOV Arch 35,5,
  SR-IOV Alma 34,5, SR-IOV Windows 31,0.
- Rangfolge Passthrough-Zweig: Alma und Ubuntu punktgleich an der Spitze
  (je 48,0); auf der Notenskala gleichen sich die Vorteile aus (N4 und N8
  zugunsten Almas, N6 zugunsten Ubuntus). Die Reihenfolge bleibt über die
  dokumentierten Nutzereingaben der Fassung 5.3 aufgelöst: PT Alma 88,5 vor
  PT Ubuntu 86, gestützt auf N8 Erweiterbarkeit (o gegen -, VC-4-fähige
  RHEL-Familie) und die N4-Feinwerte 9,5 gegen 7. Dahinter Fallback, dann
  Windows, dann Arch. Die Hauptvariantenentscheidung bleibt tragfähig.
- Rangfolge SR-IOV-Zweig: Fallback vor Ubuntu vor Arch vor Alma, Windows
  zuletzt. Ohne die Scriptpaket-Bewertung überholt Arch die Alma-Spalte
  (Rolling-Kernel über der 6.17-Schwelle gegen EL10-Kernel 6.12 ohne
  In-Tree-SR-IOV). Der P3-Befund bleibt: SR-IOV auf Alma nur mit DKMS oder
  Distributionstausch, postprojektisch.
- Fassungssprung: Ab 5.4 gilt die Notenskala (Maximum 57,5); Summen sind mit
  allen früheren Fassungen (Maximum 80 bzw. 115) nicht wertmaßstäblich
  vergleichbar, Vergleiche laufen über die Ränge. Durch die gröbere Skala
  fallen bisherige Feindifferenzierungen zusammen, unter anderem Tabelle 1
  N2 (Fallback 10 gegen 9) und N5 (Fallback 8 gegen 7); siehe
  Protokolleintrag 5.4.

Gesamtmatrix 1, Passthrough-Zweig, Fassung 5.5. Spalten: PT Alma (RHEL),
PT Ubuntu (Debian), Fallback LXC (Debian), PT Windows (WinNT),
PT Arch (Arch):

N1 ++ (5), ++ (5), ++ (5), + (4), ++ (5);
N2 ++ (5), ++ (5), ++ (5), ++ (5), ++ (5);
N3 - (2), - (2), + (4), - (2), - (2);
N4 ++ (5), + (4), o (3), o (3), o (3);
N5 + (4), + (4), + (4), o (3), + (4);
N6 + (4), ++ (5), ++ (5), ++ (5), o (3);
N7 ++ (5), ++ (5), o (3), o (3), o (3);
N8 o (3), - (2), -- (1), -- (1), -- (1).
Nicht vorhanden, daher 1 (--): N8 Windows (VC-4 nicht verfügbar). Für N5
gilt ab Fassung 5.5 die Nutzeranweisung, das Scriptpaket außerhalb der
Bewertung zu lassen (bei Bedarf schnell nachbaubar).

Gewichtete Summen: Alma 48,0, Ubuntu 48,0, Fallback 44,0, Windows 40,0,
Arch 37,0.

Gesamtmatrix 2, SR-IOV-Zweig, Fassung 5.5. Spalten: SR-IOV Alma (RHEL),
SR-IOV Ubuntu (Debian), Fallback LXC (Debian), SR-IOV Windows (WinNT),
SR-IOV Arch (Arch):

N1 + (4), + (4), ++ (5), o (3), + (4);
N2 o (3), o (3), ++ (5), - (2), o (3);
N3 o (3), o (3), + (4), - (2), o (3);
N4 ++ (5), + (4), o (3), o (3), o (3);
N5 - (2), - (2), + (4), - (2), o (3);
N6 - (2), + (4), ++ (5), + (4), + (4);
N7 -- (1), ++ (5), o (3), o (3), o (3);
N8 + (4), o (3), -- (1), -- (1), -- (1).
Nicht vorhanden, daher 1 (--): N8 Windows. Auch hier gilt ab Fassung 5.5
die Nutzeranweisung zum Scriptpaket.

Gewichtete Summen: Alma 34,5, Ubuntu 41,5, Fallback 44,0, Windows 31,0,
Arch 35,5.

Herkunft der Zellwerte: Alma-, Ubuntu- und Fallback-Spalten sind
Nutzereingaben der Fassungen 5.1 bis 5.3 (Skala 1 bis 10), per
dokumentierter Umrechnungsregel auf Notenstufen überführt; der halbzahlige
Nutzerwert N4 Alma 9,5 zählt zur Stufe ++ (5). Windows- und Arch-Spalten
sind begründete Festlegungen im Auftrag vom 19.11.2026, Begründungen im
Projektchat. Das Gewicht G3 0,5 bleibt halbzahlig. Für N5 gilt ab
Fassung 5.5 die Nutzeranweisung, das Scriptpaket außerhalb der Bewertung
zu lassen (bei Bedarf schnell nachbaubar); die N5-Werte der Windows- und
Arch-Spalten sind entsprechend nachbewertet: N5 Windows o (3),
Arch + (4) im Passthrough-Zweig, N5 Windows - (2), Arch o (3) im
SR-IOV-Zweig.

## Gesamtmatrizen je Zweig (Fassung 5.5, Dokuvorlage)

Dokuvorlage für P2/P4 sind die beiden Gesamtmatrizen je Architekturzweig
(Gesamtmatrix 1 und Gesamtmatrix 2 in der Ergebnis-Sektion), mit Familien-
und OS-Kennung in Klammern (RHEL, Debian, Arch, WinNT), Fallback LXC als
Vergleichsspalte in beiden, je gewichteter Summenzeile und je einem
eigenen Entscheidungssatz. Eine zweigübergreifende Einer-Matrix wurde auf
Nutzerentscheid zurückgezogen: Die PT/SR-IOV-Trennung der Fassung 5 bleibt
erhalten, Ränge laufen je Zweig, und die Matrizen bleiben im A4-Format der
IHK-Doku lesbar. Zur Prüfungsform gilt: Es gibt keinen amtlichen
IHK-Standard für Nutzwertanalysen; die dokumentierten Prüfungshinweise und
der Prüfer-Ruf (einfach und geradlinig, stringentes Wirkungsflussgerüst)
legen je Entscheidungsebene eine eigene Matrix mit gewichteter Summenzeile
plus ein Entscheidungssatz als übliche Form nahe (begründete Empfehlung,
keine amtliche Vorgabe).

Rolle des Fallback LXC als Mittelweg (Nutzerbewertung 19.11.2026, ohne
Wertänderung): Der unprivilegierte LXC mit Devicemapping ist
architekturneutral zur GPU-Nutzungsfrage. Er umgeht die VFIO-
Gastproblemkette des PT-Zweigs (Issue-880-Freezes, unzuverlässiger Reset)
wie die SR-IOV-Abhängigkeitskette des SR-IOV-Zweigs (VF-Treiber,
Kernel-Schwellen, Quotas), weil der Host-Kernel (PVE 9.2, Kernel 7.0) die
Karte direkt mit xe betreibt. Die wertgleiche Fallback-Spalte in beiden
Gesamtmatrizen (je 44,0) ist deshalb Begründung, nicht Redundanz. Die
Schwächen sind Container-Eigenschaften und damit ebenfalls
zweigunabhängig: Erweiterbarkeit -- (1; VC-4 und GPU-Partitionierung dem
Container verschlossen) und Boot-Integrität o (3; Extraaufwand für den
bootfesten Betrieb). In der Doku wird der Fallback deshalb einmal
eingeführt und in beiden Matrizen referenziert; im PT-Zweig trägt er die
Rolle der dokumentierten Z2-Gegenmaßnahme, im SR-IOV-Zweig die Referenz,
dass SR-IOV der Einzel-VM keinen Zusatznutzen stiftet.

## Erweiterungsmatrizen (EM1/EM2, integriert in Fassung 5.4)

Die Erweiterungsmatrizen EM1 (Windows und Arch, Passthrough) und EM2
(Windows und Arch, SR-IOV) vom 19.11.2026 sind mit Nutzeranweisung vom
19.11.2026 als Spalten in die Haupttabellen integriert; die getrennten
Fassungen sind damit obsolet. Bewertungskontext (ab Fassung 5.5 angepasst): Das Scriptpaket bleibt per
Nutzeranweisung außerhalb der Bewertung (bei Bedarf schnell nachbaubar).
Die native OVMS-Windows-Route ist belegt verfügbar; Open WebUI unter
Windows ist offen (Workbook-Livetest). Arch erfüllt alle Kernel-Schwellen,
widerspricht aber der Freeze-Regel der Projektanweisung.

Belege für die Windows- und Arch-Spalten (ab 19.11.2026):

- Intel Article 000093216: SR-IOV mit Linux als Host und Windows oder Linux
  als Gästen; Arc Pro B-Series erfordert für die Firmware-Aktivierung unter
  Windows Arc-Pro-Treiber 32.0.101.8306 oder neuer.
  https://www.intel.com/content/www/us/en/support/articles/000093216/graphics/processor-graphics.html
- ArchWiki Secure Boot: keine ab-Werk-Unterstützung, eigene Platform Keys
  per sbctl, Vorbehalt Hardware-Kompatibilität.
  https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot
  und https://man.archlinux.org/man/sbctl.8

## Beleg VC-4 (N8, nachgetragen 19.11.2026)

Crestron Virtual Control Release Notes 4.0005.00068 (Nutzerquelle vom
19.11.2026, geöffnet und ausgewertet): VC-4-Installation offiziell
unterstützt auf Red Hat, Rocky Linux und Alma Linux, je 8.x, 9.x und 10.x
(Red Hat ab 8.2, Rocky ab 8.4, Alma ab 8.3, je 9.0 und 10.0). Windows
wird als Plattform nicht genannt. Belegt N8 Alma (VC-4-fähige
RHEL-Familie) und den nicht-vorhanden-Abschlag N8 Windows (--, 1).
Ergänzender Praxisbefund: VC-4 4.0005.00068 lief in der Vorarbeit im
Parallelbetrieb mit dem KI-Stack auf Rocky Linux 10.2 (Wissensordner
rocky10-2-test2-vm).
https://www.crestron.com/release_notes/virtualcontrol-4.0005.00068_release_notes.pdf

## Änderungsprotokoll

- Fassung 3: acht Kriterien, fünf Variantenspalten (PT Alma, PT Ubuntu,
  SR-IOV Alma, SR-IOV Ubuntu, Fallback LXC).
- Fassung 4: zusätzlich Lizenz-Kriterium K9, Nutzenentfaltung K10 und
  Latenzrisiko.
- Fassung 4.1: Fallback-Wert im Erweiterbarkeitskriterium von 6 auf 9 erhöht,
  weil SR-IOV-Infrastruktur am Host-Kernel nativ vorhanden ist (PVE 9.2 erfüllt
  die 6.17-Schwelle).
- Fassung 4.2: Erweiterbarkeit als Plattform-Erweiterbarkeit mit VC-4-Bezug
  geschärft, Betriebssysteme getrennt bewertet (Alma-Spalten gehoben,
  Ubuntu-Spalten gesenkt).
- Fassung 5: Teilung in zwei Zweig-Tabellen (Kriterien ungeteilt, Trennung
  nach PT und SR-IOV), Lizenz-K9 aus der Nutzwertmatrix entfernt, K10 mit K5
  zu N6 verbunden, N9 ans Ende sortiert.
- Gewichte bis Fassung 5.2 unverändert je 1.
- Fassung 5.1 (19.11.2026, Nutzeranweisung): N4 API-Kompatibilität als
  eigenes Kriterium gestrichen (identischer OVMS-REST-Dienst in allen
  Spalten, kein Unterscheidungsbeitrag), Kriterien neu nummeriert auf N1 bis
  N8, Maximum 80 je Tabelle, Gewichte G1 bis G8 je 1 fortgeführt.
  Erweiterbarkeit (jetzt N8) des Fallbacks von 9 auf 5 gesenkt
  (Nutzerbefund: Erweiterbarkeit im Container selbst gering, Ausbau über
  weiteren LXC; Werthöhe nach Prüfung festgelegt). Netzsicherheit (jetzt N4)
  der Alma-Spalten von 8 auf 9 angehoben (Prüfung: SELinux enforcing und
  firewalld standardmäßig auf Alma 10, Ubuntu AppArmor; belegt). Zellwerte ab
  Fassung 5.1 vollständig überliefert.
- Fassung 5.2 (19.11.2026, Nutzerwerte): Netzsicherheit (N4) neu vergeben mit
  Alma 9,5 (halbzahlig), Ubuntu 7, Fallback 5 wegen Host-Nähe; vorher (5.1)
  Alma 9, Ubuntu 8, Fallback 7. Erweiterbarkeit (N8) des Fallbacks von 5 auf
  2 weiter gesenkt (Nutzerwert: der Container trägt keine
  Plattform-Erweiterung). Folgen: Passthrough-Zweig PT Alma 61,5, Fallback
  61, PT Ubuntu 58; SR-IOV-Zweig Fallback 61, SR-IOV Ubuntu 51, SR-IOV Alma
  41,5. Im Passthrough-Zweig wechselt die Spitzenposition erstmals vom
  Fallback zu PT Alma.
- Erweiterung EM1/EM2 (19.11.2026, Nutzerentscheid): Windows und Arch als
  getrennte Erweiterungsmatrizen aufgenommen, Hauptmatrix 5.3 unverändert.
  Windows: OVMS-Windows-Route belegt (Baremetal-Pakete v2026.4.1, Livetest
  Iris Xe), B60-WHQL-Treiber 32.0.101.8976, SR-IOV mit Windows-Gästen
  formal unterstützt (Intel 000093216). Arch: alle Kernel-Schwellen erfüllt,
  aber Freeze-Regel der Projektanweisung und Secure Boot nur über
  Eigenkeys sprechen gegen Projekttauglichkeit. Zellwerte begründete
  Festlegungen im Auftrag, Begründungen im Projektchat 19.11.2026.
  EM1: PT Windows 70,0, PT Arch 61,0. EM2: SR-IOV Windows 55,0,
  SR-IOV Arch 58,5.
- Skalenumstellung EM (19.11.2026, Nutzeranweisung): Bewertung der
  Erweiterungsmatrizen auf Schulnotenstufen umgestellt, 5 = ++ (höchster
  Wert des Vergleiches), 1 = -- (niedrigster Wert, nicht vorhandene
  Merkmale); Umrechnungsregel dokumentiert (++ für 9 bis 10, + für 7 bis 8,
  o für 5 bis 6, - für 3 bis 4, -- für 1 bis 2). Gewichtete Summen:
  EM1 PT Windows 38,0, PT Arch 34,0; EM2 SR-IOV Windows 30,0,
  SR-IOV Arch 33,5. Ränge unverändert: EM1 Windows vor Arch, EM2 Arch vor
  Windows; beide Varianten unter allen Hauptspalten. Hauptmatrix 5.3
  bleibt auf Skala 1 bis 10, Summen nicht vergleichbar. Durch die gröbere
  Skala fallen bisherige Differenzierungen (EM1 N7, EM2 N6) zu gleichen
  Stufen zusammen.
- Fassung 5.3 (19.11.2026, Nutzerwerte): Gewichte ersetzen die bis 5.2
  geltende Gleichgewichtung: G1 2, G2 1, G3 0,5 (herabgesetzt, weil nur
  wenige unabhängige Berichte zum Stabilitätsbefund), G4 1, G5 1, G6 3,
  G7 1, G8 2; Gewichtssumme 11,5, Maximum 115 je Tabelle. Zellwerte:
  N2 Fallback 10 (Host-Nähe, kein VM-Zwischenlayer), N7 Fallback 6
  (Extraaufwand für den bootfesten Container-Betrieb); N8 Fallback
  unverändert 2 (Bestätigung). Ab hier sind Summen gewichtet und mit
  früheren Fassungen nicht wertmaßstäblich vergleichbar. Passthrough-Zweig:
  PT Alma 88,5, PT Ubuntu 86, Fallback 85 (Fallback erstmals letzter im
  Passthrough-Zweig). SR-IOV-Zweig: Fallback 85, SR-IOV Ubuntu 76,5,
  SR-IOV Alma 59.
- Fassung 5.4 (19.11.2026, Nutzeranweisung): Notenskala auf beide
  Haupttabellen angewendet und Windows sowie Arch als Spalten integriert
  (EM1/EM2 damit obsolet). Umrechnungsregel: ++ (5) für 9 bis 10, + (4) für
  7 bis 8, o (3) für 5 bis 6, - (2) für 3 bis 4, -- (1) für 1 bis 2 und
  nicht vorhandene Merkmale; halbzahliger Nutzerwert 9,5 zur Stufe ++;
  Maximum 57,5. Passthrough-Zweig: PT Alma 48,0, PT Ubuntu 48,0, Fallback
  44,0, PT Windows 38,0, PT Arch 34,0; Alma und Ubuntu punktgleich,
  Reihenfolge über die Nutzereingaben 5.3 aufgelöst (Alma 88,5 vor
  Ubuntu 86). SR-IOV-Zweig: Fallback 44,0, SR-IOV Ubuntu 41,5, SR-IOV Alma
  34,5, SR-IOV Arch 33,5, SR-IOV Windows 30,0. Ränge gegenüber 5.3
  unverändert (PT: Alma vor Ubuntu vor Fallback; SR-IOV: Fallback vor
  Ubuntu vor Alma); Windows und Arch in beiden Zweigen am Ende. Durch die
  gröbere Skala fallen Feindifferenzierungen zusammen (unter anderem
  Tabelle 1 N2 Fallback 10 gegen 9, N5 Fallback 8 gegen 7).
- Fassung 5.5 (19.11.2026, Nutzeranweisung): Für das Kriterium N5 wird das
  Scriptpaket außerhalb der Bewertung belassen (Nutzerbegründung: bei
  Bedarf schnell nachbaubar); der bisherige Abschlag auf Windows und Arch
  entfällt. N5 neu: Tabelle 1 Windows o (3), Arch + (4); Tabelle 2
  Windows - (2), Arch o (3). Begründungen: Windows-Nativ-Route belegt,
  Open WebUI unter Windows offen; Arch-Toolchain identisch zu Alma
  (Podman, Quadlet, firewalld verfügbar); SR-IOV stiftet der Einzel-VM im
  Prüfungszeitrahmen keinen Zusatznutzen, Arch erfüllt die Kernel-Schwellen
  aber ohne Kernel-Wechsel. Folgen: Passthrough-Zweig PT Windows 40,0,
  PT Arch 37,0; SR-IOV-Zweig SR-IOV Windows 31,0, SR-IOV Arch 35,5. Arch
  überholt im SR-IOV-Zweig die Alma-Spalte (35,5 gegen 34,5); alle übrigen
  Ränge unverändert. Verbleibend nicht vorhanden: N8 VC-4 auf Windows.
- Familienzuordnung (19.11.2026, Nutzeranweisung, ohne Wertänderung):
  Linux-Familie je Variante dokumentiert (Alma RHEL-Familie, Ubuntu
  Debian-Familie, Fallback Container auf Debian-Basis des PVE-Hosts, Arch
  eigene Familie, Windows keine). Arch-Derivate qualitativ geprüft
  (Manjaro, EndeavourOS, CachyOS, Garuda, Artix): alle Rolling bzw.
  Arch-nah, keines hebt die Freeze- oder Secure-Boot-Blocker auf; Artix
  verwirft systemd und damit das Quadlet-Konzept. Keine neuen Spalten,
  keine Wertänderung. Belege: Wikipedia Manjaro, Garuda, Artix;
  artixlinux.org.
- Gesamtmatrizen je Zweig (19.11.2026, Nutzeranweisungen, ohne
  Wertänderung): je Architekturzweig eine Gesamtmatrix über alle fünf
  Varianten mit Familien-/OS-Kennung in Klammern (RHEL, Debian, Arch,
  WinNT); Fallback LXC (Debian) als Vergleichsspalte in beiden. Zuerst als
  zweigübergreifende Einer-Matrix gebaut, nach Nutzerkorrektur
  zurückgezogen: Die PT/SR-IOV-Trennung der Fassung 5 bleibt erhalten,
  Ränge laufen je Zweig. Passthrough-Zweig: PT Alma und PT Ubuntu je 48,0
  vor Fallback 44,0 vor PT Windows 40,0 vor PT Arch 37,0. SR-IOV-Zweig:
  Fallback 44,0 vor SR-IOV Ubuntu 41,5 vor SR-IOV Arch 35,5 vor SR-IOV
  Alma 34,5 vor SR-IOV Windows 31,0. Formempfehlung: je Entscheidungsebene
  eine Matrix plus ein Entscheidungssatz (kein amtlicher IHK-Standard).
- Belegnachtrag VC-4 (19.11.2026, Nutzerquelle, ohne Wertänderung): Die
  Release Notes zu Crestron Virtual Control 4.0005.00068 bestätigen die
  offizielle Installationsunterstützung für Red Hat, Rocky Linux und Alma
  Linux (je 8.x, 9.x, 10.x); Windows ist keine unterstützte Plattform.
  Damit ist N8 Alma (VC-4-fähige RHEL-Familie) belegt und der
  nicht-vorhanden-Abschlag N8 Windows (--, 1) quellenfundiert. Offener
  Punkt Beleg VC-4-Systemanforderungen geschlossen. Vorarbeiten: Die
  EM1/EM2-Zellwerte und die VC-4-Supportlage der Arch-Zeile beruhten
  zuvor auf dem unbestätigten Vorbefund; dieser ist jetzt belegt.
- N3-Kennzeichnung (19.11.2026, Nutzeranweisung, ohne Wertänderung): Die
  N3-Aussagen sind zum Entscheidungszeitpunkt Annahmen aus Community-
  Berichten ohne Herstellerquelle; die Dauerlaufstabilität wird erst mit
  T4 geprüft. Kriteriumsname unverändert, Herkunftszeichen Annahme bei
  den N3-Aussagen. Zellwerte und Gewicht G3 0,5 unverändert; die
  G3-Begründung im Doku-Text (gewichtung-begruendung.md) folgt jetzt dem
  Angabezustand.
- LXC-Mittelweg (19.11.2026, Nutzerbewertung, ohne Wertänderung): Der
  Fallback LXC als architekturneutraler Mittelweg dokumentiert; er umgeht
  die VFIO-Gastproblemkette und die SR-IOV-Abhängigkeitskette, weil der
  Host-Kernel (PVE 9.2, Kernel 7.0) die Karte direkt mit xe betreibt. Die
  wertgleiche Fallback-Spalte in beiden Gesamtmatrizen (je 44,0) ist
  Begründung, nicht Redundanz; Schwächen (Erweiterbarkeit, bootfester
  Betrieb) sind zweigunabhängige Container-Eigenschaften. Doku-Route:
  Fallback einmal einführen, in beiden Matrizen referenzieren; im PT-Zweig
  dokumentierte Z2-Gegenmaßnahme, im SR-IOV-Zweig Nachweis, dass SR-IOV der
  Einzel-VM keinen Zusatznutzen stiftet.

## Belegte Kernbefunde

1. compute-runtime Issue 880 (GSD-12154): B60 unter VFIO mit vollem ReBAR auf
   PVE 9.x, Freezes nach 6 bis 24 Stunden, Gast-Distribution unabhängig, native
   Treiberbasis stabil, zweiter unabhängiger Thread-Bericht; kleines BAR blockiert
   Compute vollständig. Herkunft: Community-Berichte (Issue-Tracker und
   Forenthread), keine Herstellerquelle, Inhalt vom Hersteller unbestätigt;
   für die eigene Umgebung gilt der Befund als angenommene Eigenschaft,
   Verifikation in T4. Restrisiko-Grundlage für Z2, Auslöser des
   dokumentierten Fallbacks (Q8).
2. ReBAR ist Pflicht: xe-KMD ohne Resizable BAR bewusst ohne Initialisierung,
   Bare-Metal wie Gast (Q6, Q7, HIGH).
3. Reset nach VM-Stopp unzuverlässig (FLR/bus reset, giving up), Erzwingen des
   Bus-Resets führte zu sofortigem Host-Crash, Kaltstart dokumentiertes
   Gegenmittel (Q8, Q27, Q28).
4. CS10-Quelltextbefund: pciids.h enthält ausschließlich PF-IDs (E210, E211,
   E212, E216) ohne VF-Makros; xe_pci.c enthält SR-IOV-Codegerüst mit
   has_sriov=true für BMG. VF-Bindung am EL10-Standardkernel DATENLÜCKE, in P3
   über Probe-VF messbar (Q3).
5. SR-IOV ab Kernel 6.17, nur Arc Pro, PF default-on; sriov_admin-Sysfs ab 6.19,
   vram_quota ab 7.0; Quoten nur bei inaktiver VF änderbar, Fair-Default beim
   VF-Enable; Potenz-2-Rundung der Quota unverifiziert (Q15, Q22, Q24, Q26, Q33).
6. ELRepo kernel-ml unsigniert, Secure Boot muss dafür geopfert werden;
   MOK-Signaturalternative nur für kmod-Pakete (ELRepo-Wiki).
7. Ubuntu 26.04 LTS GA-Kernel 7.0, Ubuntu 24.04.4 HWE-Kernel 6.17, beide
   erfüllen die SR-IOV-Schwelle mit Secure Boot haltbar. Debian 13 Kernel 6.12
   ohne BMG-Pro-IDs, trixie-backports liefern Kernel 7.0.x signiert (Q2).
8. GuC-Zeitscheibenplanung (exec_quantum_ms, preempt_timeout_us,
   sched_priority) belegt VF-Scheduling-Overhead (Q15, Kernel-ABI-Doku).

## Ergänzende Matrizen (getrennt von der Nutzwertmatrix)

- Lizenzmatrix zur proprietären Lizenzlage Red Hat gegen Canonical.
- Produktfamilien-Matrix, Kriterium F2 Lizenzlage.
- Beide als Anlagen der Projektdokumentation geplant.

## Offene Datenlücken

- VF-Latenz erst mit aktiven VFs messbar, kein Messwert im Projektumfang.
- VF-Bindung am EL10-Standardkernel (P3, Probe-VF).
- Firmware- und Herstellerfrage der konkreten B60-Karte.
- Begriff GuC-Buffer-Interface nicht verifizierbar.
- EL10-Paketstand linux-firmware (GuC-Blob) am Gerät prüfen.
- Flat-CCS-VRAM-Rundungsfix (commit 818bebeb63dd) im EL10-Kernel offen (Q19).
- Alle GPU-Messwerte offen, nur CPU-Referenzen vorhanden.
- Dauerlaufstabilität der eigenen Umgebung: Annahme bis T4 (P8); Beleglage
  nur Community-Berichte (Issue 880 plus ein zweiter Thread), keine
  Herstellerquelle, kein eigener Messwert.
- B60-Leistung unter Windows und Compute-Nutzung einer VF im Windows-Gast:
  DATENLÜCKE, Livetest belegt nur Iris Xe auf dem Workbook.
- Arch-Zellwerte sind begründete Festlegungen auf Basis belegter Grundlagen
  (Rolling Release, sbctl, VC-4-Supportlage), keine Messwerte; Arch-spezifische
  Dauerlauf- und VF-Werte ungemessen.
- Arch-Derivate nur qualitativ als Familieneigenschaften geprüft, keine
  eigenen Zellwerte; die Arch-Spalte steht für die Familie.
- Firmennetz-IP der zweiten VM-NIC (P5); CPU-Angabe geklärt 23.11.2026: Core
  Ultra 7 270K Plus (Nutzerangabe), 265K-Reste in der Doku angleichen.

## Offene Aufgaben (nächste Schritte)

- Gewichte ab Fassung 5.3 festgelegt (G1 2, G2 1, G3 0,5, G4 1, G5 1,
  G6 3, G7 1, G8 2); P2 dokumentiert sie als Nutzereingabe.
- P1-Entscheidungssätze ausarbeiten.
- Doku-Canvases je Block erstellen (Erzeugungsprozess siehe KNOWLEDGE.md,
  Block 1 bis 3).
- P8-Messvorbereitung (Messpaarung, 10 warme plus 3 kalte Requests,
  Z1-Schwelle 4,0 s bei 256 Tokens).
- Bausteine A bis F: Entscheidungssatz plus Nutzwert-Matrix-Eintrag (A),
  Risikomanagement-Absatz (B), LXC-Anforderungsliste plus Rauchtest (C),
  Umschaltkriterien als geordnete Wenn/Sonst-Zweige (D), P6-Prüfpunktliste
  zweispaltig (E), Zeitplan-Mehraufwand gegen 2,0-h-Puffer (F).
- Fortsetzungs-Startprompt für den Folgewortchat:
  startprompt-matrix-fortsetzung.md in diesem Ordner.
