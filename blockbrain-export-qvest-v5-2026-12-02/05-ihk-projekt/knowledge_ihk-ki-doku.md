---
name: ihk-ki-doku
description: "IHK-Projekt KI-Inferenzplattform: Formvorgaben, Messdesign P8, Modellportfolio, Fahrplan 11.-21.12.2026, Abnahme, offene Punkte; plus Nutzwertmatrix GPU-Anbindung Fassung 5.5 (19.11.2026, Notenskala, Windows/Arch integriert, Scriptpaket außerhalb der N5-Bewertung) und Fortsetzungs-Startprompt"
display_name: "IHK KI-Doku (Entscheidungen)"
---

# IHK KI-Doku: Entscheidungen aus den Optionsblöcken (17.11.2026)

Grundlage: Antrag 5.0 (DOCX, 17.11.2026) und Projektauftrag Qvest Mainz; Chat
"Schreiben 01-01-PROJEKT IHK DOKU ABLAUF TESTABLÄUFE", Startprompt Doku-Umsetzung.
Drei-Phasen-Arbeit: Optionsblöcke (fertig), dann Fahrplan plus Grobstruktur zur
Abnahme, dann Artefakte (Kapitel-Canvases, DOCX, XLSX, Abnahmeprotokoll).

## Verbindliche Formvorgaben (IHK Rheinhessen, verifiziert 17.11.2026)

- Quelle: ihk.de/rheinhessen Prüfungshinweise IT-Berufe (VO 2020), Nr. 6637558.
- Reine Dokumentation 10 bis 12 DIN-A4-Seiten, zuzüglich Inhaltsverzeichnis,
  Literatur- und Quellenverzeichnis, Anlagen. Ein PDF über das Azubi-Infocenter.
- Arial 11 oder ähnlich, Blocksatz, 1,5-fach, Ränder links/oben 3,5 cm,
  rechts/unten 2,5 cm.
- Beizufügen: Anlage "Projektdokumentation IT-Berufe", eidesstattliche Erklärung.
- Quellenverzeichnis alphabetisch und durchnummeriert; Internetquellen mit
  vollständiger URL. Präsentation max. 15 Min, Präsentation plus Fachgespräch
  max. 30 Min, Beamer HDMI, USB-Backup, Berichtsheft unterschrieben mitbringen.

## Block 1 bis 3: Struktur, Stil, Werkzeugkette

- Kapitelgerüst: stringent-lineares IHK-Standardgerüst nach Wirkungsfluss
  (Prüfer-Ruf: einfach und geradlinig). Phasenbezug platzsparend als Phasenlabel
  in den Kapitelüberschriften, keine eigene Zuordnungstabelle.
- Z1-Basis: verbindlich ist Antrag 5.0, Antwortbeginn unter 4,0 s bei 256 Tokens
  Eingabelänge. Die Schwelle 3,0 s der Projektanweisung 01-01 ist in 00-ki.conf
  bei der Script-Anpassung auf 4,0 s zu korrigieren.
- Ich-Form durchgängig (üblich; IHK schreibt keine Form vor).
- Zitierweise: Harvard (Name, Jahr) im Fließtext plus nummeriertes,
  alphabetisches Verzeichnis (IHK-Vorgabe bleibt erfüllt).
- Glossar nur als Anlage. Messwerte: Herkunftsspalte in jeder Messtabelle;
  offene Messungen im Kerntext als offene Messung benannt, nie schätzen.
- Erzeugungsroute: Canvases plus Generator (wie Antrag-DOCX), finale DOCX plus
  PDF-Export. Ein Canvas je Block (Planung, Umsetzung, Test und Messung,
  Abschluss). Versionsführung: nur Datum als Stand je Canvas. Nummerierung:
  kapitelweise (Tabelle 3.1, Abbildung 5.2) plus Verzeichnisse.

## Block 4: Variantenmatrizen

- Nutzwertanalyse: Gewichtungsfaktor je Kriterium (vor Bewertung festgelegt)
  mal Punkte 1 bis 10, Summe je Variante. Kein amtlicher IHK-Standard; üblich
  ist diese gewichtete Punktebewertung.
- Darstellung: nur Matrix mit gewichteter Summenzeile plus ein
  Entscheidungssatz. Inferenz-Stack mit sechs Kriterien inklusive
  API-Kompatibilität.
- Vorarbeit: Matrizen aus Vorarbeit übernehmen und in P2 bis P4 aktualisieren;
  Vorbefunde mit Herkunftsangabe in den Zellen. Entscheidungssätze müssen in
  P2/P3 verortet bleiben (Genehmigungsbeschluss). Anpassung zählt zur
  Prüfungszeit (Fußnote des Antrags).
- Verwurf-Textbausteine aus Vorarbeit, in P2/P4 der Doku: Toolkit/benchmark_app
  (misst Einzelinferenzen, nicht autoregressive Generierung), native
  OVMS-Installation (kein Distro-Paket, RedHat-Binärpaket nur bis RHEL 9,
  OpenSSL-1.1-Abhängigkeit), Docker (bewertet, über Quadlet-Bootfestigkeit
  verworfen).

## Block 5: Messdesign P8

- Messpaarung: OVMS-REST-Dienstmessung gegen GenAI-LLMPipeline-Rohmessung
  direkt auf dem GPU-Device. Parameter beider Reihen identisch: Eingabelänge
  256 Tokens, max_tokens 100.
- Stichprobe (Assistentenentscheidung): 10 warme Requests plus 3
  Kaltmessungen (Ladephase rund 45-49 s laut Vorarbeit getrennt ausweisen).
- Kennzahlen: Median, Minimum, Maximum je Reihe; Einzelwerte im Messlog,
  Auszüge im Anhang.
- RAM-Verlauf: viertelstündliche Erfassung, im Dauerlauf-Logging, plus
  Eckpunkte vor Erstinferenz, nach Gewichtheadung, nach letztem Request.
- Dauerlauf Z2: Inferenzprobe alle 5 Minuten mit geloggtem Antwortbeginn,
  288 Proben über 24 h, automatische Auswertung am Ende. Kein separater
  Erreichbarkeits-Heartbeat.

## Block 6: Umsetzungsumgebung

- Distribution: AlmaLinux 10.3 "Mauve Lion" (Nutzerentscheid). Ubuntu Studio LTS
  verworfen (Multimedia-Desktop-Distribution, Vorarbeit EL10-basiert, frühere
  Nutzerentscheidung 26.10.2026 hatte es gestrichen). Verfügbarkeit verifiziert
  17.11.2026: 10.3 stable seit 16.11.2026, ISOs auf den Mirrors
  (almalinux.org-Blog, Andrew Lukoshko, 16.11.2026). Kernel
  6.12.0-264.16.1.el10_3. Container-Stack weicht von Vorarbeit ab: Podman 6
  (Netavark einziges Netzwerk-Backend, SQLite statt BoltDB, pasta statt
  slirp4netns für Rootless, Firewall-Verwaltung nftables statt iptables;
  Vendor-Defaults wandern von /etc/containers nach /usr/share/containers,
  /etc/containers behält Vorrang). Prüfpunkte P6: Quadlet-, kinetwork- und
  Pasta-Befunde aus Rocky 10.2 (Podman 5.x) gegen Podman 6 gegenprüfen;
  Treiberkette (xe, compute-runtime, level-zero) auf neuem Kernel verifizieren,
  gleiche Kernel-Major-Version 6.12. Fallback Alma 10.2 bleibt Rückzug.
