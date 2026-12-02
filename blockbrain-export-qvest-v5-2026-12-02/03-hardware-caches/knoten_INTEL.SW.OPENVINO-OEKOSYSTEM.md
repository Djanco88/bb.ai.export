# Knoten INTEL.SW.OPENVINO-OEKOSYSTEM (OpenVINO-Ökosystem: Repos und Integrationen)

knoten_id: INTEL.SW.OPENVINO-OEKOSYSTEM
Kategorie: AI, Ökosystem und Framework-Anbindungen (Nebenstrang der Landkarte)
Status: VERIFIZIERT (Snapshot 25.11.2026; keine eigene Nutzung im Projekt)

Herkunft der Angaben: geprüft am 25.11.2026 über die GitHub-Organisationsübersicht openvinotoolkit (47 Repositories) und die OpenVINO-Integrations-Doku (Version 2025.4) auf Nutzeranfrage.

Doku-Zugänge (Nutzerübergabe 25.11.2026, fuer Aktualisierungsroutine am 1. und 15.): aktuelle Doku https://docs.openvino.ai/2026/index.html; Archiv aller Vorgängerversionen https://docs.openvino.ai/archives/index.html.

## Ebene 1: Wissen

Die Organisation openvinotoolkit führt neben den Kern-Repos weitere projektrelevante Komponenten (Stand Abruf 25.11.2026): openvino.genai (eigenes Repo "Run Generative AI models with simple C++/Python API and using OpenVINO Runtime", zuletzt aktualisiert 25.11.2026), openvino (Haupt-Toolkit), model_server, physicalai (Runtime-Paket fuer Roboter-Policies, passend zur Komponente "Physical AI" der OpenVINO-Hauptwerkzeuge), openvino_tokenizers (Tokenizer-Erweiterung), oneDNN (oneAPI Deep Neural Network Library; in der Landkarte als Framework-Anbindung in TensorFlow/PyTorch geführt), nncf (Neural Network Compression Framework fuer OpenVINO-Inferenz; Komprimierungsframework des OpenVINO-Stacks), npu_compiler (Intel NPU Compiler, MLIR; fuer das Projekt irrelevant, da keine NPU-Hardware: Tiger-Lake-Workbook ohne NPU, Rack-GPU ohne NPU), mediapipe (OVMS-Deprecation-Hintergrund), openvino_notebooks, open_model_zoo, awesome-openvino, docker_ci; archiviert u. a. operator (OpenShift/Kubernetes). [Quelle: github.com/orgs/openvinotoolkit/repositories, Abruf 25.11.2026]

Integrationen laut offizieller Doku (Stand Dokumentversion 2025.4): Hugging Face Optimum-Intel (HF hostet voroptimierte OpenVINO-IR-Modelle), OpenVINO Execution Provider fuer ONNX Runtime, torch.compile mit OpenVINO-Backend, OpenVINO-LLMs mit LlamaIndex, OpenVINO-Backend fuer ExecuTorch, OpenVINO-Integration fuer LangChain, Intel Geti, AI Playground (unterstuetzt OpenVINO-optimierte Modelle wie TinyLlama, Mistral 7B, Phi-3 mini, keine Konvertierung noetig), Intel AI Assistant Builder (Phi-3, Qwen2.5, lokale Assistenten). [Quelle: docs.openvino.ai 2025, OpenVINO Integrations, Abruf 25.11.2026; Dokumentstand 2025.4]

## Ebene 2: Entwicklung

- Fuer die KI-Plattform anschließbar ohne neue Inferenz-Stack-Teile: OVMS stellt eine OpenAI-kompatible REST-API bereit; LangChain und LlamaIndex binden OpenVINO-Modelle direkt an (Doku-Beispiele mit ov_config: PERFORMANCE_HINT, NUM_STREAMS, CACHE_DIR). [Quelle: Integrations-Doku 2025.4, Abruf 25.11.2026]
- NNCF ist das Komprimierungsframework des Ökosystems; konkrete Nutzung durch Optimum-CLI im Projekt nicht nachgewiesen. [Annahme]

## Ebene 3: Ist-Datenbank

- Kein eigener Einsatz von LangChain, LlamaIndex, ONNX-RT-EP, torch.compile, ExecuTorch, Geti, AI Playground oder AI Assistant Builder im Projekt. [DATENLÜCKE: Bewertung bleibt offen]
- AI Playground als Referenz fuer voroptimierten Mistral-7B/OpenVINO-Betrieb (Projekt nutzt Mistral-7B-Instruct-v0.3-int4-ov). [Quelle: Integrations-Doku 2025.4; Zuordnung als Referenz, Annahme]
- Snapshotcharakter: Repo- und Doku-Stände vom 25.11.2026; Prüflaufvermerk der Aktualisierungsroutine am 01.12.2026 vorgesehen.

## Kanten

- INTEL.SW.OPENVINO-OVMS / INTEL.SW.OPENVINO-GENAI / INTEL.SW.OPTIMUM-CLI (Kern-Kanten)
- INTEL.SW.LLM-MODELLE-INT4 (HF-Bezugsweg voroptimierter IR-Modelle)
- INTEL.SW.LLAMA-CPP (Drittanbieter-Schnittstelle, siehe dort)
- Hugging Face (Connector-Anbindung vorhanden)
