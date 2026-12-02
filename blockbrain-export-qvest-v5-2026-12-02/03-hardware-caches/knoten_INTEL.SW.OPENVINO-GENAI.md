# Knoten INTEL.SW.OPENVINO-GENAI (OpenVINO GenAI)

knoten_id: INTEL.SW.OPENVINO-GENAI
Kategorie: AI, LLM-Infrastruktur (Pfad A)
Status: VERIFIZIERT (CPU-Route); GPU/VF-Betrieb: DATENLÜCKE

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen; DeepWiki-Prüfung 25.11.2026 gesondert gekennzeichnet.

## Ebene 1: Wissen

OpenVINO GenAI: Paket für generative KI-/LLM-Inferenz (LLMPipeline) auf Basis der OpenVINO Runtime; offizieller Bezugsweg PyPI (pip install openvino-genai). Gehört laut OpenVINO-Doku zu den vier Hauptwerkzeugen neben Base Package, Physical AI und Model Server. [Quelle: DeepWiki openvinotoolkit/openvino, Abruf 25.11.2026] Eigenes Repository der Organisation: openvinotoolkit/openvino.genai ("Run Generative AI models with simple C++/Python API and using OpenVINO Runtime", Apache 2.0, zuletzt aktualisiert 25.11.2026). [Quelle: GitHub-Organisationsübersicht openvinotoolkit, Abruf 25.11.2026] Tokenizer-Erweiterung als eigenes Repo (openvino_tokenizers) vorhanden. [Quelle: ebenda]

## Ebene 2: Entwicklung

- Installation: pip install openvino-genai in Python-3.12-venv; Projektdokument-Route: venv /opt/ovms-env, Aufruf LLMPipeline(model_path, "GPU"). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026; Projektdokument "ihk projekt genai.docx"]
- Gabelungspunkt Pfad A/B: python3 -c "import openvino as ov; print(ov.Core().available_devices)" nach Treiberinstallation in der VM. ['CPU','GPU'] oder ['CPU','GPU.0'] -> Pfad A (GenAI auf der VF). Nur ['CPU'] -> Pfad B (Vulkan/llama.cpp). Kein OpenVINO-Workaround, eine VF als GPU nutzbar zu machen. [Quelle: Projektdokumente "ihk projekt genai.docx" / "ihk projekt llama.docx"]
- Pfad A: eine LLMPipeline pro VF (Multi-Device nicht unterstützt); pro VF ein systemd-Service mit eigener ZE_AFFINITY_MASK (0, 1, ...); GPU-Auslastung mit intel_gpu_top überwachen. [Quelle: Projektdokument "ihk projekt genai.docx"]

## Ebene 3: Ist-Datenbank

- OpenVINO GenAI 2026.4.1.0 als Python-Paket, auf der Webuo-VM in ~/ov-genai (venv, Python 3.12). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- Messwert: 7B int4, GenAI venv, Webuo-VM (4 vCPU): 44,6 s bei max_new_tokens=100. [Messwert 19.10.2026]
- GPU/VF-Inferenz: keine Messwerte. [DATENLÜCKE: VF-GPU-Betrieb noch nicht umgesetzt; Token-Rate auf VF offen]

## Kanten

- INTEL.SW.OPENVINO-BASE (baut auf OpenVINO Runtime auf)
- INTEL.SW.OPENVINO-OVMS (Pfad A/B-Entscheidung über available_devices)
- INTEL.SW.LLAMA-CPP (Pfad-B-Alternative)
- INTEL.SW.LLM-MODELLE-INT4 (führt die INT4-Modelle aus)
- INTEL.SW.OPTIMUM-CLI (mögliche Exportkette der Modelle ins OV-IR)
- INTEL.GPU.ARC-PRO-B60 (geplantes VF-Ziel; Knoten noch nicht angelegt)
- INTEL.VIRT.SR-IOV (Voraussetzung VF-Betrieb; Knoten noch nicht angelegt)
