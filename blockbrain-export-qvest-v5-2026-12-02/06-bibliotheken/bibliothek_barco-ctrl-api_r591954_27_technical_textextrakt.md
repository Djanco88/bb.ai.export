# Barco CTRL Features & Specifications (R591954, rev 27)

Textextrakt des Original-PDFs (OCR). Das Original-PDF ist die verbindliche Quelle; Bilder und Layout sind hier nicht enthalten. Bereitgestellt vom Autor, Stand November 2026.

--- Page 1 ---

# Barco CTRL

Features & Specifications

[Abbildung nur im Original-PDF enthalten]--- Page 2 ---

## **Product revision**

Software Revision: 1.17.0 and beyond

**Barco NV**

Beneluxpark 21, 8500 Kortrijk, Belgium
www.barco.com

**Manufacturer: Barco NV**

President Kennedypark 35, 8500 Kortrijk, Belgium--- Page 3 ---

# Trademarks

Brand and product names mentioned in this manual may be trademarks, registered trademarks or copyrights of their respective holders. All brand and product names mentioned in this manual serve as comments or examples and are not to be understood as advertising for the products or their manufacturers.

# HDMI™

The terms HDMI, HDMI High-Definition Multimedia Interface, HDMI trade dress and the HDMI Logos are trademarks or registered trademarks of HDMI Licensing Administrator, Inc.

# DisplayPort™

DisplayPort™, the DisplayPort™ logo and DisplayPortHDR™ logo are trademarks owned by the Video Electronics Standards Association (VESA®) in the United States and other countries.

All other trademarks and registered trademarks are trademarks or registered trademarks of their respective holders. In this manual, ™ and ® marks are not specified.

# Copyright ©

All rights reserved. No part of this document may be copied, reproduced or translated. It shall not otherwise be recorded, transmitted or stored in a retrieval system without the prior written consent of Barco.

# Warranty

Please refer to the warranty page on the Barco website:

http://www.barco.com/en/about-barco/legal/warranty-policy--- Page 4 ---

--- Page 5 ---

# Table of contents

1 Introduction ... 7

1.1 About ... 7
1.2 Document version history ... 7

2 Features ... 9

2.1 Administrator ... 9
2.2 Operator ... 14
2.3 Barco CTRL APIs ... 16

3 Specifications ... 17

3.1 Hardware specifications ... 17
3.2 Appliance specifications ... 17
3.3 Network specifications ... 26
3.4 System specifications ... 27

4 Future features & specifications ... 37

4.1 Future features ... 37

R591954 /27 Barco CTRL

5--- Page 6 ---

6

R591954 /27 Barco CTRL--- Page 7 ---

Introduction

# 1 Introduction

1.1 About...7
1.2 Document version history...7

## 1.1 About

This document outlines the features and specifications for the latest version of the Barco CTRL product line.

## 1.2 Document version history

|  Document revision | Date | Barco CTRL version | Description  |
| --- | --- | --- | --- |
|  15 | 2025-04-17 | 1.8.0 | Release of Barco CTRL 1.8.0  |
|  16 | 2025-06-25 | 1.9.0 | Release of Barco CTRL 1.9.0  |
|  17 | 2025-07-29 | 1.10.0 | Release of Barco CTRL 1.10.0  |
|  18 | 2025-08-29 | 1.10.1 | Release of Barco CTRL 1.10.1  |
|  19 | 2025-11-03 | 1.11.0 | Release of Barco CTRL 1.11.0  |
|  20 | 2025-11-28 | 1.11.0 | Minor changes  |
|  21 | 2025-12-18 | 1.12.0 | Release of Barco CTRL 1.12.0  |
|  22 | 2026-01-30 | 1.13.0 | Release of Barco CTRL 1.13.0  |
|  23 | 2026-04-14 | 1.14.0 | Release of Barco CTRL 1.14.0  |
|  24 | 2026-07-10 | 1.15.0 | Release of Barco CTRL 1.15.0  |
|  25 | 2026-08-04 | 1.16.0 | Release of Barco CTRL 1.16.0  |
|  26 | 2026-08-11 | 1.16.0 | Minor changes  |
|  27 | 2026-09-29 | 1.17.0 | Release of Barco CTRL 1.17.0  |

R591954 /27 Barco CTRL

7--- Page 8 ---

Introduction

8

R591954 /27 Barco CTRL--- Page 9 ---

Features

## 2 Features

2.1 Administrator...9
2.2 Operator...14
2.3 Barco CTRL APIs...16

### 2.1 Administrator

The overview below lists all features available in the product to install, configure, maintain, service, and troubleshoot a Barco CTRL setup. These features are typically accessible via the CTRLsystem application through a user account with the admin role.

|  Category | Feature  |
| --- | --- |
|  **Setup & configuration**  |   |
|  System access | Via a web browser using the configured DNS hostname.  |
|   |  Default local admin credentials must be changed before the system can be setup.  |
|   |  System automatically logs out the user after a period of inactivity.  |
|  Network configuration | Network onboarding checklist with QR codes to KB articles for troubleshooting.  |
|   |  Barco CTRL supports integration with **Extreme Fabric**. This integration enables multi-site Barco CTRL deployments by extending network connectivity across geographically dispersed locations through an Extreme Networks Fabric infrastructure. This requires a valid Extreme Fabric Attach license in Barco CTRL. ⚠ **Customer responsibility:***The Extreme Fabric passkey is***owned and managed by the customer or their network partner**. *Barco does not generate or distribute this passkey. Customers must obtain the passkey from their Extreme Fabric administrator and enter it into CTRLsystem. CTRLsystem provides a secure input field for this purpose and validates that the entry is a correctly formatted 64-character hexadecimal string. Customers are fully responsible for ensuring the passkey entered into CTRLsystem matches the one configured on their Extreme Fabric infrastructure. An incorrect or mismatched passkey will result in CTRL devices being denied network access by the Extreme switch.*  |
|  Server availability | High availability systems with 3 CTRL servers providing server redundancy.  |
|   |  SAS-500 server appliance support enabling large-scale deployments with increased device capacity  |
|  Notifications | Notifications shown when actions are to be taken: new device discovered, device/wall/desk needs update.  |
|  Date & Time | Set/edit system time & date.  |
|  Language | Set the interface language from a list of available languages.  |
|  Registration & Licensing | Register the system, install licenses, refresh licenses and get an overview of actively installed and in use licenses.  |
|   |  View list of purchased licenses and standard term support validity.  |
|   |  The Maintain API has been extended to accommodate compliance reporting. This feature is part of the license *OCS_LIC.CTRL.COMPLIANCE.REP*  |
|   |  Milestone XProtect plugin/integration license status is visible in the CTRLsystem license overview page.  |
|   |  System identification file content is generated by the backend to prevent tampering with registration data before sending it to the Barco activation service.  |
|  User management | Retrieve user accounts from a remote identity provider (remote users).  |
|   |  Create in-product user accounts (local users).  |
|   |  Assign the admin / operator roles to a user or user group.  |
|   |  Search, create, edit, and delete users and groups; multi-select bulk actions (assign roles, lock/unlock, delete for local users).  |
|   |  Assign roles and permissions at user or group level; inherited roles are shown in user details.  |

Assign roles and permissions at user or group level; inherited roles are shown in user details.

R591954 /27 Barco CTRL

9--- Page 10 ---

Features

|  Category | Feature  |
| --- | --- |
|   | Password policy enforcement for local users (create/reset).  |
|   | Account controls: lock/unlock users, reset local passwords, and safeguards to prevent administrative self-lockout.  |
|   | Identity attributes of remote users are read-only while roles/permissions remain editable.  |
|   | Barco CTRL supports authentication using a remote Identity Provider (IdP) based on the SAML 2.0 protocol. • Remote IdP authentication coexists with existing authentication methods, including local users and LDAP/Active Directory authentication. • A valid public certificate (RSA 2048) must be provided as part of the SAML IdP configuration. • User attributes provided by the IdP can be used for authorization in Barco CTRL. • Administrator can authenticate to CTRLsystem using enterprise credentials via a configured remote IdP. • Barco CTRL supports the configuration of up to four (4) remote SAML Identity Providers simultaneously. ⚠ If the username mapper is incorrectly configured during SAML setup and points to an attribute that does not exist in the SAML response, the system will automatically use the IdP ID as the username. Updating the username mapping in the SAML configuration alone will not update the existing username, as the username mapping is only applied during the user's first login. To correct the username, administrators must remove the user from the CTRL Admin UI. The username will then be updated according to the new mapping the next time the user logs in.  |
|  Role permissions | Users are only authorized to access the applications which their role(s) grant permission for: eg. admin can access CTRLsystem, operator can access CTRLwall or CTRLdesk.  |
|  Source permissions | Create permissions for users or user groups with the operator role by selecting: • VIEW or INTERACT action • source attributes • workplace attributes Have an overview of all permissions. Delete or edit permissions.  |
|  Multicast | Default global multicast range (required for encoders), which can be edited. Default global multicast TTL (required for encoders), which can be edited.  |
|  Device management | Devices are auto-discovered via DNS based service discovery and can be activated to add them as trusted devices to the system. Device overview: model name, IP address, MAC address, article number, serial number. Device software updates for all devices, including auto-upgrade device upon activation. Device actions: reboot, factory reset, identify. Device status reporting: online, offline, disabled, cable disconnected, needs upgrade, error status. Factory reset a device via the device feature button or via CTRLsystem, removing the device from the system. Support for OpSpace legacy hardware devices (OPS-110, OPS-210, OPS-220, NGS-D320). They can be discovered, activated, and managed in CTRLsystem after a manual installation / upgrade (including device software updates and factory reset). ℹ For detailed migration procedures, prerequisites, and step-by-step instructions, please refer to the From OpSpace to Barco CTRL Migration Guide (R5919691). Device security control can be disabled in CTRLsystem to allow activation of devices without factory-installed Barco certificates. The NGS-D440 encoder will not go into standby mode once it has been activated. Device monitoring (decoders & servers): External device health monitoring is available via SNMPv3.  |
|  Certificates | Establish secure browser connection to the system by installing/managing a public/private certificate signed by a trusted CA. In addition to installing public/private certificates signed by a trusted CA, CTRLsystem supports generating self-signed certificates directly from the interface.  |

