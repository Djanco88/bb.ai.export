# Ist-Daten Intel Arc / OpenVINO-Stack (Stand 11.11.2026)

Herkunftskennzeichnung je Angabe: [Quelle: Projektdokument], [Quelle: Wissensordner <Name>, Datum], [Messwert], [Berechnet], [DATENLÜCKE: ...]. Projektdokumente: "ihk projekt genai.docx" (SR-IOV/OpenVINO-GenAI-Route) und "ihk projekt llama.docx" (Vulkan/llama.cpp-Alternativpfad), beide Projektbibliothek OPENvino. Vgl. Wissensordner av-rack-webuo-vm, rocky10-2-test2-vm, ihk-rack-projekt für Vorgeschichte und Messprotokolle.

## 1. Hardware und Host (Ist / Ziel-Design Rack Qvest)

- Rack-Host: Proxmox VE 9.2 (Debian 13.5, Linux-Kernel 7.0 als stabiler Standard). CPU Intel Core Ultra 7 270K Plus (Arrow Lake-S; Nutzerangabe 23.11.2026, zuvor Core Ultra 7 265K); iGPU dient dem Host selbst, primäre BIOS-Ausgabe auf iGPU. RAM 2x 32 GB 6400 = 64 GB (Ausbau auf 2x 64 GB verworfen, Entscheidung 04.11.2026). [Quelle: Wissensordner ihk-rack-projekt, Stand Okt/Nov 2026]
- GPU: Intel Arc Pro B60 (BMG-G21), 24 GB GDDR6, PCIe 5.0 x8, 456 GB/s, 197 TOPS INT8, TBP 120-200 W. Ausschließlich fuer KI-Aufgaben (OpenVINO/vLLM). [Quelle: Wissensordner ihk-rack-projekt]
- Virtualisierungsentscheidung (Okt 2026): SR-IOV statt exklusivem GPU-Passthrough, da zwei VMs die GPU gleichzeitig nutzen. SR-IOV-Aktivierung ueber Intel-Arc-Pro-Treiber 32.0.101.8314 (Februar 2026); community-seitig bis zu 7 VFs je Karte. [Quelle: Wissensordner ihk-rack-projekt]
- VF-Plan (final): PF beim Host mit ca. 1 GB VRAM-Reserve; VF 4 GB an Windows-11-Pro-VM; VF mit Rest ca. 19 GB an AlmaLinux-10.2-VM (VC-4 + KI). Asymmetrische Quotas ueber sriov_admin (Sysfs-Schnittstelle, pro-VF-VRAM-Quotas fuer Kernel 7.0 dokumentiert); Fallback gleichmaessige Verteilung (2 VFs, je ca. 11,5 GB). VF-BAR-Groesse (xe.vram_bar_size) ausreichend dimensionieren; bekanntes Fehlerbild: compute-runtime/Level Zero meldet teils PF-Groesse statt VF-Partition. [Quelle: Wissensordner ihk-rack-projekt]
- Testumgebung Workbook (HP EliteBook 840 G8, i7-1185G7, 32 GB RAM, Windows 11, Hyper-V): VM "Webuo" (AlmaLinux 10.2, 4 vCPU, 15 GiB RAM) und VM Testing2 (Rocky Linux 10.2, 4 vCPU, 16 GB RAM). CPU-Flags im Gast: avx2, avx512f, avx_vnni; kein AMX, kein NPU (Tiger Lake). [Quelle: Wissensordner av-rack-webuo-vm / rocky10-2-test2-vm, 19.10./02.11.2026]

## 2. Proxmox/SR-IOV-Konfiguration laut Projektdokument (Pfad-Grundlage)

