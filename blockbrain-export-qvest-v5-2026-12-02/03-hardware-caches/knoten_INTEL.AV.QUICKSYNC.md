# Knoten INTEL.AV.QUICKSYNC (Intel QuickSync / QSV)

knoten_id: INTEL.AV.QUICKSYNC
Kategorie: AV/Media (Sektion 1 der Landkarte)
Status: DATENLÜCKE (definitionell; keine Ist-Daten im Bestand)

Herkunft der Angaben: M2-Beginn am 25.11.2026; Basis Projektanweisung v1.0 (Abschnitt 3.1 und 10) und Startbestand intel-arc-openvino-ai.

## Ebene 1: Wissen

Intel QuickSync (QSV): medienbeschleunigtes Encoding/Decoding in Intel-iGPUs/CPUs; in der Landkarte als AV-Sektion-Knoten QuickSync/iGPU geführt (M2-Kernknoten neben oneVPL und Media Driver). [Quelle: Projektanweisung v1.0, Abschnitt 3.1 und 8]

## Ebene 2: Entwicklung

[DATENLÜCKE: keine Setup-Route, keine Konfiguration im Bestand; AV-Sektion laut Abschnitt 10 vollständig offen]

## Ebene 3: Ist-Datenbank

- Community-Angabe mit Projektbezug: "VF is only recognized as a Vulkan device, so OpenVINO and Quicksync do not appear to be supported" (Level1techs, VF-Betrieb auf Arc). [LOW_CONFIDENCE, Einzelquelle; Projektdokument "ihk projekt llama.docx"]
- Keine Ist-Daten zu QuickSync im Bestand; VC-4-Betrieb auf der Rack-VM nutzt laut Ist-Basis keine dokumentierte QuickSync-Last. [DATENLÜCKE: komplette AV-Sektion initial offen, Projektanweisung Abschnitt 10]

## Kanten

- INTEL.CPU.CORE-ULTRA-270K-PLUS (iGPU als QuickSync-Träger des Hosts)
- INTEL.AV.ONEVPL, INTEL.AV.MEDIA-DRIVER (Software-Schichten der AV-Sektion)
- INTEL.VIRT.SR-IOV (Community-Angabe: kein QuickSync auf VFs; zu prüfen)
