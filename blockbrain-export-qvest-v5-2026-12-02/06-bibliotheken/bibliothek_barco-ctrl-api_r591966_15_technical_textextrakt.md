# Barco CTRL Network Design Guide (R591966, rev 15)

Textextrakt des Original-PDFs (OCR). Das Original-PDF ist die verbindliche Quelle; Bilder und Layout sind hier nicht enthalten. Bereitgestellt vom Autor, Stand November 2026.

--- Page 1 ---

# Barco CTRL

Network Design Guide

[Abbildung nur im Original-PDF enthalten]--- Page 2 ---

**Barco NV**
Beneluxpark 21, 8500 Kortrijk, Belgium
www.barco.com

**Manufacturer: Barco NV**
President Kennedypark 35, 8500 Kortrijk, Belgium--- Page 3 ---

# Trademarks

Brand and product names mentioned in this manual may be trademarks, registered trademarks or copyrights of their respective holders. All brand and product names mentioned in this manual serve as comments or examples and are not to be understood as advertising for the products or their manufacturers.

All other trademarks and registered trademarks are trademarks or registered trademarks of their respective holders. In this manual, ™ and ® marks are not specified.

# Copyright ©

All rights reserved. No part of this document may be copied, reproduced or translated. It shall not otherwise be recorded, transmitted or stored in a retrieval system without the prior written consent of Barco.

# Warranty

Please refer to the warranty page on the Barco website:

http://www.barco.com/en/about-barco/legal/warranty-policy--- Page 4 ---

--- Page 5 ---

# Table of contents

1 Network design ... 7

1.1 Network requirements ... 7

2 Network services ... 9

2.1 Configure your network ... 9
2.2 Check your network configuration ... 11
2.3 Example configurations ... 12

3 Further information ... 13

3.1 DNS request profile by device category ... 13
3.2 Network port list ... 14

R591966 /15 Barco CTRL

5--- Page 6 ---

6

R591966 /15 Barco CTRL--- Page 7 ---

Network design

# 1 Network design

1.1 Network requirements

7

## 1.1 Network requirements

These requirements apply to each system if more than one system is deployed within a single DNS domain.

### Network switch

- 1 Gbit switch to connect Barco CTRL devices:

- At least IGMPv2 capable, preferably IGMPv3 capable (ASM).

- Switchport configuration is recommended to be set to auto.

- Optionally, when using Barco CTRL encoders:

- PoE+ (IAW IEEE 802.3at) switch for powering NGS-D440 devices (avoids the need for a separate power connection).

The switch configuration should enable LLDP (transmit and receive) and transmit of the power-via-MDI TLV.

Please install CAT5e or better cabling and respect a maximum distance of 100m between switch and PoE+ powered encoder.

### Bonding

Barco CTRL devices are configured in active-passive fail-over NIC bonding mode (bonding mode = 1) by default. You can rely on this capability when designing your network for port redundancy.

- This is not configurable.
- Only one slave in the bond is active at a time.
- The bond's MAC address is externally visible only on one port to avoid confusing the network switch.
- A different slave becomes active only if the active slave fails.
- The active link is checked every 100ms for the SAN-050 and 200ms for the SAS-050 / SAS-500 server. If the active link status is offline, the slave interface is activated and the connection is re-established.
- A stream on the decoder will only be interrupted if the decoder buffer runs empty before the link reconnects.
- The decoder will automatically fully recover streaming and any interaction without human intervention.
- If the interruption is short, it might go unnoticed by the operator.

### Service computer

To install, configure, and maintain your Barco CTRL system, a standard PC or laptop is required which:

- is connected to the network and can reach the Barco CTRL server,
- has a supported browser installed.

Please refer to the Barco CTRL Features & Specifications document (R591954) for more details.

### Network load

NGS-D440 streams:

NGS-D440 is configured for a target bit rate of 30 Mb/s.

The encoder will target to reach this bit rate independent of the video timing that is configured and being streamed.

Static content will typically consume less bandwidth, but we recommend to plan your network for 30 Mb/s per NGS-D440 stream to avoid any quality of service impact.

NGS-D440 thumbnails:

