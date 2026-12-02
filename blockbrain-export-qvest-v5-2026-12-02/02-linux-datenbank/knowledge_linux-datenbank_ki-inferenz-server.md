# KI-Inferenz auf Linux-Servern (anonymisierte Berufsergebnisse)

Herkunft: berufliche Rack-, VM- und Abschlussprojekte 09–11/2026, vom Nutzer zur anonymisierten Übernahme freigegeben. Enthalten sind nur Ergebnisse, Messwerte und Wege. Keine Firmennamen, Kunden- oder Projektnamen, internen IP-Netze, Host- oder Kontonamen; Netzangaben sind auf „inneres Segment“ verallgemeinert. Detail-Originalquellen mit voller Herkunft liegen in den nicht-öffentlichen Projektwissensordnern (Arc/OpenVINO-Stack, Test-VMs, Rack-Skripte), hier steht die destillierte, übertragbare Substanz.

## Bootfestigkeit von Rootless-Containern (Kernbefund)

- Rootless Podman mit --restart unless-stopped startet nach Reboot nicht zuverlässig neu, auch mit Linger=yes nicht (daemonyloses Podman; Container blieben Exited 0). Gemessen 10–11/2026 auf AlmaLinux 10.2 und Rocky 10.2.
- Lösung: Quadlet-Units (.container-Dateien) unter ~/.config/containers/systemd/, mit Restart=always, RestartSec=10; Abhängigkeiten via After/Requires (z. B. WebUI nach Inferenzserver); gemeinsames Podman-Netz; UserNS=keep-id plus User=1000:1000.
- Fallstricke: systemctl --user enable auf generierte Units schlägt fehl und ist korrekt so (der Generator setzt [Install] selbst); nur systemctl --user start. Vor Aktivierung alte gleichnamige Container entfernen (podman rm -f), Modell- und Volume-Daten bleiben erhalten. Nicht in jeder Quadlet-Doku erwähnt, aber betriebsentscheidend.

## OVMS/OpenVINO Model Server (Praxisbefunde)

- --target_device verlangt Großschreibung (CPU, GPU, NPU, HETERO, AUTO); kleingeschrieben crash-loopt der Container.
- OVMS-Image läuft intern als eigenes Konto; ohne --userns=keep-id --user 1000:1000 fehlt dem Prozess das Schreibrecht auf das Modellverzeichnis.
- Vorbefülltes HuggingFace-Snapshot-Verzeichnis ohne Git-Repo führt zu „Skipping download“ und fehlender graph.pbtxt: Download-Zweig von OVMS selbst nutzen.
- Servable-Prüfung nur auf HTTP-200 ist unzureichend: während des asynchronen Modell-Downloads antwortet der Endpunkt mit leerer Modellliste und täuscht Erfolg vor.
- OVMS hält Modell-Gewichte nach erstem Request resident (RSS-Anstieg dauerhaft); Kapazitätsplanung danach rechnen, nicht nach Container-Start.
- RHEL-Familie taugt als Basis: AlmaLinux 10.2 und Rocky 10.2 liefen mit OVMS plus Open WebUI plus Desktop parallel stabil; parallel zu einem internen Steuerungsdienst auf 16 GB RAM ausreichend dimensioniert (ca. 8,4 GiB belegt, Swap nahe 0, 12B-INT4 bewusst nicht gewählt).

## Messwerte CPU-Inferenz (4-vCPU-Gäste auf Notebook-Virtualisierung)

- Mistral-7B-int4, OVMS: ~22,7 s für 100 Tokens (Warmmessung; GenAI-Route im selben Modell: 44,6 s).
- Mistral-Nemo-12B-int4, OVMS: 2,78–2,86 Tokens/s brutto; Kaltstart nach Container-Neuaufbau 48,9 s (Ladephase ~45 s bei warmem Seiten-Cache).
- RAM: 7B OVMS-RSS 7,43–7,48 GiB (VSZ 10,09 GiB); 12B Cgroup ~10,9 GB; Open WebUI ~0,95 GB. Overhead-Faktor ist nicht 1:1 zwischen Modellgrößen übertragbar.
- GPU/VF-Inferenz: noch keine Messwerte (offen).

## Rootless-Netzwerk und Firewall

- Unter Rootless-Podman/Pasta erreicht ein Gast die auf Host-IP publizierten Ports anderer Rootless-Container nicht (Connection refused): Container über ein gemeinsames Netz und DNS-Namen verbinden, nicht über Host-IPs.
- Freigaben als Rich Rules mit Quell-Netz statt offener --add-port: API-Port 8000/tcp und UI-Port 3000/tcp nur aus dem inneren Management-Segment.
- Ungeprüfter Befund aus zweiter Hand (eine Community-Quelle): SR-IOV-VFs einer Intel-Arc-Karte werden teils nur als Vulkan-Gerät erkannt, nicht als OpenVINO-GPU. Bewertung: Hypothese, vor Umsetzung selbst messen.

## SR-IOV mit Intel Arc Pro (Weg-Skizze)

- GRUB: intel_iommu=on iommu=pt; VF-Anzahl ist firmwareabhängig, vorab mit sriov_totalvfs prüfen (Berichte schwanken zwischen 6, 7 und 24 VFs, niedrige Konfidenz).
- VF-Zuweisung mit pcie=1 zwingend; PF muss am Xe-Treiber bleiben, niemals auf vfio-pci binden (sonst verschwinden die VFs). VF-BAR-Größe ausreichend dimensionieren.
- Entscheidungslogik OpenVINO gegen llama.cpp: nach Treiberinstallation entscheidet ein einziges Kommando (Python: openvino.Core().available_devices). GPU in der Liste: OpenVINO-Route. Nur CPU: Vulkan-/llama.cpp-Route. Keine Umgehung bekannt.
- llama.cpp-Vulkan-Build: -DGGML_VULKAN=ON; --split-mode layer ist die einzige stabile Split-Option (tensor: berichtet ~70 % Performanceverlust, niedrige Konfidenz); Layer-Splitting lastet jede VF nur sequenziell aus.

## Offene Punkte

- Echte Auth für den Inferenz-Endpunkt (Platzhalter-Keys nur im inneren Segment). 
- VF-GPU-Token-Rate gegen CPU-Referenz messen.
- API-Pfad zur Laufzeit erkennen (versionsspezifisch) und konfigurieren statt fest verdrahten.