- GRUB: intel_iommu=on iommu=pt pcie_acs_override=downstream. [Quelle: Projektdokument "ihk projekt genai.docx"]
- VFs persistent per systemd-oneshot (echo 7 > /sys/class/drm/card0/device/sriov_numvfs); tatsaechliche VF-Anzahl board-/firmwareabhaengig (Berichte: 6, 7 oder 24), pruefen mit sriov_totalvfs. [Quelle: Projektdokument "ihk projekt genai.docx"; VF-Anzahl-Angaben LOW_CONFIDENCE]
- udev-Regel 99-intel-arc-pm.rules (vendor 0x8086, device 0xe211, power/control=on). [Quelle: Projektdokument "ihk projekt genai.docx"]
- VF-Zuweisung: qm set <VMID> -hostpciN 03:00.x,pcie=1; pcie=1 zwingend. PF muss auf xe-Treiber bleiben, niemals vfio-pci binden, sonst verschwinden die VFs. VFs per Resource Mapping (BDF) anlegen. [Quelle: Projektdokument "ihk projekt genai.docx"]
- Treiber in der Alma-VM: intel-gpu-tools, intel-media-driver, intel-compute-runtime, level-zero. [Quelle: Projektdokument "ihk projekt genai.docx"]

## 3. OpenVINO-Komponenten (Ist-Staende)

- OpenVINO Model Server (OVMS): 2026.4.1, Image docker.io/openvino/model_server:latest (CPU-Variante). REST-Endpunkt OpenAI-kompatibel, Port 8000; GRPC nicht gestartet; Auth deaktiviert (API-Key "ovms-local" nur Platzhalter). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026; identisch auf Rocky-VM, 02.11.2026]
- OVMS-Startbefehl (funktionsfaehig, Rootless-Podman):
  podman run -d --name ovms --userns=keep-id --user 1000:1000 -p <IP>:8000:8000 -v ~/models:/models:rw,Z docker.io/openvino/model_server:latest --source_model <HF-Modell> --model_repository_path /models --rest_port 8000 --target_device CPU
  [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- OpenVINO GenAI: 2026.4.1.0 als Python-Paket (pip install openvino-genai, offizieller Weg PyPI), Python 3.12, venv; auf der Webuo-VM in ~/ov-genai; Projektdokument-Route: venv /opt/ovms-env, LLMPipeline(model_path, "GPU"). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026; Projektdokument "ihk projekt genai.docx"]
- Podman 5.8.2 in AlmaLinux-10-Standard-Repos. [Quelle: Projektdokument "ihk projekt genai.docx"]
- Open WebUI: ghcr.io/open-webui/open-webui:main (v0.12.x bei Erstellung 26.10.2026), Port 3000. [Quelle: Wissensordner ihk-rack-projekt / rocky10-2-test2-vm]
- OpenVINO Base-Runtime / Toolkit / Optimum-CLI: [DATENLUECKE: keine Projektdaten in den Dokumenten oder Chats; weder Version noch Einsatz vorliegend. Nur Scope des Wissensbereichs.]

## 4. Modelle (Ist)

- OpenVINO/Mistral-7B-Instruct-v0.3-int4-ov: INT4_ASYM, group_size 128, openvino_model.bin 3,90 GB; Download durch OVMS selbst (libgit2/LFS, ~11 MiB/s). [Quelle: Wissensordner av-rack-webuo-vm, 19.10.2026]
- CelesteImperia/Mistral-Nemo-12B-Instruct-OpenVINO-INT4 (HF-OpenVINO-IR-Export, INT4 asymmetrisch, Group Size 128, Apache 2.0): Verzeichnis und openvino_model.bin je 6,6 G; Skript-Default der Rack-VM. [Messwert 26.10.2026, Wissensordner ihk-rack-projekt]
- Pfad-B-Alternative (falls OpenVINO die VF nicht als GPU erkennt): bartowski/Mistral-Nemo-Instruct-2407-GGUF, Q4_K_M ca. 7,4 GB; Dokument-Angabe "99,2 % Effizienz" unbelegt uebernommen [LOW_CONFIDENCE]. [Quelle: Projektdokument "ihk projekt llama.docx"]

## 5. Messwerte (Inferenz, CPU-Betrieb)