|  Scenario | Average bandwidth  |
| --- | --- |
|  Continuous load per NGS-D440 input after device activation | 20 kb/s  |
|  Load for each source that is actively being displayed in a Barco CTRL UI | 200 kb/s  |

R591966 /15 Barco CTRL

7--- Page 8 ---

Network design

## Network uplinks

If there are more NGS-D440 encoders installed than one network switch can handle, use the following formula to estimate your required network uplinks:

• [target bandwidth] x 3 x [number of streams via uplink]

## Multicast

Barco CTRL requires multicast for the following scenarios:

• Multicast must always be available between SAN-050 decoders:

- This is required for the PTP clock for content sync on video walls.
- There is no multicast configuration required as the PTP relies on the IANA reserved address 224.0.1.129, but the network switch must not be configured to drop this multicast traffic.

• Multicast must be available to the SAN-050 decoders:

- When using Barco NGS-D440 encoders.
- When using third-party encoders or cameras that rely on multicast.

There is no need for multicast between the Barco CTRL servers and the SAN-050 decoders and/or the NGS-D440 encoders. Additionally, a SAN-050 gateway does also not require multicast connectivity to the rest of the system.

The network switches serving the subnet(s) where Barco CTRL encoders and decoders are connected must:

• have IGMP snooping enabled,
• have IGMP querier running in each subnet.

If there are no other services on your network consuming multicast addresses, there is no need to change the default Barco CTRL multicast range. The default range is large enough to support the maximum number of supported devices managed by a single Barco CTRL server.

The multicast range required for Barco CTRL to operate NGS-D440 encoders on your network is centrally configured and maintained. Any changes required to the multicast range must be done via CTRLsystem running on the Barco CTRL server.

In case there are other services in the same subnet requiring multicast, you need to use multicast ranges that do not overlap.

If there is a need to change the default range, make sure the range is still large enough. Each NGS-D440 present in a Barco CTRL system needs 5 unique multicast addresses.

To avoid the need for multicast routing when using NGS-D440 encoders, we recommend putting NGS-D440 encoders & SAN-050 decoders in the same subnet. If encoders and decoders are in different subnets, multicast routing must be configured.

The NGS-D440 multicast TTL is set to 5 by default. This is configurable from CTRLsystem. For more information, please refer to the Barco CTRL Administrator Manual (R591969).

8

R591966 /15 Barco CTRL--- Page 9 ---

Network services

## 2 Network services

2.1 Configure your network...9
2.2 Check your network configuration 11
2.3 Example configurations...12

CAUTION: If the required network services, as described in this chapter, are reachable and configured correctly, the product will operate as intended. Lack of correctly provisioning these services will result in a nonfunctional system! It is important to ensure these services are correctly provisioned before installing Barco CTRL!

### 2.1 Configure your network

CAUTION: Information for multiple Barco CTRL systems within the same domain:

- The DHCP MAC reservation and the DNS A & SRV record entries need to be repeated for each system within the domain.
- The entries for each system must be done as described in this document.
- There is no need to change any values to anything other than the recommended values for a single system.

Go through the below checklist as a prerequisite to correctly configure your network before deploying a Barco CTRL installation on your network.

In the following description we have freely chosen barcoctrl as the planned name for the Barco CTRL installation and will use example.com as placeholder for the name of the domain in which it will be installed.

CAUTION: Never use barco.internal or any other *.internal or *.local DNS domains!

While Barco does not recommend any individual DNS or DHCP solution, we have given examples for both Windows Server and DNSMASQ.

#### Server setup types

Barco CTRL can be installed with 2 different server setup types:

• Single server system: Consists of 1 Barco CTRL server.
• High availability system: Consists of 3 Barco CTRL servers.

The configuration of the network services is different depending the server setup type. The tables below provides an overview.

#### Single server system

DHCP MAC reservation

|  Server | MAC reserved IP  |
| --- | --- |
|  Barco CTRL server 1 MAC address | 192.168.0.5  |

DNS records

|  Record type | Name | Value  |
| --- | --- | --- |
|  SRV | _barcomanagement_tcp.example.com | barcoctrl.example.com  |
|  A | barcoctrl.example.com | 192.168.0.5  |

#### High availability system

