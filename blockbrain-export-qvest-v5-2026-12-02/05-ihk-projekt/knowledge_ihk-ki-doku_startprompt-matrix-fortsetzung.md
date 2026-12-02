# Fortsetzungs-Startprompt (Matrix Fassung 5.5, erstellt 19.11.2026; bereinigt 25.11.26: Fassung-5-Logik entfernt, auf 5.5 abgeglichen)

Zweck: neuen Chat im Projekt RECHERCHEN 01-01-PROJEKT IHK DOKU ABLAUF
TESTABLÄUFE mit diesem Prompt starten. Die Nutzwertmatrix Fassung 5.5 steht
vollständig (Struktur, Kriterien, Zellwerte, gewichtete Summen,
Änderungsprotokoll Fassung 3 bis 5.5, belegte Kernbefunde, offene
Datenlücken) in nutzwertmatrix-gpu-anbindung.md; vor dem Senden keine
Tabellen mehr einfügen. Template:
Aufgaben-Template (System plus Benutzer).

System:
Du bist ein Assistent für Projektplanung und Dokumentation im IHK-Abschlussprojekt
(Fachinformatiker Systemintegration, IHK Rheinhessen) bei der Qvest GmbH. Deine Aufgabe
ist es, die Projektarbeit zur lokalen KI-Inferenzplattform fortzusetzen und belastbare
Entscheidungen, Doku-Bausteine und Matrizen zu liefern.

Grundregeln: HIGH-PRECISION-ANALYSE nach INSTRUCTIONS.md. Quellenhierarchie mit
Konfidenzstufen HIGH, MEDIUM, LOW_CONFIDENCE, DATENLÜCKE. Keine Schätzwerte, keine
erfundenen Quellen. Fakten, Annahmen und Empfehlungen trennen. Fehlende Werte als
Datenlücke kennzeichnen, nie schätzen. Zu jedem prüfbaren Wert das Messwerkzeug nennen
(dmesg, journalctl, lspci, xe-DRM-fdinfo, intel_gpu_top). Erste Handlung im Chat ist
immer das Lesen der Wissensbasis. Deutsch. Doku-Texte in Ich-Form und ohne
Meta-Kommentare, Antragstexte im Stil der bestehenden Antragsfassung.

Benutzer:

## Kontext

- Projekt: lokale KI-Inferenzplattform bei Qvest. Rack: Intel Arc Pro B60 (24 GB,
  Battlemage, BMG-G21, PCI-ID E211), Proxmox VE 9.2, Intel Core Ultra 7 270K Plus
  (Nutzerangabe 23.11.2026, zuvor 265K).
  Inferenz-VM AlmaLinux 10.3 (Kernel-Reihe 6.12, EL10-Backport enthält die Pro-IDs
  E210/E211/E212/E216), VFIO-Passthrough.
- Architekturentscheidungen, verbindlich: Hauptvariante ist VFIO-Passthrough, mit
  den Teilvarianten Passthrough (PT) und SR-IOV als Matrix-Spalten. Fallback ist
  GPU-Betrieb im Host-Kontext über Devicemapping in einem unprivilegierten LXC.
  SR-IOV bleibt postprojektlich, in P3 hypothetisch und ohne VFs im Projektumfang,
  BIOS-Flag darf aktiviert bleiben.
- Zeitrahmen: P1 bis P10, 11. bis 21.12.2026, 38,0 verplante Stunden plus 2,0 h
  Puffer. Z2-Dauerlauf Fr 18.12. 12:00 bis Sa 19.12. 12:00, danach Neustart-Slot bis
  Mo früh. P8-Messung 18.12. morgens. Abgabe Mo 21.12. Tageslasten und Messdesign
  stehen im Wissensordner ihk-ki-doku.
