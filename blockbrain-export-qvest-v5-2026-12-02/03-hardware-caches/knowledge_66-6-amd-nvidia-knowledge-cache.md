---
name: 66-6-amd-nvidia-knowledge-cache
display_name: "66-6 KMD - Intel/NVIDIA/AMD - IndexDir"
description: "Index 66-6 über alle drei Hersteller-Projekte: verbindliche Nummernzuordnung 66-6-6 = NVIDIA Knowledge Hub, 66-6-66 = AMD Knowledge Base, Intel mit Namenspräfix als Vorlagenprojekt; Anker, Teamlogik und Update-Routinen; Historie der superseded Kombianweisung"
---

# 66-6 KMD - Intel/NVIDIA/AMD - IndexDir

Gemeinsamer Index der drei Hersteller-Wissensprojekte unter dem Nummernschema 66-6. Der Ordner enthält selbst keinen Fachinhalt, sondern nur Zuordnung, Querverweise und gemeinsame Regeln. Für Projektarbeit immer die Einzelanweisungen verwenden.

Verbindliche Zuordnung (Stand 25.11.2026):

- 66-6-6 = NVIDIA Knowledge Hub: siehe [66-6-6 NVIDIA Knowledge Hub](../66-6-6-nvidia-knowledge-hub/KNOWLEDGE.md)
- 66-6-66 = AMD Knowledge Base: siehe [66-6-66 AMD Knowledge Base](../66-6-66-amd-knowledge-base/KNOWLEDGE.md)
- 66-6-Intel = Intel Knowledge Cache (Vorlagenprojekt): siehe [66-6-Intel Knowledge Cache](../66-6-intel-knowledge-cache/KNOWLEDGE.md); ausgebaut am 25.11.2026 mit knoten/-Index plus 17 Knotendateien

Historie: dieser Ordner war ursprünglich die kombinierte Projektanweisung für AMD und NVIDIA (v1.0, 24.11.2026). Sie ist durch zwei einzelne Projektanweisungen ersetzt, je eigener Knowledge-Ordner mit Volltext. Die Nummernzuordnung der kombinierten Fassung war vertauscht (dort AMD auf 66-6-6, NVIDIA auf 66-6-66); korrigiert am 24.11.2026 nach Nutzerangabe. Am 25.11.2026 wurde der Index per Nutzerentscheidung um Intel erweitert, damit alle drei 66-6-Projekte an einer Stelle verzeichnet sind.

- [Projektanweisung (kombiniert, superseded)](./projektanweisung.md)

Gemeinsame Regeln aller drei Projekte:

- Vorlage ist die Intel-Anweisung v1.0 (Abschnittsstruktur, Knotenmodell, Verifikationsregeln, Teamlogik, Meilensteine M0-M4, Abnahmekriterien). Beide Einzelanweisungen (NVIDIA, AMD) folgen ihr.
- Abdeckung je Projekt explizit Consumer bis Datacenter plus Neben- und Satellitenstränge, Landkarte in fester Workload-Reihenfolge AV, AI, Virtualisierung, Workstation-Lasten, Gaming/Rest (Mining nur bei Relevanz), gefolgt von Hardware/Plattform, darüber hinaus und Nebensträngen (Vorgabe des Nutzers 24.11.2026): NVIDIA GeForce bis BlueField, Arm-Stacks (Grace, DGX Spark), GeForce NOW, Schnittstellen nativ und Dritt; AMD Ryzen Mobile bis Instinct, Architekturen (Zen, RDNA, CDNA, XDNA), Konsolen-/Semi-Custom-SoCs, APUs/Chipsätze, Adreno-Abgrenzung, AV1, Schnittstellen nativ und Dritt; Intel analog Architekturen, Chipsätze, Optane, Altera, Mobileye, Matrox-/OEM-Karten, oneDNN-Framework-Anbindungen.
- Gemeinsamer Ist-Daten-Ursprung: [Private Hardware](../privat-hardware/KNOWLEDGE.md) (RTX 2060/Turing plus Ryzen 7 4800H, RX 9070 XT/RDNA4-Stack des Freundes-PCs, Core Ultra 7 270K Plus plus Arc Pro B60, Stand 23.11.2026).
- Antwortanker je Projekt (Nutzerangabe 25.11.2026): Intel-Chats 💎ℹ️🔵, NVIDIA-Chats ♻️✅💚, AMD-Chats 💯🅰️⛔️; erste und letzte Zeile jeder Antwort, sonst kein Text in diesen Zeilen.
- Aktualisierungsroutine je Projekt (Anweisungs-Abschnitt 7): am 1. und 15. jedes Monats Prüfung auf neue Hersteller-Daten über die Hersteller-Seiten, GitHub-Releases, DeepWiki und Tavily; Prüflauf-Vermerk je Knoten, auch negatives Ergebnis; EOL-Ankündigungen sofort vermerken (24.11.2026).

Status: Index über alle drei 66-6-Projekte, Intel-Aufnahme festgehalten am 25.11.2026. Kein Archivkandidat; der Ordner bleibt dauerhaft aktiv, solange mindestens eines der drei Projekte läuft.
