# Startprompts für Redaktionsrunde und Solo-Stufe-7 (neue Chats)

Zwei wiederverwendbare Startprompts für künftige Linux-Varianten-Tests. Beide setzen zuerst den Knowledge-Ordner Linux-Datenbank als Faktenbasis voraus. Vor dem Absenden [HIER VARIANTEN EINTRAGEN] ausfüllen. Nie beide Läufe im selben Chat kombinieren: ein Solo-Stufe-7-Ergebnis im selben Kontext vor der vollen Runde verwässert die Unabhängigkeit der Rollenstimmen (Kontaminationsregel des Skills redaktionsrunde).

## Prompt 1: Solo-Stufe-7-Test mit neuer Tabelle

```
## Kontext
Fortsetzung des Distributionsvergleichs. Faktenbasis und Verifikationsmethodik liegen im Knowledge-Ordner Linux-Datenbank (distributionen.md, ki-inferenz-server.md), lies ihn zuerst. Arbeitslogik dieses Projekts: Der Skill it-av-vergleich baut Vergleichstabellen, der Stufe-7-Experte lebt im Skill redaktionsrunde (Solo-Modus Stufe 7: nur der Experte, mit Quellenpass und Beleg-Delta).

## Aufgabe
1. Lade den Skill it-av-vergleich und baue eine Vergleichstabelle für diese Varianten: [HIER VARIANTEN EINTRAGEN]. Nutze dieselben 15 Spalten wie die bestehende 21-Systeme-Tabelle (System, Desktop, Basis, Profil, Zielgruppe, Support, Besonderheiten, Paketmanager, Repo-Ökosystem, GPU-Treibersupport, Gaming, LM Studio, OpenVINO, ROCm, CUDA), damit die Zeilen mit den alten vergleichbar bleiben. Verifikationsstatus je Zelle, keine „wie X“-Verweise, Supportfristen gegen EOL-Quellen härten statt herleiten.
2. Danach lade den Skill redaktionsrunde und führe ausschließlich den Solo-Modus Stufe 7 aus: nur der Nerd, keine Redakteursrollen, keine Synthese, kein Artikel. Quellenpass vor dem Urteil über alle verfügbaren Quellen (Connectors, Linux-Datenbank, Bibliothek, passende Skills), Korrekturen und Härtungen als Beleg-Delta vor der Tabelle melden.
3. Ausgabe: nur die fünfspaltige Expertentabelle (Variante, Urteil, Würde einsetzen für, Ausblick, Note) mit dem Kennzeichnungssatz darunter (Einzelmeinung, keine Messwerte).

## Vorgaben
- Deutsch, Chain-Verifikation mit Faktliste am Ende.
- Schulnoten 1 bis 6, Doppelnoten erlaubt, bei geteilten Profilen trennen.
- Keine Em-Dashes in nutzerlesbaren Texten.
```

## Prompt 2: Volle Redaktionsrunde mit Artikel-Ausgabe

```
## Kontext
Fortsetzung des Distributionsvergleichs. Faktenbasis und Verifikationsmethodik liegen im Knowledge-Ordner Linux-Datenbank (distributionen.md, ki-inferenz-server.md), lies ihn zuerst. Formatreferenz für die Ausgabe ist der bestehende PCGH-artige Artikel-Canvas (Redaktionsrunde mit Stufenkarten, Expertentabelle, Fazit). Arbeitslogik: Skill it-av-vergleich baut die Tabelle, Skill redaktionsrunde orchestriert die Runde (volle Ausführung, kein Solo-Modus).

## Aufgabe
1. Lade den Skill it-av-vergleich und baue eine Vergleichstabelle für diese Varianten: [HIER VARIANTEN EINTRAGEN]. Gleiche 15 Spalten wie die bestehende 21-Systeme-Tabelle (System, Desktop, Basis, Profil, Zielgruppe, Support, Besonderheiten, Paketmanager, Repo-Ökosystem, GPU-Treibersupport, Gaming, LM Studio, OpenVINO, ROCm, CUDA). Verifikationsstatus je Zelle, keine „wie X“-Verweise, Supportfristen gegen EOL-Quellen härten.
2. Lade den Skill redaktionsrunde und führe die volle Runde aus: die sechs Rollen einzeln (Stufen 1 bis 6) auf der identischen Datenbasis mit Belegstatus, danach den Stufe-7-Experten separat ohne Kenntnis der Rollenurteile, mit Quellenpass über alle verfügbaren Quellen (Connectors, Linux-Datenbank, Bibliothek, passende Skills) und Beleg-Delta vor der Notentabelle, danach die Synthese in der Chefredakteursstimme mit genanntem Dissens.
3. Ausgabe als Redaktionsrunde-Artikel in einem neuen Canvas (text/html, DocT&S-Palette: Header Blau #0000FF, Experte Orange #FF9D0B, Hinweise Gelb #FFD21E, Noten-Tints aus Rot #FF323D, Text #1F2937/#334155, Gitter #D6DBE3): Intro, Datenbasis mit Transparenzhinweis zu Annahmen, die Tabelle, je Rolle eine Stufenkarte mit Zitat, die Expertentabelle mit fünf Spalten (Variante, Urteil, Würde einsetzen für, Ausblick, Note), das Fazit aus der Synthese und die Fußnote (Notenskala 1 bis 6, Einzelmeinungen, keine Messwerte).

## Vorgaben
- Deutsch, Chain-Verifikation mit Faktliste am Ende.
- Rollen einzeln und unbeeinflusst voneinander, Experte ohne Rollenurteile, Widersprüche nicht glätten.
- Schulnoten 1 bis 6, Doppelnoten erlaubt, bei geteilten Profilen trennen.
- Keine Em-Dashes in nutzerlesbaren Texten, auch nicht im Canvas.
```

## Entscheidungslogik (warum welcher Prompt)

- Schneller Erwartungs-Check zu neuen Varianten, ohne Artikel: Prompt 1 (Kaufentscheidung für die volle Runde).
- Vollständige Meinungsseite im Heft-Stil: Prompt 2.
- Solo vor der vollen Runde im selben Chat: vermeiden (Kontamination der Rollen).
- Fehlt die Tabelle, baut der it-av-vergleich-Skill sie zuerst (Routing-Regel im Skill redaktionsrunde, Schritt 1).
