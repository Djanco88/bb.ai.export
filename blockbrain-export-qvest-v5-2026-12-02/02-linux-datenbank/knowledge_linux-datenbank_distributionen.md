# Distributionsfakten (verifiziert, Stand 20.11.2026)

Quelle: Verifikationspass 20.11.2026 rund um den 21-Systeme-Vergleich (Canvas „Distributionsvergleich“) plus Zweitquellen über Tavily, GitHub, DeepWiki. Belegstatus je Fakt.

## Supportfristen und Zyklen

- Rocky Linux 10 und AlmaLinux 10: Voll-EOL 31.05.2035 (10 Jahre ab RHEL-10-Major). Belegt (EOL-Datenbanken, Distro-Vergleiche, 20.11.2026).
- AlmaLinux 10: CRB-Repo standardmäßig aktiviert seit 09.09.2025 (Update in 10.0); Kitten 10 seit 27.08.2025. Rocky: CRB standardmäßig aus. Belegt (AlmaLinux-Blog 08.09.2025).
- AlmaLinux: seit 2023 binärkompatibel zu RHEL statt 1:1-Rebuild. Belegt (Vorverifikation November 2026).
- Ubuntu 26.04 LTS: Release 23.04.2026, Standard-Support bis Mai 2031, Ubuntu Pro (privat gratis) bis Mai 2036, Legacy-Support-Pfad bis 2041. Flavors: Desktop-Pakete 3 Jahre, main 5 Jahre. Belegt (Lifecycle-Datenbanken, 20.11.2026).
- Fedora: kein LTS, je Release rund 13 Monate (bis 4 Wochen nach N+2), 6-Monats-Zyklus, Workstation-Desktop ist GNOME (Wayland), Cinnamon nur als offizieller Spin. Belegt.
- openSUSE Leap 16.1: GA 03.11.2026, KDE 6.6/GNOME 48, Kernel 6.12, SELinux default, Agama-Installer, je Minor-Release 24 Monate, SLES-Nähe; installierbar klassisch und transaktional/immutable. Belegt (Release-Meldungen 11/2026).
- openSUSE Tumbleweed: rolling mit openQA-Automatiktests und Snapper-Rollback. Belegt.
- TUXEDO OS: Debian-Wechsel, öffentliche Beta seit 16.08.2026 (FrOSCon), KDE Plasma 6.7.2, Btrfs-Standard, rolling Kernel, „Continuous Debian“ mit Staging-Mirrors; Legacy-Variante auf Ubuntu-24.04-Basis mit regulärem Support bis Mitte 2027, semi-rolling, KDE Plasma einziger Desktop, kein Snap. Belegt (Fachpresse 08/2026).
- Linux Mint: aktuell Mint 22.3 "Zena" (Release 13.01.2026) auf Ubuntu-24.04-Basis, Support bis ca. April 2029. Mint 23 auf Ubuntu 26.04 (EOL April/Mai 2031) ist für Dezember 2026 angekündigt, noch nicht erschienen (Stand 20.11.2026). LMDE als Debian-Alternative, Snap blockiert, Flatpak integriert, eigener Treiber-/Update-Manager. Belegt (Safeguard Release-Historie, PC Games Hardware 11/2026).
- CachyOS: Arch-Basis, rolling, Repos für x86-64-v3, x86-64-v4 und Zen4+ (cachyos-v3/v4 mit core/extra je Stufe), BORE-, EEVDF- und BMQ-Scheduler, komplettes AUR nutzbar. Belegt (CachyOS-Wiki, DeepWiki zu CachyOS/linux-cachyos, 20.11.2026).
- Bazzite: Fedora Atomic (Universal Blue, gebaut aus ublue-os/main), immutable, rpm-ostree; Steam, Proton, Heroic vorinstalliert; Flathub standardmäßig aktiviert; proprietäre NVIDIA-Treiber nur in separaten NVIDIA-Images (bazzite-nvidia, bazzite-gnome-nvidia), Standardimages nur offene Treiber; Rollback-fähige atomare Updates. Belegt (DeepWiki zu ublue-os/bazzite, 20.11.2026; vorherige Zelle „Treiber im Image“ war zu grob und wurde korrigiert).

## GPU- und KI-Supportmatrizen

- CUDA offiziell: Ubuntu, Fedora (je neueste Version), RHEL und RHEL-Rebuilds (Alma, Rocky), Oracle Linux, KylinOS, SLES und openSUSE Leap 15.x (historische Nennung). Für openSUSE Leap 16.x: aktuelle CUDA-Matrix prüfen, nicht übertragen. Belegt (NVIDIA CUDA-Installation-Guide, Archivfassungen 12.x geprüft).
- ROCm offiziell: Ubuntu-LTS-Pfade plus RHEL-Pfade; Rocky 9 nur für Instinct MI300; auf Mint/TUXEDO OS nur über Ubuntu-Basis ableitbar (Annahme, so kennzeichnen). Belegt (AMD-Support-Matrix, Vorverifikation).
- LM Studio: .deb und AppImage, Runtimes CPU/CUDA/ROCm/Vulkan, Headless-Betrieb über llmster/lms-CLI. Belegt (lmstudio.ai-Doku).
- OpenVINO: lauffähig via pip-Wheels auf Ubuntu-, Fedora-, RHEL-kompatiblen Basen (Alma 10.2 und Rocky 10.2 in Praxisprojekten bestätigt, siehe ki-inferenz-server.md). Belegt (Projektmessungen, anonymisiert).