10

R591954 /27 Barco CTRL--- Page 11 ---

Features

| Category | Feature |
| --- | --- |
|  | Install/manage a user certificate to have a secure connection to an external service (eg. IdP, VNC, web sources). |
| Install/manage a valid public certificate (RSA 2048) to configure an external IdP via SAML 2.0 in Barco CTRL. |
| Sources | Create & manage encoder, web, camera or desktop (RDP or VNC) sources. |
| Edit, rename, delete, search & filter sources. |
| Organize sources by assigning attributes. |
| Manage source attributes by adding custom attribute categories, build attribute trees, edit or remove attributes. |
| Configure interactive encoder, RDP, VNC or common web sources as exclusive or exclusive allowing observers. |
| Listen to and mute individual web sources, with audio enabled by default. |
| Configure source cropping for common sources (encoder, web, camera, RDP, VNC (interaction on cropped VNC source not supported)) by specifying pixel values to remove from the top, bottom, left, and right. |
| Encoder sources | Create a singlehead source by assigning a single video input of an encoder device: • 2 video inputs from one encoder can be used to create two different singlehead sources |
| Create a multihead source by assigning multiple video inputs from different encoders. • 2 video inputs from one encoder can be used in the same multihead source • 2 video inputs from one encoder cannot be used in two different multihead sources or a combination of multi- / singlehead sources |
| Find the right encoder by pressing the device identify button or by searching its serial number. |
| Designate a device for audio and interaction (only one interactivity channel per single- / multihead) for an NGS-D440 encoder: • only one device can be designated for audio and interaction in a multihead source and it has to be the same device for both audio and interaction |
| Change the video resolution & framerate of the encoded source and see the the actual negotiated resolution & framerate. |
| See the active applied looped through timing and get feedback on the OSD of the HDMI output if loop-through is not supported. |
| Disable encoder encryption for use in Transform N. |
| Configure multihead encoder sources with different stream orientations. |
| Configure and interact with remote encoder sources using relative mouse coordinates. |
| Create and configure custom resolutions for encoder devices (NGS-D320 & NGS-D440). |
| Personal web sources | Create and manage personal web sources with a personal profile for viewing and interacting with from the CTRLdesk application. |

Personal web sources can be configured with UC&C capabilities, enabling the use of web-based UC&C applications.

- UC&C-enabled personal web sources require access to a camera, microphone, and audio output (speakers or headset) connected to the master SAN-050 of a desk.
- UC&C sessions are supported only when the personal web source is running on the master SAN-050 of a desk.

### UC&C join flow and account requirements

Joining UC&C sessions using meeting links, meeting IDs, or passcodes depends on the join flow and policies enforced by the UC&C provider. Some UC&C applications require users to authenticate or provide a recognized user identity before being allowed to join a meeting, especially when used in enterprise environments. In such cases, attempts to join a session without authentication or without providing a valid identity may be blocked or may not progress beyond the join screen. Other UC&C applications may allow guest access or anonymous participation depending on their configuration. As a result, the behavior of UC&C sessions may vary across different UC&C providers and deployments. In addition, enterprise IT security policies may restrict or block the use of UC&C accounts on devices that are not recognized or trusted by the organization. These policies can

R591954 /27 Barco CTRL

11--- Page 12 ---

Features

|  Category | Feature  |
| --- | --- |
|   | impact authentication, meeting access, and the availability of UC&C features. To ensure correct operation of UC&C functionality, it is recommended to verify that the intended UC&C accounts and devices are permitted by the organization's IT security policies and compatible with the UC&C provider's access model. **1 UC&C behavior and constraints** - UC&C-enabled personal web sources run within a sandboxed environment. To ensure system security and predictability, certain interactions are restricted. Local file uploads and downloads, including chat file sharing, are not supported. Opening external links, launching new browser windows, and exporting data or profiles to the local system are also blocked. These restrictions also prevent adding custom backgrounds or opening new browser windows. - The Audio Out setting in the UC&C configuration applies only to UC&C audio, not to system audio. When USB is selected in the UC&C application, UC&C audio is routed through USB while system audio continues through Line Out. When Line Out is selected, both UC&C audio and system audio are routed through Line Out. USB audio devices (speaker, microphone, headset) are supported for UC&C sessions only; system audio is not routed through USB. - The configured UC&C web link must correspond to the final URL resolved by the UC&C provider. If the UC&C web application applies a redirection when accessed, the final redirected URL must be used; otherwise, the application may not function correctly. **2 UC&C compatibility** - UC&C capabilities have been validated with common web-based applications, including Microsoft Teams (web version), Zoom, Google Meet, Cisco Webex, and Jitsi Meet. Other applications may work but are not guaranteed. - A list of USB peripherals validated for use with the UC&C feature is available in Knowledge Base article 16098.  |
|  Common web sources | Create and manage common web sources with a generic profile for viewing on the video wall or interact with from CTRLdesk or CTRLwall. Set performance levels (LOW, MEDIUM, HIGH) for common web sources. - Low: Maximizes the number of sources per gateway; up to 5 frames per second; low memory and processing power. - Medium: Balances the number of sources and performance; up to 15 frames per second; a moderate amount of memory and processing power. - High: Minimizes the number of sources per gateway to prioritize performance; up to 30 frames per second; high memory and processing power. Common web sources are limited to 1920×1080 (FHD) resolution. 4K and higher resolutions are scaled down to FHD. Set inactivity timeout for common web sources. The default inactivity timeout is set to 2 hours.  |
|  Camera sources | Create and manage camera sources using a template (brand, model, IP, port, protocol, profile & channel) or by entering the camera url. Enter username & password to setup authentication for a camera source.  |
|  Common RDP desktop sources | Create and manage RDP desktop sources via hostname or IP address (and optionally port) and set a common user/pass for authentication. Set the resolution of the virtual desktop source. Interactive session behavior: Barco CTRL does not support multiple concurrent interactive RDP sessions for the same user credentials on the same terminal server, even if the Windows Group Policy "*Restrict Remote Desktop Services users to a single Remote Desktop Services session*" is disabled. Network Level Authentication (NLA) Requirement: NLA is prioritized for RDP connections and checked first before switching to another supported security protocol. Before Barco CTRL version 1.7.0, NLA was required for RDP connections.  |
|  Personal RDP desktop sources | Create and manage personal RDP sources for individual operators; GPO single-session restriction and NLA requirements apply identically to common RDP sources.  |
|  VNC sources | Create and manage VNC sources via hostname or IP address.  |
|  Walls / desks / gateways | Create and manage walls, desks and gateways using the same SAN-050 decoder. OPS devices (OPS-110, OPS-210, OPS-220) can only be configured as desks (not as walls or gateways). Edit, rename (wall/desk only), delete, reboot, reset, search & filter walls, desks & gateways.  |

12

R591954 /27 Barco CTRL--- Page 13 ---

Features

|  Category | Feature  |
| --- | --- |
|   | Reboot a wall/desk (all devices that are part of the wall/desk will reboot).  |
|  Walls / desks | Configure audio output for wall or desk: Set the master decoder device where keyboard, mouse or audio is connected to.  |
|   |  Organize workplaces by assigning attributes.  |
|   |  Manage workplace attributes (walls and desks) by adding custom attribute categories, build attribute trees, edit or remove attributes.  |
|   |  Configure choice of audio output for a wall or desk, Line-OUT or HDMI-OUT (if embedded HDMI audio is available for displays connected to the HDMI ports).  |
|   |  System admins can force video output for walls and desks when HDMI hotplug signals are unreliable (e.g. long cabling, fiber extenders, AV over fiber chains. etc.). ⚠ The default CTRL behavior continues to be fully HDMI-standard-compliant.  |
|  Walls | Encoder sources and camera sources are by default content synced, all decoders that play back part of this kind of source decode the same frame at the same time.  |
|   |  Set the orientation of the wall: landscape or portrait.  |
|   |  Create LED walls: Choose between LED or LCD / RPC during wall creation.  |
|   |  Create a loop-through LCD / RPC wall: Multiple Barco displays connected with each other, creating different geometries, can be mapped via a single HDMI output.  |
|   |  Walls can be created only with output timings that are supported by the underlying decoders.  |
|  Desks | Define the resolution of the desk display from a predefined list.  |
|   |  Set the orientation of for each monitor of a desk: landscape or portrait.  |
|   |  Activate the Lock Layout mode for CTRLdesk at system level.  |
|   |  Configure desks with up to 12 monitors. Each monitor can have up to 4K resolution.  |
|   |  While creating or editing a desk, administrators can choose to suppress the CTRLdesk UI.  |
|   |  Configurable shortcut key to open the CTRLdesk console. Enabled by default with CTRL as the default shortcut key.  |
|   |  Desks can be created only with output timings that are supported by the underlying decoders.  |
|   |  Desks can be configured to 'Stay signed in'. This keeps the session active until a manual logout is performed.  |
|  **Service**  |   |
|  Upgrade | See the currently installed version.  |
|   |  Upload a new image to upgrade the system. ⚠ Generally versions can be skipped in Barco CTRL. For detailed upgrade path information, always refer to the latest Release Notes (R591983).  |
|   |  If the new image contains a new UEFI (BIOS) upgrade (version or settings), the UEFI of the device will be upgraded automatically.  |
|  Diagnose | Diagnostics page shows system wide status and live logging to enable troubleshooting.  |
|   |  Diagnostics page shows the status of Primary, Secondary and Arbiter servers for High Availability (HA) systems to enable troubleshooting.  |
|   |  Download support file of the full system (server & all devices), or of the server only.  |
|   |  Download the support file of a single device.  |
|   |  Download support files of all devices in a wall or desk.  |
|   |  For High availability (HA) systems: If the DNS contains 3 entries but not all 3 servers are detected over the network, the "Incomplete server cluster" message with troubleshooting options is shown to the user when accessing servers for the 1st time or after a factory reset.  |
|   |  For High availability (HA) systems: If 2 out of 3 servers are unavailable, the "Multiple servers offline" message is displayed to the user with troubleshooting options.  |