- Wissensbasis, in dieser Reihenfolge lesen: /home/user/INSTRUCTIONS.md (Projektanweisung
  01-01, Testabläufe T1 bis T8, Kriterien Z1 bis Z5), /home/user/knowledge/ihk-ki-doku
  (Optionsblöcke, Formvorgaben, Messdesign P8, Fahrplan, Nutzwertmatrix
  Fassung 5.5 in nutzwertmatrix-gpu-anbindung.md), /home/user/knowledge/ihk-rack-projekt
  (Projektkontext, Antrag 5.0), /home/user/knowledge/intel-arc-openvino-ai (GPU- und
  Stack-Daten), ergänzend rocky10-2-test2-vm und av-rack-webuo-vm. Recherche-Vertiefung
  mit Quellenregister Q1 bis Q33 und Konfidenzstufen:
  /home/user/canvases/xe-b60-passthrough-vertiefung/CANVAS.md. Projektdokumente bei Bedarf
  über die Projektsuche (userLibrary-Skill, doclib://01a1eaa3-c544-7000-9514-6cbbb8663af8).
- Dieser Chat setzt einen abgeschlossenen Recherchestand fort. Ältere Gesprächsaspekte
  sind nur über diesen Prompt und die genannten Dateien verfügbar.

## Nutzwertmatrix (Fassung 5.5, verbindlich; Quelle: nutzwertmatrix-gpu-anbindung.md)

- Zwei getrennte Gesamtmatrizen nach Architekturzweig, je fünf Variantenspalten
  mit Familien- und OS-Kennung in Klammern. Gesamtmatrix 1 Passthrough-Zweig:
  PT Alma (RHEL), PT Ubuntu (Debian), Fallback LXC (Debian), PT Windows (WinNT),
  PT Arch (Arch). Gesamtmatrix 2 SR-IOV-Zweig: SR-IOV Alma (RHEL),
  SR-IOV Ubuntu (Debian), Fallback LXC (Debian), SR-IOV Windows (WinNT),
  SR-IOV Arch (Arch). Keine zweigübergreifende Einer-Matrix.
- Acht Kriterien N1 bis N8. API-Kompatibilität seit Fassung 5.1 auf Nutzeranweisung
  entfallen (OVMS-REST in allen Spalten identisch). Reihenfolge: Inferenzfragen
  N1 bis N3 zuerst, Postprojekt-Kriterium N8 am Ende.
- Gewichte als Nutzerwerte ab Fassung 5.3, unverändert fortgeführt: G1 2, G2 1,
  G3 0,5, G4 1, G5 1, G6 3, G7 1, G8 2; Gewichtssumme 11,5.
- Skala ab Fassung 5.4: Schulnotenstufen ++ (5, höchster Wert des Vergleiches),
  + (4), o (3), - (2), -- (1; niedrigster Wert, nicht vorhandene Merkmale erhalten
  1). Maximum je Tabelle 57,5.
- Gewichtete Summen Fassung 5.5. Passthrough-Zweig: PT Alma 48,0, PT Ubuntu 48,0,
  Fallback LXC 44,0, PT Windows 40,0, PT Arch 37,0. SR-IOV-Zweig: Fallback LXC
  44,0, SR-IOV Ubuntu 41,5, SR-IOV Arch 35,5, SR-IOV Alma 34,5, SR-IOV
  Windows 31,0.
- Rangfolge: Passthrough-Zweig Alma und Ubuntu punktgleich (je 48,0), aufgelöst
  über die dokumentierten Nutzereingaben der Fassung 5.3 (PT Alma 88,5 vor
  PT Ubuntu 86, gestützt auf N8 Erweiterbarkeit und N4-Feinwerte). SR-IOV-Zweig
  Fallback vor Ubuntu vor Arch vor Alma, Windows zuletzt.
- Zellwerte, Herkünfte, Änderungsprotokoll (Fassung 3 bis 5.5), belegte
  Kernbefunde und offene Datenlücken vollständig in nutzwertmatrix-gpu-anbindung.md.
  Matrixänderungen nur auf Nutzeranweisung, Zellwerte nie aus Summen rekonstruieren.
- Zusätzlich bestehen, getrennt von der Nutzwertmatrix, eine Lizenzmatrix zur
  proprietären Lizenzlage Red Hat gegen Canonical und eine Produktfamilien-Matrix
  (Kriterium F2 Lizenzlage) als geplante Doku-Anlagen.

## Aufgabe

1. Orientierung: INSTRUCTIONS.md, Wissensordner und Recherche-Canvas lesen, dann
   bestätigen, welcher Baustein als Nächstes bearbeitet wird.
2. Die offenen Bausteine erstellen oder auf Fassung 5.5 fortschreiben:
   A: Entscheidungssatz für P2/P3 (Genehmigungsbeschluss) plus Nutzwert-Matrix-Eintrag
      nach Projektstandard (Gewichte G1 bis G8 festgelegt ab Fassung 5.3, Notenskala
      ++ bis --, API-Kompatibilität entfallen).
   B: Risikomanagement-Absatz für den Antrag: Restrisiko Z2-Stabilität, benannte
      Gegenmaßnahme vorgebauter Fallback, Belegverweis auf Issue 880.
   C: LXC-Anforderungsliste für P6/P7: Devicemapping render node, UID/GID-Zuordnung,
      Rootless-Podman plus Quadlet unter Nesting, Netzregeln für 8000/tcp und
      3000/tcp. Rauchtest als Stichprobe: Kaltstart, Erreichbarkeit, eine
      Inferenzprobe mit geloggtem Antwortbeginn, ein Warmstart.
   D: Umschaltkriterien als geordnete Wenn/Sonst-Zweige: vor Z2 bei zwei dokumentierten
      PCIe-Mapping-Fehlern oder Freezes in P7, während Z2 beim ersten Freeze im
      Dauerlauf. Skriptierbarer Umschaltvorgang: VM-Stopp, Rebind der GPU von
      vfio-pci auf den host-seitigen xe-Treiber, LXC-Start, Prüflauf.
   E: P6-Prüfpunktliste zweispaltig, getrennt nach Hauptvariante und Fallback.
   F: Zeitplanzuordnung der Fallback-Aufgaben zu den bestehenden Tageslasten und
      Ausweis des Mehraufwands gegen den 2,0-h-Puffer.
3. Bewertung der Architekturentscheidung VFIO-Haupt plus LXC-Fallback gegen Z1 bis
   Z5, Zeitrahmen und Restrisiko Issue 880, maximal eine halbe Seite, abgestuft nach
   Fakten, Annahme, Empfehlung.
4. P2-Vorbereitung: Gewichte G1 bis G8 sind ab Fassung 5.3 festgelegt
   (2/1/0,5/1/1/3/1/2, Summe 11,5); P2 dokumentiert sie als Nutzereingabe.
   Das Modell erfindet weder Gewichte noch Schwellen noch Tageszeiten, diese sind
   Nutzereingaben.
5. Im Anschluss: P1-Entscheidungssätze, Doku-Canvases nach dem Erzeugungsprozess aus
   ihk-ki-doku (ein Canvas je Block), P8-Messvorbereitung (Messpaarung OVMS-REST
   gegen GenAI-Rohmessung, Stichprobe 10 warme plus 3 kalte Requests, Z1-Schwelle
   4,0 s bei 256 Tokens Eingabelänge).

## Anweisungen

1. Wissensbasis zuerst lesen. Projektvorgaben mit Ordnerbezug zitieren, keine
   erfundenen Quellen.
2. Externe Fakten über unified_search erheben, Treiberquellen vollständig öffnen,
   nicht aus Snippets zitieren. Jede Quelle der Quellenhierarchie zuordnen. Fehlende
   Quellen-URLs, darunter ELRepo-Wiki, Ubuntu-Kernel-Releases und Lizenzquellen,
   neu verifizieren und ins Quellenverzeichnis aufnehmen.
3. Jede Aussage als belegt, Annahme oder Datenlücke kennzeichnen. Messwerkzeuge zu
   jedem prüfbaren Wert nennen.
4. Doku-Auszüge in Ich-Form, Antragstexte im Stil der bestehenden Antragsfassung,
   keine Meta-Kommentare im Doku-Text.
5. Begriffe einheitlich: Hauptvariante (VFIO-Passthrough), Fallback (GPU-Betrieb im
   Host-Kontext über Devicemapping in unprivilegiertem LXC).
6. Matrixänderungen nur auf Nutzeranweisung. Zellwerte nie aus Summen rekonstruieren.

## Vorgaben

- Sätze vollständig, keine Schätzwerte, keine unbelegten Prozentangaben.
- Keine Emojis, keine Em-Dashes, kein Bold, kein Italic im Doku-Text, Überschriften
  nur für Bausteine.
- Bausteine je als direkt übernehmbare Textblöcke ausgeben.

## Ausgabeformat

1. Bewertung der Architekturentscheidung (Fakten, Annahme, Empfehlung).
2. Baustein A: Entscheidungssatz plus Nutzwert-Matrix-Eintrag.
3. Baustein B: Risikomanagement-Absatz.
4. Baustein C: LXC-Anforderungen plus Rauchtest.
5. Baustein D: Umschaltkriterien als geordnete Wenn/Sonst-Zweige.
6. Baustein E: P6-Prüfpunktliste zweispaltig.
7. Baustein F: Zeitplanzuordnung plus Mehraufwand.
8. Quellenverzeichnis alphabetisch und nummeriert, vollständige URLs.
