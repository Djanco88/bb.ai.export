# Knoten INTEL.AV.MEDIA-DRIVER (Intel Media Driver)

knoten_id: INTEL.AV.MEDIA-DRIVER
Kategorie: AV/Media (Sektion 1 der Landkarte)
Status: DATENLÜCKE (Paketinstallation belegt; Version und Einsatz unprotokolliert)

Herkunft der Angaben: M2-Beginn am 25.11.2026; Basis Startbestand intel-arc-openvino-ai.

## Ebene 1: Wissen

Intel Media Driver: von Intel geführter Linux-Medientreiber für Intel-GPUs; M2-Knoten der AV-Sektion. [Quelle: Projektanweisung v1.0, Abschnitt 3.1; Definition als Annahme gekennzeichnet]

## Ebene 2: Entwicklung

- Paket intel-media-driver ist Teil der Treiberliste der Alma-10-KI-VM (mit intel-gpu-tools, intel-compute-runtime, level-zero). [Quelle: Projektdokument "ihk projekt genai.docx"]

## Ebene 3: Ist-Datenbank

- [DATENLÜCKE: Version, Konfiguration, Mediennutzung im Projekt unprotokolliert; keine Ist-Daten zu QuickSync/oneVNL im Bestand laut Projektanweisung Abschnitt 10]

## Kanten

- INTEL.AV.QUICKSYNC, INTEL.AV.ONEVPL (AV-Schichten)
- INTEL.GPU.ARC-PRO-B60 (Zielgerät im Rack)
- INTEL.SW.COMPUTE-RUNTIME (gemeinsame Treiberliste der Gast-VM)