R591954 /27 Barco CTRL

13--- Page 14 ---

Features

|  Category | Feature  |
| --- | --- |
|  Back-up & restore | Create and restore backups which are stored on the server.  |
|   |  Download password protected backups from the server and restore them on the same or a different server.  |
|  Logging service | **Audit logs:** Delivers IAM admin and user actions, as well as operator actions from CTRLdesk to an external syslog server as audit events. Once configured, it can take a couple of minutes for audit logging to start.  |
|   |  **System Logs:** Deliver system log events to an external syslog server. Once configured, it can take a couple of minutes for the system logs to start being delivered to the external server.  |
|  Monitoring service | **Monitoring service (SNMPv3):** Provide SNMPv3 monitoring on servers, decoders, and encoders to enable health and status monitoring via external standard network monitoring tools. Configured manually in CTRLsystem; uses standard MIBs only (no Barco CTRL specific MIBs required).  |

## 2.2 Operator

The overview below lists all features available in the product to operate Barco CTRL. These features are typically accessible via the CTRLdesk or CTRLwall applications through a user account with the operator role.

|  Category | Feature  |
| --- | --- |
|  **Use**  |   |
|  General | When the server becomes unavailable, all content on all walls / desks keeps playing, but users can no longer make changes.  |
|   |  Position/scale sources freely on walls / desks.  |
|   |  Play multiple copies of same sources simultaneously on walls / desks (except unicast cameras, which can only be played once).  |
|   |  Operators can authenticate to CTRLwall, and CTRLdesk using enterprise credentials via a configured remote IdP.  |
|   |  Operator can enable/disable border from the CTRLwall and CTRLdesk for audio enabled sources.  |
|   |  Generic border over sources will be available on CTRLdesk and wall if enabled by API client user.  |
|   |  Shared compositions are available to operators in the Source/Composition tray in CTRLwall alongside their own compositions and can be published on wall.  |
|  CTRLwall | Set the interface language from a list of available languages.  |
|   |  Select a wall to manage from a list of walls available to the user.  |
|   |  See sources & compositions available to the user in a source tray and horizontally scroll through them.  |
|   |  Auto-refreshed thumbnails of encoder sources are shown in the source tray.  |
|   |  Copy the live view of the wall onto the preview canvas.  |
|   |  Create compositions of sources / compositions on the preview canvas, freely position overlapping sources, adjust their z-order, adjust their aspect ratio, use alignment support lines.  |
|   |  Create compositions that resembles the multihead arrangement and publish it to the wall.  |
|   |  Publish the content of the preview canvas to the selected wall.  |
|   |  For sources with audio: enable audio, control volume, mute source, save audio state, play back on the selected wall.  |
|   |  Audio will only play when the source with audio is playing on the same wall.  |
|   |  Save, load, edit, delete compositions.  |
|   |  Search & filter sources & compositions.  |
|   |  Operators with a local user account can change their password from within CTRLwall.  |
|  CTRLdesk | Access the CTRLdesk console at the bottom of all screens of an operator desk.  |

14

R591954 /27 Barco CTRL--- Page 15 ---

Features

# Category

# Feature

Open a source in a source window and freely position it anywhere on the desk, zoom in / out of the source (except for personal websources).

Operators can participate in UC&C sessions directly from CTRLdesk using UC&C-enabled personal web sources, including joining meetings, controlling camera and microphone, and participating in chat conversations.

(UC&C sessions are available only on the master SAN-050 of a desk.)

For UC&C-enabled personal web sources, UC&C application audio is routed to the selected UC&C audio output device.

All other desk audio continues to use the normal desk audio path and is not mixed with UC&C audio.

Change the display mode of a source: native, keep aspect, fill (except for personal web sources).

Create, save or load perspectives, which are predefined arrangements of sources, can mark them public (for everyone) or private (only for the current user).

View sources or perspectives available to the user in the sources panel, source types are indicated via an icon, can define favourite sources / perspectives.

Create perspectives that resemble the arrangement of multihead sources and play back and interact with all heads seamlessly.

Open the workarea to work with sources available to the user, send or drag sources from the sources panel to the workarea.

Access the quick launch bar for fast access to key sources / perspectives.

Show the label of a source.

Search & filter sources / perspectives.

Define, rename, clear layouts, can set a default layout for desks.

Create, save, overwrite and load layouts, saving the complete state of a desk.

The desk state is auto-saved as a layout upon log out and reloaded when logged back in.

Seamlessly move the cursor across all screens of a desk.

Shake the mouse or use the key combination ALT+M to display a visual cue on screen to easily locate the mouse cursor.

Get an unlock symbol on sources with interaction and can unlock those source to interact with. By default sources are locked unless they are in the workarea.

Unlocking an interactive source allows to type with the keyboard and move the mouse.

Freely position/scale a personal web source on a desk, but moving the personal web source to another decoder of the desk will restart the session.

Clicking a link in a personal web source opens it in the same window. The backspace key navigates back.

Listen to the audio of encoder sources that contain audio (via NGS-D440).

Control the audio volume of individual NGS-D440 encoder sources as well as mute the audio of the sources.

Listen to (but not control the volume of) the audio on personal web sources that contain audio.

Control the master audio volume of a desk.

Set the interface language from a list of available languages.

Select a keyboard layout to match the physical keyboard from a list of available layouts.

Seamlessly switch to another CTRLdesk with the same configuration as the previous desk.

Switch between the layouts if an administrator has turned ON the Lock Layout functionality but allowed for layout switching.

For security reasons, CTRLdesk can be locked by operators. A locked desk can be unlocked by the original operator or signed out by other users.

If an NGS-D440 encoder source goes into sleep mode, and a CTRLdesk operator has interactive permission, a mouse event will wake up the source.

R591954 /27 Barco CTRL

15--- Page 16 ---

Features

|  Category | Feature  |
| --- | --- |
|   | Operators with a local user account can change their password from within CTRLdesk.  |
|   | Use touch screens to interact with RDP sources on CTRLdesk.  |
|   | Open the CTRLdesk console using a keyboard shortcut if configured in CTRLsystem.  |
|   | Synchronized Num Lock and Caps Lock states when interacting with RDP or encoder sources, while login screens automatically enable Num Lock and disable Caps Lock for easier password entry.  |
|   | CTRLdesk monitors decoder capacity. When an action would exceed supported limits, a performance warning is shown and could block the loading of additional sources to ensure stable playback during critical operations.  |
|   | Use touch screen to interact with encoder and personal web sources on CTRLdesk. ⓘ *Multihead encoder touch support is NOT currently supported.*  |

### 2.3 Barco CTRL APIs

Baco CTRL also offers public APIs enabling integration with other applications to manage a Barco CTRL system.

To learn more about the Barco CTRL APIs, please refer to the documentation available here: Barco CTRL APIs

16

R591954 /27 Barco CTRL--- Page 17 ---

Specifications

### 3 Specifications

3.1 Hardware specifications ... 17
3.2 Appliance specifications ... 17
3.3 Network specifications ... 26
3.4 System specifications ... 27

### 3.1 Hardware specifications

Please refer to the published Hardware Reference User Guides for hardware specifications:

|  Appliance | Document  |
| --- | --- |
|  SAS-050 server | R591963  |
|  SAS-500 server | R591989  |
|  SAN-050 decoder / gateway | R591962  |
|  NGS-D440 encoder | R591795  |
|  **OpSpace legacy hardware**  |   |
|  OPS-110 decoder | R591686  |
|  OPS-210 decoder | R591488  |
|  OPS-220 decoder | R591909  |
|  NGS-D320 encoder | K5903129  |

### 3.2 Appliance specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|  **NGS-D440 encoder**  |   |   |
|  Interoperability | Video input 1 connector | HDMI 2.0  |
|   |  Video input 2 connector | HDMI 1.4  |
|   |  Video output connector | HDMI 2.0  |
|   |  Analog audio input connector | 3.5 mm Line-IN stereo jack  |
|   |  Digital audio input 1 connector | HDMI 2.0 embedded audio (48kHz only)  |
|   |  Digital audio input 2 connector | HDMI 1.4 embedded audio (48kHz only)  |
|   |  Analog audio output connector | 3.5 mm Line-OUT stereo jack (48kHz only)  |
|   |  Digital audio output connector | HDMI 2.0 embedded audio (48kHz only)  |
|   |  Network interface 1 connector | RJ-45 1000BASE-T **Power:** POE+ (POE Type 2 IAW IEEE 802.3at)  |
|   |  Network interface 2 connector | RJ-45 1000BASE-T  |
|   |  USB-C 1 connector | USB 2.0 **Power:** 20Vdc, 2.25A  |
|   |  USB-C 2 connector | USB 2.0  |
|   |  OS support | **Singlehead encoder** • Windows 10 / 11 • Ubuntu 24.04 LTS  |