- Hypervisor: Proxmox VE 9.2 mit VFIO-Passthrough-Vorarbeit.
- Partitionierung: LVM, Root 100 GB, Home 300 GB, Swap 16 GB.
- Netz: dual-homed. NIC 1 statisch Rack-Segment 10.10.30.10/16 (interner
  KI-Pfad, Vorarbeits-Netzmodell). NIC 2 statisch Firmennetz 192.168.60.0/24
  als Bezugssegment für Anwender. Rich Rules je NIC für 8000/tcp und
  3000/tcp. Löst die Vorarbeits-Inkonsistenz (KI-Endpunkt aus Firmennetz
  unerreichbar). Konkrete Firmennetz-IP offen, in P5 vergeben und in
  00-ki.conf festschreiben.
- Betrieb: Rootless Podman, kinetwork, OVMS-Quadlet, Open-WebUI-Quadlet
  (Vorlage Skript 2 Rev. 4.1), UserNS keep-id plus User 1000:1000.

## Block 7: Modellportfolio

- Quantisierung: int4-ov (Antragsbasis; Projektauftrag nennt int8 für 7B/8B,
  Antrag gewinnt).
- Hauptmodell (Muss, Klasse 7B/8B): OpenVINO/Mistral-7B-Instruct-v0.3-int4-ov,
  Apache 2.0, mit allen Vorarbeits-Befunden.
- Kann-Modell (12B/14B): CelesteImperia/Mistral-Nemo-12B-Instruct-OpenVINO-INT4,
  Apache 2.0, erprobt, CPU-Referenz 2,78 Tokens/s als GPU-Vergleichsbasis.
- Kein separater Fallback (wäre identisch mit Hauptmodell). Ausweichkandidaten
  nur als Matrix-Einträge: OpenVINO/Qwen2.5-7B-Instruct-int4-ov,
  OpenVINO/Qwen3-8B-int4-ov (beide Apache 2.0, HF verifiziert 17.11.2026),
  OpenVINO/Qwen2.5-14B-Instruct-int4-ov.
- 00-ki.conf: Default/Fallback-Logik drehen (Muss-Modell Mistral-7B,
  Kann-Modell Nemo-12B); Z1-Schwelle 4,0 s.

## Block 8: Projektfahrplan (Nutzerentscheidungen)

- Dauerlauf: Start Fr 18.12. 12:00, Ende Sa 19.12. 12:00. Nach Laufende bis
  Montag früh voller Neustart-Slot, falls Z2 scheitert.
- Tageslasten (Summe 38,0 h, alle Tage <= 8,0 h, GP 2,0 h unverbucht):
  Fr 11.12. P1 4,0; Mo 14.12. P2 4,0; Di 15.12. P3 plus P4 5,0 (M1);
  Mi 16.12. P5 plus 2,0 h P6 6,0; Do 17.12. P6-Rest plus P7 7,0;
  Fr 18.12. P8 4,0 (Messreihen morgens, Dauerlauf-Start 12:00);
  Sa 19.12. Kalenderzeit Laufende 12:00, Rest Wochenende Puffer;
  Mo 21.12. P9 plus P10 8,0, Abgabe.
- Rohfassung: fester 30-Minuten-Slot am Tagesende, innerhalb der Phasenstunden.
- Puffer 2,0 h bleibt unverbucht als Reserve.

## Block 9: Abnahme und Übergabe

- Protokoll: klassischer Rahmen mit Anmerkungsfeldern, Kriterienmatrix Z1 bis
  Z5 als Anlage darin. Wird als Formular-Artefakt gebaut.
- Einweisung: nur Admin-Einweisung (Auftraggeber plus interne IT), im
  P9-Rahmen.
- Beteiligte: Helmchen verpflichtend (Abnahme seine Rolle laut Auftrag);
  Begleitung wer Zeit hat (Albayrak oder interne IT); Anwesenheit ins
  Protokoll.
- Übergabegegenstände (Assistentenfestlegung): laufende Plattform,
  Projektdokumentation, Scriptpaket mit Ablaufdoku, Admin-Referenz,
  API-Schlüssel getrennt übergeben, Abnahmeprotokoll. IHK verlangt formal nur
  die dokumentierte Übergabe (§ 20 FIAusbV: übergeben) plus Abnahmeprotokoll
  als Z5-Nachweis.

## Block 10: Reflexion und Fachgespräch

- Reflexionskapitel: eine halbe bis ganze Kernseite am Doku-Ende.
- Präsentationsfolien: ja, 8 bis 12, deckungsgleich zur Doku; Bau außerhalb
  der Prüfungszeit (Präsentation ist separater Prüfungsteil).
- Fragenkatalog: voll, 25 bis 30 Fragen mit Antwortlinien, thematisch
  gegliedert, internes Arbeitsmittel.
- Vier Kernantwortlinien je halbe Seite mit Belegen: SR-IOV-Abgrenzung,
  Toolkit-Verwurf, native-Verwurf, Docker-Vergleich.

## Block 11: Design

- Optik: Hybrid. Neutraler Satz, Orange #F05012 nur im Titelband und in
  Tabellenköpfen. Kein Teal.
- Schrift: Arial 11 exakt nach IHK-Vorgabe (kein Inter).

## Block 12: Sicherung

- Eigener Wissensordner ihk-ki-doku (dieser Ordner). Messwerte aus P8 werden
  nach der Messung ergänzt.

## Nutzwertmatrix GPU-Anbindung (Fassung 5.5, 19.11.2026)

- Vollständiger Stand inklusive Änderungsprotokoll, Kernbefunden und
  Datenlücken: nutzwertmatrix-gpu-anbindung.md in diesem Ordner.
- Struktur: zwei Tabellen nach Zweig (Passthrough, SR-IOV), je acht
  Kriterien N1 bis N8, je fünf Spalten (Alma, Ubuntu, Fallback LXC,
  Windows, Arch). Skala ab Fassung 5.4: Schulnotenstufen ++ (5, höchster
  Wert) bis -- (1, nicht vorhandene Merkmale), Maximum 57,5;
  Umrechnungsregel aus den Nutzereingaben der Skala 1 bis 10 dokumentiert
  (++ für 9 bis 10, + für 7 bis 8, o für 5 bis 6, - für 3 bis 4, -- für
  1 bis 2; 9,5 zu ++). Gewichte (Fassung 5.3): G1 2, G2 1, G3 0,5, G4 1,
  G5 1, G6 3, G7 1, G8 2, Summe 11,5; bis 5.2 Gleichgewichtung je 1.
  API-Kompatibilität auf Nutzeranweisung vom 19.11.2026 entfallen
  (identischer OVMS-REST-Dienst).
- Gewichtete Summen Fassung 5.5 (Notenskala, Maximum 57,5): PT-Zweig
  PT Alma 48,0, PT Ubuntu 48,0, Fallback 44,0, PT Windows 40,0, PT Arch
  37,0; Alma und Ubuntu punktgleich, Reihenfolge über die Nutzereingaben
  5.3 aufgelöst (Alma 88,5 vor Ubuntu 86). SR-IOV-Zweig: Fallback 44,0,
  SR-IOV Ubuntu 41,5, SR-IOV Arch 35,5, SR-IOV Alma 34,5, SR-IOV Windows
  31,0; Arch überholt die Alma-Spalte, Windows zuletzt. Summen über
  Fassungen nur über Ränge vergleichbar; durch die gröbere Skala fallen
  Feindifferenzierungen zusammen.
- Gewichte ab Fassung 5.3 festgelegt (G1 2, G2 1, G3 0,5, G4 1, G5 1,
  G6 3, G7 1, G8 2); Zellwerte liegen vollständig im Matrixdokument.
  Gewichtungsbegründung: je Gewicht Bedingung aus dem Antrag plus
  Faktenbasis aus Testumgebung und Recherche, doku-fertig in
  gewichtung-begruendung.md (19.11.2026), inklusive internem
  Plausibilitätsvermerk. G3 0,5 ist über den Angabezustand von N3
  begründet (Nutzerklärung 19.11.2026): N3 beruht zum Entscheidungszeitpunkt
  nur auf Community-Berichten ohne Herstellerquelle, ist für die eigene
  Umgebung eine Annahme und wird erst mit T4 geprüft; Herkunftszeichen
  Annahme, Optionsrechnung G3 auf 1 ohne Rangfolgeänderung.
