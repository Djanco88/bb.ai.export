# Knoten INTEL.SW.PODMAN-QUADLET (Podman/Quadlet-Betrieb der KI-Container)

knoten_id: INTEL.SW.PODMAN-QUADLET
Kategorie: Virtualisierung/OS, Container-Betrieb (Betriebsform OVMS/Open WebUI)
Status: VERIFIZIERT (nach Reboot verifiziert 02.11.2026)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Rootless-Podman mit Quadlet-Units als betriebsfeste Betriebsform der KI-Container auf dem Rack-Design (OVMS, Open WebUI). Podman 5.8.2 in AlmaLinux-10-Standard-Repos. [Quelle: Projektdokument "ihk projekt genai.docx"]

## Ebene 2: Entwicklung

- Kernbefund Bootfestigkeit: Rootless-Container mit --restart unless-stopped starten trotz Linger=yes nach Reboot NICHT (Podman daemonless; Exit-Codes 137/0). Loesung: Quadlet-Units (ovms.container, openwebui.restart, Restart=always, RestartSec=10, openwebui After/Requires ovms, Network=kinetwork, UserNS=keep-id + User=1000:1000). Vor Aktivierung alte Container entfernen (podman rm -f). [Quelle: Wissensordner rocky10-2-test2-vm / ihk-rack-projekt, 28.10.-02.11.2026; nach Reboot verifiziert 02.11.2026]
- Rootless-Netz: Unter Rootless-Podman/Pasta erreicht ein Gast die auf Host-IP publizierten Ports anderer Rootless-Container nicht (Connection refused). Loesung: gemeinsames Netz kinetwork, OPENAI_API_BASE_URL=http://ovms:8000/v1 (aardvark-DNS), nicht Host-IP. [Quelle: Wissensordner ihk-rack-projekt, 26.10.2026]

## Ebene 3: Ist-Datenbank

- Skript 10-ovms-webui-rocky-7b.sh (Revision 4.1, md5 74cb8709ff2592649117cb2bec60c986) als Artifact; Vorlage Alma-10-Skript. Quadlet-Dateien als Artifacts. [Quelle: Wissensordner rocky10-2-test2-vm]
- Firewall-Rich-Rules fuer OVMS 8000/tcp und WebUI 3000/tcp nur aus MGMT_NET; Details im Knoten INTEL.SW.OPENVINO-OVMS. [Quelle: Wissensordner ihk-rack-projekt, 28.10.2026]

## Kanten

- INTEL.SW.OPENVINO-OVMS (Container ovms)
- Open WebUI (Drittanbieter, Container openwebui)
- INTEL.VIRT.PROXMOX-VE (Host-Hypervisor der VMs)
- INTEL.SW.LLM-MODELLE-INT4 (Modellablage ~/models im Host-Bind)
