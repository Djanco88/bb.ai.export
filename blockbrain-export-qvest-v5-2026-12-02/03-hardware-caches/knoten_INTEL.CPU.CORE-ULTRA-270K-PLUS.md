# Knoten INTEL.CPU.CORE-ULTRA-270K-PLUS (Intel Core Ultra 7 270K Plus)

knoten_id: INTEL.CPU.CORE-ULTRA-270K-PLUS
Kategorie: Hardware/Plattform, CPU (Arrow Lake-S)
Status: IN_ARBEIT (Host-CPU des Rack-Projekts; iGPU-Einzelheiten unprüft: DATENLÜCKE)

Herkunft der Angaben: importiert am 25.11.2026 aus [ist-daten.md](../../intel-arc-openvino-ai/ist-daten.md) (Stand 11.11.2026) und [ist-daten-extra.md](../../intel-arc-openvino-ai/ist-daten-extra.md) (Stand 18.11.2026); [Quelle:]-Kennzeichnungen unverändert übernommen.

## Ebene 1: Wissen

Host-CPU des Rack-Projekts: Intel Core Ultra 7 270K Plus (Arrow Lake-S; Nutzerangabe 23.11.2026, zuvor Core Ultra 7 265K). iGPU dient dem Host selbst, primäre BIOS-Ausgabe auf der iGPU. RAM 2x 32 GB 6400 = 64 GB (Ausbau auf 2x 64 GB verworfen, Entscheidung 04.11.2026). [Quelle: Wissensordner ihk-rack-projekt, Stand Okt/Nov 2026]

## Ebene 2: Entwicklung

- ARL-S-iGPU (PCI-ID 7D67) ist laut Intel-Referenz ein i915-KMD-Gerät, Full-Support-Richtwert Kernel 6.7; EL10-Kernel 6.12 darüber. Host-KDE auf der iGPU voll unterstützt. [Quelle: dgpu-docs.intel.com/i915-driver-gpus.html, Abruf 17.11.2026, Konfidenz HIGH]
- GVT-d-iGPU-Passthrough an Windows-Gäste: erfordert QEMU 10.1+ (Meteor Lake, Arrow Lake, Lunar Lake), Host-Kernel 6.8+, UEFI-only, VT-d, IGD primär, OVMF im Gast, GOP-ROM ARL_MTL_GOPv22_igd.rom; behebt Windows-Fehlercode 43. Alma 10.3 erfüllt die QEMU-Anforderung exakt (10.1.0-28). [Quelle: github.com/LongQT-sea/intel-igpu-passthru, Abruf 17.11.2026, Konfidenz MEDIUM]
- Bei voller iGPU-Durchreichung verliert der Host die lokale Anzeige. Widerspruch zum festen KDE-Bedarf am Host, solange keine zweite GPU vorhanden ist. [Konsistenz aus Guide und Forenbericht]
- ARL-iGPU-SR-IOV: experimentell; Maintainer: Upstream für MTL/ARL nicht bereit; Bericht über 12-24 h System-Hangs. Alma 10.3 nimmt Paket IGVM 0.4.0 auf (Ökosystem-Signal, kein Support). [Quelle: github.com/strongtz/i915-sriov-dkms Issue 359, Abruf 17.11.2026, Konfidenz HIGH für experimentellen Status, LOW-MEDIUM für Fehlerbild]
- Windows-Treiber für ARL-iGPU: Intel Arc/Graphics Windows 32.0.101.9175 WHQL, 4. Nov. 2026 (neueste bei Abruf), Core Ultra Serie 2 (Arrow Lake-S), Windows 10 22H2 bis Windows 11 26H2. [Quelle: intel.de Download-Seite, Abruf 17.11.2026, Konfidenz HIGH]

## Ebene 3: Ist-Datenbank

- Praxisbeleg iGPU-Durchreichung: Forenbericht 9. Mai 2026, Arrow-Lake-iGPU nach Guide-Anwendung erstmals funktionierende Windows-11-Durchreichung (zuvor Code 43). [Quelle: forum.proxmox.com, Abruf 17.11.2026, Konfidenz LOW-MEDIUM (Einzelfall)]
- Grafikkonflikt am Host bleibt: KDE fester Bedarf am Host und iGPU-Passthrough an Windows-VM schließen einander lokal aus; Optionen bewertet im Chat vom 17.11.2026. Projektanweisung: PVE 9.2 festgelegt; Host-Wechsel wäre dokumentierte Abweichung. Windows-VM ist nicht Bestandteil des IHK-Projekts. [Bewertung 17.11.2026]
- PCI-ID für den 270K Plus selbst unprüft (iGPU-Referenz 7D67 gilt für ARL-S-Serie). [DATENLÜCKE: iGPU-Einzelheiten für den 270K Plus unprueft]
- Ergänzung 26.11.2026 (Import Board-Projekt-Chat #011): vPro Eligibility ja, ECC-Unterstützung ja, PCIe-Konfigurationen 1x16+2x4, 2x8+2x4, 1x8+4x4; damit grundsätzlich CPU-x8/x8-fähig (Boards nutzen es nur im Industrie-/Workstation-Segment); AMT 19 auf W880-Boards (z. B. BCM RX880W) mit dieser CPU nutzbar. [Quelle: Intel-Spezifikationsseite SKU 245692, Abruf 26.11.2026, Konfidenz HIGH; frühere Annahme kein vPro auf K-Serie damit widerlegt]

## Kanten

- INTEL.VIRT.PROXMOX-VE (Rack-Host-Plattform)
- INTEL.GPU.ARC-PRO-B60 (Zweite GPU im System, KI-Zweck)
- INTEL.AV.QUICKSYNC (iGPU-Medienpfad, definitionell)
- INTEL.VIRT.SR-IOV (ARL-iGPU-Variante experimentell)