DHCP MAC reservation

|  Server | MAC reserved IP  |
| --- | --- |
|  Barco CTRL server 1 MAC address | 192.168.0.5  |
|  Barco CTRL server 2 MAC address | 192.168.0.6  |
|  Barco CTRL server 3 MAC address | 192.168.0.7  |

R591966 /15 Barco CTRL

9--- Page 10 ---

Network services

DNS records

|  Record type | Name | Value  |
| --- | --- | --- |
|  SRV | _barcomanagement_tcp.example.com | barcoctrl.example.com  |
|  A | barcoctrl.example.com | 192.168.0.5  |
|  A | barcoctrl.example.com | 192.168.0.6  |
|  A | barcoctrl.example.com | 192.168.0.7  |

#### DHCP

- Configure the DHCP service to provide dynamic IP addresses for all encoders and decoders that connect to the network domain.
- Enable the following options:

- Option 3: IP address of the default gateway.
- Option 6: addresses of available DNS servers.
- Option 15: domain name (single domain name only!).
- Option 42: addresses of available NTP servers.

- Create a DHCP reservation for the server:

- MAC based fixed IP address lease for the server.
- The MAC address of the server to be used for the reservation is printed on the device.

Barco recommends running the DHCP service on a dedicated server and not on the network switch to avoid creating a single point of failure and to run the DHCP services redundant, which is a best practice for any enterprise IT network design.

When CTRL is deployed on an isolated subnet, the DHCP Option 3 should be set to an unused IP address within the IP range of this subnet.

The DHCP Option 3 (Router/Gateway) must contain a single IP address only. Configuring multiple default gateways is not supported and will cause SAS servers to fail to register on the network.

For network gateway redundancy, Barco strongly recommends using a First Hop Redundancy Protocol (FHRP) such as VRRP or HSRP at the router level. This presents a single virtual IP as the default gateway, providing seamless failover without requiring any changes to the CTRL system or DHCP configuration.

Example for Windows Server:

Set-DhcpServerv4OptionValue -OptionId 42 -Value $NTPServerIPaddress

Set-DhcpServerv4OptionValue -DnsDomain "example. com" -DnsServer $DNSServerIPaddress -Router $RouterIPaddress -Force

Add-DhcpServerv4Reservation -ScopeId $DHCPScopeID -IPAddress $SASIPAddress -ClientId $SAS_MAC_Address

#### DNS

##### A record

- A record definition (RFC1035): <domain-name> [<ttl>] [<class>] <type> <address></address></type></ttl></domain-name>

- Domain name: Fully qualified domain name for the host. This will be used in the SRV Record.
- TTL: Time to live. Class: Use the default IN.
- Type: Needs to be A for an A Record.
- Address: IP address of the host. Example of an A Record: barcoctrl.example.com. IN A 10.128.66.231
- In many installations, the DNS server is linked to the DHCP server so that a host record for every DHCP client is created automatically. The Barco CTRL server has a unique default hostname based on its MAC address. This name is not friendly for users, so we recommend creating a unique name for the site.

##### SRV record

- SRV record definition (RFC2782): Service._Proto.Name [<ttl>] Class SRV Priority Weight Port Target</ttl></dd></td>

- Service: Name of the service. Needs to be _barcomanagement.
- Proto: Name of the protocol used for the service. Needs to be _tcp.
- Name: Domain name of the network.
- TTL: Time to live.
- Class: For SRV records this needs to always be IN.
- Priority: Priority for this target host, lowest numbered priority. Use default or 1.
- Weight: A server selection mechanism. Use default or 0.
- Port: Port of the service on the target host. Needs to be 8883.
- Target: The domain name of the target host. Use the name given to the Barco CTRL server in the A record.

Example of an SRV record: _barcomanagement._tcp.example.com. IN SRV 1 0 8883 barcoctrl.example.com

Barco recommends running the DNS service on a dedicated server (this can be the same server running the DHCP service) and not on the network switch as many DNS servers on network switches do not support adding an SRV record. Only higher end switch models may be capable of supporting a DNS SRV record.

Example for Windows Server:

10

R591966 /15 Barco CTRL--- Page 11 ---

Network services