## Leitplanken für künftige Vergleiche

- Herleitung über den Major-Lifecycle des Upstreams ist nur zulässig mit Kennzeichnung „abgeleitet“; jede Supportfrist einmalig gegen eine EOL-Quelle härten, dann gilt sie als belegt.
- „Wie X“-Verweise in Tabellen vor jeder Übergabe zu konkreten Werten auflösen (Export/Sortierung verliert Kontext).
- Expertise-Spalten (Gaming etc.) sind qualitative Einschätzungen; Messgröße definieren oder als Einschätzung deklarieren.
- Zeilen zu Distributionen im Umbruch (z. B. Plattformwechsel) brauchen ein Stand-Datum, sonst altern sie unbemerkt.

## Verifikationsmethodik (welcher Connector wofür)

- Sinnvoll: Tavily (Zweitquellen zu Pressedaten), GitHub (Organisationen, Repos, Metadaten), DeepWiki (Repo-Struktur, README-Aussagen, Repo-Interne Details; Ausfälle möglich, retry lohnt sich).
- Nicht einschlägig für Distributionsfakten: Figma (Design-Daten), data.gouv.fr (französische Verwaltungsopendata), Cloudflare-Doku (nur Cloudflare-Produkte; Server veraltet/deprecat).
- Scholar Gateway: keine vergleichenden Studien zu Linux-Releasemodellen und keine akademische EEVDF-/BORE-Evaluierung im verfügbaren Korpus (Negativbefund 20.11.2026); gefunden wurden nur randbezogene Arbeiten zu Paketverwaltung und ältere Scheduler-Grundlagen.

## Verifikationspass 23.11.2026 (Erweiterungsrunde auf 37 Systeme)

- Debian 13: voll bis 09.08.2028, LTS bis 30.06.2030 (debian.org, endoflife.date). Belegt.
- RHEL 10: Full bis etwa 05/2030, Maintenance bis 31.05.2035 (eosl.date, Red-Hat-Lifecycle). Belegt.
- CUDA-Matrix erweitert: der CUDA-13.5-Guide nennt offiziell Debian 12, Debian 13 und RHEL 10 (NVIDIA CUDA Installation Guide); damit tragen Debian, LMDE und MX belegte CUDA-Zellen. Belegt.
- FreeBSD 15.0: Release 02.12.2025, Serie bis 31.12.2029, Punkt-Releases nur 3 Monate nach Nachfolger (freebsd.org). Belegt. NVIDIA pflegt FreeBSD-Treiberzweig (belegt bis 560er-Reihe 08/2024, Folgereihen ungeprüft).
- OpenWrt: 24.10 EOL 09/2026, gepflegt ist nur die 25.12-Serie; apk hat opkg ersetzt (GitHub, helpnetsecurity). Belegt.
- SteamOS 3.8 Stable 06/2026: erweiterte Unterstützung für ROG-Ally-Familie, Legion Go und MSI Claw, initiale Steam-Machine-Unterstützung; Powered-by-SteamOS-Badge nur Deck, Steam Machine, Legion Go S (GamingOnLinux u. a.). Belegt.
- Standdaten der Erweiterungszeilen: Zorin 18 (10/2025, Ubuntu 24.04, Updates bis mind. 06/2029), elementary 8 Circe (bis 04/2029 laut Projekt-Wiki), Pop!_OS 24.04 LTS mit COSMIC stable (12/2025), MX 25 auf Debian 13 (09.11.2025), Solus 4.9 Serenity (18.04.2026, Kernel 6.18.21, Mesa 26, Xfce-4.20-Edition vollwertig; Korrektur 24.11.2026, vorher Stand 4.8), Nobara 44 ISOs (10/2026, offiziell Rolling seit 42, 05/2025), Manjaro 25 Zetar (04/2025), KDE neon auf Ubuntu 24.04 rebased (NVIDIA-Fälle laut FAQ out of scope), LMDE 6 auf Debian 12, ReactOS 0.4.15 (21.03.2025, Alpha), EndeavourOS ISO 2026.08.15. Belegt je Quellmeldung.
- LiberNT: ReactOS-Fork mit Windows-11-24H2-Kompatibilitätsziel, amd64/arm64/riscv64, KI-assistierte Codebasis, kein stabiler Release (ComputerBase, Phoronix, Tom's Hardware, GitHub, 11/2026); Identifikation des Listeneintrags "riber" per Rückfrage. Belegt.
- Lindows/Linspire: Verkauf an Xandros 07/2008, seither inaktiv (MakeUseOf). Belegt.
- RDNA4-Sachstand (Radeon 9070 XT): Kernel ab 6.13.5, aktuelle linux-firmware, Mesa ab 25.0, RADV als Referenztreiber, OOB laut AMD auf Fedora 41+ und Ubuntu 25.10 (Phoronix, Level1Techs, PCGH). Belegt. LLM-Inferenz auf der 9070 XT: Vulkan über RADV teils 20 bis 35 Prozent schneller als ROCm-HIP (Benchmarks 2026, Sekundärquellen); ROCm 7.x nennt die Karte offiziell als gfx1201. Belegt mit Sekundärquellencharakter.