- 7B int4, GenAI venv, Webuo-VM (4 vCPU): 44,6 s bei max_new_tokens=100. [Messwert 19.10.2026]
- 7B int4, OVMS Rocky-VM: Warmmessung ~22,7 s fuer max. 100 Tokens. [Messwert 02.11.2026; exakte Tokenzahl und Kaltmessung offen]
- 12B int4, OVMS Test-VM: 100 Completion-Tokens (17 Prompt-Tokens) in 35,93 s = 2,78 Tokens/s brutto, netto 2,78-2,86 [Berechnet]; Warm: 10 Tokens in 3,70 s. [Messwert 26.10.2026]
- 12B Kaltmessung nach Container-Neuaufbau: 48,94 s (Ladephase ~45 s bei warmem Seiten-Cache). [Messwert 28.10.2026]
- RAM: OVMS haelt Gewichte nach erstem Request resident. 7B: OVMS-RSS 7,43-7,48 GiB, VSZ 10,09 GiB. 12B: used +5,7 GiB nach Gewichtheadung, ovms-Cgroup ~10,9 GB, openwebui ~0,95 GB, Swap ~0. 12B-RSS unter der Prognose 12,4 GiB; Overhead-Faktor der 7B-Referenz nicht 1:1 uebertragbar. [Messwerte 20.10./26.10.2026, Wissensordner av-rack-webuo-vm / ihk-rack-projekt]
- GPU/VF-Inferenz: keine Messwerte. [DATENLUECKE: VF-GPU-Betrieb noch nicht umgesetzt; Token-Rate auf VF offen]

## 6. Betrieb (Podman, Quadlet, Netz)

- Kernbefund Bootfestigkeit: Rootless-Container mit --restart unless-stopped starten trotz Linger=yes nach Reboot NICHT (Podman daemonless; Exit-Codes 137/0). Loesung: Quadlet-Units (ovms.container, openwebui.container; Restart=always, RestartSec=10, openwebui After/Requires ovms, Network=kinetwork, UserNS=keep-id + User=1000:1000). systemctl --user enable auf generierte Units schlaegt fehl (korrekt; Generator setzt [Install] selbst), nur systemctl --user start noetig. Vor Aktivierung alte Container entfernen (podman rm -f). [Quelle: Wissensordner rocky10-2-test2-vm / ihk-rack-projekt, 28.10.-02.11.2026; nach Reboot verifiziert 02.11.2026]
- Rootless-Netz: Unter Rootless-Podman/Pasta erreicht ein Gast die auf Host-IP publizierten Ports anderer Rootless-Container nicht (Connection refused). Loesung: gemeinsames Netz kinetwork; OPENAI_API_BASE_URL=http://ovms:8000/v1 (aardvark-DNS), nicht Host-IP. [Quelle: Wissensordner ihk-rack-projekt, 26.10.2026]
- OVMS-Fallstricke: --target_device cpu (kleingeschrieben) wird abgelehnt ("Supported: CPU, GPU, NPU, HETERO, AUTO"), Crash-Loop; Grossschreibung Pflicht. OVMS-Image laeuft als Konto ovms (UID 5000); ohne --user trotz keep-id kein Schreibrecht auf ~/models (Rootless-Mapping 524288+(n-1)); Fix --userns=keep-id --user 1000:1000. Vorbefuelltes HF-Snapshot-Verzeichnis ohne Git-Repo fuehrt zu "Skipping download" und fehlender graph.pbtxt; Download-Zweig von OVMS nutzen. Servable-Pruefung nur auf HTTP-200 unzureichend (leere Modellliste {"data":[]} waehrend asynchronem Download taeuscht Erfolg vor). [Quelle: Wissensordner av-rack-webuo-vm / rocky10-2-test2-vm]
- Firewall: Rich Rules statt --add-port; OVMS 8000/tcp und WebUI 3000/tcp nur aus MGMT_NET (192.168.60.0/24 bestaetigt); Rack-VLAN-Ziel 10.10.10.0/24 (Streaming), 10.10.20.0/24 (Steuerung), 10.10.30.0/24 (Management, KI-VM .10). [Quelle: Wissensordner ihk-rack-projekt, 28.10.2026]
- Skript 10-ovms-webui-rocky-7b.sh (Revision 4.1, md5 74cb8709ff2592649117cb2bec60c986) als Artifact; Vorlage Alma-10-Skript. Quadlet-Dateien als Artifacts. [Quelle: Wissensordner rocky10-2-test2-vm]

