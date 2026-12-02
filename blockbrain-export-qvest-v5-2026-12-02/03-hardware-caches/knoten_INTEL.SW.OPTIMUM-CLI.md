# Knoten INTEL.SW.OPTIMUM-CLI (Optimum-CLI / optimum-intel)

knoten_id: INTEL.SW.OPTIMUM-CLI
Kategorie: AI, Modell-Export und -Komprimierung
Status: IN_ARBEIT (Nutzung und Kommandoumfang per DeepWiki belegt 25.11.2026; konkrete Version und eigener Einsatzstand: DATENLÜCKE)

Herkunft der Angaben: DeepWiki-Prüfung 25.11.2026 aus Anlass des M1-Teilimports (DATENLÜCKE der Projektbasis).

## Ebene 1: Wissen

optimum-intel ist die Hugging-Face-Integrationsschicht für OpenVINO mit Transformers, Diffusers, Sentence Transformers und timm; sie exportiert Modelle in das OpenVINO-IR-Format und führt Inferenz über die OpenVINO Runtime aus. CLI-Einstieg ist optimum-cli mit dem Unterbefehl export openvino; es gibt keinen separat benannten "Optimum CLI für OpenVINO". [Quelle: DeepWiki huggingface/optimum-intel, Abruf 25.11.2026]

## Ebene 2: Entwicklung

- Export: optimum-cli export openvino --model MODEL OUTPUT; exportiert Hub- oder lokale Modelle ins OpenVINO-IR. [Quelle: DeepWiki huggingface/optimum-intel, Abruf 25.11.2026]
- Gewichts-Komprimierung beim Export: --weight-format int4 (auch int8, fp16 u. a.); data-aware über --dataset; Algorithmen --awq, --gptq, --scale-estimation. Volle Quantisierung von Gewichten und Aktivierungen über --quant-mode (z. B. int8) mit Kalibrierdatensatz; --weight-format und --quant-mode schließen sich gegenseitig aus; ohne passende Default-Konfiguration ist für --quant-mode ein Dataset Pflicht. [Quelle: DeepWiki huggingface/optimum-intel, Abruf 25.11.2026]

## Ebene 3: Ist-Datenbank

- Konkrete Release-Version: nicht dokumentiert, README verweist ohne Nummer auf die Releases-Seite. [DATENLÜCKE; Quelle: DeepWiki huggingface/optimum-intel, Abruf 25.11.2026]
- Eigener Einsatzstand im Projekt: keiner dokumentiert. [DATENLÜCKE: Base/Toolkit/Optimum-CLI waren initial komplett offene Punkte; Herstellungsweg der im Projekt genutzten INT4-OpenVINO-IR-Modelle nicht dokumentiert]

## Kanten

- INTEL.SW.LLM-MODELLE-INT4 (Exportprodukt: INT4-Modelle im OpenVINO-IR)
- INTEL.SW.OPENVINO-TOOLKIT (IR-Format und Runtime-Ziel)
- INTEL.SW.OPENVINO-GENAI (GenAI ist Alternative für die Inferenz des fertigen Exports, nicht der Exporter)
- Hugging Face (Bezugsweg der Modelle, Anbindung über Connector)