- Windows und Arch (19.11.2026, Nutzeranweisungen): zunächst als
  Erweiterungsmatrizen EM1/EM2 angelegt, ab Fassung 5.4 als Spalten in die
  Haupttabellen integriert (EM1/EM2 obsolet). Zellwerte begründete
  Festlegungen im Auftrag, Begründungen im Projektchat; ab Fassung 5.5
  Scriptpaket außerhalb der N5-Bewertung (Nutzerbegründung: bei Bedarf
  schnell nachbaubar), N5 nachbewertet (Windows o (3) und Arch + (4) im
  PT-Zweig, Windows - (2) und Arch o (3) im SR-IOV-Zweig); verbleibend
  nicht vorhanden mit 1 (--): N8 VC-4 (Windows). Belege: Intel Article
  000093216 (SR-IOV mit Windows- oder Linux-Gästen, Arc Pro B ab Treiber
  32.0.101.8306), ArchWiki Secure Boot (sbctl, Eigenkeys,
  Hardware-Vorbehalt), OVMS-Windows-Baremetal-Pakete v2026.4.1 plus
  Livetest (Iris Xe), B60-WHQL-Treiber 32.0.101.8976. Beleg VC-4
  (nachgetragen 19.11.2026, Nutzerquelle): Crestron Virtual Control
  Release Notes 4.0005.00068, VC-4 offiziell auf Red Hat, Rocky Linux,
  Alma Linux (je 8.x bis 10.x), Windows nicht unterstützt; belegt N8
  Alma und den N8-Windows-Abschlag (--, 1).
- Linux-Familien (19.11.2026, Nutzeranweisung, ohne Wertänderung): je
  Variante dokumentiert: Alma RHEL-Familie (rpm, dnf), Ubuntu
  Debian-Familie (deb, apt), Fallback LXC auf Debian-Basis des PVE-9.2-
  Hosts (Kernel 7.0, Container teilt Host-Kernel), Arch eigene
  Rolling-Familie (pacman), Windows keine (Windows NT, WHQL).
  Arch-Derivate qualitativ geprüft: Manjaro (Rolling, eigene Repos mit
  verzögerten stabilen Zweigen, systemd), EndeavourOS (nah an Arch),
  CachyOS (CPU-optimierte Pakete), Garuda (Rolling, Zen-Kernel), Artix
  (ohne systemd, Quadlet entfällt); keines hebt die Freeze- oder
  Secure-Boot-Blocker auf, daher keine eigenen Spalten. Belege:
  Wikipedia Manjaro/Garuda/Artix, artixlinux.org.
- Gesamtmatrizen je Zweig (19.11.2026, Nutzeranweisung, ohne Wertänderung):
  zwei Gesamtmatrizen, je Architekturzweig eine Matrix über alle fünf
  Varianten mit Familien-/OS-Kennung in Klammern (RHEL, Debian, Arch,
  WinNT), Fallback LXC (Debian) als Vergleichsspalte in beiden. Die
  zwischenzeitlich gebaute zweigübergreifende Einer-Matrix ist nach
  Nutzerkorrektur zurückgezogen; PT/SR-IOV-Trennung bleibt erhalten,
  Ränge je Zweig. Passthrough-Zweig: PT Alma und PT Ubuntu je 48,0 vor
  Fallback 44,0 vor PT Windows 40,0 vor PT Arch 37,0. SR-IOV-Zweig:
  Fallback 44,0 vor SR-IOV Ubuntu 41,5 vor SR-IOV Arch 35,5 vor SR-IOV
  Alma 34,5 vor SR-IOV Windows 31,0. IHK-Form: kein amtlicher Standard;
  üblich und Prüfer-freundlich ist je Entscheidungsebene eine Matrix mit
  gewichteter Summenzeile plus ein Entscheidungssatz (A4-Lesbarkeit,
  Wirkungsfluss, 10-12 Kernseiten).
- Fallback LXC als Mittelweg (19.11.2026, Nutzerbewertung, ohne
  Wertänderung): architekturneutral zur GPU-Nutzungsfrage; umgeht die
  VFIO-Gastproblemkette (Issue 880) und die SR-IOV-Abhängigkeitskette
  (VF-Treiber, Kernel-Schwellen, Quotas), da der Host-Kernel (PVE 9.2,
  Kernel 7.0) die Karte direkt mit xe betreibt. Wertgleiche Spalte in
  beiden Gesamtmatrizen (je 44,0) ist Begründung, nicht Redundanz;
  Schwächen (N8 -- VC-4/Partitionierung verschlossen, N7 o bootfester
  Betrieb) sind zweigunabhängige Container-Eigenschaften. Doku-Route:
  Fallback einmal einführen, in beiden Matrizen referenzieren.
- Belegte Faktenlage (Issue 880, ReBAR-Pflicht, CS10-Quelltext, Kernel-Schwellen)
  mit Quellenverweis im Matrixdokument; Recherchetiefe in der Canvas
  xe-b60-passthrough-vertiefung (Q1 bis Q33).
- Fortsetzungs-Startprompt für den Folgewortchat:
  startprompt-matrix-fortsetzung.md in diesem Ordner. Der Hinweis, die
  Fassung-5-Tabellen vor dem Senden mit Zellwerten einzufügen, ist obsolet:
  Die Zellwerte liegen ab Fassung 5.2 im Matrixdokument.

## Antragwechsel (26.11.2026, Chat J, Antwort #009.12)

Nutzerangabe: Antrag 5.0 wurde noch nicht bei der IHK eingereicht. Nutzerentscheidung: Der Antrag wird vor Einreichung ersetzt; Ziel ist ein neues betriebliches Individualprojekt ohne AV-Rack- und Original-Kontext-Bezug. Kandidat ist die Benchmark-Linie aus Chat J (LXC plus Arc-Pro-Karte plus NPU, OVMS, Qwen3.8-27B-int4-ov, Qwen3-30B-A3B-Instruct-2507-int4-ov, NPU-Modelle Qwen3.5-9B und Qwen3-VL-4B-gq), siehe phase3-stack-diversifikation.