R591954 /27 Barco CTRL

17--- Page 18 ---

Specifications

| Type | Specification | Value |
| --- | --- | --- |
|  |  | **Multihead encoder** • Windows 10 / 11 using the Barco CTRL Multihead Filter Driver • Ubuntu 24.04 LTS |
| Stream encryption | **Default:** ON → for playback in Barco CTRL on SAN-050 with e-2-e encryption When configured OFF → for use with Transform N When configured **OFF**: • Can play in Barco TransForm N • Does not play on SAN-050 |
| Usability | Maximum video timings supported | **1 video input connected:** • HDMI-In 1: 5120 x 1440 @ 60fps / 3840 x 2160 @ 60fps • HDMI-In 2: 1920 x 1200 @ 60fps **2 video inputs connected:** • HDMI-In 1/2: 1920 x 1200 @ 60fps |
| Minimum video timing supported | • HDMI-In 1: pixelclock >= 50 Mhz • HDMI-In 2: pixelclock >= 25 Mhz |
| Supported orientation | Landscape or portrait |
| Video timings that can be configured in CTRLsystem from the dropdown list as the default timing in the EDID. | **1 video input connected:** • 3840 x 2160 @ 60fps | factory default • 3840 x 2160 @ 30fps • 3840 x 1600 @ 60fps • 3840 x 1200 @ 60fps • 3840 x 1200 @ 30fps • 3840 x 1080 @ 60fps • 3440 x 1440 @ 60fps • 2560 x 1600 @ 60fps • 2560 x 1440 @ 60fps • 2560 x 1080 @ 60fps • 1920 x 1200 @ 60fps • 1920 x 1080 @ 60fps • 1920 x 1080 @ 30fps • 1400 x 1050 @ 60fps • 1400 x 1050 @ 50fps **2 video inputs connected:** • 1920 x 1200 @ 60fps • 1920 x 1080 @ 60fps • 1920 x 1080 @ 30fps • 1400 x 1050 @ 60fps • 1400 x 1050 @ 50fps |
| Validated video input timings These timings have been validated by Barco as working. • Can be configured at and forced by the source or set as custom resolution in CTRLsystem (eg. ignore the EDID). (sorted by total amount of pixels) | **1 video input connected (up to a maximum of 60fps):** • 1920 x 1440 • 2560 x 1080 • 2048 x 1536 • 2560 x 1440 • 2560 x 1600 • 3840 x 1080 • 3840 x 1200 • 3440 x 1440 • 3840 x 1600 • 5120 x 1440 • 3840 x 2160 **Up to 2 video inputs connected (up to a maximum of 60fps):** • 1024 x 768 • 1152 x 864 • 1280 x 720 • 1280 x 768 • 1280 x 800 |

18

R591954 /27 Barco CTRL--- Page 19 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | - 1360 x 768 - 1280 x 960 - 1440 x 900 - 1280 x 1024 - 1344 x 1008 - 1400 x 1050 - 1600 x 1024 - 1680 x 1050 - 1600 x 1200 - 1920 x 1080 - 2048 x 1080 - 1920 x 1200  |
|   | Validated video output timings - These timings have been validated by Barco as working.(sorted by total amount of pixels) | - 1024 x 768 @ 60fps - 1280 x 720 @ 50fps - 1280 x 720 @ 60fps - 1280 x 768 @ 50fps - 1280 x 768 @ 60fps - 1152 x 864 @ 50fps - 1152 x 864 @ 60fps - 1280 x 800 @ 50fps - 1280 x 800 @ 60fps - 1360 x 768 @ 50fps - 1360 x 768 @ 60fps - 1280 x 960 @ 50fps - 1280 x 960 @ 60fps - 1440 x 900 @ 50fps - 1440 x 900 @ 60fps - 1280 x 1024 @ 50fps - 1280 x 1024 @ 60fps - 1344 x 1008 @ 50fps - 1344 x 1008 @ 60fps - 1400 x 1050 @ 50fps - 1400 x 1050 @ 60fps - 1600 x 1024 @ 50fps - 1600 x 1024 @ 60fps - 1680 x 1050 @ 50fps - 1680 x 1050 @ 60fps - 1600 x 1200 @ 50fps - 1600 x 1200 @ 60fps - 1920 x 1080 @ 30fps - 1920 x 1080 @ 50fps - 1920 x 1080 @ 60fps - 2048 x 1080 @ 50fps - 2048 x 1080 @ 60fps - 1920 x 1200 @ 50fps - 1920 x 1200 @ 60fps - 1920 x 1440 @ 50fps - 1920 x 1440 @ 60fps - 2048 x 1536 @ 50fps - 2048 x 1536 @ 60fps - 2560 x 1440 @ 50fps - 2560 x 1440 @ 60fps - 2560 x 1600 @ 50fps - 2560 x 1600 @ 60fps - 3840 x 1600 @ 60fps - 3840 x 2160 @ 25fps - 3840 x 2160 @ 30fps - 3840 x 2160 @ 50fps - 3840 x 2160 @ 60fps  |
|   | Supported audio inputs | - HDMI audio (48kHz only) - 3.5 mm Line-IN stereo jack  |
|   | Video loop-through | Video loop-through supports low-quality downscaling: 3840x2160 → 1920x1080 Video loop-through does not support color space conversion. - HDMI-IN 1 → HDMI-OUT  |

R591954 /27 Barco CTRL

19--- Page 20 ---

Specifications

| Type | Specification | Value |
| --- | --- | --- |
|  | Audio loop-through | All audio inputs are looped through (no sample rate conversion) to the corresponding outputs: • Line-IN → Line-OUT • HDMI-IN 1 → HDMI-OUT |
| USB-C 1 & 2 | Upstream channel for connecting keyboard / mouse to a host PC for enabling interaction on encoder sources **Device class:** • 03h - Human Interface Device (HID) — keyboard / mouse **only** • 09h - USB hub |
| HDCP | Not supported HDCP content will not be encoded |
| Performance | Network load | Please refer to the Barco CTRL Network Design Guide (R591966). |
| Scalability | Number of heads | Up to 8 NGS-D440 devices can be part of a multihead source, supporting up to: • 8x 4K 2160p30 heads • 8x 4K 2160p60 heads • 8x FHD 1080p30 heads • 8x FHD 1080p60 heads • or a mix of FHD (maximum 7x FHD) and 1x 4K • resolutions can be mixed |
| Compatibility | Multicast querier | • IGMPv3 (preferred) | ASM • IGMPv2 | ASM |
| Multicast addresses | 5 per device (2 video and 3 audio) |
| Multicast TTL | Configurable up to 32 **Default:** 5 |
| MTU | 1500 |
| Availability | Network redundancy | Active backup (bonding mode 1) |
| System power state when power is re-applied after outage | Power On |
| Status LEDs | Please refer to NGS-D440 Hardware Reference User Guide (R591795). |
| Sleep / Standby | **Before activation:** After 5 min of no signal. 🕒 *Encoders will not show in Barco CTRL when in sleep or standby mode!* For more details, please refer to the NGS-D440 Hardware Reference User Guide (R591795). Any of these will make sure the encoder does **NOT** go into standby mode: • USB host connected • Identification mode enabled • Busy installing • HDMI cable detected (+5V) The encoder can come out of standby mode by any interactivity signal sent over USB. **After activation:** Never goes into standby mode. |
| **NGS-D320 encoder (OpSpace migration)** |
| Interoperability | Video input connector 1 | Dual Link DVI |
| Video input connector 2 | DisplayPort 1.1a (SST only) |
| Video input connector 3 | HDMI 1.4 |

20

R591954 /27 Barco CTRL--- Page 21 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   | Video output connector 1 | Dual Link DVI  |
|   |  Video output connector 2 | DisplayPort 1.2 (SST only)  |
|   |  Video output connector 3 | HDMI 1.4  |
|   |  Analog audio input connector 1 | 3.5 mm Line-IN stereo jack (48kHz only)  |
|   |  Analog audio input connector 2 | **Not supported!** 3.5 mm headset jack - mono MIC-IN & stereo-OUT  |
|   |  Digital audio input connector | HDMI 1.4 embedded audio (48kHz only)  |
|   |  Analog audio output connector | 3.5 mm Line-OUT stereo jack (48kHz only)  |
|   |  Digital audio output connector | HDMI 1.4 embedded audio (48kHz only)  |
|   |  Network interface connectors 1 & 2 | RJ-45 1000BASE-T  |
|   |  USB ports 1 to 3 | USB-A 2.0  |
|   |  USB port 4 | Micro USB-B OTG 2.0  |
|   |  Stream encryption | **Not supported!**  |
|  Usability | Maximum video timings supported | **1 video input connected** • 2560×1600@60 / 4096×2160@30 **2 video inputs connected** • 1920×1200@60 / 2560×1600@30  |
|   |  Supported orientations | Landscape or portrait  |
|   |  Video timings that can be configured in CTRLsystem from the dropdown list as the default timing in the EDID. | **1 video input connected** • 3840 x 1200 @ 30 fps • 2048 x 1080 @ 60 fps • 1920 x 1200 @ 60 fps • 1920 x 1080 @ 60 fps • 1920 x 1080 @ 30 fps • 1400 x 1050 @ 60 fps • 1400 x 1050 @ 50 fps **2 video inputs connected** • 1920 x 1200 @ 60 fps • 1920 x 1080 @ 60 fps • 1920 x 1080 @ 30 fps • 1400 x 1050 @ 60 fps • 1400 x 1050 @ 50 fps  |
|   |  Custom resolution support | *Encoder limits* **1 video input connected** • 2560×1600@60 / 4096×2160@30 **2 video inputs connected** • 1920×1200@60 / 2560×1600@30 *Additional interface specific limits* **DVI** • min width: 360 • max width: 3840 • min height: 240 • max height: 2160 • min refresh: 15 Hz • max refresh: 120 Hz • min pixelclock: 25 MHz • max pixelclock: 165 MHz **HDMI** • min width: 360  |

