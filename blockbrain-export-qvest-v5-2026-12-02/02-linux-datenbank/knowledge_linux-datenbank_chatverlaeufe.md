# Verlauf der Linux-Gespräche und Entscheidungen

Chronologische Destillate der Linux-Chats (November 2026). Enthalten: Themenfluss, bewusste Entscheidungen und deren Begründung, Fassungsstände der Artefakte. Nutzername für Exporte anonymisiert (Regel 25.11.2026).

## Chat 1: Fedora-LTS-Frage bis 21-Systeme-Vergleich (Stand 16–20.11.2026)

Themenfluss: Frage nach Fedora als LTS-Variante (Ergebnis: kein LTS, ca. 13 Monate je Release) über ELRepo-Kernel-Pflege zu einer privaten Empfehlung (Linux Mint mit Cinnamon) und dann zum breiten Distributionsvergleich.

Bewusste Entscheidungen:
- Vergleichsbasis: 21 Systeme (Mint, TUXEDO OS, CachyOS, Bazzite, Fedora, Alma, Rocky, Leap, Tumbleweed, Ubuntu Desktop/Server/Studio, Kubuntu, Xubuntu, Lubuntu, MATE, Budgie, Cinnamon, Unity, Edubuntu, Kylin) mit 15 Spalten (System, Desktop, Basis, Profil, Zielgruppe, Support, Besonderheiten, Paketmanager, Repo-Ökosystem, GPU-Treibersupport, Gaming, LM Studio, OpenVINO, ROCm, CUDA).
- Alle „wie Ubuntu“-Verweise in konkrete Werte auflösen; persönliche Projektdaten aus der Tabelle entfernen; Verifikationsstatus je kritischer Zelle.
- Review als DocT&S-HTML (keine Critical Issues), Meeting-Brief und 3P-Update als separate Dokumente.
- Aufsatz als PCGH-artiger Artikel (DocT&S-Palette: Header Blau #0000FF, Experte Orange #FF9D0B, Hinweise Gelb #FFD21E, Noten-Rot-Tints #FF323D) mit Redaktionsrunde Stufen 1–6 (Praktikum, Produktberater, Hardware-Redakteur, Leiter Testlabor, Daten-Redakteurin, Chefredakteur) und Stufe-7-Experten (Mega-Linux-Nerd) mit 21 Einzelurteilen und Schulnoten.
- Skill it-av-vergleich erstellt (Bezugsabfrage, 6 Basisspalten, Spalten-Nachfrage mit 4 Optionen, Canvas-Tabelle, Regeln).

## Chat 2: Verifikationspass und Artikel-Nacharbeit (20.11.2026)

Verifikationspass über DeepWiki, GitHub, Figma, DataGouv, Cloudflare-Entwicklerplattform, Tavily, Scholar Gateway:
- Faktisch ergiebig: Tavily (TUXEDO-Debian-Beta 16.08.2026, Alma-CRB 09.09.2025, Rocky/Alma-EOL 31.05.2035, Leap 16.1 GA 03.11.2026, Ubuntu 26.04 bis 2031/2036/2041, Fedora 13 Monate), GitHub (Organisationen und Repos), DeepWiki (CachyOS-v3/v4-Repositories und Scheduler, Bazzite-Detailbefunde).
- Nicht einschlägig: Figma, DataGouv, Cloudflare (Scheinverifikation vermieden); Scholar Gateway dünn (Negativbefund dokumentiert).

Korrekturen aus dem Pass:
- Bazzite-Zelle „Treiber im Image“ präzisiert: offene Treiber im Standardimage, proprietäre NVIDIA-Treiber nur in NVIDIA-Images.
- Rocky/Alma-Support von „ca. 2035 (abgeleitet)“ auf „Ende Mai 2035 (belegt)“ gehärtet; Review-Finding entsprechend geschlossen.
- Fedora-Zeile: Desktop auf GNOME als Standard (Wayland) umgestellt, Cinnamon nur noch als Spin; Artikelstimmen angeglichen.
- Expertenurteil-Tabelle um Spalte „Würde einsetzen für“ erweitert (persönlicher Use-Case je System; Fußnote: Einzelmeinung, keine Kaufanweisung).

Bewusste Entscheidung Skill gegen Template (Beratung 20.11.2026): Skill statt Template, weil mehrstufige Ordnung mit Dateizugriff nötig ist; Rollen einzeln auf identischer, verifizierter Datenbasis aufrufen, Stufe-7-Experte separat ohne Redaktionsurteile (Kontaminationsvermeidung), Fazit gemeinsam. Evidenzbasis: Multi-Persona-Kollaboration hilft bei wissens-/begründungsintensiven Aufgaben, Rollen steuern Ton und Tiefe, nicht Faktentreue (Knowledge-Topic prompt-vorlagen, Zheng et al. 2024, Wang et al. 2023).

Umsetzung 20.11.2026: Skill „redaktionsrunde“ erstellt (SKILL.md plus rollen.md mit Aufgaben-Templates je Rolle). Linux-Datenbank als Wissensordner angelegt (diesen Ordner).

## Chat 3: Erweiterungsrunde Redaktionsrunde 2 (20.11.2026)

Neuer Canvas „Redaktionsrunde 2“: zunächst 28 Systeme (Arch-Familie, Debian-Lager, BSD, Randobjekte; Ubuntu auf Desktop/Server/Studio reduziert, Rubrik „riber“ als Annahme zu LibreELEC interpretiert), auf Nutzerwunsch ergänzt um die neun Nicht-Ubuntu-Rückkehrer aus Runde 1 (Mint, TUXEDO OS, CachyOS, Bazzite, Fedora, Alma, Rocky, Leap, Tumbleweed); Endstand 37 Zeilen. Neue Verifikate: Mint 22.3 auf 24.04-Basis (Mint 23 auf 26.04 erst für 12/2026 angekündigt), TUXEDO OS finale Debian-Beta, CachyOS-cuda-Paket im Repo, Bazzite-NVIDIA-Images, Nobara 44 unified ISO. Mint-Zeile in distributionen.md entsprechend korrigiert. Zweite Erweiterung auf Nutzerwunsch (23.11.2026): die neun offiziellen Ubuntu-Flavors aus Runde 1 zurück im Canvas (Kubuntu, Xubuntu, Lubuntu, Ubuntu MATE, Ubuntu Budgie, Ubuntu Cinnamon, Ubuntu Unity, Edubuntu, Ubuntu Kylin), Endstand 46 Zeilen. Neue Verifikate: Flavor-Support drei Jahre bis April 2029 auf 26.04-Basis (linuxconfig.org, LinuxStans, konsistent), Grundsystem 26.04 bis 05/2031. Artefakte-Absatz unten aktualisiert.

## Chat 3: Skill-Ausbau und Startprompts (20.11.2026, Nachmittag)

Bewusste Entscheidungen:
- Solo-Modus Stufe 7 im Skill verankert: bei „nur der Nerd“/„nur Stufe 7“ entfallen die sechs Rollen und die Synthese, Ausgabe als fünf Spalten (Variante, Urteil, Würde einsetzen für, Ausblick, Note) plus Kennzeichnungssatz.
- Quellenpass für den Stufe-7-Experten eingeführt: vor dem Urteil alle verfügbaren Quellen nutzen (Connectors, Knowledge, Bibliothek, Skills), nur tragende Fakten härten, Korrekturen als Beleg-Delta melden, keine stille Ersetzung der Datenbasis. Einzige Ausnahme von der Datenbasis-Bindung der Rollen.
- Stufe 8 abgelehnt: Stufen 1 bis 6 sind inhaltlich definiert, Stufe 7 ist die Sonderrolle; „mehr Quellen“ ist eine Prozesseigenschaft, kein Autoritätsniveau.
- Routing-Regel: fehlt eine tabellarische Datenbasis und soll eine entstehen, lädt der Skill zuerst it-av-vergleich; der Experte erzeugt keine Tabellen selbst.
- Trennregel für Solo und volle Runde: Solo-Stufe-7 nur als Vorschau in einem eigenen Chat, nie als Vorspann vor der vollen Runde im selben Kontext (Kontamination der Rollenstimmen).
- Zwei Startprompts für neue Chats erstellt und in diesem Ordner gespeichert: Solo-Test und volle Redaktionsrunde mit Artikel-Ausgabe.

## Artefakte (Fassungsstand 20.11.2026)

- Canvas „Distributionsvergleich“: Tabelle 21 Zeilen mal 15 Spalten, verifiziert, Annahmen gekennzeichnet.
- Canvas PCGH-artiger Artikel: Intro, Datenbasis, Paketmanager, Gaming, EdgeAI, eingebettete Tabelle, Redaktionsrunde, Expertenurteil-Tabelle mit 4 Spalten, Fazit, Fußnoten.
- Canvas „Redaktionsrunde 2“ (46 Systeme): Hauptabelle 15 Spalten mit Belegstatus-Chips, sechs Stufenkarten, Stufe-7-Experte mit Quellenpass und Beleg-Delta, Expertentabelle 5 Spalten, Synthese mit Dissens, Faktenliste.
- Canvas Review, Meeting-Brief, 3P-Update: DocT&S-HTML.
- Skill it-av-vergleich und redaktionsrunde.
- Dieser Wissensordner Linux-Datenbank.

## Anonymisierungsregel für diesen Ordner

Vom Nutzer entschieden (20.11.2026): Daten aus der Arbeit nur anonymisiert aufnehmen; nur Ergebnisse, Messwerte und Wege speichern; Firmennamen, Kundendaten, interne IP-Netze, Host- und Benutzernamen sowie Projektkennungen nicht übernehmen. Vollständige, nicht-anonymisierte Projektstände verbleiben in den bestehenden Projektwissensordnern.

## Chat 3: Erweiterungsrunde 37 Systeme und Privat-PC-Beratung (20. bis 23.11.2026)

Themenfluss: Erweiterung um 28 neue Varianten (unter anderem FreeBSD, OpenWrt, ReactOS, LiberNT, Red Star OS, Lindows, Zorin, MX, Nobara, SteamOS, NixOS, Void, Gentoo) als eigener Canvas, danach Zusammenführung mit den Zeilen des ersten Vergleichs auf 37 Systeme, Solo-Modus Stufe 7 mit zusammengeführter Expertentabelle, dann Beratung für einen privaten Gaming-PC (i7-12700K, 64 GB, Radeon 9070 XT, Gaming plus KI-Nebenbei) und Kürzung der Expertentabelle auf die vier Bewerber für dieses Gerät.

Bewusste Entscheidungen:
- Erweiterungs-Canvas (Typ table): 15 Spalten identisch zur 21-Systeme-Tabelle, Zellstatus B/A/U/E je Zelle, Sortierung Desktop (21 Zeilen), Server (7), Nische (9); Ubuntu gemäß Vorgabe auf Desktop, Server und Studio reduziert, die neun Ubuntu-Flavors bleiben draußen.
- Listeneintrag "riber" war keiner Distribution zuordenbar, per Rückfrage geklärt als LiberNT.
- Solo-Modus Stufe 7 unverändert: nur der Nerd, Quellenpass vor dem Urteil, Beleg-Delta vor der Tabelle, Kennzeichnungssatz darunter.
- Expertenurteil-Canvas: erst Gesamturteil über 37 Zeilen mit Fazit, dann auf Nutzerwunsch auf die Bewerber CachyOS (2), Nobara (2-3), Arch (1), Bazzite (2) für den Privat-PC gekürzt; die vollständige Tabelle bleibt im Datenbasis-Canvas.
- Empfehlung für den Gaming-PC eines Freundes (Klarstellung 23.11.2026: Rechner gehört einem Freund): CachyOS erste Wahl (v3-Repos, RDNA4-Rolling-Frische), KI-Route LM Studio über Vulkan statt ROCm. Details und Hardwaredaten im Wissensordner privat-hardware.
- Nutzer-Hardware 23.11.2026: eigener Homework-Laptop ASUS TUF A15 (Ryzen 7 4800H, RTX 2060 6 GB, 32 GB, Win 11) im Wissensordner privat-hardware dokumentiert; Turing bleibt in CUDA 13 und im 580-Zweig supportet, Maxwell/Pascal/Volta sind raus.
