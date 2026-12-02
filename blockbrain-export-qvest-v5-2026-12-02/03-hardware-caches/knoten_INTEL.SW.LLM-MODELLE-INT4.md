# Knoten INTEL.SW.LLM-MODELLE-INT4 (INT4-LLM-Modelle im OpenVINO-IR)

knoten_id: INTEL.SW.LLM-MODELLE-INT4
Kategorie: AI, Modelle
Status: VERIFIZIERT (CPU-Betrieb); GPU/VF-Betrieb: offen

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

INT4-quantisierte LLMs im OpenVINO-IR-Format (Hugging-Face-Exporte, INT4_ASYM, group_size 128); im Projekt Mistral-7B und Mistral-Nemo-12B; GGUF Q4_K_M als Pfad-B-Alternative (llama.cpp). Exportweg solcher IR-Modelle generell über Optimum-CLI (siehe Knoten INTEL.SW.OPTIMUM-CLI; Herstellung der konkreten Projektmodelle nicht dokumentiert).

## Ebene 2: Entwicklung

- Bezug über Hugging Face; Download durch OVMS selbst (libgit2/LFS, ca. 11 MiB/s im Projekt). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- Betrieb über OVMS (--source_model) oder GenAI LLMPipeline; Skript-Default der Rack-VM ist das 12B-Modell. [Quelle: Wissensordner ihk-rack-projekt]

## Ebene 3: Ist-Datenbank

- OpenVINO/Mistral-7B-Instruct-v0.3-int4-ov: INT4_ASYM, group_size 128, openvino_model.bin 3,90 GB. [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- CelesteImperia/Mistral-Nemo-12B-Instruct-OpenVINO-INT4 (HF-OpenVINO-IR-Export, INT4 asymmetrisch, Group Size 128, Apache 2.0): Verzeichnis und openvino_model.bin je 6,6 G; Skript-Default der Rack-VM. [Messwert 26.10.2026, Wissensordner ihk-rack-projekt]
- Phi-3-mini-FastDraft-50M-int8-ov: Draft-Modell für Speculative Decoding, kein Chatmodell; nur Windows-Livetest 18.11.2026. [Messwert 18.11.2026]
- RAM-Verhalten unter OVMS (resident nach erstem Request) und Token-Raten: siehe Knoten INTEL.SW.OPENVINO-OVMS (Messwerte 20.10.-02.11.2026).
- Pfad-B-Alternative: bartowski/Mistral-Nemo-Instruct-2407-GGUF, Q4_K_M ca. 7,4 GB [Quelle: Projektdokument "ihk projekt llama.docx"; "99,2 % Effizienz" unbelegt, LOW_CONFIDENCE].
- Offen: Kalt-Antwortzeit 12B (time_total nicht protokolliert); Token-Rate auf VF (GPU). [DATENLÜCKE]

## Kanten

- INTEL.SW.OPENVINO-OVMS (Serving)
- INTEL.SW.OPENVINO-GENAI (Pfad A)
- INTEL.SW.LLAMA-CPP (Pfad B, GGUF-Alternative)
- INTEL.SW.OPTIMUM-CLI (möglicher Exportweg)
- INTEL.GPU.ARC-PRO-B60 (geplantes VF-Ziel; Knoten noch nicht angelegt)
