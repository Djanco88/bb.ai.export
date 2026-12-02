# Script-Engineering: verbindliche Muster (komplett anonymisiert)

Destillat vom 25.11.2026 aus den vollständigen Projektständen 10-11/2026 (Installations- und Umbaupakete, Extraktions- und Prüfdisziplin). Vollständig anonymisiert. Diese Muster gelten projektübergreifend für jedes Linux-Installations-Scriptpaket. Vollständige Originale in den Projektwissensordnern (siehe projekt-quellen.md).

## Aufbau (drei Schichten je Script)

1. Vorlauf: Ablageort und Rechte, Ausführungsort (Host gegen VM, expliziter Guard), Voraussetzungen (Reihenfolge, Reboot- und Kaltstart-Punkte, Snapshots), Log-Pfad.
2. Hauptlauf: Skriptkorpus; erwartete Ausgabe je Schritt vor der Ausführung definieren.
3. Nachlauf: Prüfung (Syntax- und Wirkprüfung), manuelle Gegenproben, Abbruchfälle mit Ursache und Lösung, nächster Schritt.

## Verbindliche Regeln

- Idempotenz: Zielzustand vor der Änderung prüfen; jedes Script wiederholbar. Ist-Zustand vor jedem Abbruch, Löschen und Überschreiben verifizieren; nie aus Logausgaben allein schließen.
- set -euo pipefail; kein stiller Fehlerdurchlauf.
- Jeden Lauf per tee protokollieren (Nachweis), Log mit Scriptname, Datum, Zeit.
- Rollback-Punkt vor jedem Eingriff: VM-Snapshot beziehungsweise Sicherung der geänderten Host-Konfiguration.
- Alle Adressen, Pfade, Ports, Namen zentral in einer conf-Datei; keine Hartkodierung; conf identisch auf allen Zielen unter /etc ablegen.
- Zahlen im Scriptkommentar mit Herkunft; Messlücken als DATENLÜCKE; keine Schätzwerte als Fakt; Berechnungen nachvollziehbar.
- Zeilenenden LF prüfen: CRLF ist Abbruchgrund. bash -n vor jedem Lauf; nach jeder Änderung erneut.
- Guard für die Ausführungsumgebung (z. B. [ -d /etc/pve ] gegen Ausführung auf dem falschen System); Host-Scripte nur auf dem Host, VM-Scripte nur in der VM.
- Nummerierungsfolge = Ausführungsreihenfolge und Lieferstruktur; Reboot- und Kaltstart-Unterbrechungen im Vorlauf dokumentieren; Zerstörungsvariablen (Wipe) nur mit expliziter Bestätigung belegt.
- Bei erwarteten Abweichungen: anhalten und melden, nicht eigenmächtig korrigieren; fachliche Fehler und Inkonsistenzen nur melden [DATENLÜCKE-Register].

## Auslieferungs- und Extraktionsmuster (aus .txt mit Markdown-Rahmen)

- Skriptkorpus zwischen den bash-Fences exakt und vollständig extrahieren, ohne Markdown-Rahmen, LF, UTF-8.
- Renderingschäden systematisch reparieren, danach bash -n: "${VAR}" zu "$ VAR" oder zerstörte Variablenreferenzen wiederherstellen; fehlende Funktionsrümpfe { } ergänzen; if/fi-Blöcke rekonstruieren; zerstörte EOT-Heredocs reparieren; Reparatur im Kopfkomentar dokumentieren (Datum, Stelle).
- Nur Syntax- und Rendering-Reparatur; keine inhaltlichen Verbesserungen, keine neuen Funktionen, keine geänderten Werte.
- Konsistenzprüfung nach der Extraktion: Cross-Check der conf-Variablen gegen jedes Script; Ergebnismeldungen der einen Datei gegen Voraussetzungen der nächsten; verbindlicher Lieferplan nur aus der abschließenden Verifikationsdatei.