Add-DnsServerResourceRecordA -Name "barcoctrl" -ZoneName "example.com" -AllowUpdateAny -IPv4Address $SASIPAddress -TimeToLive 01:00:00 -CreatePtr

Add-DnsServerResourceRecord -Srv -Name "_barcomanagement._tcp" -ZoneName "example.com" -DomainName "barcoctrl.example.com" -Priority 0 -Weight 0 -Port 8883

# NTP

There is no need to add the NTP server addresses manually into all the encoders and the Barco CTRL server; they will get the setting via the configured DHCP option 42.

## 2.2 Check your network configuration

# DHCP

Check the DHCP settings on a Windows system:

- Using the Windows command prompt on a laptop or PC in the same subnet as the server: >ipconfig-all
- Check that all your settings are represented correctly.

# DNS

Check the DNS settings with a Windows system:

- Using the Windows command prompt on a laptop or PC in the same subnet as the server: >nslookup (calls the tool in interactive mode)

Check the A record or host record:

- barcoctrl

Check if the host record for the Barco CTRL server exists. We gave it the name barcoctrl:

- Server: barcoctrl.example.com - The responding name server identifies itself.
- Address: 10.128.224.11 - The responding name server shows its IP.
- barcoctrl.example.com internet address = 10.128.66.231 - The answer, the IP of our Barco CTRL server has been found.

Check the SRV record:

- >set type=all

Command to retrieve all kinds of records.

- > barcomanagement._tcp

Search for the service.

- Server: karyxz.example.com - The responding DNS server shows its name.
- Address: 10.128.224.11 - The responding server shows its IP.

Check the SRV service location:

- _barcomanagement._tcp.example.com SRV service location:

- priority = 1
weight \(= 0\)
- port = 8883
svr hostname = barcoctrl.example.com
- barcoctrl.example.com internet address = 10.128.66.231 - The answer looks all OK. Priority and weight can stay on defaults.

# NTP

Check the NTP settings using a Windows system:

- >w32tm /query /peers

- #Peers: 1
- Peer: karadc10.example.com
State: Active
Time Remaining: 1196.1241060s
Mode: 3 (Client)
- Stratum: 4 (secondary reference - synced by (S)NTP)
- PeerPoll Interval: 11 (2048s)
- HostPoll Interval: 11 (2048s)

# Finding the Barco CTRL system

- Configure your network.
Commission the server into the network.
- Connect your service PC to the network and make sure the server is reachable.
- Open a supported browser on your service PC.
- Type in the URL configured as A record:

- fi.barcoctrl.example.com

- Barco CTRL will load in your browser, and you will be able to start the first time setup of the system.

R591966 /15 Barco CTRL

11--- Page 12 ---

Network services

### 2.3 Example configurations

#### Windows (high availability system)

This is what the network configuration of a high availability system on Windows can look like:

[Abbildung nur im Original-PDF enthalten]

Image 2–1

12

R591966 /15 Barco CTRL--- Page 13 ---

Further information

### 3 Further information

3.1 DNS request profile by device category...13
3.2 Network port list...14

### 3.1 DNS request profile by device category

The following table summarizes expected DNS request behavior by Barco CTRL device category and operating scenario:

|  Category | SAS-050 / SAS-500 (server) | SAN-050 (gateway) | SAN-050 / OPS-110 / OPS-220 (decoder) | NGS-D440 / NGS-D320 (encoder)  |
| --- | --- | --- | --- | --- |
|  Discovery and onboarding | - SRV record request to resolve CTRL servers at rate 30 requests/min until HA cluster is formed. - Real-time update on Diagnostics OSD. | SRV record request to resolve CTRL servers at rate 30 requests/min until activated. | SRV record request to resolve CTRL servers at rate 30 requests/min until activated. | SRV record request to resolve CTRL servers at rate 30 requests/min until activated.  |
|  Idle scenario | Count of requests **Single-server system** - One to retrieve the count of SRV records. - One for each SRV record to retrieve the information. - The above 2 are sent once/30-sec.**High-availability system** - Same as above multiplied by three for the three servers in the cluster**Rationale** - Enable traffic for the onboarding server or proxy it to the master. - Figure out if it is not yet in an HA system and if the current server is the onboarding server. - The onboarding server is the only one activated or the one with the lowest IP address. - This server should serve traffic. - If it is in an HA system, all the servers need to serve (and proxy in the case of the others). | 2-requests/min (OSD checking for DNS availability) Retry rate for common-websource/RDP failing to open target | No sources on the desk. No requests. | The encoder is not streaming. No requests.  |
|  LDAP, SAML | Connection to LDAP/SAML server. Connection attempts retry every 10 sec. | No impact | No impact | No impact  |