R591954 /27 Barco CTRL

21--- Page 22 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | - max width: 5120 - min height: 240 - max height: 2160 - min refresh: 15 Hz - max refresh: 120 Hz - min pixelclock: 25 MHz - max pixelclock: 297 MHz**DP** - min width: 360 - max width: 5120 - min height: 240 - max height: 2160 - min refresh: 15 Hz - max refresh: 120 Hz - min pixelclock: 25 MHz - max pixelclock: 360 MHz  |
|   | Validated video input timings These timings have been validated by Barco as working • can be configured at and forced by the source or set as custom resolution in CTRLsystem (eg. ignore the EDID). | - 640 x 480 @ 50 fps - 640 x 480 @ 60 fps - 800 x 600 @ 50 fps - 800 x 600 @ 60 fps - 1024 x 768 @ 50 fps - 1024 x 768 @ 60 fps - 1152 x 864 @ 50 fps - 1152 x 864 @ 60 fps - 1176 x 664 @ 50 fps - 1176 x 664 @ 60 fps - 1280 x 720 @ 50 fps - 1280 x 720 @ 60 fps - 1280 x 768 @ 50 fps - 1280 x 768 @ 60 fps - 1280 x 800 @ 50 fps - 1280 x 800 @ 60 fps - 1280 x 960 @ 50 fps - 1280 x 960 @ 60 fps - 1280 x 1024 @ 50 fps - 1280 x 1024 @ 60 fps - 1344 x 1008 @ 50 fps - 1344 x 1008 @ 60 fps - 1360 x 768 @ 50 fps - 1360 x 768 @ 60 fps - 1440 x 900 @ 50 fps - 1440 x 900 @ 60 fps - 1600 x 1024 @ 50 fps - 1600 x 1024 @ 60 fps - 1600 x 1200 @ 50 fps - 1600 x 1200 @ 60 fps - 1680 x 1050 @ 50 fps - 1680 x 1050 @ 60 fps - 1920 x 1080 @ 50 fps - 1920 x 1080 @ 60 fps - 1920 x 1200 @ 50 fps - 1920 x 1200 @ 60 fps - 1920 x 1440 @ 50 fps - 1920 x 1440 @ 60 fps - 2048 x 1536 @ 50 fps - 2048 x 1536 @ 60 fps - 2560 x 1080 @ 30 fps - 2560 x 1080 @ 50 fps - 2560 x 1080 @ 60 fps - 2560 x 1440 @ 50 fps - 2560 x 1440 @ 60 fps - 2560 x 1600 @ 50 fps - 2560 x 1600 @ 60 fps - 3440 x 1440 @ 30 fps - 3840 x 1600 @ 30 fps - 3840 x 1080 @ 30 fps  |

22

R591954 /27 Barco CTRL--- Page 23 ---

Specifications

| Type | Specification | Value |
| --- | --- | --- |
|  |  | • 3840 x 1080 @ 60 fps • 3840 x 2160 @ 25 fps • 3840 x 2160 @ 30 fps • 4096 x 2160 @ 25 fps • 4096 x 2160 @ 30 fps • 5120 x 1440 @ 30 fps |
| Supported audio inputs | • HDMI audio (48kHz only) • 3.5 mm Line-IN stereo jack |
| Video loop-through | All video inputs are looped through 1:1 (no scaling or color space conversion) to the corresponding outputs: • DVI-IN -> DVI-OUT • HDMI-IN → HDMI-OUT • DP-IN → DP-OUT |
| Audio loop-through | All audio inputs are looped through (no sample rate conversion) to the corresponding outputs: • Line-IN → Line-OUT • HDMI-IN → HDMI-OUT |
| Keyboard / mouse | Micro USB-B |
| HDCP | Not supported HDCP content will not be encoded |
| Performance | Encoding performance | H.264 up to level 5.1 and / or V2D: • up to 2 streams • max 60fps up to 2560x1600 • max 30fps up to 4K |
| Encoding profiles | Remote desktop (mixed content): • V2D low latency (interaction enabled) or V2D (interaction disabled) • High resolution graphics: V2D 4:4:4 • Full motion video: H.264 |
| Scalability | Number of heads | Up to 8 devices can be part of a multihead source. Can only be used in multihead sources consisting exclusively of NGS-D320 encoders. |
| Compatibility | Multicast querier | • IGMPv3 (preferred) | ASM • IGMPv2 | ASM |
| Multicast addresses | 5 per device (3 video and 2 audio) |
| Multicast TTL | Configurable up to 32 **Default:** 5 |
| MTU | 1500 |
| Availability | Network redundancy | Active backup (bonding mode 1) |
|  | System power state when power is re-applied after outage | Power On |
|  | Status LEDs | Please refer to the NGS-D320 User Guide (K5903129). |
| **SAN-050 decoder** |
| Interoperability | Video output connector 1 to 4 | HDMI 2.0 - no CEC on board |
| Analog audio output | 3.5 mm Line-OUT stereo jack |
| USB ports 1 to 4 | USB-A |
| Network interface connector 1 & 2 | RJ-45 1000BASE-T |
| Usability | Maximum video output timing | **1 display connected:** 4096 x 2160 @ 60fps |

R591954 /27 Barco CTRL

23--- Page 24 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | **More than 1 display connected:** The maximum supported timing depends on the actual timing. See the below list for details.  |
|   | Minimum video output timing | 640 x 480 @ 60fps  |
|   | Supported orientations | Landscape or portrait  |
|   | Number of displays of the same physical size with a given resolution that can be connected to a single SAN-050 decoder (sorted by total amount of pixels) | Supported video resolutions per number of connected displays: **One display connected (up to a maximum of 60fps):** • 2160 x 1200 • 2560 x 1600 • 3840 x 1080 • 2048 x 2160 • 3840 x 1200 • 3440 x 1440 • 3840 x 1440 • 3840 x 1600 • 5120 x 1440 (only up to 30fps) • 3840 x 2160 • 4096 x 2160 **Up to 2 displays connected (up to a maximum of 60fps):** • 1024x2160 • 2048x1080 • 1920x1440 • 2560x1080 • 2048x1536 • 2560x1440 • 1920x2160 **Up to 3 displays connected (up to a maximum of 60fps):** • 1920 x 1200 **Up to 4 displays connected (up to a maximum of 60fps):** • 640x480 • 720x576 • 800x600 • 1176x664 • 1024x768 • 1280x720 • 1280x768 • 1152x864 • 1280x800 • 1360x768 • 1280x960 • 1440x900 • 1280x1024 • 1344x1008 • 1400x1050 • 1600x1024 • 1680x1050 • 1600x1200 • 960x2160 • 1920x1080  |
|   | USB ports | **Device class:** Standard USB port supporting all device classes While the USB port and operating system support all device classes and will enumerate any USB device connected, Barco CTRL itself only supports USB devices relevant for the available system functionality. **Touch screen support:** Allows interacting with encoder, personal web and RDP sources in CTRLdesk via touch. Only one touch screen per desk, connected as main display to the HDMI-1 port of the primary SAN-050 decoder.  |
|   | Noise levels (1m distance) | Ambient 0°C - 30°C: max. 24 dB Ambient 30°C - 40°C: max. 36.9 dB  |
|  Availability | Network redundancy | Active backup (bonding mode 1)  |

24

