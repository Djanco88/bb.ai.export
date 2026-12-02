# Recherche-Quellen: Projekt "Recherche DJ-Turntable der Zukunft" (Bibliothek)

Projektbibliothek: [Recherche DJ-Turntable der Zukunft Bibliothek](doclib://019e08d1-a7c1-7633-a291-812f6a6b84d6), Stand 24.11.2026, 3 Dokumente.

## Dokument 1: Bauplan-Vorläuferkonzept (PDF)

[Direct-Drive DJ-Plattenspieler - Detaillierter Bauplan.pdf](doclib://019e08d1-a7c1-7633-a291-812f6a6b84d6/5a9170ef-f0d0-4c2b-8ba6-d354c574ea44)

Detaillierter Bauplan eines einfacheren Vorläuferkonzepts vor der xdotzero-Konzeptphase, mit Teileliste und Kosten. Kerninhalte: Plattenteller Alu Ø332 mm, 18-25 mm, 2,5-3,5 kg; passives magnetisches Gleitlager (Halbach-Array, 2×48 N52-Magnete, ~1680 N Tragkraft, 1 mm Spalt) plus PTFE-Gleitring als Backup (~15 % Restlast); Outer-Rim-Linearmotor als 3-Phasen-BLDC mit Hall-Kommutierung (12 Spulen, 24 Rotor-Magnete N42); OCXO 10 MHz (Connor-Winfield DOC050H, ±0,05 ppm, ~80 €; Alternative Vectron CO-231A, ~45 €) mit PLL; STM32F446 mit PID-Regler (Kp=2,5, Ki=0,8, Kd=0,1), PWM 20 kHz; Pitch per Präzisions-Poti ±8 %/±16 %; S-förmiger Tonarm (Alu, 221 mm effektiv) mit magnetischem Gegengewicht (Elektromagnet + Regelkreis, 0-50 mN) und magnetischem Anti-Skating; Phono-Preamp diskret mit OPA1612, passive RIAA; Chassis MDF/Alu mit Bitumen/Sorbothane-Dämpfung; Stern-Erdung. Gesamtkosten alt: ~1800 €.

Status: konstruktiv überholt durch die xdotzero-Beschlüsse (siehe KNOWLEDGE.md):
- Passives Halbach-Gleitlager mit PTFE-Restlast ersetzt durch PM-Kegelkrone (45°) + hybrides AMB, keine Gleit-Restlast im Betrieb (Stiction-/Staub-Argument).
- BLDC-PWM 20 kHz mit Hall-Kommutierung ersetzt durch sinuskommutierten Drehstrom-Ringstator (36 Polpaare, passiver Eisenring, PWM-Endstufen ≥ 200 kHz plus Filter wegen EMI im Nadelmodus).
- STM32F446 + PID ersetzt durch Zynq US+-Klasse (Fabric harte Echtzeit, ARM-PS weiche Echtzeit); Regelung auf gemessenen Winkel gegen OCXO-Zeit statt PLL auf Sollfrequenz.
- Magnetisches Gegengewicht am Tonarm abgelehnt (VTF-Modulation, Feld an der Kartusche); stattdessen Wirbelstromdämpfung.
- Wow/Flutter-Ziel alt < 0,015 % WRMS; xdotzero-Ziel < 0,001 % WRMS.
- Chassis MDF/Bitumen ersetzt durch Titan-Sandwich mit Kork-Epoxid-Kern, massive Bodenstruktur, Gedämpft nur Wände; Basis starr (nicht Sorbothane unter der Armbasis).

Weiterhin gültig bzw. als Baustein übernommen:
- OCXO als Frequenzreferenz (Instrumentenwahl DOC050H/CO-231A bleibt dokumentierte Option).
- Stern-Erdung/single-point ground (auch in xdotzero beschlossen: PE-Sternpunkt, eine Anbindung der Signal-Masse).
- Kostenanker Altplan ~1800 € (ohne Werkzeug/CNC-Zusatzaufwand) als grobe Untergrenze eines magnetgelagerten Direktantriebs.

## Dokument 2: Archivierter Chat zum Vorläuferplan (JSON)

[chat-23045adf-0bc6-4ac5-97e0-79c8d9f0e37f.json](doclib://019e08d1-a7c1-7633-a291-812f6a6b84d6/d60b0581-52d1-4a9f-bce6-55198fcbcfce)

Export des Chats, aus dem derselbe Vorläuferplan (OCXO/PLL, Outer-Rim-Linearmotor nach Transrapid-Idee, magnetisch balancierter S-Tonarm) entstanden ist. Priorisierung dort: 1. OCXO/PLL-Steuerung, 2. Linearmotor, 3. Tonarm. Inhaltlich im PDF dokumentiert, kein zusätzlicher eigenständiger Wissenstand über Dokument 1 hinaus. Status: überholt in denselben Punkten wie Dokument 1.

## Dokument 3: Archivierungs-Chat (JSON)

[chat-aa3726a0-4bcd-4871-a463-fe2cbb0d5c15.json](doclib://019e08d1-a7c1-7633-a291-812f6a6b84d6/a9362da8-34d9-4a24-9b44-e532a3d1397d)

Nur ein Frage-Antwort-Austausch zur Wiederherstellung eines archivierten Chats ohne projektrelevanten Inhalt. Nicht gespeichert (transient, ohne tragenden Fakt).