R591966 /15 Barco CTRL

13--- Page 14 ---

Further information

|  Category | SAS-050 / SAS-500 (server) | SAN-050 (gateway) | SAN-050 / OPS-110 / OPS-220 (decoder) | NGS-D440 / NGS-D320 (encoder)  |
| --- | --- | --- | --- | --- |
|  Audit / system log dispatching | Connection to SIEM server. Connection attempts retry every 10 sec. | No impact | No impact | No impact  |
|  Reboot | Non-activated: As per discovery and onboarding. Activated: Once every reboot. | Non-activated: As per discovery and onboarding. Activated: Once every reboot. | Non-activated: As per discovery and onboarding. Activated: Once every reboot. | Non-activated: As per discovery and onboarding. Activated: Once every reboot.  |
|  During operator actions | No requests | Customer interaction dependent: Load/unload of common sources such as RDP or web to serve a single instance of player on the decoder. When web-based sources are accessed using embedded Chromium browsers, additional DNS requests will be observed. These are generated by the browser itself (e.g., DNS prefetching, Safe Browsing, connectivity checks) and are not initiated by the application. Such requests typically occur during page initialization and teardown. Requests can occasionally occur during operation. | Customer interaction dependent: Various requests to resolve FQDN names of active sources such as personal web servers, personal RDP, VNC, and camera sources. When web-based sources are accessed using embedded Chromium browsers, additional DNS requests will be observed. These are generated by the browser itself (e.g., DNS prefetching, Safe Browsing, connectivity checks) and are not initiated by the application. Such requests typically occur during page initialization and teardown. Requests can occasionally occur during operation. | No requests  |

### 3.2 Network port list

Overview of all ports, protocols, and traffic direction for all services across the various communication paths.

For routing traffic across subnets, the required ports must be open for Barco CTRL to operate correctly.

Communication between server and PC

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  80 | TCP / HTTP | IN | Redirect to HTTP | Web browsers connecting to http:// will be automatically redirected to https://  |
|  443 | TCP / HTTP | IN | Barco CTRL webservices | Typical port for web applications. Your particular web application might be hosted on a different port. If that's the case, make sure that those port(s) are reachable as well.  |

14

R591966 /15 Barco CTRL--- Page 15 ---

Further information

# Communication between devices (encoders, decoders), server and network services

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  67 | UDP / DHCP | OUT | Dynamic Host Configuration Protocol | Enables devices to receive an IP address  |
|  53 | UDP / DNS | OUT | Domain Name System | Enables devices to resolve IP addresses  |
|  123 | UDP / NTP | OUT | Network Time Protocol | Enables devices to receive time  |

# Communication between servers of a high availability system

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  53 | UDP / DNS | IN | Domain Name System | Enables devices to resolve IP addresses  |
|  443 | TCP / HTTPS | IN | Webserver | Web server proxy  |
|  51820 | UDP | IN / OUT | Wireguard VPN | Secure communication between servers  |
|  8883 | TCP / MQTTS | IN | Message bus | Enables device discovery & configuration  |

# Communication between devices (encoders, decoders) and server

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  53 | UDP & TCP / DNS | OUT | Domain Name System | Enables devices to resolve IP addresses  |
|  8443 | TCP / HTTPS | OUT | Support file, upgrade service, thumbnails, etc. | Internal services for central management. Communication between devices and the server.  |
|  8883 | TCP / MQTTS | OUT | Discovery & configuration | Enables device discovery & configuration  |
|  7001 | TCP / HTTPS | OUT | Wall / desk notification channel | Wall / desk real-time commands and events  |
|  24224 | TCP | OUT | Telemetry data | Live logging and diagnostics of the devices  |

