# Barco CTRL Release Notes 1.17.0 (R591983, rev 26)

Textextrakt des Original-PDFs (OCR). Das Original-PDF ist die verbindliche Quelle; Bilder und Layout sind hier nicht enthalten. Bereitgestellt vom Autor, Stand November 2026.

--- Page 1 ---

# Barco CTRL

# Release Notes

Release 1.17.0

# HDMI™

The terms HDMI, HDMI High-Definition Multimedia Interface, HDMI trade dress and the HDMI Logos are trademarks or registered trademarks of HDMI Licensing Administrator, Inc.

All other trademarks and registered trademarks are trademarks or registered trademarks of their respective holders. In this manual, ™ and ® marks are not specified.

# About

This document concerns the release note history of the Barco CTRL product line.

The Barco CTRL product is a distributed network system, consisting of a number of appliances, acting together as a whole. The system has a single software image and version. The system image includes the software for all the appliances. The Barco CTRL system indicates whether the correct version is running on each appliance.

A user of Barco CTRL only needs to be aware of the system version.

# Release overview

Release date

01 October 2026

Supported hardware

|  Appliance | Models  |
| --- | --- |
|  Server | SAS-050 & SAS-500  |
|  Decoder | SAN-050, OPS-110, OPS-210, OPS-220  |
|  Gateway | SAN-050  |
|  Encoder | NGS-D440 & NGS-D320  |

RS91983 /26 | 2026-10-02

BARCO--- Page 2 ---

## Supported upgrade paths

|  Current Barco CTRL version | Upgrade to 1.17.0 | Notes  |
| --- | --- | --- |
|  Barco CTRL 1.8.0 to Barco CTRL 1.10.1 | Direct upgrade supported. Recommended upgrade sequence to Barco CTRL 1.17.0: 1. Servers 2. Gateways 3. Decoders 4. Encoders | Encoder sources will stop functioning until decoders are upgraded. RDP audio will stop functioning until gateways are upgraded.  |
|  Barco CTRL 1.11.0 to Barco CTRL 1.14.0 |  | RDP audio will stop functioning until gateways are upgraded.  |
|  Barco CTRL 1.14.2 or above | Direct upgrade supported (See notes for details). However, If upgrading from Barco CTRL 1.14.2, upgrading via **USB stick is recommended**. Recommended upgrade sequence to Barco CTRL 1.17.0: 1. Servers 2. Gateways 3. Decoders 4. Encoders **HA upgrade procedure** (if using USB): - **Sequential upgrades are required** - upgrading multiple HA servers in parallel is **not supported**. - After upgrading each server: 1. Verify that the cluster has returned to a **healthy state**. 2. Proceed with upgrading the next server. | **UI behavior during upgrade from Barco CTRL 1.14.2** When upgrading from version **1.14.2** using **CTRLsystem**, the interface may incorrectly display the message: *“Upgrade failed”* along with an option to retry. **Important** - This message can be misleading - the upgrade process may still be running successfully in the background. - To avoid confusion or potential issues, upgrading via **USB stick is recommended**. If upgrading through CTRLsystem - Do **not** interrupt the process when this message appears. - Allow the system up to **25 minutes** to complete the upgrade and reboot. RDP audio will stop functioning until gateways are upgraded.  |

For high availability systems:

- Running Barco CTRL version 1.8.0 or above: Further upgrades of a healthy system can be performed directly from within CTRLsystem by uploading the upgrade file.

The system will check for a **valid software coverage license** before allowing upgrades.

## New features

CTRLsystem enhancements

### Extreme Fabric integration support

Barco CTRL now supports integration with **Extreme Fabric**. This integration enables multi-site Barco CTRL deployments by extending network connectivity across geographically dispersed locations through an Extreme Networks Fabric infrastructure.

This allows CTRL devices to be automatically placed onto the correct network VLAN without manual per-port switch configuration, and supports multi-site deployments where sources at one location can be streamed to displays at another over WAN via an Extreme Fabric backbone.

- 2 ---- Page 3 ---

