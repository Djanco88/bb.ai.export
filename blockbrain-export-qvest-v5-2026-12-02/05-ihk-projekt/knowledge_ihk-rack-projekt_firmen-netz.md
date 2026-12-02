# Firmennetz Qvest (Bezugssegment des IHK-Projekts)

Stand 18.11.2026, erhoben per ipconfig am Workbook (HP EliteBook 840 G8, QDE-5CG13450L1).

## Bezugssegment 192.168.60.0/24

- Subnetzmaske 255.255.255.0, Standardgateway 192.168.60.253
- DHCP-Server 192.168.60.1, DHCP aktiv, Lease an MAC gebunden (Test belegt: nach Umsteck auf Dock-Port dieselbe IPv4 zurueckerhalten)
- DNS-Server 192.168.60.1 und 192.168.50.5 (unverschluesselt)
- AD-DNS-Suffix qve.qvg.qvest-ad.com, Netzwerkname QVG.qvest-ad.com, Netzwerkkategorie Privat
- Workbook-Ethernet (Realtek USB GbE, MAC 50:81:40:b9:7c:61): 192.168.60.34 (zuvor 192.168.60.36, Lease vom 30.10.2026)
- Zweites Segment im DNS sichtbar: 192.168.50.x (DNS 192.168.50.5), vermutlich weiteres Firmensegment, unbestätigt

## Host-seitige Hyper-V-Netze (Workbook)

- vEthernet (Default Switch): 172.18.32.1/20, Gateway fuer VMs ins Internet, Hyper-V-DHCP; Subnetz wechselt nach Reboot/Dienstneustart (zuvor 172.31.48.1/20), nicht statisch verwenden
- vEthernet (WebUI - Ministral 3): statisch 172.23.128.2 und 172.23.128.81/20, Gateway 172.23.128.1, fuer Host-zu-VM-Zugriff (SSH, WinSCP, WebUI)

## DHCP-Test am 18.11.2026

Umstecken des Ethernet-Kabels vom Notebook-Port auf den Docking-Station-LAN-Port: identische MAC, identische Lease-Rueckgabe (192.168.60.34), kein Port-Security- oder 802.1X-Einfluss festgestellt. Dock-Port liegt im selben Bezugssegment.

## IP-Scan 192.168.60.0/24 (18.11.2026, Angry IP Scanner, ICMP ein Durchlauf)

- 192.168.60.1 = MNZ1-PSW-001 (Hewlett Packard), NETLOGON/SYSVOL-Freigaben und Drucker: Domain Controller, DNS und DHCP auf einer Maschine
- 192.168.60.253 = WatchGuard-Appliance (Firewall-Gateway)
- Belegte Ranges: 192.168.60.10 bis .77 (mit Luecken), zusaetzlich .18, .227, .253; 24 Hosts aktiv
- 192.168.60.10 bis .14 Cisco Meraki (Access Points), .21/.22 Meraki (vermutlich Switches), .50/.53/.65 Crestron (NVX/DIN), .57 Cisco GoAhead, .52 Gude, .63 Sennheiser TeamConnect, .70 Shure, .227 HP Inc. (nginx/FTP), .47 Dell mit IIS
- Alte Notebook-Adresse .36 wurde neu vergeben (QGR-840-SGE, andere MAC): DHCP vergibt abgelaufene Leases erneut, belegt
- Empfehlung VM-IP: ausserhalb der belegten Cluster, z. B. 192.168.60.240/.245; vor Festlegung einzeln gegenpruefen; echte DHCP-Poolgrenze bleibt DATENLUECKE bis Auslesen auf MNZ1-PSW-001
- Scan-Datei im Projekt-Upload: ipscan 192.168.60.0 - 24.html (fuer Doku-Anhang)

## Routing-Befund 192.168.50.x (18.11.2026)

Ping von 192.168.60.34 auf 192.168.50.5: 4/4 Antworten, 11-12 ms, TTL 125 ( mindestens drei Router-Hops). Die Segmente 60.x und 50.x sind geroutet, das Gateway 192.168.60.253 leitet dazwischen. T5-Gegenprobe aus 192.168.50.x damit grundsaetzlich moeglich. Namensaufloesung nachtraeglich belegt: tracert 192.168.50.5 loest ueber den Firmen-DNS zu CGN1-VSW-015.QVE.QVG.qvest-ad.com auf. Route: Hop 1 = 192.168.60.253 (Gateway), Hop 2 und 3 antworten nicht auf ICMP (gefiltert, kein Fehler), Hop 4 = Ziel mit 11-12 ms. CGN1-VSW-015 ist dem Namensschema nach ein Virtual-Switch-Host.

## Konsequenz fuer das IHK-Projekt

- Bezugssegment fuer 00-ki.conf und die Firewall-Rich-Rules: 192.168.60.0/24
- Statische VM-IP ausserhalb des DHCP-Pools legen oder im DHCP reservieren, sonst Adresskonflikt-Risiko (DHCP arbeitet aktiv lease-basiert)
- Gegenprobe fuer T5 (Netzsicherheit) aus einem anderen Segment, z. B. 192.168.50.x, sofern erreichbar; Erreichbarkeit vor dem Test verifizieren
