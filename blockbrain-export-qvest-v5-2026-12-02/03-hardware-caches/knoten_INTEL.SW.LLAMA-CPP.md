# Knoten INTEL.SW.LLAMA-CPP (llama.cpp, Vulkan/SYCL-Alternative, Pfad B)

knoten_id: INTEL.SW.LLAMA-CPP
Kategorie: AI, Drittanbieter-Inferenz (GGUF)
Status: IN_ARBEIT (Routen und Backends dokumentiert; keine eigenen Messwerte: DATENLÜCKE)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026); DeepWiki-Prüfung 25.11.2026 gesondert gekennzeichnet.

## Ebene 1: Wissen

llama.cpp: Drittanbieter-Inferenz für GGUF-Modelle; in der Landkarte als Vulkan-Alternative mit SYCL-Route und OpenVINO-Backend geführt [Quelle: Projektanweisung v1.0 Abschnitt 3.2; DeepWiki ggml-org/llama.cpp, 24.11.2026]. Backends laut Build-Doku: Vulkan (-DGGML_VULKAN=ON, per Default aus), SYCL (-DGGML_SYCL=ON, per Default aus; Intel-Compiler icx/icpx, -DGGML_SYCL_F16=ON für FP16, sonst FP32; primär für Intel-GPUs konzipiert), OpenVINO (-DGGML_OPENVINO=ON, per Default aus; Intel CPU/GPU/NPU, einziger Backend dieses Satzes mit NPU-Support; Multi-GPU über GGML_OPENVINO_DEVICE=GOP-Liste, z. B. GPU.0,GPU.1, mit -sm layer). SYCL-Split-Modi: none (mit --main-gpu DEVICE_ID), layer (Default), tensor (erfordert Flash Attention, für zwei GPUs optimiert); row laut SYCL-Guide nicht unterstützt. [Quelle: DeepWiki ggml-org/llama.cpp, Abruf 25.11.2026]

## Ebene 2: Entwicklung

- Pfad B laut Projektdokument: Vulkan-Treiber (mesa-vulkan-drivers, vulkan-loader, vulkan-tools, vulkan-devel, glslc); Build mit -DGGML_VULKAN=ON -DGGML_SYCL=OFF; VFs müssen als Vulkan0..Vulkan4 in --list-devices erscheinen. llama-server mit --split-mode layer --tensor-split 1,1,1,1,1 -ngl 99 --port 8080 -c 8192. --split-mode layer laut Dokument einzige stabile Option; tensor laut Dokument 70 % Performanceverlust, row fällt auf layer zurück. Layer-Splitting: jede VF nur ~1/5 der Zeit ausgelastet (sequenziell). Open-WebUI-Anbindung: OPENAI_API_BASE_URL=http://host.containers.internal:8080/v1, Key sk-no-key. [Quelle: Projektdokument "ihk projekt llama.docx"]
- Gabelungspunkt zu Pfad A: python3 -c "import openvino as ov; print(ov.Core().available_devices)" in der VM; nur ['CPU'] -> Pfad B. [Quelle: Projektdokumente "ihk projekt genai.docx" / "ihk projekt llama.docx"]

## Ebene 3: Ist-Datenbank

- Pfad-B-Modell: bartowski/Mistral-Nemo-Instruct-2407-GGUF, Q4_K_M ca. 7,4 GB; Dokument-Angabe "99,2 % Effizienz" unbelegt übernommen [LOW_CONFIDENCE]. [Quelle: Projektdokument "ihk projekt llama.docx"]
- Community-Beleg zur VF-Erkennung: Level1techs-Forum, "VF is only recognized as a Vulkan device, so OpenVINO and Quicksync do not appear to be supported" [LOW_CONFIDENCE, Einzelquelle; Projektdokument "ihk projekt llama.docx"]. Widerspruch zu prüfen: Treiberkette Xe-Kerneltreiber + compute-runtime auf Alma 10.2 vorab validieren. [Quelle: Wissensordner ihk-rack-projekt]
- Aussage, der Vulkan-Weg sei der einzige stabile Ansatz für VF-Multi-GPU-Setups, wenn OpenVINO die VF nicht als GPU erkennt: bis zur eigenen Messung unbelegt [Hypothese].
- Kein eigener Build, keine Token-Rate gemessen. [DATENLÜCKE]

## Kanten

- INTEL.SW.OPENVINO-GENAI / INTEL.SW.OPENVINO-OVMS (Pfad A/B-Entscheidung über available_devices)
- INTEL.SW.LLM-MODELLE-INT4 (GGUF-Alternative zu den OV-IR-Modellen)
- INTEL.GPU.ARC-PRO-B60 (VF-Ziel; Knoten noch nicht angelegt)
- INTEL.VIRT.SR-IOV (VFs; Knoten noch nicht angelegt)
- Open WebUI (Drittanbieter, Anbindung via OpenAI-API-Basis-URL)
