# Ist-Daten-Zwischenstand (Recherche-Arbeitsplatz, Stand 18.11.2026)

Zwischenstand des Recherchechats "RECHERCHEN 01-01-PROJEKT IHK DOKU ABLAUF TESTABLÄUFE".
Alle Angaben mit Quelle, Abrufdatum und Konfidenz. Noch nicht in ist-daten.md
eingearbeitet; bei Einarbeitung dorthin Herkunftsformat von ist-daten.md verwenden
und DATENLÜCKEN übernehmen. Konfidenzstufen: HIGH (Hersteller-/Primärquelle),
MEDIUM (fundierte Zweit- oder Communityquelle mit Deckung), LOW (Einzelfallbericht),
LÜCKE (nicht verifiziert).

## 1. Host-Variante: AlmaLinux 10.3 bare-metal als KVM-Hypervisor mit KDE

Auftrag: Alternative zu Proxmox VE 9.2 als Host; Zweck Variantenmatrix-Eintrag,
echte Ersatz-Option und hypothetische Betrachtung. Grafikkonzept: B60 per
Passthrough an die KI-VM (unverändert), iGPU des Hosts als Streitobjekt zwischen
Host-KDE (fester Bedarf) und Windows-VM (passthrough-Wunsch). Host-CPU inzwischen
Core Ultra 7 270K Plus (Nutzerangabe 23.11.2026, zuvor 265K); iGPU-Einzelheiten
fuer den 270K Plus unprueft.

### 1.1 Virtualisierungsstack Alma 10.3