CTRLsystem enhancements

⚠ Customer responsibility: The Extreme Fabric passkey is owned and managed by the customer or their network partner. Barco does not generate or distribute this passkey. Customers must obtain the passkey from their Extreme Fabric administrator and enter it into CTRLsystem. CTRLsystem provides a secure input field for this purpose and validates that the entry is a correctly formatted 64-character hexadecimal string. Customers are fully responsible for ensuring the passkey entered into CTRLsystem matches the one configured on their Extreme Fabric infrastructure. An incorrect or mismatched passkey will result in CTRL devices being denied network access by the Extreme switch.

ℹ License requirement: Extreme Fabric Attach functionality requires a valid Extreme Fabric Attach license. The Fabric Attach configuration options in CTRLsystem are only visible and accessible when a qualifying license is active on the system.

# Configurable MTU for encoders

Administrators can now configure the MTU (Maximum Transmission Unit) of encoders as a system-wide setting in CTRL. This enables reliable streaming over WAN links with restricted MTU sizes.

- Configurable MTU range: 1100–1500 bytes (default: 1500)
- Lowering the MTU also reduces the RTP payload size of audio and video streams, preventing packet fragmentation and drops by intermediate firewalls.
- Changing the MTU will cause a brief loss of ethernet connectivity (approximately 10–30 seconds) while the setting is applied.

# CTRLwall & CTRLdesk enhancements

# Visual audio indicator for sources

Operators can now enable an audio-based border indicator on sources displayed on CTRLdesk or CTRLwall. When audio activity is detected on a displayed source, a visual border automatically highlights it, providing immediate awareness of active audio channels in the control room.

Key capabilities:

- Per-instance control: The audio border can be enabled or disabled per source instance on CTRLwall and CTRLdesk.
- If audio is muted but the border indicator is enabled, the border will still display based on the audio configuration state.
- Supported source types: All source types with audio capability are supported (encoders, RDP, web personal sources).
- Pulsating alarm handling: Built-in 5-second tolerance prevents the border from flickering for intermittent or pulsating alarm signals.
- API access: The audio border can also be controlled via the externally available CTRL API.

ℹ Important operational limitations & configuration requirements:

- Source-level volume setting: Source-level volume must be configured to 100% to ensure reliable audio threshold detection.
- Operator-level volume threshold: Reliable audio border detection is not guaranteed when operator volume is set below approximately 5% (volume levels between 1% and 5% remain selectable, but may not trigger visual border activation depending on source signal gain).

# CTRLdesk enhancements

# Keyboard Shortcuts for layout recall

CTRLdesk operators can now load layouts instantly using keyboard shortcuts. Up to 12 layouts can be mapped to predefined shortcut keys (F1 - F12), allowing operators to switch between pre-configured views without navigating through the console menu.

Key highlights:

- Per-user configuration: Shortcut mappings are specific to per user and assigned to a layout.
- Instant layout switching: Pressing the assigned shortcut immediately loads the mapped layout, when not interacting with a source. If interacting with a source, operator need to launch CTRLdesk console using the shortcut (like Ctrl + Ctrl) followed by the layout shortcut.

- 3 ---- Page 4 ---

# CTRLdesk enhancements

- Locked-layout aware: Shortcuts respect existing locked-layout rules; fully locked desks prevent layout changes via shortcuts.

This feature streamlines multi-source interaction in control rooms by eliminating the need to manually open the console, reducing keystrokes and enabling faster response to operational events.

# Touchscreen interaction for encoder and personal web sources

CTRLdesk now supports touch interaction with encoder sources (NGS-D440 and NGS-D320) and personal web sources.

This enables operators to interact more intuitively with their sources, providing a more natural and efficient way to control applications and content directly on their touch-enabled desks.

# API enhancements

# Source configuration via Barco CTRL Configure API

Barco CTRL now exposes configure APIs that allow customers to programmatically create and configure sources. This enables scripting and automation, especially useful for large-scale deployments and migration scenarios.

This release supports creation and configuration via the Barco CTRL Configure API of the web sources (personal and common).

