# Knoten INTEL.SW.OPENVINO-OVMS (OpenVINO Model Server)

knoten_id: INTEL.SW.OPENVINO-OVMS
Kategorie: AI, Inferenz-Server
Status: VERIFIZIERT (CPU-Route); GPU/VF-Betrieb: DATENLÜCKE

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026) des Startbestands intel-arc-openvino-ai; [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

OpenVINO Model Server (OVMS): Inferenz-Server für OpenVINO-Modelle mit OpenAI-kompatibler REST-Schnittstelle und gRPC. Offizielle Quelle: GitHub openvinotoolkit/model_server (Releases). Betrieb im Projekt als Rootless-Podman-Container und nativ auf Windows.

## Ebene 2: Entwicklung

- Startbefehl (funktionsfähig, Rootless-Podman):
  podman run -d --name ovms --userns=keep-id --user 1000:1000 -p <IP>:8000:8000 -v ~/models:/models:rw,Z docker.io/openvino/model_server:latest --source_model <HF-Modell> --model_repository_path /models --rest_port 8000 --target_device CPU
  [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- Bootfestigkeit nach Reboot nur über Quadlet-Unit (ovms.container, Restart=always, RestartSec=10, UserNS=keep-id + User=1000:1000; openwebui After/Requires ovms, Network=kinetwork). systemctl --user enable auf generierte Units schlägt fehl (korrekt; Generator setzt [Install] selbst), nur systemctl --user start nötig. Vor Aktivierung alte Container entfernen (podman rm -f). [Quelle: Wissensordner rocky10-2-test2-vm / ihk-rack-projekt, 28.10.-02.11.2026; nach Reboot verifiziert 02.11.2026]
- Windows-Route nativ (ohne Container, ohne WSL): Baremetal-Pakete ovms_windows_2026.4.1_python_on.zip und _python_off.zip; python_on nötig für volle Chat-Templates (eingebettete Python-Runtime); gRPC-Parameter im Windows-Binary --port, nicht --grpc_port. [Quelle: OVMS-Release-/Doku-Recherche 17./18.11.2026]
- Einrichtungs-Fallstricke:
  - --target_device cpu (kleingeschrieben) wird abgelehnt ("Supported: CPU, GPU, NPU, HETERO, AUTO"), Crash-Loop; Großschreibung Pflicht. [Quelle: Wissensordner av-rack-webuo-vm / rocky10-2-test2-vm]
  - OVMS-Image läuft als Konto ovms (UID 5000); ohne --user trotz keep-id kein Schreibrecht auf ~/models (Rootless-Mapping 524288+(n-1)); Fix --userns=keep-id --user 1000:1000.
  - Vorbefülltes HF-Snapshot-Verzeichnis ohne Git-Repo führt zu "Skipping download" und fehlender graph.pbtxt; Download-Zweig von OVMS nutzen.
  - Servable-Prüfung nur auf HTTP-200 unzureichend (leere Modellliste {"data":[]} während asynchronem Download täuscht Erfolg vor).
  - Rootless-Netz: Unter Rootless-Podman/Pasta erreicht ein Gast die auf Host-IP publizierten Ports anderer Rootless-Container nicht (Connection refused); Lösung gemeinsames Netz kinetwork, OPENAI_API_BASE_URL=http://ovms:8000/v1 (aardvark-DNS). [Quelle: Wissensordner ihk-rack-projekt, 26.10.2026]
  - Firewall: Rich Rules statt --add-port; 8000/tcp (OVMS) und 3000/tcp (WebUI) nur aus MGMT_NET (192.168.60.0/24 bestätigt; Rack-VLAN-Ziele 10.10.10.0/24 Streaming, 10.10.20.0/24 Steuerung, 10.10.30.0/24 Management, KI-VM .10). [Quelle: Wissensordner ihk-rack-projekt, 28.10.2026]

## Ebene 3: Ist-Datenbank

- OVMS 2026.4.1, Image docker.io/openvino/model_server:latest (CPU-Variante); REST-Endpunkt OpenAI-kompatibel, Port 8000; GRPC nicht gestartet; Auth deaktiviert (API-Key "ovms-local" nur Platzhalter). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026; identisch auf Rocky-VM, 02.11.2026]
- Neuestes stabiles Release v2026.4.1 vom 6.10.2026, kein Nachfolger bis 17.11.2026; Hotfix (OpenVINO Runtime 2026.4.1, DFlash ohne max_tokens-Pflicht, Fix doppelte /v1/models-Meldungen, Issue 4604); keine projektrelevanten Breaking Changes. [Quelle: Release Notes v2026.4.1, Abruf 17.11.2026, Konfidenz HIGH]
- Deprecation ab nächstem Release: Ubuntu-22-Pakete entfallen (Ubuntu 26 kommt), MediaPipe-Calculatoren mit TF werden entfernt; projektrelevant: nein (Docker-Basis Ubuntu 24.04, kein MediaPipe). [Quelle: Release Notes v2026.4.1, Abruf 17.11.2026, Konfidenz HIGH]
- Image-Split: openvino/model_server:2026.4.1 = nur CPU; openvino/model_server:2026.4.1-gpu = GPU, NPU, CPU (Ubuntu 24.04); Ist-Bestand nutzt latest (CPU-Variante); für GPU-Betrieb gepinntes -gpu-Image verwenden (Änderung in 30-ki-stack.sh, 00-ki.conf). [Quelle: Release Notes v2026.4.1, Abruf 17.11.2026, Konfidenz HIGH]
- Windows-Livetest 18.11.2026 (Vorarbeit, keine Prüfungszeit), HP EliteBook 840 G8, i7-1185G7, Iris Xe: OVMS 2026.4.1 python_on läuft nativ auf Windows 11; Log "Available devices for Open VINO: CPU, GPU"; GPU hier = Iris Xe (Tiger Lake), nicht die B60; keine Aussage über B60-Leistung. Port 9000 (gRPC-Default) durch VuWall TRx Management Server belegt; Nutzerentscheidung: Dienst nicht beenden (Domänen-Gerät), Start mit --port 9100 --rest_port 8000. Servable-Check bestanden: Phi-3-mini-FastDraft-50M-int8-ov; Hinweis: Draft-Modell für Speculative Decoding, kein Chatmodell. [Messwert/Nutzer-Log 18.11.2026]
- Messwerte CPU-Inferenz: 7B int4, OVMS Rocky-VM: Warmmessung ~22,7 s für max. 100 Tokens (exakte Tokenzahl und Kaltmessung offen). 12B int4, OVMS Test-VM: 100 Completion-Tokens (17 Prompt-Tokens) in 35,93 s = 2,78 Tokens/s brutto, netto 2,78-2,86 [Berechnet]; Warm: 10 Tokens in 3,70 s; Kaltmessung nach Container-Neuaufbau: 48,94 s (Ladephase ~45 s bei warmem Seiten-Cache). [Messwerte 02.11./26.10./28.10.2026]
- RAM: OVMS hält Gewichte nach erstem Request resident. 7B: OVMS-RSS 7,43-7,48 GiB, VSZ 10,09 GiB. 12B: used +5,7 GiB nach Gewichtheadung, ovms-Cgroup ~10,9 GB, openwebui ~0,95 GB, Swap ~0; 12B-RSS unter der Prognose 12,4 GiB; Overhead-Faktor der 7B-Referenz nicht 1:1 übertragbar. [Messwerte 20.10./26.10.2026, Wissensordner av-rack-webuo-vm / ihk-rack-projekt]
- Offen: echter API-Key zu planen (OVMS ohne Auth nur im internen Segment); Token-Rate auf VF (GPU) vs. CPU-Referenz 2,78 Tok/s. [DATENLÜCKE: VF-GPU-Betrieb noch nicht umgesetzt]

## Kanten

- INTEL.SW.LLM-MODELLE-INT4 (bedient diese Modelle)
- INTEL.SW.OPENVINO-BASE (OVMS 2026.4.1 nutzt OpenVINO Runtime 2026.4.1)
- INTEL.SW.LLAMA-CPP (Pfad-B-Alternative, falls VF nur als Vulkan-Device erkannt wird)
- INTEL.SW.OPENVINO-GENAI (Pfad A/B-Entscheidung über available_devices)
- INTEL.GPU.ARC-PRO-B60 (geplantes GPU/VF-Ziel; Knoten noch nicht angelegt)
- INTEL.VIRT.SR-IOV (Voraussetzung VF-Betrieb; Knoten noch nicht angelegt)
- Podman/Quadlet (Betriebsumgebung; Knoten noch nicht angelegt)
- Open WebUI (Drittanbieter; ghcr.io/open-webui/open-webui:main, v0.12.x bei Erstellung 26.10.2026, Port 3000; v0.13.4 Stand 18.11.2026 [PyPI, HIGH])
