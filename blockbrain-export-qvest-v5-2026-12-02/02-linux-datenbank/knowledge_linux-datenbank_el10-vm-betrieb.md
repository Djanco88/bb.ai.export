# Enterprise-Linux 10 als VM: Betriebserfahrungen (komplett anonymisiert)

Destillat vom 25.11.2026 aus den vollständigen Projektständen 10-11/2026 (Test- und Rack-VMs). Vollständig anonymisiert: keine IP-Adressen, Netze, Host-, Benutzer- oder Firmennamen, keine Gerätekennungen. Belegstatus je tragendem Fakt. Vollständige Originale in den Projektwissensordnern (siehe projekt-quellen.md).

## Desktop und Basis

- Anaconda-Auswahl „Server with GUI“ (GNOME) aktiviert GDM als Nebeneffekt. Bei KDE-Planung: systemctl disable gdm plus systemctl enable sddm, sonst Yield-Konflikt zweier Display-Manager. [Messbefund 11/2026]
- Hostname ungesetzt lässt den Prompt zwischen Namen wechseln; statischer Hostname per hostnamectl set-hostname empfohlen. [Messbefund 11/2026]

## Netzwerkmuster in virtualisierten EL10-Gästen

- Dynamische NIC am Virtualisierungs-Default-Switch: Subnetz wechselt je Host-Sitzung; nie statisch verwenden; DNS-Timeouts im Container-Netz möglich, Downloads per Retry erfolgreich; Modell-Downloads laufen asynchron weiter. [Messbefund 10/2026]
- Statische zweite NIC am internen Switch ohne Gateway für stabile Zugriffsadresse; Hyper-V-Prüfpunkt vor jedem Systemeingriff als Rollback-Ziel. [Projektpraxis 10/2026]

## kernel-ml (ELRepo) unter Hyper-V

- kernel-ml enthält KEINEN Hyper-V-Anzeigetreiber: hyperv_fb und hyperv_drm fehlen vollständig (modprobe FATAL, Modulsuche komplett). Folge: kein DRM-Gerät, Wayland (GNOME-Standard auf EL10) kann den Greeter nicht öffnen; EL10 hat keinen Xorg-Fallback (X.Org-Server in RHEL/Alma 10 entfernt, nur Xwayland). GUI unter kernel-ml auf Hyper-V damit nicht darstellbar; headless weiterarbeiten per SSH und Cockpit (9090). [Messbefund 26.10.2026]
- kernel-ml ist unsigniert: Secure Boot im Gast deaktivieren; GRUB-Standard via grubby setzen; Persistenz über Reboot verifizieren. [Messbefunde 10/2026]
- qemu-guest-agent ist auf Hyper-V funktionslos (kein QEMU-virtio-Kanal): Dienst deaktivieren, Paket kann installiert bleiben; hyperv-daemons stattdessen aktiv. [Messbefund 26.10.2026]

## Crestron VC-4 auf EL10

- VC-4 4.0005.00068 unterstützt RHEL/Rocky/Alma 8.x, 9.x und 10.x in einem einheitlichen Installationspaket (Alma-10-Support seit 4.0005.00037); Unified Installer prüft die OS-Version selbst; Release Notes nennen keine Kernel-Mindestversion (Userspace-Anwendung). [Quelle: Crestron Release Notes, Abruf 10/2026]
- Installationsdisziplin: Paketanalyse vor jeder Installer-Ausführung (Verzeichnislisting, RPM-Suche, head auf den Installer, grep auf os-release/dnf/rpm/systemctl/selinux, unzip -l), Lauf mit sudo und tee-Protokollierung als Nachweis, danach rpm -qa-, Dienst- und Port-Verifikation. [Projektpraxis 10/2026]
- Installation nach /opt/crestron (nie /home), Standardports, DB-Kennwort ohne Leerzeichen; bootfeste Dienste: virtualcontrol, httpd, mariadb. redis ist KEIN Systemdienst: VC-4 bringt eigenen redis als Subprozess (localhost:6980) von virtualcontrol.service mit. [Messbefund 11/2026]
- Externe VC-4-Ports: 80/443, 161/163 UDP, 843, 41794/41796, 49200; interne Ports (Datenbank-, Redis-, Ereignis-Ports, u. a. 3306, 6980, 50051, 5000/UDP) bleiben loopback-gebunden und werden nie freigegeben (Negativtest als Abnahmekriterium). [Crestron-Prüfsumme 10-11/2026]
- TCP-Keepalive 30/30/8 via sysctl-Datei ist Interpretation einer Hersteller-Vorgabe [DATENLÜCKE: gegen Crestron-Doku bestätigen]. VC-4-RAM idle: ~530 MB. [Messwert 11/2026]
- Empfohlene Reihenfolge im Gast: Standard-Kernel installieren und VC-4 verifizieren (unterstützte Baseline), dann Optional-Kernel booten und VC-4 erneut verifizieren (Rollback via GRUB). [Projektentscheid 11/2026]

## Ressourcen und Swap

- Parallelbetrieb VC-4 plus Desktop plus KI-Stack (Inferenzserver plus WebUI) auf 16 GB RAM ausreichend: ~8,4 GiB belegt, Swap ~0; 12B-INT4-Modell bewusst nicht gewählt. [Messwert 11/2026]
- Swap-Datei per fstab persistent anlegen; vm.swappiness=10 über sysctl-Datei. [Projektpraxis 10/2026]

## firewalld unter SSH

- Unprivilegierte firewalld-Abfragen scheitern in SSH-Sitzungen (fehlender Polkit-Agent): Abfragen immer mit sudo.
- Freigaben als Rich-Rules mit Quell-Netz statt offenem --add-port; API- und UI-Ports nur aus dem inneren Management-Segment. [Projektpraxis 10-11/2026]

## Messungen vom Windows-Host aus

- curl.exe verwenden statt des PowerShell-Alias curl (Invoke-WebRequest); alternativ Invoke-WebRequest mit $ProgressPreference='SilentlyContinue'; JSON-Body am robustesten per Datei (curl -d "@body.json"), inline-JSON wird durch PowerShell-Quoting zerlegt. [Messpraxis 10-11/2026]
