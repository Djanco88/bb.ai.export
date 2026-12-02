# Knoten INTEL.SW.COMPUTE-RUNTIME (compute-runtime / Level Zero)

knoten_id: INTEL.SW.COMPUTE-RUNTIME
Kategorie: Virtualisierung/OS, GPU-Computing-Schicht
Status: DATENLÜCKE (Paketliste belegt; Versionen und Verhalten gegen B60 unprüft)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Intel compute-runtime mit Level Zero: GPU-Computing-Schicht (OpenCL/Level-Zero-Frontends), auf der OpenVINO Geraete-Plugins und die Gabelungspruefung (available_devices) aufsetzen. Treiber in der Alma-VM: intel-gpu-tools, intel-compute-runtime, level-zero (zusammen mit intel-media-driver). [Quelle: Projektdokument "ihk projekt genai.docx"]

## Ebene 2: Entwicklung

- Treiberkette im Gast vor Pfad-A-Freigabe validieren: Xe-Kerneltreiber + compute-runtime/level-zero auf Alma 10.2 (Community-Widerspruch zur VF-Erkennung, siehe Knoten INTEL.SW.LLAMA-CPP). [Quelle: Wissensordner ihk-rack-projekt]
- Bereits bekannte VF-Besonderheit: compute-runtime/Level Zero meldet teils PF-Groesse statt VF-Partition (VF-BAR-Groesse xe.vram_bar_size ausreichend dimensionieren). [Quelle: Wissensordner ihk-rack-projekt]

## Ebene 3: Ist-Datenbank

- [DATENLÜCKE: Versionen der compute-runtime und level-zero im Projekt unprotokolliert]
- Offene P6-Prüfung: compute-runtime- und level-zero-Verhalten gegen B60 auf EL10-Kernel 6.12 (Intel-Richtwert fuer xe Full Support: 6.15; BMG-Reifung laut Community erst 6.17, LOW_CONFIDENCE). [Quelle: ist-daten-extra 1.4/6, Abrufe 17.11.2026]
- GPU-Device-Test (Windows, Iris Xe): OVMS-Log "Available devices for Open VINO: CPU, GPU" zeigt Device-Erkennung durch die Runtime. [Messwert 18.11.2026, Knoten INTEL.SW.OPENVINO-OVMS]

## Kanten

- INTEL.GPU.ARC-PRO-B60 (Zielgerät)
- INTEL.VIRT.SR-IOV (VF-Erkennung)
- INTEL.SW.OPENVINO-GENAI (available_devices-Gabelung)
- INTEL.SW.LLAMA-CPP (Vulkan-Alternative bei fehlender VF-Erkennung)
