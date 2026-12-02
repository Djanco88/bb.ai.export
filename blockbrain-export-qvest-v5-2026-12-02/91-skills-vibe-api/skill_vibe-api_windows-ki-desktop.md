---
name: windows-ki-desktop
description: Lade diesen Skill, wann immer der Nutzer die Windows-Bare-Metal-KI-Variante
  (Sonderaufgabe), Windows 11 als Main-OS, Core Ultra 7 270K Plus mit Arc Pro B65,
  OVMS unter Windows, Whisper auf der NPU unter Windows, LM Studio als Alternative,
  Zocken auf der B65 oder das Desktop-KI-Setup ohne Proxmox erwähnt.
version: 1
sharing: private
---
# Windows-KI-Desktop (Sonderaufgabe, Konzept 18.11.2026)

Variante: kompletter lokaler KI-Stack auf Windows 11 Pro direkt auf der Hardware. Kein Proxmox, keine SR-IOV-VF-Aufteilung, keine vCPUs; Prozessoraffinität ersetzt Pinning. Ergänzt den Skill projektspecs (Rack), ersetzt ihn nicht.

## Hardware
- Core Ultra 7 270K Plus: 8 P + 16 E = 24 Threads, kein Hyperthreading, NPU 13 TOPS, DDR5-7200 nativ
- Arc Pro B65: 32 GB GDDR6, 608 GB/s, 20 Xe2-Cores (Rechenleistung identisch zur B60), 197 INT8-TOPS, 200 W, PCIe 5.0 x16; BMG-G31 mit dem Speichersystem der B70
- RAM: 64 GB (2x32 DDR5-7200, Dual Channel). Budget: Windows 6-8 GB; OVMS-Modelload 15-20 GB transient; Embedding + Reranker 3-4 GB resident; STT-NPU-Staging 2-2,5 GB; docling 2-3 GB im Batch; Open WebUI 1-2 GB; Rest Page Cache
- iGPU als BIOS-Primäranzeige (hält die B65 frei); Netzteil ~850 W

## Dienste und Geräte (alle gleichzeitig lauffähig, getrennte Rechenwerke)
- Qwen3.8-27B-int4-ov (Generator + natives VLM) auf der B65: ~15 GB Gewichte + ~15 GB KV-Rest
- Whisper large v3 turbo FP16 (~1,6 GB) auf der NPU
- Qwen3-Embedding-0.6B int8 auf CPU, P-Cores
- Qwen3-Reranker-0.6B seq-cls fp16 auf CPU, P-Cores
- PaddleOCR über docling-serve auf CPU, E-Cores, nur während Indexierung
- Open WebUI per pip/uv nativ, LAN-fähig. Signalweg: Eingabe (Tastatur oder Sprache über Whisper/NPU) über WebUI, dann Embedding, Reranker Top-50 auf Top-10, Generator, Antwort mit Quellenangabe

## Betrieb
- OVMS nativ als ovms.exe, ein Windows-Dienst je Modell (sc create oder NSSM); Ports: 8000 Generator, 8001 Embeddings, 8002 Rerank; Start/Stopp je Betriebsart über eine Batch-Datei, GPU-Instanz zuletzt laden
- Alternative ohne Konsole: LM Studio; Vulkan-Backend erkennt die Arc automatisch; int4-GGUF; eingebautes Dokumenten-RAG ohne eigene Embedding-/Reranker-Dienste; OpenAI-kompatibler Server; messbar langsamer als die OpenVINO-Route; IPEX-LLM ist seit Januar 2026 von Intel archiviert, keine Route mehr
- NPU: Treiber über Windows Update (Gerätemanager: Intel(R) NPU Accelerator); NPU führt nur statische Eingabeformen aus (Whisper mit fixer Chunk-Konfiguration, Formatcheck vor Rollout)
- Gaming: B65 ist eine DX12-Ultimate-Karte, Leistung grob Arc-B580-Klasse, etwas darunter; KI-Dienste vorher stoppen; Monitor für Zocksessions an der B65 anschließen; WebUI darf laufen bleiben (ohne Backends nur Verbindungsfehler)

## Entscheidungen (18.11.2026)
- Generator bleibt Qwen3.8-27B-int4-ov: Wahl war nicht speichergetrieben (natives VLM, dicht, MTP-Kopf, 262k Kontext); die B65 bringt ~+33 Prozent Decode-Obergrenze (~44 tok/s, ungemessen) und den doppelten KV-Rest
- INT8 weight-only für den Generator verworfen: ~29-30 GB Gewichte passen nicht in die Quota, Decode-Bandbreite halbiert, kein XMX-Gewinn bei weight-only (u8/i8-DPAS nur bei W8A8-PTQ, dort Qualitätssrisiko ohne Nutzen)
- 8-Bit bleibt dort, wo es sitzt: Embedding int8-WO, Whisper int8-WO als Bandbreitenoption

## Offen
- SR-IOV-Support der B65 unbelegt (B60 dokumentiert); vor einem Kauf gegen sriov-Dokumentation und Treiberstand prüfen
- ovms.exe mit GPU-Zielgerät gegen den B65-Treiberstand verifizieren (OVMS-LLM-Demos sind auf Core Ultra unter Windows 11 getestet)