## 7. GPU-Route: Entscheidungslogik OpenVINO vs. llama.cpp (Projektdokumente)

- Einziger Gabelungspunkt: python3 -c "import openvino as ov; print(ov.Core().available_devices)" nach Treiberinstallation in der VM. ['CPU','GPU'] oder ['CPU','GPU.0'] -> Pfad A (OpenVINO GenAI auf der VF). Nur ['CPU'] -> Pfad B (Vulkan/llama.cpp). Kein OpenVINO-Workaround, eine VF als GPU nutzbar zu machen. [Quelle: Projektdokumente "ihk projekt genai.docx" / "ihk projekt llama.docx"]
- Pfad A: eine LLMPipeline pro VF (Multi-Device nicht unterstuetzt); pro VF ein systemd-Service mit eigener ZE_AFFINITY_MASK (0, 1, ...); GPU-Auslastung mit intel_gpu_top ueberwachen. [Quelle: Projektdokument "ihk projekt genai.docx"]
- Pfad B: Vulkan-Treiber (mesa-vulkan-drivers, vulkan-loader, vulkan-tools, vulkan-devel, glslc); llama.cpp-Build mit -DGGML_VULKAN=ON -DGGML_SYCL=OFF; VFs muessen als Vulkan0..Vulkan4 in --list-devices erscheinen; llama-server mit --split-mode layer --tensor-split 1,1,1,1,1 -ngl 99 --port 8080 -c 8192. --split-mode layer einzige stabile Option; tensor hat laut Dokument 70 % Performanceverlust, row faellt auf layer zurueck. Layer-Splitting: jede VF nur ~1/5 der Zeit ausgelastet (sequenziell). Open WebUI-Anbindung: OPENAI_API_BASE_URL=http://host.containers.internal:8080/v1, Key sk-no-key. [Quelle: Projektdokument "ihk projekt llama.docx"]
- Community-Beleg zur VF-Erkennung: Level1techs-Forum, "VF is only recognized as a Vulkan device, so OpenVINO and Quicksync do not appear to be supported" [LOW_CONFIDENCE, Einzelquelle; Projektdokument "ihk projekt llama.docx"]. Widerspruch zu pruefen: Treiberkette Xe-Kerneltreiber + compute-runtime auf Alma 10.2 vorab validieren [Quelle: Wissensordner ihk-rack-projekt].
- Laut Projektdokument ist der Vulkan-Weg der einzige stabile Ansatz fuer VF-Multi-GPU-Setups, wenn OpenVINO die VF nicht als GPU erkennt. Diese Aussage ist bis zur eigenen Messung unbelegt [Hypothese].

## 8. Offene Punkte / naechste Messungen

- [DATENLUECKE: Optimum-CLI, OpenVINO Base/Toolkit-Versionen im Projekt]
- [DATENLUECKE: VF-GPU-Erkennungstest auf der Rack-VM (available_devices); entscheidet Pfad A/B]
- [DATENLUECKE: Token-Rate auf VF (GPU) vs. CPU-Referenz 2,78 Tok/s]
- [DATENLUECKE: Kalt-Antwortzeit 12B (time_total nicht protokolliert)]
- OVMS ohne Auth nur im internen Segment; echter API-Key zu planen.
- SR-IOV-Firmware-Abhaengigkeit vor Beschaffung/Umsetzung verifizieren; sriov_admin-Quotas auf PVE 9.2 konkret verifizieren.