- K1 Kernel 6.12.0-264.16.1.el10_3, libvirt 12.5.0, QEMU-KVM 10.1.0-28,
  Cockpit 366.1.1, Mesa 26.1.1, Podman 6.1.1, containers-common 6.1
  (Vendor-Defaults nach /usr/share/containers), CRB ab Werk aktiviert,
  SPICE reaktiviert (Alma-Abweichung zu RHEL). [Quelle:
  https://wiki.almalinux.org/release-notes/10.3.html, Abruf 17.11.2026]
  Konfidenz HIGH.
- K11 RHEL-10-Doku dokumentiert GPU-Abtrennung vom Host und vollständige
  Übergabe an eine VM als offiziellen Weg auch für Windows-Gäste (Kapitel
  "Managing GPU devices in virtual machines"). Volltext der Doku nicht
  abrufbar (JS-Shell), Aussage aus Suchsnippet. [Quelle:
  https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_windows_virtual_machines/managing-gpu-devices-in-virtual-machines,
  Abruf 17.11.2026] Konfidenz MEDIUM.
- K12 cockpit-machines 355-1.el10 im AlmaLinux-10.3-AppStream (alle
  Architekturen); 348.x in 10.2; CS10/Kitten bereits 359-1.el10. Web-VM-
  Verwaltung ab Werk, ohne EPEL. Ein Reddit-Störbericht (Seite nicht lesbar)
  bleibt Einzelfall, ungeklärt. [Quelle:
  https://fr2.rpmfind.net/linux/rpm2html/search.php?query=cockpit-machines,
  Abruf 17.11.2026] Konfidenz HIGH für Verfügbarkeit.
- K12b virt-manager 5.1.0-2.el10 im Alma-10.3-CRB für x86_64 (CRB ab Werk
  aktiv), AppStream für andere Architekturen. Kein EPEL nötig. [Quelle:
  https://fr2.rpmfind.net/linux/rpm2html/search.php?query=virt-manager,
  Abruf 17.11.2026] Konfidenz HIGH.

### 1.2 Desktop KDE auf Alma 10.3

- K5 KDE Plasma 6 über EPEL 10.3: plasma-workspace 6.7.5-1.el10_3 (stabil).
  Installation: dnf install plasma-desktop oder dnf group install
  kde-desktop-environment; SDDM als Display-Manager. EPEL-10.3-Zweig erhält
  nur Bugfix- und Security-Updates, keine Major-Sprünge; epel10 (CentOS
  Stream) wird alle paar Monate aus stabilem Fedora synchronisiert. [Quelle:
  https://fedoraproject.org/wiki/SIGs/KDE/EPEL und
  https://packages.fedoraproject.org/pkgs/plasma-workspace/plasma-workspace/,
  Abruf 17.11.2026] Konfidenz HIGH.
- K6 RHEL 10 hat den X.org-Server aus den Paketquellen entfernt (Wayland mit
  XWayland). KDE am Host läuft als Wayland-Session. [Quelle:
  https://kofler.info/almalinux-10/, Abruf 17.11.2026] Konfidenz MEDIUM.

### 1.3 Grafik: iGPU des 265K (Host-CPU inzwischen 270K Plus laut Nutzerangabe 23.11.2026; PCI-ID fuer den 270K Plus unprueft)

- K7 ARL-S-iGPU (PCI-ID 7D67) ist laut Intel-Referenz ein i915-KMD-Gerät,
  Full-Support-Richtwert Kernel 6.7; EL10-Kernel 6.12 darüber. Host-KDE auf
  der iGPU voll unterstützt. [Quelle:
  https://dgpu-docs.intel.com/overview/supported-hardware/i915-driver-gpus.html,
  Abruf 17.11.2026] Konfidenz HIGH.
- K2 GVT-d-iGPU-Passthrough an Windows-Gäste: erfordert QEMU 10.1+ (für
  Meteor Lake, Arrow Lake, Lunar Lake), Host-Kernel 6.8+, UEFI-only, VT-d,
  IGD primär, OVMF im Gast, GOP-ROM ARL_MTL_GOPv22_igd.rom; behebt
  Windows-Fehlercode 43. Alma 10.3 erfüllt die QEMU-Anforderung exakt
  (10.1.0-28). [Quelle: https://github.com/LongQT-sea/intel-igpu-passthru,
  Abruf 17.11.2026] Konfidenz MEDIUM (Community-Guide).
- K3 Praxisbeleg: Forenbericht 9. Mai 2026, Arrow-Lake-iGPU nach Guide-
  Anwendung erstmals funktionierende Windows-11-Durchreichung (zuvor Code
  43). [Quelle:
  https://forum.proxmox.com/threads/anyone-managed-to-get-igpu-arrow-lake-to-passthru-successfully-to-windows-11.183402/,
  Abruf 17.11.2026] Konfidenz LOW-MEDIUM (Einzelfall).
- K4 Bei voller iGPU-Durchreichung verliert der Host die lokale Anzeige
  (Konsistenz aus Guide und Forenbericht). Widerspruch zum festen
  KDE-Bedarf am Host, solange keine zweite GPU vorhanden ist.
- K8 Windows-Treiber für ARL-iGPU: Intel Arc/Graphics Windows 32.0.101.9175
  WHQL, 4. Nov. 2026 (neueste bei Abruf), Core Ultra Serie 2 (Arrow Lake-S),
  Windows 10 22H2 bis Windows 11 26H2. [Quelle:
  https://www.intel.de/content/www/de/de/download/785597/intel-arc-graphics-windows.html,
  Abruf 17.11.2026] Konfidenz HIGH.
- K9 ARL-iGPU-SR-IOV: experimentell; Maintainer: Upstream für MTL/ARL nicht
  bereit; Bericht über 12-24 h System-Hangs. Alma 10.3 nimmt Paket IGVM
  0.4.0 auf (Ökosystem-Signal, kein Support). [Quelle:
  https://github.com/strongtz/i915-sriov-dkms/issues/359, Abruf 17.11.2026]
  Konfidenz HIGH für experimentellen Status, LOW-MEDIUM für Fehlerbild.

### 1.4 B60-Treiberlage im EL10-Kernel (betrifft Hauptprojekt)

- K10 Intel-Referenz: Arc Pro B60 (E211, Xe2/Battlemage) ist xe-KMD-Gerät,
  Full-Support-Richtwert Kernel 6.15; Initial-Support-Spalte leer. [Quelle:
  https://dgpu-docs.intel.com/overview/supported-hardware/xe-driver-gpus.html,
  Abruf 17.11.2026] Konfidenz HIGH für Richtwerte.
- K10a CONFIG_DRM_XE=m im EL10-Kernel (Red-Hat-Konfigurationsbaum,
  aktiviert per OS-BUILD-Patch Januar 2025). [Quelle:
  https://www.mail-archive.com/kernel@lists.fedoraproject.org/msg18012.html,
  Abruf 17.11.2026] Konfidenz HIGH.
- K10b E211-Rückport nachgewiesen im CS10-Quellbaum: INTEL_BMG_G21_IDS
  enthält 0xE202, E209, E20B, E20C, E20D, E210, E211, E212, E216 (dazu
  E220-E223), und zwar sowohl am Tag kernel-6.12.0-211.el10 (Basis RHEL
  10.2, dort direkt in INTEL_BMG_IDS) als auch am Tag kernel-6.12.0-264.el10
  (Basis RHEL 10.3-Kernel 6.12.0-264.16.1.el10_3). Reiner Upstream 6.12
  kennt die IDs nicht (Beleg Debian 13 Stock-Kernel 6.12 ohne BMG-Pro-Aliasse
  für die B70). [Quellen:
  https://gitlab.com/api/v4/projects/redhat%2Fcentos-stream%2Fsrc%2Fkernel%2Fcentos-stream-10/repository/files/include%2Fdrm%2Fintel%2Fpciids.h/raw?ref=kernel-6.12.0-264.el10
  und ...ref=kernel-6.12.0-211.el10;
  https://blog.anantshri.info/experiments-with-intel-arc-pro-b70-on-debian-13/,
  alle Abruf 17.11.2026] Konfidenz HIGH. Endgültige Formality: Bindung am
  Gerät in P5/T1 prüfen (lspci -k, modinfo xe).
- K10c Reifevorbehalt: Intel-Richtwert 6.15 bleibt; laut Community-Blog
  landeten BMG-Reifungsarbeiten (inkl. SR-IOV-Groundwork) erst in 6.17
  [LOW_CONFIDENCE, Einzelquelle: https://idfs.ai/blog/six-days-with-the-intel-arc-pro-b70].
  compute-runtime/level-zero gegen B60 auf EL10 bleibt P6-Prüfung.

### 1.5 IOMMU

- K13 EL10: CONFIG_INTEL_IOMMU=y, CONFIG_INTEL_IOMMU_DEFAULT_ON nicht
  gesetzt (CS10 main und am 264-Tag). Intel-IOMMU ab Werk aus; für
  Passthrough intel_iommu=on setzen (RHEL-Doku: virt-host-validate warnt
  entsprechend). [Quellen: CS10-Kernel redhat/configs/common/generic/x86/
  CONFIG_INTEL_IOMMU und CONFIG_INTEL_IOMMU_DEFAULT_ON, ref=main und
  ref=kernel-6.12.0-264.el10; Red Hat Docs "Preparing RHEL to host virtual
  machines", Abruf 17.11.2026] Konfidenz HIGH.

### 1.6 PVE-9.2-Gegenüberstellung (nur verifizierte Werte)

- P1 PVE 9.2: Debian 13.5 Trixie, Kernel 7.0 stabiler Standard, QEMU 11.0,
  LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.1, Dynamic Load Balancer, Release
  21. Mai 2026. [Quelle:
  https://forum.proxmox.com/threads/proxmox-virtual-environment-9-2-available.183742/,
  Abruf 17.11.2026] Konfidenz HIGH.
- P2 PVE-IOMMU: ab Kernel 6.8 auch bei Intel ab Werk aktiviert (PVE-Wiki
  PCI(e)-Passthrough; AMD schon immer). Für PVE 9.2 mit Kernel 7.0 gilt:
  kein Kernelparameter nötig. [Quelle:
  https://pve.proxmox.com/wiki/PCI(e)_Passthrough, Abruf 17.11.2026]
  Konfidenz HIGH.
- P3 KDE auf PVE-Host: Debian 13 liefert als erste Debian-Version Plasma 6
  (6.3.5) aus den Hauptarchiven, nachinstallierbar. [Quelle:
  https://linuxiac.com/kde-plasma-6-3-5-set-to-debut-with-debian-13/ und
  https://www.debian.org/releases/trixie/release-notes.en.pdf, Abruf
  17.11.2026] Konfidenz HIGH.
- Matrixkriterien (Kernel 6.12 vs 7.0; QEMU 10.1 vs 11.0; IOMMU aus vs ein;
  cockpit-machines/virsh vs qm/Web-UI; KDE 6.7.5 via EPEL vs KDE 6.3.5 via
  Debian-Archive; kein Cluster/HA/DLB/vzdump vs vorhanden; Passthrough
  libvirt-XML vs qm set -hostpci). Für SR-IOV-Hypothese P3: In-Tree-xe-
  SR-IOV ab Kernel 6.17, PVE 9.2 erfüllt es, Alma 10.3 (6.12) nicht ohne
  DKMS (siehe 3.2). Beide erfüllen die QEMU-10.1-Anforderung der
  ARL-iGPU-Durchreichung.

### 1.7 Bewertung

Host-Variante technisch vollständig tragfähig; Grafikkonflikt bleibt: KDE
fester Bedarf am Host und iGPU-Passthrough an Windows-VM schließen einander
lokal aus. Optionen bewertet im Chat vom 17.11.2026 (iGPU am Host vs
Passthrough vs iGPU-SR-IOV vs zweite GPU). Projektanweisung: PVE 9.2 ist
festgelegt (ihk-ki-doku Block 6); Host-Wechsel wäre dokumentierte Abweichung,
Scripte 10 und 20 wären komplett neu zu schreiben. Windows-VM ist laut
Projektumfang nicht Bestandteil des IHK-Projekts.

## 2. OVMS-Releases und Breaking Changes

- O1 Neuestes stabiles Release: v2026.4.1, 6. Okt. 2026; kein Nachfolger bis
  17.11.2026. Projektnutzung entspricht dem aktuellen Stand. [Quelle:
  https://github.com/openvinotoolkit/model_server/releases/tag/v2026.4.1,
  Abruf 17.11.2026] Konfidenz HIGH.
- O2 2026.4.1 ist Hotfix: OpenVINO Runtime 2026.4.1, DFlash ohne max_tokens-
  Pflicht, Fix doppelte /v1/models-Meldungen (Issue 4604). Keine projekt-
  relevanten Breaking Changes. [Quelle: Release Notes v2026.4.1] Konfidenz HIGH.
- O3 Deprecation ab nächstem Release: Ubuntu-22-Pakete entfallen (Ubuntu 26
  kommt), MediaPipe-Calculatoren mit TF werden entfernt. Projektrelevant: nein
  (Docker-Basis Ubuntu 24.04, kein MediaPipe). Konfidenz HIGH.
- O4 Image-Split: openvino/model_server:2026.4.1 = nur CPU;
  openvino/model_server:2026.4.1-gpu = GPU, NPU, CPU (Ubuntu 24.04). Ist-
  Bestand nutzt latest (CPU-Variante); für P6-GPUBetrieb ist das gepinnte
  -gpu-Image zu verwenden (Änderung in 30-ki-stack.sh, 00-ki.conf). [Quelle:
  Release Notes v2026.4.1] Konfidenz HIGH.

## 3. SR-IOV-Firmwarestand Arc Pro B60

- S1 Firmware ist der Schalter: SR-IOV erscheint erst nach Firmware-Update.
  Routen: Windows-Arc-Pro-Treiber 32.0.101.8314 (Feb. 2026, bis 7 VFs,
  Firmware-Update während Installation, danach warm/kalt in Linux sichtbar);
  igsc (ASRock B60 Passive, 13. Feb. 2026); LVFS (ASRock B60, 24 VFs
  gemeldet). Bestätigt und konkretisiert den Ist-Wert Treiber 32.0.101.8314.
  [Quellen:
  https://community.intel.com/t5/Graphics/Sparkle-Intel-Arc-Pro-B60-24GB-Blower-missing-SR-IOV-capability/m-p/1737252
  und https://forum.level1techs.com/t/b60-sr-iov-support-emerges-in-latest-arc-pro-drivers-7-vfs/246129,
  Abruf 17.11.2026] Konfidenz MEDIUM (Community-Konsens, drei Quellen).
- S2 In-Tree-xe-SR-IOV für B50/B60 ab Kernel 6.17, sonst DKMS. PVE 9.2
  (Kernel 7.0) erfüllt; Alma 10.3 (6.12) nicht ohne DKMS (Freeze-Konflikt).
  [Quelle:
  https://forum.level1techs.com/t/proxmox-9-0-intel-b50-sr-iov-finally-its-almost-here-early-adopters-guide/238107,
  Abruf 17.11.2026] Konfidenz MEDIUM.
- S3 VF-Anzahl firmware- und vendorabhängig, Berichte 2 bis 24 VFs je Karte
  (B50-Dokumentationsfall: Rückschritt 12 auf 2). Verbindlich allein
  sriov_totalvfs am Gerät. Deckt die Ist-Streuung (6, 7, 24). [Quelle:
  Intel Community B50-VF-Thread, Abruf 17.11.2026] Konfidenz MEDIUM.
- S4 Aktueller Arc-Pro-Workstation-Treiber: 32.0.101.8976, Q3.26, 25. Sept.
  2026, laut Release Notes spezifisch für Arc Pro B60 und B50; allgemeines
  Arc-Paket 32.0.101.9175 (4. Nov. 2026) listet Arc Pro B60/65/70. [Quellen:
  https://downloadmirror.intel.com/929467/ReleaseNotes_101.8976_WHQL.pdf,
  https://www.intel.de/content/www/de/de/support/products/242616/graphics/intel-arc-pro-dedicated-graphics-family/intel-arc-pro-b-series-graphics.html,
  https://www.deskmodder.de/blog/2026/09/29/intel-arc-grafiktreiber-32-0-101-9033-whql-und-arc-pro-32-0-101-8976-q3-26-veroeffentlicht/,
  Abruf 17.11.2026] Konfidenz HIGH.
- S5 Vendor-Varianten: veraltete Behauptung "Sparkle ohne SR-IOV" (Dez. 2025)
  durch spätere Praxis überholt (4 Sparkle B60 mit 24/28 VFs auf PVE 9.2
  nach Firmware-Update); Negativfall bleibt: Zycoo-B60 ohne SR-IOV trotz
  Firmware-Update (Reddit, undatiert). Kartenhersteller vor jeder SR-IOV-
  Aussage prüfen. [Quellen:
  https://forum.level1techs.com/t/the-ultimate-battlemage-battlematrix-proxmox-sr-iov-setup-for-intel-b60-and-b70-gpus/254024,
  https://www.reddit.com/r/IntelArc/comments/1r5pibr/happy_to_report_the_latest_drivers_enable_sriov/,
  Abruf 17.11.2026] Konfidenz LOW-MEDIUM.

## 4. Windows-Route OVMS nativ (W1-W4)

- W1 OVMS läuft nativ auf Windows 11, ohne Container und ohne WSL: zum
  Release v2026.4.1 werden Baremetal-Pakete ovms_windows_2026.4.1_python_on.zip
  und ovms_windows_2026.4.1_python_off.zip bereitgestellt. [Quelle:
  https://github.com/openvinotoolkit/model_server/releases/tag/v2026.4.1,
  Abruf 17.11.2026] Konfidenz HIGH.
- W2 Die python_on-Variante ist nötig für volle Chat-Templates (eingebettete
  Python-Runtime); python_off hat eingeschränkte Template-Unterstützung.
  [Quelle: OVMS-Release-/Doku-Recherche 17.11.2026] Konfidenz MEDIUM.
- W3 Für die Windows-Route ist kein WSL erforderlich; WSL2 wäre im
  Produktivbetrieb ein Nested-VM-Risiko und wird verworfen. [Bewertung
  aus dem Recherchegespräch 17.11.2026]
- W4 Bewertung: OVMS-nativ-auf-Windows ist eine reale Option für das reale
  Rack. Im IHK-Projekt genehmigungs- und zeitkritisch (Projektumfang: KI-VM
  mit AlmaLinux 10.3 festgelegt, Windows-VM nicht Bestandteil); designierter
  Fallback bleibt Pfad B (llama.cpp/Vulkan), CPU-Notmodus als letzte Stufe.

## 5. Workbook-Livetest OVMS/Open WebUI (18.11.2026, Vorarbeit, keine Prüfungszeit)

Gerät: HP EliteBook 840 G8, i7-1185G7, Iris Xe iGPU (Tiger Lake), 32 GB RAM,
Windows 11 Enterprise 25H2, Domänen-Gerät, Nutzer dencek; Ethernet 192.168.60.34,
vEthernet "WebUI-Ministral3" 172.23.128.x, DNS qvest-ad. [Quelle: Skill
"workbook" / Nutzerangabe, Stand 18.11.2026]

- L1 OVMS 2026.4.1 python_on läuft nativ auf Windows; Log: "Available devices
  for Open VINO: CPU, GPU". GPU hier = Iris Xe (Tiger Lake), NICHT die B60.
  Belegt die Windows-Route, keine Aussage über B60-Leistung (Geltungsbereich
  in der Doku beachten). [Messwert, Nutzer-Log 18.11.2026]
- L2 Port 9000 (gRPC-Default) belegt durch VuWall TRx Management Server
  (Core.Service.exe, PID 17672, Session 0, ca. 505 MB, AV-Firmensoftware).
  Nutzerentscheidung: Dienst nicht beenden (Domänen-Gerät); OVMS-Start mit
  --port 9100 --rest_port 8000 (gRPC-Parameter heißt im Windows-Binary --port,
  nicht --grpc_port). [Messwert/Nutzerentscheidung 18.11.2026]
- L3 Servable-Check bestanden: http://localhost:8000/v1/models listet
  Phi-3-mini-FastDraft-50M-int8-ov (owned_by OVMS), keine leere Modellliste
  (Screenshot projekt-intern). Hinweis: phi-3-mini-FastDraft-50M ist ein
  Draft-Modell für Speculative Decoding, kein Chatmodell; echte Chat-Tests
  nur mit int4-ov-Hauptmodell. [Messwert 18.11.2026]
- L4 PowerShell-Falle: curl ist Alias auf Invoke-WebRequest; Downloads mit
  curl.exe -L oder Invoke-WebView mit $ProgressPreference='SilentlyContinue'.
  [Nutzerbefund 18.11.2026]
- L5 Port 3000 belegt durch iphlpsvc (svchost.exe, PID 13804); Ursache
  vermutlich netsh-portproxy-Regel zur alten WebUI-Ministral3-Instanz
  (172.23.128.x), über show all nicht verifiziert. Nutzerentscheidung:
  Regel bleibt, alte Instanz wird behalten, neue Open WebUI auf PORT=3001.
  iphlpsvc/netsh nicht anfassen. [Befund 18.11.2026; Ursache Vermutung]
- L6 Open WebUI-Installation auf dem Workbook offen: "open-webui serve" ->
  CommandNotFoundException; venv nie gebaut; unklar, ob Python installiert;
  Nutzer meldet Scheitern sowohl der pip-/venv-Route als auch der uv-Route
  (winget install astral-sh.uv); exakte Fehlerausgaben liegen nicht vor.
  Nächster Schritt: python --version und winget-/pip-Fehlerausgaben
  einsammeln. [Stand 18.11.2026, LÜCKE]
- L7 Open WebUI-Sachdaten: Version 0.13.4 [PyPI, Abruf 18.11.2026, HIGH];
  offiziell Python 3.12 (3.13 ungetestet mit Abhängigkeitsbrüchen, 3.11
  läuft, ist aber nicht mehr die offizielle Empfehlung); pip-Route lauscht
  ab Werk auf 8080, über Umgebungsvariable PORT frei setzbar, DATA_DIR
  setzen für Persistenz; Desktop-App existiert separat (Windows, winget);
  Verbindung zu OVMS: Einstellungen -> Connections -> OpenAI API, URL
  http://localhost:8000/v1, Dummy-Key (Feld darf nicht leer sein, OVMS
  ignoriert Keys). [Quellen: https://pypi.org/project/open-webui/ und
  https://docs.openwebui.com/getting-started/quick-start/, Abruf
  18.11.2026] Konfidenz HIGH.
- L8 portproxy-Kontext: netsh interface portproxy-Regeln werden vom
  IP-Hilfsdienst iphlpsvc betrieben,Listener erscheint als svchost.exe
  statt als Programm; Löschen einer Regel via netsh interface portproxy
  delete v4tov4 mit den Parametern aus show all. [Quellen:
  https://superuser.com/questions/1660118/windows-ip-helper-service-iphlpsvc-is-it-possible-to-change-port
  und https://sshflow.com/blog/portproxy/, Abruf 18.11.2026] Konfidenz
  HIGH. Im Projekt nicht angewendet (Nutzerentscheidung L5).

## 6. Offene Punkte / DATENLÜCKEN

- Firmwarestand und Kartenhersteller der eigenen B60: am Gerät mit igsc
  abfragen; sriov_totalvfs der eigenen Karte messen (P3-Hypothese, Hauptprojekt).
- E211-Bindung am Gerät: lspci -k und modinfo xe in P5/T1 (Formalität, K10b
  vorab geklärt).
- compute-runtime- und level-zero-Verhalten gegen B60 auf EL10-Kernel 6.12
  (P6-Prüfung, Intel-Richtwert 6.15, K10/K10c).
- Reddit-Einzelfall cockpit-machines-Störung ungeklärt (K12b).
- Zycoo-Negativfall SR-IOV undatierbar (S5).
- Ggf. Nachtragen: Datum von Arc-Treiber 32.0.101.8974 (B60-SKU-Seite nennt
  32.0.101.9150/9175 je nach Unterseite; Workstation-Linie 8976 vom 25.09.2026
  ist die verbindliche).

## 5. Quellenverzeichnis (alphabetisch, nummeriert, Vorstufe für IHK-Doku)

1. AlmaLinux Wiki: 10.3 Release Notes. https://wiki.almalinux.org/release-notes/10.3.html
2. CrunchyMonkies/Deskmodder/Geeks3D (Treiberberichte, siehe Abschnitt 3).
3. Debian: Release Notes trixie. https://www.debian.org/releases/trixie/release-notes.en.pdf
4. Fedora Packages: plasma-workspace. https://packages.fedoraproject.org/pkgs/plasma-workspace/plasma-workspace/
5. Fedora Wiki: SIGs/KDE/EPEL. https://fedoraproject.org/wiki/SIGs/KDE/EPEL
6. Intel: Arc Graphics Windows 32.0.101.9175. https://www.intel.de/content/www/de/de/download/785597/intel-arc-graphics-windows.html
7. Intel: Arc Pro Workstation Driver Release Notes 101.8976. https://downloadmirror.intel.com/929467/ReleaseNotes_101.8976_WHQL.pdf
8. Intel: i915 KMD Driver GPUs. https://dgpu-docs.intel.com/overview/supported-hardware/i915-driver-gpus.html
9. Intel: Xe KMD Driver GPUs. https://dgpu-docs.intel.com/overview/supported-hardware/xe-driver-gpus.html
10. kofler.info: AlmaLinux 10. https://kofler.info/almalinux-10/
11. Level1Techs-Forum: B60 SR-IOV emerges (246129); Early Adopter's Guide (238107); Ultimate BattleMage Setup (254024).
12. LongQT-sea: intel-igpu-passthru. https://github.com/LongQT-sea/intel-igpu-passthru
13. Mail-Archiv kernel@lists.fedoraproject.org: OS-BUILD PATCHv5 Enable Intel Xe Graphics. https://www.mail-archive.com/kernel@lists.fedoraproject.org/msg18012.html
14. openvinotoolkit/model_server: Releases. https://github.com/openvinotoolkit/model_server/releases
15. Proxmox: Forum Release-Ankündigung 9.2 (183742); Wiki PCI(e)_Passthrough.
16. Red Hat Docs: Managing GPU devices in VMs; Preparing RHEL to host VMs.
17. rpmfind: cockpit-machines, virt-manager (AlmaLinux-Spiegel).
18. Shrivastava, Anant: Experiments with Arc Pro B70 on Debian 13. https://blog.anantshri.info/experiments-with-intel-arc-pro-b70-on-debian-13/
19. strongtz/i915-sriov-dkms: Issue 359. https://github.com/strongtz/i915-sriov-dkms/issues/359

## 7. Recherche Stand 26.11.2026 (Chat J, Phase-3-Projekt Stack-Diversifikation)

- Q1 sriov_admin-VRAM-Quota per Sysfs: Patchserie "drm/xe/pf: Allow to change VFs VRAM quota using sysfs" (Michal Wajdeczko, v2 Februar 2026) fügt sriov_admin/.bulk_profile/vram_quota und sriov_admin/vf<n>/profile/vram_quota hinzu; ABI-Dokumentation nennt KernelVersion 7.0; Merge-Status nicht bestätigt (Serien-Status "warning"). [Quelle: https://ratatoskr.run/intel-xe/2026/02/13116415/t und https://ratatoskr.run/intel-xe/2026/02/13116183/t, Abruf 26.11.2026] Konfidenz MEDIUM. Vorabprüfung am eigenen Gerät: ls /sys/bus/pci/drivers/xe/<BDF>/sriov_admin/.
- Q2 Praxisbericht Arc Pro B50, Kernel 7.0.0.3: asymmetrische VF-VRAM-Provisionierung funktioniert nur über debugfs; sysfs-Quota-Attribute existieren auf der Karte nicht. Deckt die debugfs-Angabe der av-rack-scripte v1.3; löst den Widerspruch zur älteren Sysfs-Aussage zugunsten "am Gerät prüfen". [Quelle: https://forum.level1techs.com/t/intel-arc-pro-b50-sr-iov-and-me/236473/148, Abruf 26.11.2026] Konfidenz LOW-MEDIUM (Einzelfallbericht).
- Q3 vLLM auf Intel-GPU, zwei Routen: a) OpenVINO-Backend-Plugin vllm-project/vllm-openvino (CPU plus integrierte und diskrete Intel-GPUs, VLLM_OPENVINO_DEVICE=GPU.n, INT4/INT8-Gewichte, KV-Cache-Umgebungsvariablen; Doku-Fassung v0.6.3). b) natives XPU-Backend: pre-built XPU-Wheels auf wheels.vllm.ai, vllm-xpu-kernels, FP16 Default, BF16 nur Data-Center-GPUs (nicht Arc); Tensor Parallel unterstützt, Pipeline Parallel beta. [Quellen: https://docs.vllm.ai/en/v0.6.3/getting_started/openvino-installation.html; https://docs.vllm.ai/en/stable/getting_started/installation/gpu/; https://docs.vllm.ai/en/v0.9.2/getting_started/installation/gpu.html; https://github.com/vllm-project/vllm-xpu-kernels, Abruf 26.11.2026] Konfidenz HIGH für Existenz der Routen. VF-Tauglichkeit (Level-Zero/SYCL in VF) bleibt DATENLÜCKE.
- Q4 Intel-NPU-Treiber: KMD intel_vpu ist In-Tree (drivers/accel), Gerät /dev/accel/accel0; Arrow-Lake-Support ab UMD v1.5.0; UMD v1.38.0 mit Ubuntu 26.04 und Kernel 7.0.0-31-generic verifiziert, v1.39.1 fügt Nova Lake hinzu. [Quelle: https://github.com/intel/linux-npu-driver/blob/main/docs/overview.md und Releases-Seite, Abruf 26.11.2026] Konfidenz HIGH. Formalität am PVE-9.2-Host: modinfo intel_vpu.

## 8. Recherche Beschleunigungsoptionen (Phase 3, Chat J, Abruf 26.11.2026)

- B1 OVMS Speculative Decoding mit MTP: Die OVMS-Demo nutzt OpenVINO/Qwen3.8-27B-int4-ov, das einen MTP-Kopf bundled (openvino_mtp_model.xml); OVMS erkennt ihn über draft_models_path automatisch; num_assistant_tokens steuert das Draft-Budget; stärkster Effekt bei Concurrency 1; Präfix-Caching im MTP-Modus nicht unterstützt; max_tokens erforderlich; Modell benötigt OVMS 2026.4 oder Weekly-Build. [Quelle: https://docs.openvino.ai/2026/model-server/ovms_demos_continuous_batching_speculative_decoding.html, Abruf 26.11.2026] Konfidenz HIGH.
- B2 DFlash: Speculative-Decoding-Strategie mit dediziertem Draft-Modell und Hidden-State-Verifikation; Strategiewahl automatisch aus Export-Metadaten; gleiche Request-Schnittstelle wie andere Modi; Tuningregel laut Doku: num_assistant_tokens bis zum Plateau steigern, dann zurücknehmen. [Quelle: OVMS-Doku wie B1; https://github.com/openvinotoolkit/model_server/pull/4602, Abruf 26.11.2026] Konfidenz HIGH.
- B3 OVMS Continuous Batching mit Paged Attention: Demo-Deployment über OpenAI-API (chat/completions, completions, responses); Intel-Whitepaper nennt 2,2-fachen Durchsatz für LLM-Serving (Herstellerangabe, Messung im Whitepaper nicht eigenständig nachvollzogen); erhöhter Speicherbedarf. [Quellen: https://github.com/openvinotoolkit/model_server/blob/main/demos/continuous_batching/README.md; https://www.intel.com/content/dam/develop/public/us/en/documents/llm-with-model-server-white-paper.pdf, Abruf 26.11.2026] Konfidenz HIGH für Funktion, MEDIUM für den 2,2x-Wert.
- B4 OpenVINO/GenAI-Funktionsumfang: MTP-Speculative-Decoding für Gemma 4 und Qwen-3.x auf CPU und GPU; EAGLE-3 für LLMs und VLMs; wortgenaue Zeitstempel in der Whisper-Pipeline auf CPU, GPU und NPU; Speculative Decoding auch auf NPU; FastDraft-Draft-Modelle (Herstellerangabe bis 3x bei Code-Kompletion, 2x bei Zusammenfassung). NPUW-seitig gibt es Arbeiten zu Continuous Prefill (PR 38606, dort standardmäßig aktiv, wenn das kompilierte Modell es erlaubt). [Quelle: https://github.com/openvinotoolkit/openvino/releases, Abruf 26.11.2026; https://github.com/openvinotoolkit/openvino/pull/38606, Abruf 26.11.2026] Konfidenz HIGH für Funktionsvorhandensein, MEDIUM für Leistungszahlen (Herstellerangaben).
