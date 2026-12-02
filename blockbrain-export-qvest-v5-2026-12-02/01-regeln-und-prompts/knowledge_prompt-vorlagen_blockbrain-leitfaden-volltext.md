# Blockbrain Prompt-Leitfaden für Mistral-Modelle (Volltext)

Provenienz: Volltext vom Nutzer am 19.11.2026 übermittelt und zur dauerhaften Sicherung eingefügt. Live-URL am 18. und 19.11.2026 nicht abrufbar (Cloudflare-Fehler 1101), daher diese Kopie. Quelleninterne Inkonsistenz (siehe Ende): Inhaltsverzeichnis listet ein Reasoning-Kapitel, das im Fließtext fehlt; der Fließtext enthält dafür ein Widerspruchs-Kapitel, das im Inhaltsverzeichnis fehlt. Kapitelnummerierung im Fließtext ab Abschnitt 5 um eins gegenüber dem Inhaltsverzeichnis verschoben.

Live-URL: https://docs.blockbrain.ai/de/for-users/prompt-writing-guide/mistral-models-prompt-guide

---

# Prompt-Leitfaden für Mistral-Modelle

Mistral reagiert auf präzises Prompting mit klarer Rollenbeschreibung.

**Inhaltsverzeichnis**

1. Geben Sie dem Modell einen klaren Zweck
2. Prompts klar strukturieren
3. Formatierung verwenden
4. Fügen Sie Beispiele hinzu, wenn Genauigkeit oder Format wichtig sind
5. Reasoning nicht übermäßig nutzen
6. Subjektive Wörter vermeiden
7. Vermeiden Sie das selbstständige Zählen von Wörtern oder Zeichen
8. Verwenden Sie verbale Skalen statt numerischer Skalen
9. Prompt-Vorlagen

(Hinweis: Die Linkziele des Original-Inhaltsverzeichnisses zeigen auf gitbook-Editierpfade und wurden hier nicht übernommen.)

***

### 1. Geben Sie dem Modell einen klaren Zweck

Mistral empfiehlt, frühzeitig einen klaren Zweck festzulegen, oft durch einen einfachen Rollen-und-Aufgaben-Aufbau wie: **„Sie sind <Rolle>, Ihre Aufgabe ist es, <Aufgabe>."**

**Weniger wirksam**

```
Analysieren Sie dieses Kundenfeedback.
```

**Wirksamer**

```
Sie sind ein Analyst für Kundeneinblicke. 
Ihre Aufgabe ist es, dieses Kundenfeedback zu überprüfen und zu identifizieren
die 3 häufigsten wiederkehrenden Beschwerden.
```

*Tipp: Beginnen Sie mit Rolle + Aufgabe, bevor Sie detaillierte Anweisungen hinzufügen.*

***

### 2. Prompts klar strukturieren

Mistral empfiehlt ausdrücklich, Prompts hierarchisch mit klaren Abschnitten und Unterabschnitten zu organisieren.

Eine gute Struktur umfasst oft:

* Kontext
* Aufgabe
* Anweisungen oder Schritte
* Einschränkungen
* Ausgabeformat

**Unklarer Prompt**

```
Überprüfen Sie diesen Text und sagen Sie mir, was wichtig ist.
```

**Klarer Prompt**

```
Kontext: Interne Q2-Überprüfung für nicht-technische Führungskräfte
Aufgabe: Fassen Sie das Dokument zusammen
Anweisungen:

Identifizieren Sie die 3 wichtigsten Erkenntnisse

Entfernen Sie technischen Jargon

Nennen Sie alle wesentlichen Risiken oder Chancen
Einschränkungen: Bleiben Sie unter 200 Wörtern
Ausgabeformat: Nur 3 Aufzählungspunkte
```

***

### 3. Formatierung verwenden

Formatierung ist ein zentrales Prompting-Werkzeug. Am besten verwendet man Strukturen wie Markdown und/oder XML-ähnliche Tags, weil sie lesbar, parsbar und für Modelle vertraut sind.

**Empfohlene Formate:**

* Markdown-Überschriften
* Aufzählungspunkte und nummerierte Schritte
* XML-ähnliche Abschnitte wie `<context>`, `<task>`, `<constraints>`

**Beispiel**

```
<context>
Dies wird für eine Vorstandspräsentation verwendet.
</context>

<task>
Fassen Sie den Bericht für Führungskräfte zusammen.
</task>

<constraints>
- Verwenden Sie einfache Sprache
- Unter 120 Wörtern bleiben
- Nur Aufzählungspunkte ausgeben
</constraints>
```