# Shared composition support via API

Barco CTRL now supports viewing shared compositions, created via the API, to be visible to all wall operators. Shared compositions are read-only for non-owners; they can be moved and resized within a layout but not edited.

This feature is available only via API.

# API-driven source border highlighting

Barco CTRL now supports configurable visual borders on displayed sources via the Operate API. External integrations can programmatically highlight any source shown on a videowall or operator desk by applying a border with customizable style, color and blinking rate.

Key capabilities:

- Apply a border to any source type displayed on a wall or desk via API
- Configure border color (any hex value), blinking rate and border style (static or blinking)
- Per-instance control: The border can be enabled or disabled per source instance on CTRLwall and CTRLdesk
This feature is available only via API.

# Further changes

- Support for Mobotix Mx6/Mx7 series camera templates (H264 & MJPEG) with RTSP multicast and unicast profiles.
- Various fixes and improvements.

For details about these features, please refer to the Barco CTRL User (R591968) and Administrator (R591969) manuals.

For an overview of all features in this release, refer to detailed Barco CTRL Features & Specifications overview (R591954).

- 4 ---- Page 5 ---

# Known issues

|  CTRLsystem issues | KB-article  |
| --- | --- |
|  Sometimes, after deleting all published common web sources in CTRLwall or closing them in CTRLdesk, some sessions remain active and there is no way to clear gateway capacity. | KB15829  |
|  During a high availability onboarding, 'Server redundancy unavailable' banner may be visible for a brief period while the system is internally creating and configuring the high availability system. | KB15404  |
|  Sometimes, the devices are not visible in the diagnostics UI. | KB15349  |
|  If the configured external user management does not work, the Permissions page will also not work. | KB15288  |
|  Degraded Server redundancy may need to be checked manually. | KB15292  |
|  CTRLwall & CTRLdesk issues | KB-article  |
|  Audio is not reliably started when an RDP source is published on wall or desk. | KB16215  |
|  Audio borders are not reliably displayed when using multi head encoder sources. | KB16211  |
|  Ghost HDMI port on multi device wall blocks wall creation. | KB15976  |
|  Editing desks with unsupported timings breaks desk layout. | KB15977  |
|  Right-clicking on a common-web source causes the context menu to incorrectly expand to full screen. | KB15980  |
|  If NTP sync is not available, encoder sources may not render on walls or desks. | KB15390  |
|  CTRLwall issues | KB-article  |
|  In CTRLwall, when interacting with common web sources, the Shift key does not work if Caps lock is enabled. | KB15195  |
|  Sometimes, after an upgrade, chromium fails to download, which leads to failure of common web source rendering on walls. | KB15415  |
|  Some special keys might not work when interacting with a common web source in CTRLwall. | KB12537  |
|  After an upgrade to 1.8.0, the source list in CTRLwall might be empty. | KB15285  |
|  CTRLdesk issues | KB-article  |
|  Input delay, duplicated and/or missing characters when typing on touch screen. | KB15840  |
|  On-screen (logout) layout should not be restored on a backup-restore operation. | KB15271  |
|  Mouse pointer missing on encoder sources, after keyboard/mouse connection reset. | KB15263  |
|  OpSpace migration issues | KB-article  |
|  CTRLdesk does not work reliably when more than 2x FHD or 1x 4K displays are connected to OPS-110/210/220 decoders. | KB15833  |
|  Sometimes displays get stuck on a black screen while creating a desk using OPS-110/210/220 decoders. | KB15831  |
|  Sometimes, a black screen instead of the login window appears when clicking on the sign-in button in CTRLdesk (on desks with OPS-110/210/220 devices). | KB15771  |
|  Lines/tearing on secondary head NGS-D320 source. | KB15604  |
|  V2D source quality issues on multi monitor SAN devices (Macroblocks). | KB15614  |
|  CTRLdesk made from OPS devices only has audio on the master. | KB15625  |

- 5 ---- Page 6 ---

For more information and troubleshooting tips, please refer to the *Barco knowledge base*.

- 6 -