R591954 /27 Barco CTRL--- Page 25 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   | System power state when power is re-applied after outage | Last state  |
|   |  Status LEDs | Please refer to the SAN-050 Hardware Reference User Guide (R591962).  |
|  Scalability | Maximum amount of RDP sources / heads per SAN-050 decoder | Up to 8 RDP sources (each head of a multihead RDP source counts as 1 source in this case)  |
|  **OPS-110 / OPS-210 / OPS-220 decoder (OpSpace migration)**  |   |   |
|  Interoperability | Video output connectors | • **OPS-110/210:** DP 1.2 • **OPS-220:** DP 1.4 All models use DisplayPort, with output counts ranging from **2 to 4** depending on the model.  |
|   |  Audio connectors | • 3.5 mm Line-OUT • 3.5 mm MIC/Line-IN (all OPS models)  |
|   |  USB ports | Varies by model Includes combinations of **USB-A 2.0, USB-A 3.0, USB-A 3.1**, and **1x USB-C** (only OPS-220).  |
|   |  Network interface connectors | 2x RJ-45 1000BASE-T (All models)  |
|  Usability | Configuration restrictions | Can only be configured as desks (not as walls or gateways). Cannot be combined with SAN-050 decoders in desk configurations.  |
|   |  Supported display configurations | Same geometry and orientation options as SAN-050 decoders in desk configurations.  |
|  Performance | Decoding performance | Please refer to the Barco CTRL Decoder Performance sheet (R591958).  |
|   |  Maximum resolution support | • **OPS-110:** Max 2x FHD (1920x1080@60Hz) • **OPS-210:** Max 1x 4K (3840x2160@60Hz) / 2x QHD (2560x1440@60Hz) • **OPS-220:** Max 1x 5K (5120x2880@60Hz) / 2x 4K (3840x2160@60Hz).  |
|   |  Specific limitation | **OPS-210 with Nvidia M4000 graphics card:** Limited to 2x FHD@30Hz sources from NGS-D440 encoders (no hardware h.265 decoding support).  |
|   |  Boot time | ~1 minute (similar to SAN-050)  |
|   |  Device discovery time | < 30 seconds after software installation  |
|  Availability | Network redundancy | Active backup (bonding mode 1)  |
|   |  System power state when power is re-applied after outage | Last state  |
|  Security | Device certificate | No factory-installed Barco certificate. Requires device security control to be disabled in CTRLsystem for activation.  |
|   |  Device access | WebUI access and secure shell access revoked after migration to Barco CTRL.  |
|  **SAS-050 server**  |   |   |
|  Interoperability | Video output connector 1 to 4 | HDMI 2.0 Only used to show the OSD with system and network status information.  |
|   |  USB ports 1 to 4 | USB-A  |
|   |  Network interface connector 1 & 2 | RJ-45 1000BASE-T  |
|  Usability | Display output | **Correct network configuration:** Displays network configuration of the server.  |

R591954 /27 Barco CTRL

25--- Page 26 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | **Incorrect network configuration:** displays network troubleshooting OSD.  |
|   |  USB ports | **Device class:** Standard USB port supporting all device classes. While the USB port and operating system supports all device classes and will enumerate any USB device connected, Barco CTRL itself only supports USB devices relevant for the available system functionality.  |
|   |  Noise levels (1m distance) | Ambient 0°C - 30°C: max. 24 dB Ambient 30°C - 40°C: max. 36.9 dB  |
|  Availability | Network redundancy | Active backup (bonding mode 1)  |
|   |  System power state when power is re-applied after outage | Last state  |
|   |  Status LEDs | Please refer to the SAS-050 Hardware Reference User Guide (*R591963*).  |
|  **SAS-500 server**  |   |   |
|  Interoperability | Video output connector 1 | VGA Only used to show the OSD with system and network status information.  |
|   |  USB ports 1 to 3 | USB-A • 1x Front • 2x Rear  |
|   |  Network interface connector 1 & 2 | RJ-45 1000BASE-T  |
|  Usability | Display output | **Correct network configuration:** Displays network configuration of the server. **Incorrect network configuration:** Displays network troubleshooting OSD.  |
|   |  USB ports | **Device class:** Standard USB port supporting all device classes. While the USB port and operating system supports all device classes and will enumerate any USB device connected, Barco CTRL itself only supports USB devices relevant for the available system functionality.  |
|  Availability | Network redundancy | Active backup (bonding mode 1)  |
|   |  System power state when power is re-applied after outage | Last state  |
|   |  Power Redundancy | Dual, (1+1) Redundant, Hot-Plug Power Supply, 600W MM (100-240Vac)  |
|   |  Hard Disk Redundancy | RAID-1  |

### 3.3 Network specifications

For a detailed overview of the network specifications, please refer to the Barco CTRL Network Design Guide (*R591966*).

|  Type | Specification | Value  |
| --- | --- | --- |
|  Interoperability | Domain | FQDN  |
|   |  Maximum number of Barco CTRL systems per domain | **Depending on system type:** • Single server system: 60 • High availability system: 20 (20 x Primary + 20 x Secondary + 20 x Arbiter = 60 servers)  |
|   |  Device / service discovery | DNS  |
|   |  Addressing | DHCP, IPv4  |
|   |  Time | NTP  |

26

R591954 /27 Barco CTRL--- Page 27 ---

Specifications

| Type | Specification | Value |
| --- | --- | --- |
|  | Multicast | **Enabled:** • IGMPv3 (preferred) | ASM • IGMPv2 | ASM |
| Network design, services & ports list | Please refer to the Barco CTRL Network Design Guide (*R591966*). |
| SNMP versions | SNMPv3 only (SNMPv1/v2c not supported) |
| Monitoring protocols | SNMPv3 (read-only polling/GET; no SET operations) |
| Monitoring configuration | Manually configured via CTRLsystem |
| SNMP notifications | Not supported (no traps/informs) |
| MIBs | Barco CTRL devices support and expose OIDs from the listed standard MIBs. Importing those MIBs on your monitoring system is optional (recommended for human-readable names); polling via numeric OIDs works without them. No Barco CTRL specific MIB is needed: • SNMPv2-MIB: *https://mibs.observium.org/mib/SNMPv2-MIB* • HOST-RESOURCES-MIB: *https://mibs.observium.org/mib/HOST-RESOURCES-MIB/* • IF-MIB: *https://mibs.observium.org/mib/IF-MIB/* • DISMAN-EVENT-MIB: *https://mibs.observium.org/mib/DISMAN-EVENT-MIB/* • UCD-SNMP-MIB: *https://mibs.observium.org/mib/UCD-SNMP-MIB* • SNMP-FRAMEWORK-MIB: *https://mibs.observium.org/mib/SNMP-FRAMEWORK-MIB/* • SNMP-MPD-MIB: *https://mibs.observium.org/mib/SNMP-MPD-MIB/* • SNMP-USER-BASED-SM-MIB: *https://mibs.observium.org/mib/SNMP-USER-BASED-SM-MIB/* • SNMP-VIEW-BASED-ACM-MIB: *https://mibs.observium.org/mib/SNMP-VIEW-BASED-ACM-MIB/* |
| Security | Webserver communication protocol | • TLS 1.3 (preferred) • TLS 1.2 |
| Public (RSA 2048)/private certificate standard | X.509 |
| Public (RSA 2048)/private certificate file format | .pem |
| SNMPv3 authentication | USM HMAC-SHA-96 (SHA-1-96) - required |
| SNMPv3 privacy | AES-128 - required |
| SNMPv3 mode | USM authPriv only (authNoPriv and noAuthNoPriv not supported) |

### 3.4 System specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|  **System**  |   |   |
|  Capacity | Maximum number of devices | **SAS-050 server:** 200 overall devices, with following limits: • 200 NGS-D440 as encoders • 100 SAN-050 as decoders • 20 SAN-050 as gateways **SAS-500 server:** 1000 overall devices, with following limits: • 500 NGS-D440 as encoders • 500 SAN-050 as decoders • 20 SAN-050 as gateways  |
|   |  Average upgrade file size | < 5GB  |
|   |  Average backup file size | up to 10MB  |

R591954 /27 Barco CTRL

27--- Page 28 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|  Performance | Server boot time | < 5 minutes, from power on to system login  |
|   |  Server upgrade time | < 15 minutes, from upload of new software file to operation restored  |
|   |  Time to download support file | < 3 minutes  |
|   |  Time for the changes in source permissions to take place on a desk | ~ 10 seconds  |
|  Availability | Server redundancy | **Single server:** no redundancy **Redundant server cluster:** N+1, high availability, protected against one server going down.  |
|   |  Server nodes | **Single server:** one **Redundant server cluster:** 3, one active, one passive, one arbiter  |
|   |  Server redundancy network topology | Each member of a high availability system can be in a different network segment / subnet. Therefore supporting geo-redundant scenarios.  |
|   |  Server redundancy formation | 10 minutes, in a correctly configured network environment  |
|   |  Server redundancy fail-over time | < 3 minutes  |
|   |  Server redundancy system behavior during fail-over | During fail-over, all sources keep playing and can be interacted with, no new content can be loaded, no users can log in  |
|   |  Backup file compatibility | A backup file taken on a Barco CTRL software version can be restored on the same or on a higher software version.  |
|  **Devices**  |   |   |
|  Performance | Encoder boot time | < 30 seconds, from power on to configured and streaming.  |
|   |  Decoder boot time | < 1 minute, from power on to configured and playing content.  |
|   |  Device discovery time | < 30 seconds, from power on to discovered by the server.  |
|   |  Identify device | < 2 seconds, from apply identify to identifiable. Device to server only.  |
|   |  Activate device | < 2 seconds, from adding device to device ready to receive configuration.  |
|   |  Apply device configuration | < 1 second  |
|   |  Device goes offline | max. 2 minutes until device status update is visible in CTRLsystem.  |
|   |  Upgrade encoder device | < 2 minutes, from apply upgrade to operation restored.  |
|   |  Upgrade decoder device | < 5 minutes, from apply upgrade to operation restored.  |
|   |  Factory reset encoder device | < 2 minutes, from apply factory reset to device discovered  |
|   |  Factory reset decoder device | < 5 minutes, from apply factory reset to device discovered  |
|   |  Maximum device batch size on bulk operations | **Barco CTRL system with a SAS-050 server:** • **NGS-D440:** 10 • **SAN-050:** 5 **Barco CTRL system with a SAS-500 server:** • **NGS-D440:** 50 • **SAN-050:** 50  |
|  **Sources**  |   |   |
|  Scalability | Attributes | Maximum number of **custom attribute categories**: 4 ℹ️ *The “Location” attribute category is pre-defined!* Total number of attributes to build attribute trees: 1,500 (across sources and workplaces)  |
|  Performance | Decoding | Please refer to the Barco CTRL Decoder Performance sheet (R591958).  |