Offene Konflikte bei Übernahme der Benchmark-Linie als IHK-Projekt: Die Nutzerentscheidung rein theoretisch und datumsfrei (Chat J, #009.3) kollidiert mit der IHK-Pflicht zur realen, nicht-fiktiven Durchführung; ebenso die Positionierung Benchmark ausserhalb der Abnahmekriterien (wäre dann selbst Prüfungsgegenstand mit neu zu definierenden Abnahmekriterien). Entscheidung des Nutzers ausstehend.

Prüfungsrechtliche Basis für den Neuentwurf: fiktive Projekte unzulässig und Genehmigung des Antrags vor Durchführungsbeginn nötig (IHK Rhein-Neckar, Dokumentation betriebliche Projektarbeit); FI-SI Bearbeitungszeit 40 Std. (Hinweise betriebliche Projektarbeit IT-Berufe, Ausbildungsordnung); bis 10 Prozent Unterschreitung erlaubt, Zeitüberschreitung führt zur Ablehnung (Merkblatt IHK Nürnberg); Einverständnis des Ausbildungsbetriebs und betrieblicher Projektauftrag Pflicht (IHK Braunschweig, Genehmigungsverfahren); Ausgangssituation, Projektziel, Zeitplanung Pflichtfelder (IHK Rheinhessen, Prüfungshinweise Nr. 6637558).

Themenfestlegung (Chat J, Antwort #009.13, Nutzerentscheidung): Neues Antragsthema steht fest: Ermittlung der Leistungsfähigkeit lokaler Inferenzmodelle zum Produktiveinsatz für Coding, Scripting, Q-SYS-Schematic-Designing, Simpl# und vergleichbare Entwicklungsaufgaben. Antragsentwurf 6.0 als Canvas angelegt (Projektbezeichnung, Ausgangssituation, Ziel, Aufgabenkorpus mit vier Kategorien und objektiven Prüfkriterien, Modellkandidaten, Nutzen, 40-Stunden-Zeitplanung als Stundenblöcke, Abgrenzung FI-SI Systemintegration). AV-Bezug nur noch als Anwendungsdomäne des Aufgabenkorpus, nicht als Infrastrukturkontext. Technische Basis: Benchmark-Konzept aus phase3-stack-diversifikation (GPU-LXC mit Qwen3.8-27B und Qwen3-30B-A3B, NPU-Ausbaustufe Qwen3-VL-4B-gq, 9B-NF4 als dokumentierter Fehlversuch). Kalendarische Fristen, Betreuer und Ist-Situationssätze im Entwurf als Platzhalter offen.

Nutzererweiterung (Chat J, Antwort #009.14): Thema zusätzlich auf Compliance getrimmt: Einhaltung der EU-DSGVO (örtliche Fundstellen: Art. 28 Auftragsverarbeitung, Art. 44 ff. Drittlandübermittlung, EUR-Lex ELI-Einzelnormen; Paraphrasen, Volltextzitate erst bei Doku-Finalisierung, amtlicher Volltextabruf während Fetch-Störung nur teilweise möglich) und Schutz kundenexklusiver Entwürfe als Geschäftsgeheimnisse (§ 2 GeschGehG, gesetze-im-internet). Antragscanvas um Abschnitt Compliance-Anforderungen erweitert: Trennung DSGVO (personenbezogene Daten) von GeschGehG (Betriebs- und Geschäftsgeheimnisse) als erwartbare Fachgesprächsnachweisfrage; Kundenvertragsklauseln als Annahme offen.

Tagungsergebnis (Chat J, Antwort #009.15): 72-Stunden-Tagung als Canvas (tagung-72h-projektvergleich) mit vier Panels nach Nutzercommission: 10 Ausbilderstimmen Stufen 1 bis 6, IHK-Ausschuss 5 Stimmen Stufen 4,4,5,5,6, Compliance-Team Stufen 5,6,7, getrennt davon zwei isolierte Stufe-7-Experten (KI-Inferenz, Compliance) mit Schulnoten. Leitfrage: ist das neue Produktiveinsatz-Projekt stärker als die gekürzte Benchmark-Variante. Ergebnis: Projekt A (Produktiveinsatz-Evaluierung mit Compliance-Sockel) Noten 2 und 2, Projekt B (reiner Device-Benchmark) Noten 3 und 4; Stimmbild Ausbildungsstab 8 zu 2, Ausschuss 5 zu 0, Compliance 2 zu 0, jeweils für A als Antrag. Kernbefund: B ist kein echter Konkurrent, weil A den Infrastrukturkern von B enthält, B geht als Messdesign-Anhang in A auf. Dissens festgehalten: Senior-Fachprüfer und Alt-Ausbilder sehen in der methodischen Reinheit von B eine höhere Fachgesprächstiefe. Zwei Prüfnachzüge für A vor Einreichung benannt: Kundenvertragsklauseln und dokumentierte Netzabtrennung. Alle Urteile als Einzelmeinungen gekennzeichnet.

Nachgang-Definition (Chat J, Antwort #009.16, Nutzerentscheidung): erster Produktiveinsatz der lokalen Inferenzplattform nach Projektende ist das Barco-Videowall-Ökosystem für das Leitstellensystem Stadt Frankfurt am Main (CTRL-API-Nutzung, Hintergrundkarussell-Streams für 6 Wechsel-Desks). Reiner Nachgang, nicht Prüfungsgegenstand des Antrags; Spezifikation und Konzept im Ordner barco-ctrl-api (bericht-und-scripte.md) und im zugehörigen Canvas festgehalten. Konsequenz für die Doku: der Kunde wird in Antrag, Doku und Präsentation nicht namentlich genannt, anonymisiert als Leitstellenkunde; Begründung: Vertraulichkeit kundenexklusiver Systeme ist zugleich das tragende Nutzenargument des Projekts (Selbstwiderspruch vermeiden).

- [Startprompt Antrag 6.0 und Projektauftrag neu](./startprompt-antrag-neuaufbau.md): Aufgaben-Template (System plus Benutzer) nach prompt-vorlagen für den Chat, der beide DOCX (Antrag Neufassung, Qvest-Projektauftrag) auf das Produktiveinsatz-Thema umbaut; enthält Lesereihenfolge, Skills (userLibrary, canvas, artifacts, document-review, qvest-docs, qvest-tone, knowledge-mutations), Konnektor-Hinweis (unified_search/web_search nur für Z4-Cloud-Preisbasis) und alle feststehenden Strukturentscheidungen (Kategorie 5 als Kann, 40-Stunden-Umbau, Messdesign-Anhang, Compliance-Sockel, Anonymisierung Leitstellenkunde, neuer Titelvorschlag), erstellt 26.11.2026 (Chat N, Antwort #013.8).

Auftragstext-Entwurf Projektauftrag (Chat N, 26.11.2026, Antwort #013.9, Nutzervorgabe Systemwelten): Projektauftrag-Auftragstext formuliert; Anwendungsdomänen-Liste auf Kurzform gekürzt. Volltext: Projektbezeichnung: Konzeption und produktive Bereitstellung einer lokalen KI-Inferenzplattform für die Entwicklungsaufgaben des Betriebs in den Systemwelten von u. a. Crestron, Q-SYS, Extron, VuWall und Barco. Auftrag: Konzeption und produktive Bereitstellung einer lokalen Inferenzplattform auf der bereitgestellten Serverplattform mit Intel Arc Pro B60 (24 GB VRAM). Der Inferenzdienst der GPU (OpenVINO Model Server) stellt int4-Modelle bereit und operiert als Container in einem LXC auf dem Hypervisor; die OpenAI-kompatible API des Dienstes steht neben dem internen Firmennetz bei Bedarf auch den virtuellen Maschinen des Hypervisors als Maschinenverbraucher zur Verfügung. Als lokale Einheit wird sichergestellt, dass personenbezogene Daten im Herrschaftsbereich des Betriebs verarbeitet werden und kundenexklusive Entwürfe als Geschäftsgeheimnisse im Herrschaftsbereich des Betriebs verbleiben. Der Auftragnehmer ermittelt die Leistungsfähigkeit lokaler Inferenzmodelle je Aufgabenkategorie und weist sie gegen die Nachweiskriterien Z1 bis Z5 des Projektantrags Version 6.0 nach; für die Wirtschaftlichkeitsbetrachtung nach Z4 gilt eine Nutzungsgrößenordnung von mindestens 100 Anfragen pro Tag, bestätigt mit Unterzeichnung dieses Auftrags. Der erste Produktiveinsatz nach Projektende erfolgt bei einem Leitstellenkunden (ohne Namensnennung). Vollliste der Systemwelten aus der Nutzervorgabe zur Referenz: Crestron, Q-SYS, Extron, VuWall, Barco, Matrox, Audinate/Dante, Shure, Avid, Biamp, Bose, Cisco und Poly, Blackmagic Design und AJA, Lawo, Riedel.

## Antrag 6.0 und Projektauftrag Qvest, Neufassung fertiggestellt (26.11.2026, Chat P, Antwort #015.2)

Beide Dokumente erzeugt und ersetzen die Fassung 5.0 beziehungsweise den Altauftrag; Altdokumente wurden nicht eingereicht. Auslieferung als Canvas-Inhaltsfassungen (antrag-6-produktiv-inferenz, projektauftrag-qvest-6-0) und als DOCX über die Artifact-Route (Projektantrag_6.0.docx, Projektauftrag_Qvest_6.0.docx). Konsistenzprüfung beider Dokumente gegen die Alt-Rest-Liste bestanden (kein Mistral-7B, keine 4,0-Schwelle als Z1, kein 38-Stunden-Plan, keine Zielklassen 7B/8B int8 und 12B/14B int4, kein Versions-5.0-Verweis, 270K Plus korrekt).

Nutzerentscheidungen des Chats: Projektbezeichnung Variante 1 verbindlich für beide Dokumente, identisch verwendet: Konzeption und produktive Bereitstellung einer lokalen KI-Inferenzplattform für Entwicklungsaufgaben (Coding, Scripting, Q-SYS-Schematic-Designing, Simpl#).

Inhaltliche Setzungen der Fassung 6.0: Feldgerüst des Antrags 5.0 beibehalten (IHK Pflichtfelder, Nr. 6637558), Abschnitt 2.2 Compliance-Anforderungen (Art. 28, Art. 44 ff. DSGVO getrennt von § 2 GeschGehG) als dokumentierte Erweiterung #009.14. Muss-Kriterien als vier Aufgabenkategorien mit objektiven Prüfkriterien, Prüfsatz je zehn Aufgaben, Erfüllung ab acht bestandenen Aufgaben je Kategorie (Festlegung, im Chat gekennzeichnet). Kann-Kriterien: Kategorie 5 Embed/Rerank-Paarmessung, Baseline-B-Zellen, K-Eigenexport per optimum-cli, NPU-Ausbaustufe Qwen3-VL-4B-int4-gq, zusätzliche Lastprofile. Entscheidungsabschnitt Inferenz-Stack, GPU-Anbindung (Passthrough, SR-IOV, LXC-Devicemapping; Nutzwertmatrix Fassung 5.5 referenzierbar mit Gewichtungsbegründung), Modellwahl inklusive dokumentiertem Fehlversuch Qwen3.5-9B-nf4-ov (NF4-Blocker auf 13-TOPS-NPU der Arrow-Lake-Klasse, belegt Intel-Spek und OpenVINO-NPU-Guide). Zeitplan 40,0 Stunden verplant, alle Pakete maximal 6 Stunden: P1 4,0; P2 3,0; P3 3,0; P4 3,0; P5 4,0; P6 5,0; P7 4,0; P8 6,0; P9 2,0; P10 6,0; Tageslasten Fr 11.12. bis Mo 21.12.2026 (4+5+6+6+5+6+8), Dauerlauf N8 als Nebenlauf ab Fr 18.12. abends, 24 Stunden Kalenderzeit. Z-Kriterien neu: Z1 Prüfsatzerfolg je Kategorie, Z2 Dauerlauf übertragen, Z3 Netz-/Compliance-Integration mit dokumentierter Netzabtrennung, Z4 Wirtschaftlichkeitsvergleich (Nutzungsgrößenordnung mindestens 100 Anfragen pro Tag, Auftraggeberbestätigung im Projektauftrag), Z5 Abnahme gegen Z1 bis Z4. Anhang A Messdesign, ausdrücklich nicht Prüfungsgegenstand; Referenz auf datumsfreies Testmatrix-Rahmenwerk der Vorarbeit. Qwen3.5-9B-NF4 außerdem im Antrag als Fehlversuch benannt; Open WebUI-930-MB-RAM-Angabe im Text als zu verifizierende Größe formuliert.

Z4-Preisbasis (belegt, Abruf 26.11.2026, offizielle Alibaba-Cloud-Model-Studio-Preisliste Model inference pricing): qwen3-30b-a3b-instruct-2507 (International-Preisliste, Non-Thinking) 0,20 USD je Million Eingabe-Tokens, 0,80 USD je Million Ausgabe-Tokens; qwen3-coder-30b-a3b-instruct 0,45 beziehungsweise 2,25 USD; Tokenzahlen je Anfrage aus den Prüfsatzläufen nach Z1, Preisverifikation am Abgabetag. Anschaffungswert rund 4.000 Euro aus der Vorbefassung übernommen, im Antrag mit Auftraggeber-Bestätigungsvorbehalt gekennzeichnet.

Offene Punkte dazu: Firmennetz-IP des Dienstes als Platzhalter (Vergabe in P5), konkrete Uhrzeiten des Blockplans und des Dauerlauffensters als offene Ist-Werte, Kundenvertragsklauseln und dokumentierte Netzabtrennung als Prüfnachzüge vor Einreichung (#009.15), globale Alternative der Preisseite (Global-Scope 0,108/0,431 USD) bei Bedarf als zweite Spalte in der Doku-Rechnung dokumentieren.

Endkontrolle nach Nutzeranweisung (26.11.2026, Antwort #015.3): Nutzerentscheidung, Aufbau, Umfang und Schreibweise strikt an den hochgeladenen Original-DOCX (Antrag 5.0, Projektauftrag Qvest) auszurichten. Beide finalen DOCX sind seither Klon-Pakete der Originale: nur document.xml neu, alle Formatteile unverändert (Antrag: Crestron Sans Pro, Orangeneingang, FFD6C9-Tabellenköpfe, D6DBE3-Gitter; Auftrag: Funnel Sans, Qvest-Logo aus Original-Media, INTERNAL-Label, Teal-Band, Footer). Tabellenraster und Abschnittsfolge 1 bis 12 deckungsgleich; Tageslasten vom Tableau in einen Satz überführt, Anhang A von neun Punkten auf einen Absatz gestraft, Muss-/Kann-Kriterien in Fließtext des Originals zurückgeführt. Einzige Aufbau-Zusätze bleiben Abschnitt 2.2 Compliance, Anhang A und der Hinweis auf die eidesstattliche Erklärung (alle Nutzerentscheidung beziehungsweise Formvorgabe Startprompt). Geprüft und bestanden: XML-Validierung, Paketintegrität, Logo vorhanden, Tabellenraster identisch, keine Alt-Reste (Mistral, 38,0, Zielklassen, Version-5.0-Verweis). Wortumfang Antrag 1895 gegen Original 1229, Auftrag 288 gegen 197; Mehrumfang vollständig auf Nutzerentscheidungsinhalt (vier Kategorien mit Prüfkriterien, Compliance-Sockel, Portfolio, Preisbasis, Nutzungsgrößenordnung) zurückgeführt, keine stilistischen Eigenwüchse. Build-Skript unter /home/user/work/build_docx.py (muss nach Umgebungsreset neu angelegt werden).

Nachtrag Nutzerentscheidung (26.11.2026, Antwort #015.4, überschreibt die Titelvariante): Projektbezeichnung in beiden Dokumenten umgestellt auf: Konzeption und produktive Bereitstellung einer lokalen KI-Inferenzplattform für Entwicklungsaufgaben (Planning, Designing, Coding, Scripting, Troubleshooting). Projektauftrag nennt zusätzlich die Herstellerwelten: Crestron, Q-SYS, Extron, VuWall, Barco, Matrox, Audinate/Dante, Shure, Avid, Biamp, Bose, Cisco & Poly, Blackmagic Design & AJA, Lawo & Riedel. Auftrag-Stack-Satz gekürzt (Qwen und OpenAI-API-Nennung entfernt): stellt int4-Modelle bereit; als Schnittstelle dient Open WebUI. Die vier IHK-Prüfkategorien Coding, Scripting, Q-SYS-Schematic-Designing, Simpl# samt Ist-Analyse, Muss-/Kann-Kriterien, Z1-Prüfsätzen und Anhang A bleiben im Antrag unverändert (Nutzerwahl aus drei Optionen). Hinweisdisziplin: "Open WebUI als API" ist fachlich ungenau (API liefert der OVMS, Open WebUI ist die Nutzerschicht); im Auftrag stand deshalb nur "als Schnittstelle dient Open WebUI", im Antrag bleibt die präzise Architekturbeschreibung.

Nachtrag Auftrag-Formulierung (26.11.2026, Antwort #015.6, Nutzerkürzung): Auftrag-Absatz im Projektauftrag ersetzt. Neu: Der Inferenzstack der GPU stellt int4-Modelle bereit und soll parallel auf dem Hypervisor als Container operieren, damit dieser als Hostinstanz ebenso Functions an die VMs teilen kann, wenn benötigt (SR-IOV-VF-Fähigkeit der B60 als Kann-Fähigkeit, P3-Entscheidung bleibt offen). Datensatz gekürzt zu: Als lokale Einheit wird so sichergestellt, dass personenbezogene Daten und kundenexklusive Entwürfe im Herrschaftsbereich des Betriebs bleiben. Entfallen im Auftrag: OVMS/Open-WebUI-Nennung, DSGVO/GeschGehG-Zitate, Anonymisierungsvermerk und der Langschluss beim Leitstellenkunden. Begründete Glättungen: Schutzgutlabel "als Geschäftsgeheimnisse" nur für die Entwürfe zutreffend, deshalb ohne Label im Auftrag (Antrag 2.2 trennt weiterhin); Anonymisierungspolitik bleibt in Antrag 2.1 verankert. Antrag unangetastet, nur der Projektauftrag wurde chirurgisch gepatcht (nur der Absatz-Run ersetzt, alle Formatteile unverändert).

Nachtrag Titel-Klammer und Herstellerwelt (26.11.2026, Antwort #015.7): Klammer beider Dokumente bereinigt auf sieben Tätigkeiten: (Planning, Designing, Coding, Scripting, Testing, Configuration, Documentation). Gestrichen: Troubleshooting (Nutzerentscheidung), Prototyping (Teilmenge Designing), Optimization (Teilmenge Testing), Commissioning und Support (geringer Modellanteil); Configuration blieb als AV-distinkte Tätigkeit drin. Herstellerwelt im Auftrag reduziert auf: u. a. von Crestron, Q-SYS, Audinate/Dante, Barco, VuWall und Extron (u.-a.-Formulierung deckt die gestrichenen Marken ab). Beide DOCX chirurgisch gepatcht, alle Formatteile unverändert, Prüfungen bestanden.

Nachtrag Ist-Analyse (26.11.2026, Antwort #015.8, Nutzererweiterung): Kategorie-Aufzählung in Antrag 2.1 erweitert und Zahlwort gestrichen: allgemeine Softwareentwicklung (Coding), betriebliche Automatisierung durch Skripte (Scripting), Erstellung von Dokumentation wie das Pflichtenheft, Entwurf von Schematics auf Q-SYS-Basis (Q-SYS-Schematic-Designing), Crestron-Programmierung mit Simpl#, Konfigurationen vor Inbetriebnahmen sowie das Supporting, u. v. m. Folgeanpassungen für Widerspruchsfreiheit: 2.1 Anwendungen und 3.1 Nutzen ohne Zahlwort, 2.3 Soll nun "vier geprüfte Aufgabenkategorien"; die explizite Nennung der vier Prüfkategorien in Einsatzgebiet, Muss-Kriterien und Z1 blieb unverändert. Nur Antrag gepatcht.

Nachtrag Strukturstraffung Kapitel 2/3 (26.11.2026, Antwort #015.9): Nutzerentscheidung, Abschnitte weiter zu verschmelzen. 2.7 (Notwendige technische Einrichtungen, Hardware-Spezifikationen bereits per Nutzerkürzung entfernt) als Label-Zeile ins 4. Projektumfeld überführt; 2.8 (Zu berücksichtigende Einschränkungen) mit 3.1 Nutzen verschmolzen zu "3.1 Nutzen und zu berücksichtigende Einschränkungen" (DSGVO-Güter nur noch einmal genannt, Hardware-Mitnutzung-Satz und Messdesign-Verweis entfallen, Messdesign bleibt als Anhang A erhalten). Kapitel 2 endet seither bei 2.6; offene Kennzeichnung: Pflichtbegriffe "Notwendige technische Einrichtungen" und "Zu berücksichtigende Einschränkungen" laufen jetzt als Label beziehungsweise geänderte Überschrift statt eigener Abschnitte. Bei Edits am Canvas kurzzeitig ein doppeltes 2.6-Heading entstanden, sofort korrigiert.

Nachtrag Portfolio-Kürzung (26.11.2026, Antwort #015.10): Nutzerentscheidung, der Absatz "Basisdienst und Modellportfolio" in 2.3 komplett zu entfernen (OVMS/WebUI/Quadlet-Beschreibung, Qwen3-30B-A3B-Generator, Qwen3.8-27B-VLM, Qwen3-Coder, NPU-Ausbaustufe, 24-GB-Sequenzbetrieb entfallen aus dem Antrag). Nur die instabile Variante bleibt als Einschränkung und steht jetzt in 3.1: Instabile Variante Qwen3.5-9B (NF4-Datentyp auf der NPU der Arrow-Lake-Klasse nicht verfügbar), als dokumentierter Fehlversuch geführt. Offene Kennzeichnung: 2.6 Kernaufgabe ("Generator- und Coding-Modell aus dem Portfolio") und Sachziel-Bullet ("Qwen-Klasse (int4)") referenzieren weiter ein Portfolio, das im Antrag nicht mehr aufgezählt ist; die Architektur steht nur noch im 4. Projektumfeld (Technologien-Zeile). Für die Projektdoku gilt weiterhin der volle Portfolio-Stand.

Nachtrag Zeitplan auf fünf Phasen und Technologie-Kürzung (26.11.2026, Antwort #015.11): Nutzerentscheidungen: 1) Technologien müssen nicht im Antrag genannt werden (Auswahl ist als Entscheidung mit Nutzwertanalyse angelegt); Zeile „Eingesetzte Technologien: Proxmox VE, LXC, Intel-GPU-Softwarestack, OpenVINO Model Server, Open WebUI" aus dem 4. Projektumfeld entfernt. Damit steht die Architektur nirgends mehr im Antrag; die offene Kennzeichnung aus #015.10 (Portfolio-Referenzen in 2.6 und Sachziel) besteht unverändert. 2) Serverplattform-Satz in 2.1 gekürzt auf „Als Serverplattform steht ein bestehender Rack-Server zur Verfügung." (Hardware-Spezifikationen ganz aus dem Antrag raus). 3) Zeitplan von zehn Phasen plus N8 auf fünf Phasen verdichtet, Nutzerwahl per Klärfrage: Phase 3 auf 13,0 h gekürzt, damit 37,0 h geplant plus 3,0 h Puffer (Rechnung 10+7+13+2+5=37; Zusammenlegungen: P1-P3 zu Phase 1, P4+P7 zu Phase 2, P5+P6+P8 zu Phase 3, Auswertung/Abnahme als Phase 4 mit 2,0 h, Doku als Phase 5 mit 5,0 h statt 6,0 h). Tabelle: Spaltenkopf nur „Ergebnis" (Meilenstein entfallen), je Zeile nur zwei Stichworte, keine N8-Zeile mehr. Unter der Tabelle nur noch der N8-Satz (Aufsetzen/Start in Phase 3, Auswertung in Phase 4); ZEIT_N1-Absatz komplett entfernt. Damit überschrieben: 6-Stunden-Obergrenze der Arbeitspakete, Tageslasten-Liste (4/5/6/6/5/6/8), Doku-6-h-Planung, Puffer 0,0; nur der Rahmen 11.12. bis 21.12.2026 und Dauerlauf als Kalenderzeit-Nebenlauf bleiben. Folgeanpassungen: 2.6-Referenzen „in P2"/„in P3" zu „in Phase 1"; Zeitziel-Bullet auf „in höchstens 40 Stunden Prüfungszeit". Antrag-DOCX chirurgisch gepatcht (Tabellen-Neubau aus Zeilen-Templates, XML valide, 6 Tabellen, keine Alt-Reste), Canvas synchron, Artefakt neu veröffentlicht. Projektauftrag unverändert (keine Phasen-Referenzen).

## Prüfer-Sicht-Anweisung und Zwei-Themen-Prüfrunde (26.11.2026, Chat R, #005/#017)

Chat-Anweisung Prüfer-Sicht (Nutzervorgabe, Teams-Tipps einer Kolleg:in, 26.11.2026, dauerhaft für Antrag, Doku und Präsentation): Form schlägt Projekt; die Prüfer wollen Kopf-Arbeit, nicht Handarbeit; gefragt sind geistige Leistungen (was als Fachmann entschieden wurde), nicht Durchführungszeiten wie vier Stunden Serveraufbau; die Reduzierung ist abgeschlossen, der Schwerpunkt liegt auf der theoretischen Arbeit; einer der Prüfer will alles einfach und stringent (geradlinig).

Zwei-Themen-Prüfrunde (26.11.2026, Chat R): Antrag 5.0 (Infrastruktur-Plattform) gegen Antrag 6.0 (Produktiveinsatz-Evaluierung). Verfahren: document-review je Antrag (Maßstab: Entscheidungshilfe 17.07.2025, zwei Ablehnungsbeispiele, Kolleg:in-Tipps, FIAusbV, IHK-Leitfaden FISI max 15 Prozent Doku, DIN 5008 freiwillig ohne Normpflicht), dann Redaktionsrunde Stufe 1 bis 6, dann drei Ausschüsse plus zwei isolierte Stufe-7-Experten. Ergebnis: 6.0 gewinnt (Ausschüsse 4:1, 3:0, 2:0; Experte stringent 4 gegen 2-3; SI-Fachprüfer 3 gegen 2). Empfehlung: Antrag 6.0 mit Projektauftrag 6.0 einreichen. Kritische Befunde 5.0: Doku 6,0 von 38,0 h = 15,8 Prozent über der Schwelle; Nebenlaufzeile N8 ohne Stundenwert und teils leere Ergebnis-Spalte im Zeitplanraster (Ablehnungsmuster verworrene Zeitplanung); int8/int4-Widerspruch zum Altaufttrag. Nacharbeiten 6.0 vor Einreichung: Zählfehler 2.6 (acht Kriterien angekündigt, sieben benannt), Fassungsverweis 5.5 streichen, offene Position Kundenvertragsklauseln 2.2 vorab klären oder als Phase-1-Prüfaufgabe, Fachbegriffe erläutern (SR-IOV, LXC, Devicemapping, NPU, iGPU, optimum-cli, Embedding/Reranker), Titel-Klammer auf deutsche Kurzform prüfen, Phase 3 (13,0 h) intern gliedern. Vollständige Runde im Canvas ihk-zwei-themen-pruefrunde. Quellen: FIAusbV (gesetze-im-internet.de/fiausbv), IHK Rheinhessen Prüfungshinweise Nr. 6637558, IHK-Leitfaden FISI AO 2020 Tr6 24.07.2026 (max 15 Prozent Doku), DIN 5008:2020-03.

## Antrag 6.1, Prüferfassung fertiggestellt (26.11.2026, Chat R, #005/#017)

Nutzerentscheidungen (26.11.2026, Chat R): 1) Titel-Klammer mit den sieben englischen Tätigkeitsbegriffen gestrichen; Projektbezeichnung jetzt: Konzeption und produktive Bereitstellung einer lokalen KI-Inferenzplattform für Entwicklungsaufgaben. 2) Achtes Nutzwertkriterium im Antrag ist Skalierungspotential durch PF-Host-Verbund (Verbund aus physischer Kartenfunktion am Host und virtuellen Funktionen in den Gästen), Kriterienzahl acht stimmt mit der Aufzählung. 3) Kundenvertragsklauseln-Abgleich gilt als erledigt; Satz samt Klammernote (offene Position) aus 2.2 gestrichen. 4) Ausgabeformat blieb offen, geliefert wurden beide Wege.

Fassung 6.1 erzeugt als Klon-Patch des hochgeladenen Antrags 6.0 (nur document.xml neu, alle Formatteile unverändert, Crestron Sans Pro, Orangeneingang, Tabellenraster identisch; orange Kernaufgabe-Hervorhebungen erhalten). Sieben Eingriffe: Kopfzeile Version 6.1; Titel ohne Klammer; 2.2 ohne Kundenvertragsklauseln-Satz; 2.3 int4 als komprimiertes Rechenformat erläutert; 2.5 Fachbegriffe erläutert (Embedding/Reranker, GPU, NPU, iGPU, optimum-cli, Bildverarbeitung); 2.6 GPU-Anbindung schlicht formuliert (beiden Variantenzweigen entfallen, SR-IOV/Devicemapping/Container erläutert); 2.6 Fassungsverweis 5.5 gestrichen, achtes Kriterium ergänzt. Auslieferung: Canvas antrag-6-1-prueferfassung (Textfassung) plus Projektantrag_6.1.docx über die Artifact-Route. Prüfungen bestanden: XML valide, Paket intakt, keine Alt-Reste (Fassung 5.5, offene Position, Planning-Klammer, Virtual Functions), 120 Absätze.

Titelwechsel (Nutzerentscheidung, 26.11.2026, Chat R, Antwort #017.21, überschreibt alle früheren Titelvarianten einschließlich #015.4): Verbindliche Projektbezeichnung in Antrag und Projektauftrag ist jetzt: Hypervisor-Infrastruktur mit On-Premise-Inferenz für sämtliche Operations- und Produktiv-Workloads. Umgesetzt als Klon-Patch je nur in document.xml: Antrag 6.1 neu veröffentlicht (Titel-Absatz ersetzt, 137 Absätze, alle anderen Paketteile byteidentisch), Projektauftrag als Projektauftrag_Qvest_6.1.docx neu veröffentlicht (Projektbezeichnung ersetzt, Klammer entfallen, beide Verweise von Projektantrag Version 6.0 auf Version 6.1 umgestellt; Funnel-Sans-Format, Logo und INTERNAL-Label unverändert). Canvas antrag-6-1-prueferfassung aktualisiert (Titel in Abschnitt 1, Änderungsprotokoll Punkt 8). Hinweis einmalig gegeben: Titel spannt weiter (sämtliche Operations- und Produktiv-Workloads) als der Antragsinhalt (vier Entwicklungskategorien; Auftrag-Auftragstext nennt Entwicklungsaufgaben); Stringenz-Prüfer könnte nachfragen, Nutzerentscheidung respektiert.

Designwechsel (Nutzerentscheidung, 26.11.2026, Chat R, Antwort #017.22): Projektantrag_6.1.docx trägt jetzt Qrange Variante 4 (Qvest CD 2025), umgesetzt als helle Dokumentvariante (Weiß-Basis mit Orange-Kopf; die Skill-Regeln erlauben für Dokumente die helle Form, solange die Textfarbe Off-Black bleibt). Zuordnung: Kopf- und Überschriftenbänder Qvest-Orange #F05012 mit weißer Schrift (unverändert); Tabellenkopfflächen #FFD6C9 zu Graugrün #E2E8E5, deren Text #334155 zu Off-Black #121111; Gitter #D6DBE3 zu Graugrün #E2E8E5; Summenzeilen #FFF7F4 zu #F0F3F2 (50 Prozent Weißmischung aus Graugrün, per CD-Regel abgeleiteter hellerer Wert); Akzenttext #C2410C (Untertitel 2.1 bis 3.1, Kernaufgabe-Markierungen) zu Qvest-Orange #F05012; Schrift Crestron Sans Pro zu Funnel Sans (948 Attributverweise, plus docDefaults in styles.xml und fontTable.xml; Ist Funnel Sans nicht installiert, greift in Word eine Ersatzschrift, Skill-Regel nennt Inter). Inhalt, Absatzzahl und Texte byteidentisch, nur document.xml, styles.xml, fontTable.xml geändert, alle übrigen Paketteile unverändert. Projektauftrag_Qvest_6.1.docx bleibt bewusst unverändert (Nutzerangabe: Qrange 4 nur für den Antrag). Canvas-Änderungsprotokoll um Punkt 9 erweitert. Hinweis einmalig gegeben: dunkle Vollflächen (Off-Black-Seitengrund) wurden für das IHK-Einreichdokument nicht gesetzt, da die helle Dokumentvariante die zulässige Dokumentform der Variante 4 ist.

PAO-Einträge erstellt (26.11.2026, Chat R, Antwort #017.23): Einreichweg bei IHK Rheinhessen ist das Azubi-Infocenter, Menü „Digitaler Projektantrag" (PAO), Feldstruktur FI-SI in sieben Blöcken (Projektbezeichnung, Projektbeschreibung in fünf Punkten, Einsatzgebiet, Projektumfeld, Projektphasen, Durchführungszeitraum, Projektverantwortliche; belegt: PAO-Beschreibung FI-SI Stand Januar 2025 und Prüfungshinweise IT-Berufe Nr. 6637558). Canvas pao-eintraege-antrag-6-1 enthält die Eintragetexte aus Antrag 6.1. PAO-Vorgabe: Arbeitspakete höchstens 6 Stunden, Dokumentation höchstens 8 Stunden; die fünf Antragphasen (P1 10,0; P2 7,0; P3 13,0; P4 2,0; P5 5,0) wurden dafür in zehn Pakete zerlegt, Phasensummen unverändert 37,0 von 40 Stunden (Empfehlung, im Antrag-DOCX noch nicht rückgespiegelt). Lücke: Telefonnummer des Ausbilders fehlt im Antrag und in den PAO-Einträgen, vor Einreichung ergänzen. Anlagen laut Prüfungshinweise: Anlage Projektdokumentation, eidesstattliche Erklärung, Berichtsheft.

Endverifikation und Entscheidungshilfe (26.11.2026, Chat R, Antwort #017.24): Nutzer lud Projektantrag_6.11.docx hoch (Kopfzeile weiter Version 6.1) und das IHK-Formular „Entscheidungshilfe zum Projektantrag" (Stand 17.07.2025). Befund: 6.11 ist inhaltlich identisch mit der veröffentlichten 6.1 außer einer Nutzeränderung in 2.6 (Kernaufgabe- und Kriterien-Absatz zusammengeführt, „Entscheidung in Phase 1."); Qrange-4-Design erhalten (13 Orange-Fills, 55 Graugrün, 13 Off-Black, 4 F0F3F2, Funnel Sans, keine Alt-Farben); Word-Rückspeicherung hat drei Leerabsätze ergänzt (140 statt 137) und Run-Formatierung konsolidiert (Funnel-Verweise 322 statt 948, ein Akzent-Run weniger). Entscheidungshilfe-Formular: 13 Prüfpunkte, dem Projektantrag zwingend beizufügen, Unterschriften Prüfling und Projektbetreuer; alle 13 Punkte gegen Antrag 6.11 verifiziert erfüllt (Doku 5,0 h = 12,5 Prozent, unter 15-Prozent-Vorgabe). Kanvas endverifikation-entscheidungshilfe (Qrange 4 dunkel, HTML, Qvest-Logo negativ) dokumentiert die Prüfpunkt-Tabelle mit Abschnittsverweisen auf Antrag und Auftrag, Konsistenzprüfung beider Dokumente und sieben Auflagen vor Einreichung (Entscheidungshilfe-Original beifügen und unterschreiben; Anhang A und eidesstattliche Erklärung klären; Anlage Projektdokumentation und Berichtsheft; Unterschriften Abschnitt 12 und Auftrag; Telefonnummer Ausbilder; Dateiname 6.11 zu 6.1 umbenennen; Funnel Sans auf Druckrechner). Gesamtstatus GRÜN.

OVMS-Stringenzfund neutralisiert (26.11.2026, Chat R, Antwort #017.26): Nutzer lud grafik.png hoch, eine Renderansicht der Phasentabelle aus seiner lokalen Antragsfassung. P3 lautet jetzt „Bereitstellung des Inferenz-Basisdienstes und der API"; OVMS und OpenVINO kommen in der Tabelle nicht mehr vor. Die Stack-Entscheidung liegt damit allein in 2.6, die Präjudizierung aus #017.25 ist behoben. Belegstand: Grafik-Upload per Bildanalyse verifiziert; die lokale DOCX-Fassung selbst wurde nicht hochgeladen und ist nicht eingelesen (Web-App-Zugriff). Verbleibende Lvl-7-Restpunkte: Titelspannung (dokumentierte Nutzerentscheidung), Singular „Entscheidung in Phase 1" (Mikrobefund), formale Rechtschreibungs-Endlektüre, Einreichungsauflagen (Anlagen, Unterschriften).

Kanvas entscheidungshilfe-pruefpunkte (26.11.2026, Chat R, Antwort #017.27): Markdown-Fassung der 13-Punkte-Tabelle der IHK-Entscheidungshilfe mit Befund und Abschnittsverweisen auf Antrag 6.11 und Auftrag 6.1, alle Punkte erfüllt; ergänzt die HTML-Endverifikation (endverifikation-entscheidungshilfe) um eine kopierbare Markdown-Tabelle.

Offene Folgepunkte: Nutzwertmatrix-Dokument: N8-Bezeichnung bei der Doku-Erstellung an die Antragsterminologie Skalierungspotential durch PF-Host-Verbund angleichen. Befund 26.11.2026: In der hochgeladenen Fassung 6.0 sind Anhang A (Messdesign) und der Hinweis auf die eidesstattliche Erklärung nicht enthalten, abweichend vom Protokollstand aus Chat P (#015.3); vor Einreichung klären, ob Anhang A beigefügt wird. Erledigt 26.11.2026 (#017.21): Projektauftrag trägt die neue Bezeichnung, Titel-Abgleich beider Dokumente abgeschlossen. Erledigt 26.11.2026 (#017.22): Antrag im Qvest-CD-Design (Qrange 4), bisherige Formvorgabe „Crestron Sans Pro und Qrange-1-Farben im Antrag" ist damit superseded.

## Offene Punkte (Stand 17.11.2026)

- CPU-Angabe geklärt 23.11.2026 (Nutzerangabe): Rack läuft mit Core Ultra 7
  270K Plus. Antrag 2.6 ist korrekt; restliche Doku angleichen bleibt offen.
- Firmennetz-IP der zweiten VM-NIC offen (P5).
- Alma 10.3: verfügbar, offener Punkt geschlossen (17.11.2026). Neu offen:
  Podman-6-Verhalten gegen Vorarbeits-Befunde in P6 gegenprüfen.
- Mistral-Preisbasis obsolet: Z4 der Fassung 6.0 rechnet gegen die Qwen-Klasse (0,20/0,80 USD je Million Tokens, Alibaba Cloud Model Studio, Abruf 26.11.2026); tagesaktuelle Verifizierung am Abgabetag bleibt Pflicht.
- Alle GPU-Messwerte sind DATENLÜCKE; nur CPU-Referenzen vorhanden.
- Anlagen zum Einreichen nicht vergessen: Anlage Projektdokumentation
  IT-Berufe, eidesstattliche Erklärung, unterschriebenes Berichtsheft.
