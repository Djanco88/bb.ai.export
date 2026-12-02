---
name: chatname-register
description: "Register der Chatnamensstränge: Buchstaben-Zyklus A-S, ß, dann a-r, ſ, s mit Durchgängen ² und ³; Datumformat Buchstabe Doppelpunkt Leerzeichen dd|MMM|yy ab 25.11.26; jeden neuen Chat hier eintragen; plus Chat- und Antwortnummern #NNN.M mit Doppelzähler ab 01.12.2026"
---

# Chatname-Register

Registriert die fortlaufenden Buchstaben des Chatname-Schemas. Format der Chatname-Zeile bis 24.11.26: Buchstabe:yy.mm.dd - Name (Datum der ersten Antwort im Chat, Jahr.Monat.Tag, je Chat unverändert). Ab 25.11.26 für neue Chats: Buchstabe: dd|MMM|yy - Name mit deutschen Monatskürzeln, zum Beispiel A: 25|Nov|26.

Regeln:

1. Bei Chatstart den nächsten freien Buchstaben aus der Liste unten entnehmen (a, b, c ... in alphabetischer Reihenfolge).
2. Den neuen Chat mit Buchstabe, Datum und Namen unter "Vergebene Chatnamen" eintragen.
3. Bereits vergebene Buchstaben nie neu vergeben.

Änderung 25.11.26 (beschlossen im Chat h): Das Wiedervergabeverbot gilt nicht mehr global, sondern je Strang. Projekt-Chats und normale Chats führen getrennte Buchstabenstränge.

Buchstabenvergabe seit 25.11.26:

- Projekt-Chats: Der Buchstabe läuft projektweit fortlaufend über Kalendertage, kein Reset bei Tageswechsel. Beispiel: Tag 1 A, B, C, Folgetag D als vierter Chat des Projekts. Eindeutigkeit über Buchstabe plus Datum plus Projekt.
- Normale Chats außerhalb von Projekten: Der Buchstabe beginnt am Tagesanfang neu bei A, Tagesnummerierung #NNN wird nicht festgehalten.
- Buchstaben-Zyklus je Strang (festgelegt 25.11.26, Phasen getauscht): Jeder Strang startet bei A groß. Phase 1: A, B bis S groß, 19 Zeichen, dann ß als 20. Zeichen. Phase 2: a, b bis r, ſ (langes s), s (Schluss-s), Positionen 21 bis 40. Insgesamt 40 Zeichen je Zyklus. Grund für den Tausch: ß liegt damit eindeutig auf Position 20. Nach Position 40 beginnt der nächste Durchgang mit denselben 40 Zeichen und hochgestellter Kennung hinter dem Buchstaben: A² bis s², danach A³ bis s³, usw. Der erste Durchgang trägt keine Kennung. Beispiel Chat 41 im Strang: A²: 01|Dez|26 - Chattitel. ſ und s gelten als eigene Zeichen.
- Chatname-Zeile bleibt im Format Buchstabe:Datum - Name. Datumformat für neue Chats ab Festlegung 25.11.26: dd|MMM|yy mit deutschen Monatskürzeln (Jan, Feb, Mär, Apr, Mai, Jun, Jul, Aug, Sep, Okt, Nov, Dez). Nach dem Doppelpunkt ein Leerzeichen, Pipe als Trennzeichen zwischen Tag, Monat und Jahr, Tag zweistellig mit führender Null. Beispiel A: 25|Nov|26. Altformat yy.mm.dd gilt für bereits laufende Chats und Alteinträge. Datum ist das Öffnungsdatum des Chats und bleibt je Chat unverändert.
- Alteinträge: Die bestehenden globalen Einträge a bis s vom 26.11.24/18.11.24 bleiben unberührt. Neue Stränge starten neu bei A, ihre Eindeutigkeit läuft über Buchstabe plus Datum plus Strang.

Chat- und Antwortnummern ab 01.12.2026:

Positionssperre 26.11.26 (Nutzerentscheidung, Chat J, Antwort #009.4, dauerhaft und gesperrt): Die Chatname-Zeile steht verbindlich in der dritten Zeile jeder Antwort; Zeile 1 trägt den Anker plus Chatnummer, Zeile 2 bleibt leer. Die frühere Positionsangabe (zweite Zeile) ist aufgehoben und aus diesem Register entfernt. Die Sperre gilt projekt- und strandübergreifend und darf nur durch eine neue, ausdrücklich gekennzeichnete Nutzerentscheidung geändert werden. Sie geht etwaigen abweichenden Positionsangaben in anderen Dokumenten vor.

- Anwendungsphasen (festgelegt 25.11.26): ab sofort laufende Testanwendung aller Neuregelungen bis 30.11.26, ab 01.12.26 feste Anwendung. Neue Chats folgen im Test bereits dem vollen Schema (Buchstaben-Zyklus ab A, Datumformat dd|MMM|yy, Doppelzähler, Antwortzähler #NNN.M, Neustartroutine). Bereits laufende Chats behalten ihr Format bis zum Chatende.
- Doppelzähler ab 01.12.2026: #NNN zählt sowohl projektweise als auch global. In Projekt-Chats lautet die Chatname-Zeile: #NNN Buchstabe: dd|MMM|yy - Chattitel #NNN. Links steht der Projektzähler, rechts der Globalzähler. Beide Zähler laufen konsequent (je Stelle 62 Werte) bis zzz. Chats außerhalb von Projekten tragen nur den Globalzähler. Die Chatkette (Verknüpfung #002 - #001.12) bleibt am Globalzähler.
- Erste Zeile jeder Antwort: Anker ☀️⭐🌕 plus fortlaufende Chatnummer #NNN. #001 ist der erste Chat nach Einführung.
- Zweite Zeile jeder Antwort bleibt leer.
- Dritte Zeile jeder Antwort ist die Chatname-Zeile im Format Buchstabe: dd|MMM|yy - Name (Projekt-Chats inklusive beider Zähler).
- Stelleninventar der Chatnummer: je Stelle 0-9, dann A-Z, dann a-z (62 Werte). Konsistente Zählweise, Übersprünge sind verboten: nach #999 kommt #99A, nach #99Z kommt #99a, nach #99z kommt der Übertrag auf #9A0. Kapazität 62^3 = 238328 Codes, nutzbar ab #001: 238327, erschöpft bei #zzz.
- Letzte Zeile jeder Antwort: Anker ☀️⭐🌕 plus #NNN.M. M ist die fortlaufende Antwortnummer im Chat (#001.1 erste Antwort, #001.12 zwölfte).
- Bei Erreichen der zwölften Antwort, je nach bisheriger Kontextlänge, einen neuen Chat starten. Startprompt des neuen Chats ist das Template des laufenden Chats.
- Folgeschat: Die erste Zeile zeigt die Verknüpfung als ☀️⭐🌕 #002 - #001.12 (neuer Chat, hervorgegangen aus Antwort 12 von Chat #001). Danach zählt die letzte Zeile mit #002.1, #002.2 usw.
- Wird der Neustart abgelehnt: weitermachen und spätestens nach 4 weiteren Antworten (etwa #NNN.16) erneut einen neuen Chat mit Startprompt und Template-Daten aus dem bisherigen Verlauf vorschlagen. Den Neustart kann der Nutzer auch jederzeit selbst verlangen.
- Der Neustart mit Startprompt und Template-Daten kann an den Zykluspunkten (zwölfte Antwort, spätestens vier Antworten nach Ablehnung) auch vom Nutzer selbst verlangt werden. Der Folgeschat verweist dann auf die jeweils aktuelle Antwortnummer, Beispiel: ☀️⭐🌕 #002 - #001.7.
- Zweck: Jeder so nummerierte Chat mit seinen Template-Daten ist ein chat-unabhängiger Abzweig und dient als Restore- und Snapshot-Punkt.

Offene Punkte: keine. Der Übergang nach #999 wurde am 25.11.26 auf konsistente Zählweise festgelegt, der Gültigkeitsbereich von #NNN am 25.11.26 auf projektweise plus global festgelegt, der Buchstaben-Zyklus am 25.11.26 auf groß zuerst mit ß auf Position 20 (A-S, ß, dann a-r, ſ, s) festgelegt, der Nachfolger nach Position 40 am 25.11.26 auf Durchgänge mit hochgestellter Kennung ², ³ usw. festgelegt, das Datumformat am 25.11.26 auf Buchstabe Doppelpunkt Leerzeichen dd|MMM|yy festgelegt, die Anwendungsphasen am 25.11.26 auf Test ab sofort bis 30.11.26 und feste Anwendung ab 01.12.26 festgelegt.

## Vergebene Chatnamen

| Buchstabe | Datum | Chatname |
| --- | --- | --- |
| a | 26.11.24 | INSTRUCTIONS-Block Test und Kürzung (UI-Titel: Regeln für Systemanweis...) |
| b | 26.11.24 | Gulaschsuppen-Rezepte |
| c | 26.11.24 | Ketchup Arten |
| d | 26.11.24 | Cola Sorten |
| e | 26.11.24 | Käsesorten UNESCO Erbe |

| f | 26.11.24 | Recherche DJ-Turntable der Zukunft |
| g | 26.11.24 | Druckkopfsysteme |
| h | 26.11.24 | 66-6-Intel Knowledge Cache |
| i | 26.11.24 | The Power Spielregeln |
| j | 26.11.24 | Urlaubsgeld Weihnachtsgeld Qvest GmbH |
| k | 26.11.18 | Arbeitsvertrag Qvest Fallstricke |

Nächster freier Buchstabe: v (nur relevanzführend für den historischen Globalstrang vor der Regeländerung 25.11.26; neue Stränge starten gemäß Zyklus neu bei A). Buchstabe u vergeben am 25.11.26 an den Chat Landebahn-Generation Begriffsfrage (Öffnungsdatum 26.11.24, Annahme).

| r | 26.11.24 | Pentium Pro Intel Test |

| s | 26.11.24 | Günstige 32GB-GPU LLM-Inferenz |

| p | 26.11.24 | Konnektoren-Erklaerung Connector-Liste |

| n | 26.11.24 | H100 3D-Pipeline |

| l | 26.11.24 | Stellen-Matching Person-Qvest-Posten |
| m | 26.11.24 | Linux für alten Laptop Redaktionsrunde |
| o | 26.11.24 | C&C Alarmstufe Rot 2 Programmiersprache |
| q | 26.11.24 | LLM-Inferenz-Vergleich strata lmstudio llamacpp vllm ovms (Redaktionsrunde) |

| t | 26.11.20 | Distributionsvergleich 2 Redaktionsrunde Canvas (46 Systeme, Extratabelle Kurzliste); nachgetragen am 25.11.26, Öffnungsdatum aus Canvas-Stand 20.11.2026 rekonstruiert (Annahme) |

| u | 26.11.24 | Landebahn-Generation Begriffsfrage; nachgetragen am 25.11.26, Öffnungsdatum aus Datumswechsel der Sitzung rekonstruiert (Annahme) |


Duplikathinweis: die Zeilen b und e existierten doppelt (kurz und ausgeschrieben); die ausgeschriebenen Formen "Gulaschsuppen-Rezepte" und "Käsesorten UNESCO Erbe" sind die gültigen Einträge. Die ausgeschriebenen Doppelzeilen am Dateiende wurden am 26.11.24 bereinigt.

Noch ohne Buchstabe (Datum unbekannt, aus Chatliste 26.11.24 erkannt): Bolognese-Rezepte nach UNE..., Intel SR-IOV Konfiguration, Lorem Ipsum Design, Prüfungsbewertung Netz..., Prüfungsbewertung Syst..., 55-4-VC4 verbinden.

## Vergebene Chatnamen, Strang ab 25.11.26 (neue Chats, Zyklus ab A)

| Buchstabe | Datum | Chatname |
| --- | --- | --- |
| A | 25.11.26 | Knowledge-Aufbau aus Konnektoren (#001, Build-Knowledge-from-Connectors) |
| B | 25.11.26 | Knowledge-Sanitizing |
| C | 25.11.26 | Blockbrain-Export Setups (#003, Global/Knowledge/Skills für Qvest) |
| D | 25.11.26 | Intel Cache Erweiterung OpenVINO-Knoten (#004) |
| E | 26.08.26 | Titelberatung Associate Service Engineer Pro AV Qvest; Öffnungsdatum aus Datumswechsel der Sitzung rekonstruiert (Annahme) |
| F | 25.11.26 | Chat Archivierung (#005; Globalzähler Fortsetzung nach #004, Annahme) |
| G | 25.11.26 | Miró Motiv-Künstlerfrage (#006) |
| H | 25.11.26 | Fried Chicken Übelkeit Ursachenfrage (#007) |
| I | 25.11.26 | IHK FISI AP2 Prüfungsaufgaben online finden (#008) |
| J | 26.11.26 | Diversifikation von Stack-Inferenzen auf Deviceebenen eines Hypervisors (#001 Projektzähler; #009 Globalzähler, Annahme) |
| K | 26.11.26 | Qwen3-30B-A3B MoE Übersicht (#010 Globalzähler, Fortsetzung nach #009, Annahme) |
| L | 26.11.26 | Board-Duell Redaktionsartikel RX880W vs W880-ACE SE (#002 Projektzähler; #011 Globalzähler, Annahme) |
| M | 26.11.26 | Realtek RTL8125BG vs RTL8125 (#012 Globalzähler, Fortsetzung nach #011, Annahme) |
| N | 26.11.26 | Testmatrix Stack-Inferenz Rack (#003 Projektzähler; #013 Globalzähler, Annahme) |
| O | 26.11.26 | CoE-Ankündigung Pseudomisierung (#014 Globalzähler, normaler Chat) |
| P | 26.11.26 | Antrag 6.0 und Projektauftrag Qvest Neubau (#004 Projektzähler; #015 Globalzähler, Folgeschat nach #013.8, Annahme) |
| Q | 26.11.26 | LLM-GPU-Eignung fünf Karten (#016 Globalzähler, normaler Chat, Fortsetzung nach #015, Annahme) |
| R | 26.11.26 | IHK Antrag Prüfer-Sicht Geistige Arbeit (#005 Projektzähler; #017 Globalzähler, Zwei-Themen-Prüfrunde Antrag 5.0 gegen 6.0) |
| S | 27.11.26 | Richtfunk Glasfaser Ersatz (#018 Globalzähler, normaler Chat) |
| T | 30.11.26 | IHK Antrag CP4-VC4-Migration mit lokalem LLM (#006 Projektzähler; #019 Globalzähler, Antrag als Canvas antrag-cp4-vc4-migration) |
| U | 30.11.26 | Antrag-Check gegen Anlage Entscheidungshilfe und IHK-Rheinhessen-Kriterien (#007 Projektzähler; #020 Globalzähler, Annahme: neuer Chat, da kein Verlauf aus Chat T übernommen) |
| V | 01.12.26 | Typst-Vorlage IHK Projektdokumentation aus Prüfungshinweisen, Anlage-Checkliste und Macke-Struktur (#008 Projektzähler; #021 Globalzähler, Fortsetzung nach #020, Annahme) |
| W | 01.12.26 | Funktionstestkatalog CP4-VC4 (#009 Projektzähler; #022 Globalzähler, Folgeschat nach #021.11) |
| X | 01.12.26 | Rack-CPU 250K Plus für Ausbaustufe 3 (#023 Globalzähler, normaler Chat, Strangfortführung nach Praxis der Einträge O/Q/S, Annahme); Chat auf Nutzerwunsch gelöscht am 02.12.26, Ergebnisse (Betriebsarten sriov_numvfs 0/2, RAM-Analyse, iGPU/NPU-Routen, Gehäuse-/Kühler-/Netzteil-Beratung mit Montech-Zwischenentscheidung, Argus-NIC-SR-IOV, Endkonfig-Bestellliste) nach privat-hardware (Endkonfig-Abschnitt 02.12.2026) und phase3-stack-diversifikation (chatverlaeufe.md, Themenblock Chat X) persistiert |
| Y | 01.12.26 | Intertech Argus SR-IOV Faehigkeit (#024 Globalzähler, normaler Chat, Fortsetzung nach #023, Annahme); Chat auf Nutzerwunsch gelöscht am 02.12.26, Ergebnisse nach 66-6-intel-knowledge-cache (Knoten INTEL.NETZ.ETHERNET-NICS) persistiert |
| Z | 01.12.26 | Rack NVMe PCIe 5.0 plus ZFS-Spiegel (#025 Globalzähler, normaler Chat, Fortsetzung nach #024, Annahme); Chat auf Nutzerwunsch gelöscht am 02.12.26, Ergebnisse nach privat-hardware (Update 02.12.2026: 2x Crucial P510 2TB ZFS-Spiegel statt Dreiplattenplan, Netzteilwechsel auf Fortron Advan GM 850W statt Montech Century II 850W, CI-03B-Käfigausbau, Lastprofil, Aufstellung Cube/Core Nano, H-606-Silentvariante) persistiert |
| ß | 02.12.26 | Nvidia A16 LLM-Eignung (#001 Projektzähler 66-6-6; #026 Globalzähler, Fortsetzung nach #025, Annahme) |
| a | 02.12.26 | Radeon AI PRO R9700 vs Radeon Pro W7800 (#001 Projektzähler 66-6-66 AMD; #027 Globalzähler, Fortsetzung nach #026, Annahme) |
| A | 02.12.26 | Amtliche Schreiben Bahnheim Kelleröffnung Rechtmäßigkeit (#001 Projektzähler 88-0; #028 Globalzähler, Fortsetzung nach #027) |
| b | 02.12.26 | Überweisungsgültigkeit Behandlungsserie GKV (#029 Globalzähler, normaler Chat, Fortsetzung nach #028, Annahme; Titel bewusst neutral ohne Gesundheitsangaben) |
| c | 02.12.26 | Blockbrain-Export v5 ZIP-Paket (#030 Globalzähler, normaler Chat, Fortsetzung nach #029, Annahme) |

Projektzuordnung des Projektstrangs (01.12.2026): Chat V (#008) gehört zum Vibe-Projekt "11-1-1-IHK-PROJEKT-DOKU" (vom Nutzer umbenannt am 01.12.2026). Nummernfamilie 11-1-1 nach dem Muster der 66-6-Familie (66-6-6 NVIDIA, 66-6-66 AMD, 66-6-Intel): wiederholte Ziffer als Familienschlüssel, Tripel-Präfix, Großbuchstaben-Titel. Die Zuordnung der früheren Projektzähler-Chats #001 bis #007 zum selben Vibe-Projekt ist Annahme; eine dokumentierte Nummernvergabestelle für die 11-Familie existiert noch nicht.