28

R591954 /27 Barco CTRL--- Page 29 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   | Latency @ 60fps | Interactive encoder source (NGS-D320/D440): 34ms - 50ms (Round trip latency mouse to screen aka hand-to-eye) Non-interactive encoder source (NGS-D320/D440): 300ms Camera source: < 400ms Web source: N/A  |
|   |  Bit depth | Encoded video source (NGS-D320/D440): 8bpp Camera source: 8bpp RDP source: 8bpp VNC source: 8bpp Web source: 8bpp  |
|   |  Chroma sub-sampling | Encoder source (NGS-D320): 4:2:0 / 4:2:2 / 4:4:4 (depending on profile setting) Encoder source (NGS-D440): • Default: 4:2:2 (advanced upsampling) • Fallback: 4:2:0 NGS-D440 fallback: - When the CTRLsystem setting Only allow devices with factory-installed certificates is disabled + Can play on SAN-050 & OPS decoders - When the CTRLsystem setting Encoder encryption is disabled for play back in Barco TransForm N Camera source: depends on camera model RDP source: 4:4:4 VNC source: 4:4:4 Personal Web source: 4:4:4 Common web source: 4:2:0  |
|   |  Load / switch time Time it takes for a source to load or to switch to another source | Encoder source (NGS-D320/D440): < 3s Camera source: < 3s RDP source: < 4s VNC source: < 3s Personal web source: < 3s Common web source: < 6s  |
|   |  Content sync on video walls All decoders that play part of this kind of source decode the same frame at the same time | Encoded video source (NGS-D320): YES for h.264 encoding profiles Encoded video source (NGS-D440): YES Multicast camera source: YES Unicast camera source: NO RDP source: NO VNC source: NO Common web source: NO  |
|  Interoperability | Camera source models support | Please refer to the Barco CTRL Camera Interoperability matrix (R591959).  |
|  Compatibility | Audio support on video walls | Encoder source (NGS-D320/D440): YES Multicast camera source: NO Unicast camera source: NO RDP source: YES VNC source: NO Common web source: NO  |
|   |  Audio support in CTRLdesk | Encoder source (NGS-D320/D440): YES Multicast camera source: NO Unicast camera source: NO RDP source: YES VNC source: NO Personal web source: YES (only mute control, no volume control) Common web source: NO  |
|   |  Touch screen support in CTRLdesk | Prerequisites: • A touch-enabled CTRLdesk.  |

R591954 /27 Barco CTRL

29--- Page 30 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | - The remote source must have **mouse emulation disabled**. When mouse emulation is active, touch inputs are treated as standard mouse events, which prevents touch gestures from functioning. - The application or website being operated must not block (multi)touch events.**Encoder source (NGS-D320/D440):** YES ! *Multihead encoder touch support is NOT currently supported.* **Multicast camera source:** NO **Unicast camera source:** NO **RDP source:** YES **VNC source:** NO **Personal web source:** YES **Common web source:** NO  |
|  ! *Please refer to the Gateway section below for more common web source & common RDP source specifications.*  |   |   |
|  **Web sources (personal & common)**  |   |   |
|  Web source URL | hostname or IP address  |   |
|  Web source browser compatibility | Chrome version 121 or higher  |   |
|  Web source HTML5 compatibility | https://html5test.com/ **Score:** 526 / 555  |   |
|  Web source trust | - Chrome root store - User certificates  |   |
|  **RDP sources (personal & common)**  |   |   |
|  RDP source URL | hostname or IP address  |   |
|  RDP source supported hosts | - Windows 10 Pro - 22H2 - Windows 11 Pro - Windows Server 2022 Datacenter: Azure Edition - 21H2 - Windows Server 2019 - Windows Server 2025  |   |
|  RDP protocol version | Version 10  |   |
|  RDP server authentication | **Before Barco CTRL 1.11.0:** - No validation on RDP server connections, all RDP servers connected are trusted**Since Barco CTRL 1.11.0:** - RDP server connections are validated using certificate authentication, which ensures the identity of the server and confirms that it is trusted.  |   |
|  RDP codec support | **Supported codec:** H.264/AVC 4:4:4 (AVC444) - required **Unsupported codecs:** H.264/AVC 4:2:0 (AVC420), legacy bitmap/planar modes (including RDPGFX_Planar)  |   |
|  Group policy configuration (RDP host) | Required Windows Group Policy configuration (RDP host): - Prioritize H.264/AVC 444 graphics mode for Remote Desktop connections → Enabled - Configure H.264/AVC hardware encoding for Remote Desktop connections → Enabled - Configure Image Quality for RemoteFX Adaptive Graphics → Must not be set to "Lossless" (causes unsupported RDPGFX_Planar codec). Setting to "HIGH" may result in reduced image quality. Default (Not Configured) is recommended.  |   |
|  **VNC sources**  |   |   |
|  VNC source URL | hostname or IP address  |   |

30

R591954 /27 Barco CTRL--- Page 31 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   | VNC client authentication | Password, 8 characters  |
|   |  VNC server authentication | - Only allow encrypted server connections with a user certificate signed by a trusted CA. (Default option) - Only allow encrypted server connections, trust anonymous (self-signed) certificates - Allow all server connections  |
|   |  VNC payload | Compatible with Remote Framebuffer Protocol: RFC6143: https://www.rfc-editor.org/rfc/rfc6143.html  |
|   |  VNC encryption | Compatible with VeNCrypt  |
|   |  VNC servers | - **TigerVNC** on Linux Redhat 8 supported versions & Debian supported versions (10, 11, 12) - **TightVNC** on Windows 10  |
|   |  VNC interaction | VNC servers that support Scancode mode aka raw mode aka QEMU RFB extension: - TigerVNC  |
|  Cropping behavior | Supported source types | Only common sources are supported: Encoder (NGS-D440, NGS-D320), web, camera, RDP. VNC source is supported for view only purpose. Interaction on cropped VNC source is not supported. Personal web and personal RDP sources are not supported for cropping.  |
|   |  Cropping parameters | Defined by pixels removed from top, bottom, left, and right of the source. Minimum overall geometry after cropping: 100 × 100 pixels.  |
|  **Gateways**  |   |   |
|  Performance | Resolution & maximum number of common web sources per gateway | **Common web source resolution** Common web sources are limited to 1920×1080 (FHD) resolution. 4K and higher resolutions are scaled down to FHD. **Approximate source capacity** - **LOW** performance profile: Up to 12 sources per gateway. - **MEDIUM** performance profile: Up to 9 sources per gateway. - **HIGH** performance profile: Up to 5 sources per gateway.*These figures are indicative. The actual number of supported sources will vary depending on the mix of performance profiles and the complexity of the web sources. Resource-intensive web sources, even if they appear static (e.g., dashboards), may consume more resources than expected, impacting overall capacity.* - **Low** profile: Maximizes the number of sources per gateway; up to 5 frames per second; low memory and processing power. - **Medium** profile: Balances the number of sources and performance; up to 15 frames per second; a moderate amount of memory and processing power. - **High** profile: Minimizes the number of sources per gateway to prioritize performance; up to 30 frames per second; high memory and processing power.  |
|   |  Maximum number of common web source subscribers | 20 subscribers, distributed across all common web sources of a same gateway *Each common web source being shown counts as 1 subscriber, independent of where the common websource is shown eg. shown multiple times on the same SAN-050 or on the same computer / same CTRLwall instance.*  |
|   |  Common web source session time out | Configurable (from 5 minutes to 10 hours). Default setting is **2 hours** *Common web source sessions on the gateway keep running even after there are no subscribers left to a particular session. This is done to ensure the session state is kept in case the common web source is reloaded and to keep the web pages from reloading, completely loosing all state and session info. As a consequence it is important to match the number of common web sources, created in a system, with the available*  |

R591954 /27 Barco CTRL

31--- Page 32 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | gateway capacity for that system. See also the below capacity specifications.  |
|   |  Maximum number of RDP sources per gateway | **FHD RDP sources:** 60 **4K UHD RDP sources:** 15  |
|   |  RDP source session time-out | **< 1 second** When the last subscriber to the source is closed, the RDP session on the gateway immediately drops.  |
|   |  Maximum amount of RDP heads | 16  |
|  Capacity | Load | For optimal performance in all scenarios it is recommended to calculate the amount of gateway capacity required to an average load of 50% for the total gateway cluster. This ensures: • All content can always be played with specified performance. • Capacity left for redundancy in case a node of the gateway cluster goes down.  |
|   |  Maximum number of common web sources per system | Number of configured common web sources must match available gateway capacity in the gateway cluster. ⚠ This restriction is not relevant for RDP sources.  |
|   |  Combined RDP / common web sources per gateway | To calculate load when running combination of RDP sources and common web sources in a single Barco CTRL system: • Up to 5x HIGH common web sources or 60x FHD / 15x 4K RDP sources per gateway. • For each up to 12x FHD or 3x 4K RDP sources, one HIGH common web source less can be processed.  |
|  Availability | Gateway redundancy | Active-active load balanced cluster • If a gateway fails, the running sessions will be redistributed to the available capacity on the remaining healthy gateways. • If no capacity is available, a signal error will be shown. • The session redistribution has a time out of 1 minute.  |
|   |  Gateway session fail-over time | 2 minutes, to restore operational playback, or provide an error in case there's no capacity left in the gateway cluster.  |
|  **Walls**  |   |   |
|  Interoperability | Wall tile resolution | 1920 x 1080  |
|   |  Aspect ratio | 16:9  |
|   |  Display Technology | LCD, RPC, LED ℹ Only one display technology can be chosen per wall. For LCD and RPC, all panels in the wall should be of the same resolution. For LED wall specifications, refer to the Barco CTRL Administrator Manual (R591969).  |
|  Usability | Geometry | Rectangular  |
|   |  Orientation | Landscape / Portrait  |
|   |  Output configuration | **Loop-through support (m x n)*** Barco Display tiles for following loopt-hrough combinations are supported: • 1x2 - FHD: 50fps, 60fps - SXGA+: 50fps, 60fps - SXGA: 50fps, 60fps - XGA: N/A • 2x1 - FHD: 50fps, 60fps - SXGA+: 50fps, 60fps - SXGA: 50fps, 60fps  |

