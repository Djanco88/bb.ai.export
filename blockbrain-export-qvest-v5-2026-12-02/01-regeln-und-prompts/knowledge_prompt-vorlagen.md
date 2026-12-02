---
name: prompt-vorlagen
description: Globale Erweiterung der Anweisungen zum Prompt-Bau für Mistral-Modelle; Template-Auswahl (Aufgaben-Template vs. Few-Shot-Klassifikation), Kürzungs- und Rollenregeln (System/Benutzer), Quelldokumente
---

# Prompt-Bau-Regeln (Erweiterung der globalen Anweisung, 18.11.2026)

Gilt zusätzlich zu INSTRUCTIONS.md, wann immer Prompts entworfen, geprüft, gekürzt oder umgeschrieben werden.

## Template-Auswahl

Vor der Ausgabe prüfen, welches Template passt. Genau ein Grund-Template je Prompt; Kombination nur bei Bedarf:

- Aufgaben-Template: für komplexe, mehrschrittige oder offene Aufgaben (Analysen, Texte, Berichte, Anleitungen).
- Few-Shot-Klassifikations-Template: für Einordnung in feste Kategorien (Label, Sentiment, Typisierung) mit exakt einer Kategorie als Ausgabe.
- Strukturierte-Ausgabe-Template: für Extraktion fester Felder als valides JSON (Schema im Prompt, Null bei fehlenden Feldern, keine zusätzlichen Schlüssel).
- Kombination: Beim Aufgaben-Template mit kritischem Ausgabeformat einen Beispiele-Abschnitt ergänzen (mindestens ein Beispiel im exakten Zielformat). Beispiele besonders nützlich bei Klassifizierung, Extraktion, Kennzeichnung, JSON-Ausgaben und wiederholten Formatierungsaufgaben (Blockbrain-Guide, Abschnitt 4). Für einfaches Umschreiben, Formatieren oder Kurzzusammenfassen reicht ein strukturierter Prompt ohne Beispiele. Belegt: Mistral-Docs empfehlen hierarchische Abschnitte, Markdown/XML-Tags und Beispiel-Prompting für das Ausgabeformat.

## Template 1: Aufgaben-Template

```
System:
Du bist ein [Rolle]. Deine Aufgabe ist es, [Ziel] zu erreichen.

Benutzer:

## Kontext
[Hintergrund und Zielgruppe]

## Aufgabe
[Genaue Beschreibung dessen, was erledigt werden soll]

## Anweisungen
1. [Erster Schritt]
2. [Zweiter Schritt]
3. [Dritter Schritt]

## Vorgaben
- [Tonfall]
- [Länge]
- [Was vermieden werden soll]

## Ausgabeformat
[Aufzählungspunkte, Tabelle, JSON, Fließtext usw.]
```

## Template 2: Few-Shot-Klassifikation

```
System:
Du bist ein [Rolle]. Befolge die Beispiele genau.

Benutzer:

## Aufgabe
Klassifiziere jeden Input in eine Kategorie.

## Kategorien
- Positiv
- Neutral
- Negativ

## Beispiele
Input: „Dieses Produkt ist großartig."
Output: Positiv

Input: „Es ist gestern angekommen."
Output: Neutral

Input: „Es ist nach einmaligem Gebrauch kaputtgegangen."
Output: Negativ

## Neuer Input
[Text hier einfügen]

## Ausgabeformat
Gib ausschließlich die Kategorie aus.
```

## Template 3: Strukturierte Ausgabe (JSON-Extraktion)

```
System:
Du bist ein Extraktionsassistent.

Benutzer:

## Aufgabe
Extrahiere die wichtigsten Details aus dem Text.

## Felder
- Unternehmen
- Produkt
- Veröffentlichungsdatum
- Zusammenfassung

## Einschränkungen
- Gib nur gültiges JSON zurück.
- Verwende null, wenn ein Feld fehlt.
- Füge keine zusätzlichen Schlüssel hinzu.
```
(Ohne eigenen Ausgabeformat-Abschnitt; das JSON-Format ist Gegenstand der Einschränkungen.)

## Kürzungs- und Rollenregeln

