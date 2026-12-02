---
name: redaktionsrunde
description: Lade diesen Skill, wann immer eine Redaktionsrunde, ein Expertenurteil
  mit Schulnoten, eine Review-Runde mit mehreren Redakteursstimmen oder ein Stufen-1-6-Rundflug
  mit abschließendem Stufe-7-Experten zu einem Thema, einer Tabelle oder einem Dokument
  gewünscht ist. Orchestriert Einzelaufrufe je Rolle, ein separates Expertengespräch
  und die abschließende Synthese.
version: 5
sharing: private
assets:
  rollen.md: text, 7.0 KB
---
# Redaktionsrunde mit Stufe-7-Experte

Orchestriert eine mehrstufige Urteilsrunde über eine vorhandene, geprüfte Datenbasis (Vergleichstabelle, Artikeldraft, Produktliste, Konzept). Rollen Templates liegen in rollen.md und müssen bei jedem Aufruf unverändert als Aufgaben-Template (System-Rolle plus Benutzer-Rolle) genutzt werden.

## Ablauf

1. Bezugsabfrage per ask_user_question, falls nicht aus der Anfrage hervorgehend: Thema, Datenbasis (Datei, Canvas oder Sachverhalt), Itemanzahl, Ausgabeziel (Chat oder Canvas). Fehlt eine tabellarische Datenbasis, soll aber eine Vergleichstabelle entstehen, zuerst den Skill it-av-vergleich laden und die Tabelle bauen lassen; die Redaktionsrunde und der Stufe-7-Experte urteilen über Datenbasen, sie erzeugen sie nicht selbst. Eine frei formulierte Sachverhaltsdarstellung genügt als Datenbasis, wenn der Nutzer keine Tabelle will.
2. Datenbasis prüfen: Verifikationsstatus je tragendem Fakt ermitteln (belegt, Annahme, unbelegt). Offene Belege nachziehen, solange die Zahl der offenen Punkte klein bleibt; sonst als Annahme kennzeichnen. Die Datenbasis geht mit Belegstatus an jede Rolle, identisch und ungekürzt bei allen.
3. Sechs Rollen einzeln, je ein eigener Aufruf, Reihenfolge Stufe 1 bis 6: Praktikum, Produktberater, Fachredakteur, Testlabormanager, Datenredaktion, Chefredaktion. Je Rolle ein kurzes Urteil mit Begründung aus der Rollenperspektive. Widersprüche zwischen den Rollen sind gewollt und werden nicht geglättet.
4. Stufe-7-Experte separat. Bekommt nur die Datenbasis, nie die sechs Redaktionsurteile (Kontamination vermeiden). Vor dem Urteil läuft sein Quellenpass: er nutzt alle verfügbaren Quellen, die die Umgebung bereitstellt (angeschlossene Connectors wie Websuche, Web-Extraktion, Repository- und Akademikkonnektoren; persönliches Knowledge; Nutzerbibliothek; passende Skills), und schärft damit ausschließlich die tragenden Fakten der Datenbasis (Zahlen, Fristen, Versionen, Kennzahlen). Gefundene Korrekturen und Härtungen meldet er als Beleg-Delta vor der Notentabelle, er ersetzt die Datenbasis nicht still. Danach benotet er je Item auf deutscher Schulnotenskala (1 sehr gut bis 6 ungenügend, Doppelnoten wie 2–3 erlaubt), plus Spalte „Würde einsetzen für“ mit persönlichem Use-Case je Item und Spalte „Ausblick“ mit der erwarteten Entwicklung je Item (belegte Läufe und Pläne nennen, Unbelegtes als Einschätzung kennzeichnen).
5. Synthese gemeinsam: ein abschließender Aufruf in der Chefredaktionsstimme, der alle Einzelurteile inklusive Experte erhält. Ergebnis offen, Dissens wird genannt, nicht weggekürzt.
6. Ausgabe: je Stimme ein Abschnitt mit Stufennummer, dann die Notentabelle mit den Spalten Variante, Urteil, Würde einsetzen für, Ausblick, Note. Bei Canvas-Ausgabe DocT&S-Palette (Header Blau #0000FF, Experte Orange #FF9D0B, Hinweise Gelb #FFD21E, Noten-Tints aus Rot #FF323D, Text #1F2937/#334155, Gitter #D6DBE3). Kein Em-Dash in nutzerlesbaren Texten.

## Solo-Modus Stufe 7

Wird nur der Experte verlangt („nur der Nerd“, „nur Experteurteil“, „nur Stufe 7“), entfallen Schritt 3 (sechs Rollen) und Schritt 5 (Synthese). Es bleiben: Bezugsabfrage bzw. die bereitgestellte Datenbasis, Datenbasis-Prüfung mit Belegstatus, Quellenpass und der einzelne Expertenaufruf aus rollen.md und die Ausgabe direkt als Notentabelle mit den fünf Spalten Variante, Urteil, Würde einsetzen für, Ausblick, Note. Der Kennzeichnungssatz (Einzelmeinung, keine Messwerte) wird unter die Tabelle gesetzt.

## Regeln

- Rollen steuern Ton und Expertentiefe, nicht die Faktentreue. Fakten kommen ausschließlich aus der Datenbasis mit ihrem Belegstatus. Einzige Ausnahme ist der Quellenpass des Stufe-7-Experten: dort dürfen externe Quellen tragende Fakten Härten oder korrigieren, das Ergebnis wird als Beleg-Delta offengelegt.
- Notenvergabe im Aufruf über verbale Skalen (sehr gut bis ungenügend), numerische Noten erst bei der Ausgabe. Selbstberechnung von Längen oder Punkten den Rollen nicht auftragen.
- Urteile sind Meinungsäußerungen der Kunstfiguren. Am Ende der Runde einmalig kennzeichnen: Einzelmeinungen, keine Messwerte.
- Die Rolle der Stufenexpertise darf an die Domäne angepasst werden (Linux-Nerd, Physiker, Mechaniker), die Stufenlogik und die Trennung der Aufrufe bleiben unverändert.
- Bei mehr als 15 Items darf je Rolle gruppiert werden, die Notentabelle bleibt je Item vollständig.