# Communication between decoders and server

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  443 | TCP / HTTPS | OUT | Login | Allows operator to login to CTRLdesk.  |

# Communication between decoders

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  8081 | TCP | IN | HID input manager | Distributes keyboard, mouse, and touchscreen events between SAN-050 decoders of the same desk  |
|  5893 | TCP / HTTPS | IN | Message bus | Communication between devices of the same desk / wall.  |
|  322 | TCP / RTSPS | IN | Real Time Streaming Protocol | Enables to setup connections and do  |

R591966 /15 Barco CTRL

15--- Page 16 ---

Further information

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|   |  |  |  | session management for audio between decoders.  |
|  5004 | UDP / RDP | OUT | Real Time Transport Protocol | Audio streaming between decoders.  |
|  5005 | UDP / RTCP | IN / OUT | Real Time Control Protocol | Audio network stream metrics, control and feedback.  |

# Communication between encoders & decoders

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  322 | TCP / RTSPS | IN | Real Time Streaming Protocol | Enables to setup connections and do session management for NGS-D440 encoders  |
|  5004 | UDP / RTP (multicast) | OUT | Real Time Transport Protocol | Video / audio streaming from NGS-D440 encoders  |
|  5005 | UDP / RTCP | IN / OUT | Real Time Control Protocol | Network stream metrics, control, and feedback  |
|  5900 | TCP / VNC | IN | Virtual Network Computing | Keyboard / mouse interactivity on NGS-D440 encoders  |

# Communication between gateways & decoders for common web sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  32768 - 60999 | UDP | IN / OUT | WebRTC | Video streaming and interactivity for common web sources.  |

# Communication between gateways & decoders for RDP (Remote Desktop Protocol) sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  2048 - 3072 | TCP | OUT | Remote Desktop Protocol | RDP multi-session streams from gateway to decoder.  |

# Communication between gateways & browser running CTRLwall

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  32768 - 60999 | UDP | IN / OUT | WebRTC | Video streaming and interactivity for common web sources.  |

# Communication between decoders and camera sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  554 (typical) | TCP / RTSP | OUT | Real Time Streaming Protocol | Enables to setup connections and do session management for the camera. This is only a typical port. Consult the camera's documentation for correct port info!  |

16

R591966 /15 Barco CTRL--- Page 17 ---

Further information

# Communication between decoders and web sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  443 (typical) | HTTPS | OUT | Web server | Access web content. This is only a typical port. Actual port info depends on your network setup!  |

# Communication between gateways and RDP (Remote Desktop Protocol) sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  3389 (typical) | RDP | OUT | RDP Host | Access RDP sessions. This is only a typical port. Actual port info depends on your RDP setup!  |

# Communication between decoders and VNC (Virtual Network Computing) sources

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  5900 (typical) | VNC | OUT | VNC Host | Access VNC servers. This is only a typical port. Actual port info depends on your VNC setup!  |

# Communication between server and idP (identity Provider)

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  636 | LDAPS | OUT | Active Directory | To connect to an external LDAP identity provider  |
|  3269 | LDAPS | OUT | Active Directory | To connect to an external LDAP identity provider  |
|  389 | LDAP | OUT | Active Directory | To connect to an external LDAP identity provider  |
|  3268 | LDAP | OUT | Active Directory | To connect to an external LDAP identity provider  |

# Communication between server and syslog /SIEM

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  514 | TCP / Syslog | OUT | Log streaming (audit & system) | To connect to an external Syslog or SIEM server.  |

# Communication between devices and SNMP broker

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  161 | UDP/ Syslog | OUT | SNMP | To connect to an external SNMP broker.  |

R591966 /15 Barco CTRL

17--- Page 18 ---

Further information

# Network Diagnostics: Testing reachability of Barco CTRL appliances

|  Port | Protocols | Direction | Service | Function  |
| --- | --- | --- | --- | --- |
|  N/A | ICMP | IN / OUT | Ping | Used to test the reachability of a host on an IP network and for hosts to respond with an echo.  |

18

R591966 /15 Barco CTRL--- Page 19 ---

--- Page 20 ---

R591966 /15 | 2026-09-30

www.barco.com