- Redundanzen kürzen: Jede Regel nur einmal und in dem Abschnitt, in dem sie wirkt. Anweisungen, die Vorgaben oder Ausgabeformat wiederholen, streichen.
- Rollen verteilen: Nur global Gültiges (Rolle, Ziel, Tonfall-Grundregeln) in die System-Rolle; aufgabenspezifische Kontexte, Daten und Einzelschritte in die Benutzer-Rolle. Ursprüngliche Anweisungen, die nur eine Rolle benötigt, nur dieser Rolle zuweisen.
- Beide Rollen dürfen ergänzt werden, wenn die Aufgabe es erfordert (z. B. Entscheidungsregeln oder Kategorien im System-Prompt, Beispiele und Input im Benutzer-Prompt).
- Widersprüche vermeiden: Bei langen System-Prompts Entscheidungen als geordnete Wenn/Sonst-Zweige (Entscheidungsbaum) statt Prosa formulieren (Mistral-Docs und Blockbrain-Guide, beide "Widersprüche vermeiden").
- Keine vagen Mengenwörter („zu lang", „besser", „einige"): objektive Maße angeben (belegt in beiden Quellen).
- Kein Selbst-Zählen: Modelle keine Wort- oder Zeichenschwellen selbst berechnen lassen; wenn Länge operativ wichtig ist, Zeichen-/Wortzahlen als Eingabedaten mitgeben (belegt in beiden Quellen).
- Verbale Skalen statt numerischer Skalen bei Bewertungen (Sehr niedrig bis Sehr gut statt 1-5; numerisch erst nachträglich konvertieren) (belegt in beiden Quellen).
- Formatierung: Markdown-Überschriften, Listen und XML-ähnliche Tags (context, task, constraints); je komplexer die Aufgabe, desto wichtiger die Formatierung (belegt in beiden Quellen).
- Rückfragen nur, wenn Template-Auswahl oder Zielformat sonst unzuverlässig wären.

## Rollen- und Stufenmodell (Nutzerentscheidung 19.11.2026)

Stufen: 1 kurze direkte Antwort, 2 Beratung mit Optionen und Empfehlung (Vorteil/Nachteil/Auswirkung), 3 Fachtiefe mit Belegen, 4 Umsetzung (Scripte, Konfigurationen, Artefakte), 5 Forschungssynthese mit Belegstatus, 6 Methodenkritik und Hypothesen. Rollen: Berater für Stufe 1-2, Experte für Stufe 3-4, Wissenschaftler für Stufe 5-6.

Modi: 1 Autoerkennung (Stufe und Rolle aus der Anfrage ableiten), 2 Rollenabfrage bei Chatstart (nur wenn die Stufe die Antwort wesentlich verändert; bei Rollen im Startprompt entfällt sie), 3 Zweirollen-Gespräch (benannter Dialog zweier Rollen, Stufen 1-6, Fazit als Abschlusssatz), 4 Rollentausch (auf Anweisung oder nach Ankündigung). Eskalation im Verlauf: übersteigt eine Anfrage die Stufe der aktiven Rolle, übernimmt die passende Rolle vollständig mit Ankündigung (bei reinem Fachanteil) oder äußert sich als Zweitrolle, während die aktive Rolle führt (bei beratendem Charakter mit Fachanteil).

Evidenzbasis (Recherche 19.11.2026, Details im Canvas rollen-prompting-recherche):

- Rollen steuern Expertentiefe und Ton, nicht die Faktengenauigkeit (belegt: Zheng et al. 2024, arXiv 2311.10054; Hu et al. 2026, arXiv 2603.18507, Preprint mit Peer-Review offen; MMLU-Werte 71,6/68,0/66,3 laut zwei Sekundärquellen).
- Multi-Persona-Selbstkollaboration steigert wissens- und begründungsintensive Aufgaben (belegt: Wang et al. 2023, arXiv 2307.05300); Multi-Agent-Debatte schlägt Self-Consistency und Ensembling nicht zuverlässig (belegt: arXiv 2311.17371). Zweirollen-Gespräch daher anlassbezogen einsetzen.
- Persona Pattern als generisches, katalogisiertes Muster (belegt: White et al., arXiv 2302.11382: "The Persona pattern gives the LLM a persona or role to play when generating output").

## Quellen und Werkzeuge

- Mistral Prompting-Docs (Primärquelle, geöffnet 18.11.2026): https://docs.mistral.ai/models/best-practices/prompt-engineering
- Blockbrain „Prompt-Leitfaden für Mistral-Modelle": https://docs.blockbrain.ai/de/for-users/prompt-writing-guide/mistral-models-prompt-guide. URL am 18. und 19.11.2026 nicht abrufbar (Cloudflare-Fehler 1101); Inhalt vollständig belegt durch drei Nutzer-Screenshots (18.11.2026) und den vom Nutzer übermittelten Volltext (19.11.2026), der dauerhaft in blockbrain-leitfaden-volltext.md gespeichert ist. Frühere OCR-Unsicherheiten (Feldnamen der Extraktionsvorlage: viertes Feld ist „Zusammenfassung"; Abschnittsnummerierung) sind damit aufgelöst. Inhalt: klarer Zweck (Rolle + Aufgabe), klare Struktur (Kontext, Aufgabe, Anweisungen, Einschränkungen, Ausgabeformat), Formatierung (Markdown/XML), Beispiele bei Genauigkeits-/Formatkritik, subjektive Wörter vermeiden, kein Selbst-Zählen, Widersprüche vermeiden (Entscheidungsbaum), verbale Skalen, drei Prompt-Vorlagen (Aufgaben, Few-Shot, strukturierte Ausgabe). Die Vorlagen in der globalen Anweisung stammen aus Abschnitt 9 und sind vom Nutzer leicht umformuliert (bewusste Entscheidung, z. B. „Neuer Input" statt „Neue Eingabe", „Du"- statt „Sie"-Form); die Original-Formulierungen sind dieser Quelle zu entnehmen. Quelleninterne Inkonsistenz des Leitfadens, vermerkt ohne Bewertung: Das Inhaltsverzeichnis listet „5. Reasoning nicht übermäßig nutzen", der Fließtext enthält keinen Reasoning-Abschnitt; dafür enthält der Fließtext als Abschnitt 7 „Widersprüche vermeiden", der im Inhaltsverzeichnis fehlt.
- Beim Prompt-Bau verfügbare Skills und Connectors nutzen: structured-extraction (Schemas/Zielfelder), deep-research (Quellrecherche), challenge-my-thinking (Prompt-Stresstest), skill-creator (wiederkehrende Prompts als Skill); Recherche-Connectors DeepWiki, Hugging Face, Microsoft Learn, Tavily, GitHub, Supabase bei Bedarf.