32

R591954 /27 Barco CTRL--- Page 33 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | - XGA: N/A • 2x2 - FHD: 25fps, 40fps, 50fps - SXGA+: 50fps, 60fps - SXGA: 50fps, 60fps - XGA: 50fps, 60fps • 3x1 - FHD: N/A - SXGA+: N/A - SXGA: 50fps, 60fps - XGA: 60fps • 1x3 - FHD: 25fps, 30fps, 50fps, 60fps - SXGA+: 30fps, 50fps, 60fps - SXGA: 30fps, 50fps, 60fps - XGA: 50fps, 60fps • 1x4 - FHD: N/A - SXGA+: N/A - SXGA: N/A - XGA: 50fps, 60fps *m=columns, n=rows ⚠ The SAN-050 decoders must be upgraded to CTRL version 1.10.0 or above to support all resolutions.  |
|   | Source borders | **Audio driven borders:** Have following default, non configurable values • Color: #FF0000 (Primary Red) • Width: 6px • Style: Static **Generic (API driven) borders:** • Color: Default: #FF0000 (Primary Red); configurable via API • Width: Default: 3px; not configurable • Style: Default: Static; configurable (Static, Blinking) • Blinking rate: Default: 2 sec; configurable (0.5 sec - 10 sec)  |
|  Scalability | Maximum wall size | **Maximum overall panels per wall:** 250 FHD, subject to following limitations: • Maximum width: 50 FHD panels per wall • Maximum height: 10 FHD panel per wall • Maximum SAN-050 per wall: 100 ⚠ In order to use grids for a wall of this size in CTRLwall, it is recommended to zoom in to 400% so that snap to grid functionality can work properly.  |
|   |  Maximum visual objects per wall | Maximum visual objects (sources or compositions) per wall: 100 Maximum visual objects (sources) within a composition: 100  |
|  Performance | Reboot | < 1 minute, from applying reboot in CTRLsystem to wall operation restored  |
|   |  Content sync | +/- 1 frame at the output of the SAN-050 decoder within the same video wall. **Supported source types:** Encoder sources (NGS-D440); Multicast cameras **PTP domain:** Default 1, not configurable **PTP compatibility:** No other PTP devices allowed in the same subnet & PTP domain as SAN-050 decoders of the video wall. ⚠ Content sync is a source feature at the INPUT of the SAN-050 decoder. It ensures the playback of that source is in sync on all SAN-050 devices. It is not a display feature on each output and therefore does not guarantee perfect sync on walls with more than 1 HDMI connection.  |

Desks

R591954 /27 Barco CTRL

33--- Page 34 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|  Usability | Geometry | **Within one decoder:** - Rectangular - Displays have same size & resolution**Across decoders of the same desk:** - Any shape - Displays can be different size & resolution - All displays must be in contact with each other  |
|   |  Orientation | Landscape / Portrait  |
|   |  Default keyboard layout | US English (QWERTY)  |
|   |  “Follow me” | The CTRLdesk(s) should have: - Same number of SAN-050 devices and same CTRLdesk shape per SAN-050. - Same number of displays, display resolution and physical display size.  |
|   |  Browser Profile | Operator browser profile: - Takes up to 30 seconds to sync the browser profile changes after navigating away from the personal web source. - ‘Stale’ browser profiles are not synced.*A browser profile is marked ‘stale’ if a user profile is updated via a personal web source opened on a different SAN-050 within the same desk. To resume syncing, all personal web sources should be closed once from all the SAN-050s which have a stale profile.*  |
|   |  CTRLdesk console shortcut key | The following keys can be configured as shortcut: - *Ctrl* (**default**) - *Shift* - *Alt* - *Caps Lock* - *Shift Lock* - *Num Lock* - *Scroll Lock*It takes up to 30 seconds to reflect the change in shortcut key in CTRLdesk.  |
|   |  Consistent Num Lock and Caps Lock behavior | Num Lock and Caps Lock states are automatically managed for login screens and synchronized with remote sources (RDP and encoder) during interaction.  |
|   |  Source borders | **Audio driven borders:** Have following default, non configurable values - Color: #FF0000 (Primary Red) - Width: 6px - Style: Static**Generic (API driven) borders:** - Color: Default: #FF0000 (Primary Red); configurable via API - Width: Default: 3px; not configurable - Style: Default: Static; configurable (Static, Blinking) - Blinking rate: Default: 2 sec; configurable (0.5 sec - 10 sec)  |
|  Scalability | Maximum desk size | 12 SAN-050 decoders: - 12 times 1x 4K display per SAN-050 - 3 times 4x FHD displays per SAN-050 - Any combination that gets to a maximum of 12 displays.  |
|  Performance | Reboot | < 1 minute, from applying reboot in CTRLsystem to wall operation restored  |
|  **Users**  |   |   |
|  Interoperability | Supported directory protocols | - LDAPv2 - LDAPv3 - LADPS  |

34

R591954 /27 Barco CTRL--- Page 35 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   | Supported identity providers | Active Directory hosted on: • Windows Server 2012 • Windows Server 2016 • Windows Server 2019  |
|  Scalability | Remote users | Maximum number of **users** that can be **configured**: 10,000 Maximum number of **user groups** that can be **configured**: 10,000 Maximum number of **users** that can be **simultaneously logged in**: 100  |
|   |  Local users | Maximum number of **users** that can be **configured**: 100 Maximum number of **user groups** that can be **configured**: 100 Maximum number of **users** that can be **simultaneously logged in**: 100  |
|   |  Permissions | Maximum number of **source attributes** per permission: 40 Maximum number of **workplace attributes** per permission: 20 Maximum number of **permissions for a single user or a user group with the operator role**: 10 Maximum number of **source permissions across all users and user groups**: 1000  |
|  **CTRLsystem**  |   |   |
|  Scalability | Maximum number of concurrent users | 1  |
|  Compatibility | Browser support | Chrome version 120 or higher Firefox version 120 or higher Edge version 119 or higher **⚠ For Firefox users:***Due to some known bugs in Firefox that Barco has no control over, drag and scroll events in CTRLsystem and CTRLwall may not work as expected. Barco recommends the use of either Google Chrome or Microsoft Edge to guarantee the best user experience.*  |
|  Usability | Optimal resolution | FHD 100% zoom in browser Microsoft Windows scaling: 100%  |
|   |  Languages | Czech, German, English, Spanish, French, Italian, Dutch  |
|  Security | Automatic log out | After 10 minutes of inactivity  |
|  **CTRLwall**  |   |   |
|  Scalability | Maximum number of concurrent users | 1  |
|  Compatibility | Browser support | Chrome version 120 or higher Firefox version 120 or higher Edge version 119 or higher **⚠ For Firefox users:***Due to some known bugs in Firefox that Barco has no control over, drag and scroll events in CTRLsystem and CTRLwall may not work as expected. Barco recommends the use of either Google Chrome or Microsoft Edge to guarantee the best user experience.*  |
|  Usability | Optimal resolution | FHD 100% zoom in browser Microsoft Windows scaling: 100%  |
|   |  Languages | Czech, German, English, Spanish, French, Italian, Dutch  |
|  Security | Automatic log out | After 10 minutes of inactivity  |
|  **CTRLdesk**  |   |   |
|  Usability | Languages | • English • Arabic • Czech • Dutch • French  |

R591954 /27 Barco CTRL

35--- Page 36 ---

Specifications

|  Type | Specification | Value  |
| --- | --- | --- |
|   |  | - German - Japanese - Korean - Polish - Portuguese - Russian - Spanish  |
|  Compatibility | Supported keyboard layouts | - Arabic (101) - Arabic (102) AZERTY - Belgian (comma) - Belgian (period) - Belgian French - Canadian French - Canadian Multilingual - Croatian - Czech - Dutch - English (India) - English (Legacy, AZERTY) - English (Standard, AZERTY) - German (IBM) - German - Italian - Latin American - Norwegian - Polish (Programmers) - Portuguese (Brazil, ABNT) - Portuguese - Spanish - Swedish - Swiss French - Swiss German - United Kingdom - United States - International - US  |
|  Security | Automatic log out | After 30 days of inactivity Activity inside a source (e.g., interacting with an RDP session) does not count as activity for resetting the logout timer.  |

36

R591954 /27 Barco CTRL--- Page 37 ---

Future features & specifications

# 4 Future features & specifications

4.1 Future features ...37

## 4.1 Future features

These features are not yet implemented.

- Source sharing for encoder sources (federation)
- Milestone XProtect (VMS) integration
- Configurable mouse cursor size and color
- Rename devices in CTRLsystem

R591954 /27 Barco CTRL

37--- Page 38 ---

Future features & specifications

38

R591954 /27 Barco CTRL--- Page 39 ---

--- Page 40 ---

R591954 /27 | 2026-10-02

www.barco.com