*Tipp: Je komplexer die Aufgabe, desto wichtiger wird die Formatierung.*

***

### 4. Fügen Sie Beispiele hinzu, wenn Genauigkeit oder Format wichtig sind

Verwenden Sie Beispiel-Prompting, insbesondere Few-Shot-Prompting, wenn Sie eine höhere Genauigkeit oder strengere Kontrolle über das Ausgabeformat wünschen.

**Dies ist besonders nützlich für:**

* Klassifizierung
* Extraktion
* Kennzeichnung
* JSON-Ausgaben
* wiederholte Formatierungsaufgaben

```
# Aufgabe
Erkennen Sie die Sprache des Eingabetextes.

# Beispiele
Eingabe: Hallo, wie geht es Ihnen?
Ausgabe: {"language_iso": "en"}

Eingabe: Bonjour, comment allez-vous?
Ausgabe: {"language_iso": "fr"}
```

**Tipp:** Wenn die Ausgabestruktur wichtig ist, zeigen Sie dem Modell mindestens ein Beispiel des genauen Formats, das Sie möchten.

***

### 5. Subjektive Wörter vermeiden

Wörter wie „zu lang", „interessant", „besser", „einige" oder „ein paar" sind vage. Mistral empfiehlt, sie durch objektive Maße zu ersetzen.

**Statt:** Machen Sie es kürzer
**Verwenden Sie:** Halten Sie es unter 120 Wörtern

***

### 6. Vermeiden Sie das selbstständige Zählen von Wörtern oder Zeichen

Mistral rät davon ab, sich darauf zu verlassen, dass das Modell Schwellenwerte selbst berechnet. Wenn die Länge operativ wichtig ist, übergeben Sie die Anzahl stattdessen als Daten.

***

### 7. Widersprüche vermeiden

Je länger der System-Prompt wird, können leichte Widersprüche auftreten. Wenn die Anweisungen komplexe Bedingungen erfordern, verwenden Sie ein Entscheidungsbaum-Format.

```
# So aktualisieren Sie Datenbankdatensätze:
- Wenn die Daten keine neuen Informationen enthalten:
  - Ignorieren Sie diese Daten.
- Andernfalls, wenn die Daten dem vorhandenen Datensatz direkt widersprechen:
  - Löschen Sie den vorhandenen Datensatz und erstellen Sie einen neuen.
```

***

### 8. Verwenden Sie verbale Skalen statt numerischer Skalen

Für Bewertungen empfiehlt Mistral Bezeichnungen wie Sehr niedrig, Niedrig, Neutral, Gut, Sehr gut statt einer reinen 1-5-Skala.

***

### 9. Prompt-Vorlagen

#### Allgemeine Aufgaben-Vorlage

```
System:
Sie sind eine [Rolle]. Ihre Aufgabe ist es, [Ziel].

Benutzer:
## Kontext
[Hintergrund und Zielgruppe]

## Aufgabe
[Genau das, was erledigt werden soll]

## Anweisungen
1. [Schritt eins]
2. [Schritt zwei]
3. [Schritt drei]

## Einschränkungen
- [Ton]
- [Länge]
- [Was vermieden werden soll]

## Ausgabeformat
[Aufzählungspunkte, Tabelle, JSON, Absatz usw.]
```

#### Few-Shot-Vorlage

```
System:
Sie sind eine [Rolle]. Befolgen Sie die Beispiele genau.

Benutzer:
## Aufgabe
Klassifizieren Sie jede Eingabe in eine Kategorie.

## Kategorien
- Positiv
- Neutral
- Negativ

## Beispiele
Eingabe: "Dieses Produkt ist großartig."
Ausgabe: Positiv

Eingabe: "Es kam gestern an."
Ausgabe: Neutral

Eingabe: "Es ging nach einmaligem Gebrauch kaputt."
Ausgabe: Negativ

## Neue Eingabe
[Text hier einfügen]

## Ausgabeformat
Geben Sie nur die Kategorie zurück.
```

#### Vorlage für strukturierte Ausgabe

```
System:
Sie sind ein Extraktionsassistent.

Benutzer:
## Aufgabe
Extrahieren Sie die wichtigsten Details aus dem Text.

## Felder
- Unternehmen
- Produkt
- Veröffentlichungsdatum
- Zusammenfassung

## Einschränkungen
- Geben Sie nur gültiges JSON zurück
- Verwenden Sie null, wenn ein Feld fehlt
- Fügen Sie keine zusätzlichen Schlüssel hinzu
```
