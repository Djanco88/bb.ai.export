# Barco CTRL Administrator Manual CTRLsystem (R591969, rev 22)

Textextrakt des Original-PDFs (OCR). Das Original-PDF ist die verbindliche Quelle; Bilder und Layout sind hier nicht enthalten. Bereitgestellt vom Autor, Stand November 2026.

--- Page 1 ---

# Barco CTRL

CTRLsystem

Administrator Manual

[Abbildung nur im Original-PDF enthalten]--- Page 2 ---

**Barco NV**
Beneluxpark 21, 8500 Kortrijk, Belgium
www.barco.com

**Manufacturer: Barco NV**
President Kennedypark 35, 8500 Kortrijk, Belgium--- Page 3 ---

# Trademarks

Brand and product names mentioned in this manual may be trademarks, registered trademarks or copyrights of their respective holders. All brand and product names mentioned in this manual serve as comments or examples and are not to be understood as advertising for the products or their manufacturers.

# HDMI™

The terms HDMI, HDMI High-Definition Multimedia Interface, HDMI trade dress and the HDMI Logos are trademarks or registered trademarks of HDMI Licensing Administrator, Inc.

All other trademarks and registered trademarks are trademarks or registered trademarks of their respective holders. In this manual, ™ and ® marks are not specified.

# Copyright ©

All rights reserved. No part of this document may be copied, reproduced or translated. It shall not otherwise be recorded, transmitted or stored in a retrieval system without the prior written consent of Barco.

# Warranty

Please refer to the warranty page on the Barco website:

http://www.barco.com/en/about-barco/legal/warranty-policy--- Page 4 ---

--- Page 5 ---

# Table of contents

# 1 Introduction...9

1.1 How this manual is organized...10

1.1.1 Numbering 10
1.1.2 Styles and icons... 10

1.2 Online manuals 10

# 2 Barco CTRL overview 11

2.1 Barco CTRL intended purpose... 12
2.2 Components of a Barco CTRL system 12

# 3 CTRLsystem setup 13

3.1 Essential information... 14

3.1.1 Prerequisites... 14
3.1.2 NGS-D440 sleep / standby mode 14

3.2 How to set up CTRLsystem 15

3.2.1 Access CTRLsystem... 15
3.2.2 Change the default password 16
3.2.3 Choose your language 16
3.2.4 Upgrade the server to the latest version 17
3.2.5 Restore the system from a local backup file 19
3.2.6 Set the desired time zone and clock format... 20
3.2.7 Complete the product activation 20
3.2.8 Set up Server redundancy 23
3.2.9 Extreme fabric integration 28
3.2.10 Install your public certificate 30
3.2.11 Add devices to CTRLsystem 31
3.2.12 Upgrade CTRLsystem... 32
3.2.13 Automatic device upgrade 35
3.2.14 Create your first wall 35
3.2.15 Create your first desk 40
3.2.16 Create your first source 44
3.2.17 Set up external user management 48
3.2.18 Create your first permission 53
3.2.19 Take your first server backup 58

# 4 CTRLsystem interface 61

R591969 /22 Barco CTRL

5--- Page 6 ---

4.1 CTRLsystem pages ... 62
4.2 CTRLsystem menus ... 64
4.3 Change CTRLsystem interface language ... 66
5 CTRLsystem standard operations ... 69
5.1 CTRLsystem ... 70
5.1.1 Access ... 70
5.1.2 Change password ... 71
5.1.3 Date & time settings ... 72
5.1.4 View legal information ... 73
5.1.5 Upgrade ... 74
5.1.5.1 How to upgrade CTRLsystem (single server) ... 75
5.1.5.2 How to upgrade CTRLsystem (Server redundancy) ... 78
5.1.5.3 How to upgrade devices ... 82
5.2 Sources ... 83
5.2.1 Source types overview ... 83
5.2.2 Exclusive sources (for CTRLdesk only) ... 84
5.2.3 Create sources ... 84
5.2.3.1 Create Barco encoder sources ... 84
5.2.3.2 Create 3rd party IP sources ... 93
5.2.3.3 Create web sources ... 95
5.2.3.4 How to create RDP (Remote Desktop Protocol) sources ... 100
5.2.3.5 How to create VNC (Virtual Network Computing) sources ... 110
5.2.4 Edit sources ... 112
5.2.5 Delete sources ... 113
5.3 Walls ... 115
5.3.1 Create walls ... 115
5.3.2 Edit walls ... 122
5.3.3 Delete walls ... 124
5.3.4 Barco CTRL with LED walls ... 126
5.3.4.1 Introduction ... 126
5.3.4.2 Key considerations when designing an LED wall ... 127
5.3.4.3 How to configure Barco LED (Truepix series) with Barco CTRL ... 127
5.3.4.4 How to create a large wall ... 128
5.4 Desks ... 129
5.4.1 Create desks ... 129
5.4.2 Edit desks ... 136
5.4.3 Delete desks ... 137
5.5 Devices ... 139
5.5.1 Add devices ... 139
5.5.2 View device details ... 141
5.5.3 Reboot devices ... 145
5.5.4 Unassign devices ... 146
5.5.5 Reset devices to factory settings ... 147
5.5.6 Encoder network properties ... 149
5.6 Download support files ... 150
5.6.1 Download a complete system support file ... 150
5.6.2 Download support files of walls/desks/sources ... 151
5.6.3 Download device-specific support files ... 152
5.6.4 Download server support files in a high availability system ... 153
6 Server redundancy ... 155
6.1 Server redundancy information ... 156
6.2 Server redundancy requirements ... 157

6

R591969 /22 Barco CTRL--- Page 7 ---

6.3 Set up Server redundancy from scratch ... 161
6.4 Convert a single-server system to a high availability system ... 166
6.5 Convert a single-server system with already existing license to a high availability
system ... 169
6.6 Reactivate Server redundancy ... 172
6.7 Upgrade a high availability system ... 177

# 7 CTRLsystem advanced operations ... 179

7.1 User management ... 180

7.1.1 Local user management ... 180

7.1.2 External user management ... 192

7.1.2.1 LDAP user management ... 192

7.1.2.2 SAML IDP user management ... 205

7.1.3 General user management operations ... 218

7.2 Source permissions ... 227

7.2.1 Attributes and categories ... 227

7.2.1.1 Rename categories ... 228

7.2.1.2 Create attributes ... 229

7.2.1.3 Rename attributes ... 230

7.2.1.4 Delete attributes ... 232

7.2.1.5 Assign attributes ... 233

7.2.2 Permissions ... 234

7.2.2.1 Create permissions ... 234

7.2.2.2 Edit permissions ... 237

7.2.2.3 Delete permissions ... 239

7.3 Encoder encryption ... 241

7.4 Device security control ... 243

7.5 System supervision via the Diagnostics page ... 247

7.6 Certificate management ... 248

7.6.1 Public certificates ... 248

7.6.1.1 CA-signed certificates ... 248

7.6.1.2 Self-signed certificates ... 251

7.6.1.3 General public certificate actions ... 253

7.6.2 User trust store certificates ... 255

7.7 Audit event logging ... 257

7.8 System event log streaming ... 266

7.9 SNMP monitoring ... 274

7.10 Gateway management ... 281

7.10.1 Gateway information ... 281

7.10.2 Create gateways ... 281

7.10.3 Delete gateways ... 283

7.11 Extreme fabric integration ... 285

7.12 Lock layouts on CTRLdesk ... 287

7.13 CTRLdesk keyboard shortcuts ... 289

7.14 Server reboot ... 291

7.15 Server backups ... 292

7.16 Factory reset ... 299

7.17 Licensing ... 301

7.17.1 License types ... 301

7.17.1.1 Basic license (R9833645) ... 301

7.17.1.2 HD out license (R9833640) ... 301

7.17.1.3 Source view license (R9833641) ... 301

7.17.1.4 Server redundancy (R9833642) ... 302

7.17.1.5 Gateway license (R9833651) ... 302

R591969 /22 Barco CTRL

7--- Page 8 ---

7.17.1.6 Standard term support (R9833643)... 302
7.17.1.7 Compliance reporting (R9833653)... 302
7.17.1.8 Fabric Attach (R9833646)... 303

7.17.2 How to view license information ... 303
7.17.3 How to update licenses... 304

7.18 Barco CTRL APIs... 308

7.18.1 API overview... 308
7.18.2 API documentation... 308
7.18.3 API client management ... 309

7.18.3.1 Add API clients ... 309
7.18.3.2 Edit API clients ... 311
7.18.3.3 Delete API clients... 313
7.18.3.4 Additional API client actions... 314

# 8 Troubleshooting ... 317

8.1 Troubleshooting on-screen display (OSD) ... 318
8.2 Hard reset of Barco CTRL devices ... 318

8.2.1 Hard reset of SAN-050... 318
8.2.2 Hard reset of SAS-050 ... 318
8.2.3 Hard reset of SAS-500 ... 318
8.2.4 Hard reset of NGS-D440... 319
8.2.5 Hard reset of migrated OpSpace devices ... 319

8.3 Recovery in case of SAS-050 hardware failure/replacement ... 319

8.3.1 Single server replacement in a single server system ... 319
8.3.2 Single server replacement in a high availability system... 320
8.3.3 Multiple server replacement in a high availability system ... 321

8.4 Recovery in case of SAN-050 hardware failure/replacement... 322

8

R591969 /22 Barco CTRL--- Page 9 ---

# Introduction

# 1

1.1 How this manual is organized ... 10
1.2 Online manuals ... 10

R591969 /22 Barco CTRL

9--- Page 10 ---

Introduction

## 1.1 How this manual is organized

This section explains the structure of the present manual as well as the typographic styles and icons used therein.

Safety information is provided concerning the operation of devices from Barco.

### 1.1.1 Numbering

# **Chapters**

Chapters are referred to as chapters; parts of chapters are referred to as sections.

Chapters, sections, pages, and figures are numbered individually.

- Pages are numbered in Arabic numerals, except the title page (no number) and the table of contents, which has Roman numerals.
- Chapters and sections are written in "dot syntax", e.g. 4.2.3.

### 1.1.2 Styles and icons

# **Styles**

|  Styles | Description  |
| --- | --- |
|  1. Ordered list | User actions  |
|  **Bold** | Labels, menus, and buttons are printed in **bold**.  |
|  *Blue* | Links to both other chapters of this manual and to sites on the Internet are printed in *blue*.  |
|  Courier | Names of files and parts of programs are printed in Courier.  |

# **Icons**

The following icons may be used in this document. Their meaning is explained in the table below:

|  Symbol | Description  |
| --- | --- |
|   | Failure to observe instructions marked by this icon may result in damage to the equipment!  |
|   | Next to this icon are important notes.  |
|   | This icon marks tips.  |

## 1.2 Online manuals

The software and hardware user manuals can be downloaded from the secured Barco website: www.barco.com/mybarco.

10

R591969 /22 Barco CTRL--- Page 11 ---

# Barco CTRL overview

# 2

2.1 Barco CTRL intended purpose... 12
2.2 Components of a Barco CTRL system... 12

R591969 /22 Barco CTRL

11--- Page 12 ---

Barco CTRL overview

## 2.1 Barco CTRL intended purpose

Barco CTRL facilitates the utilization and observation of third-party systems that are used in a wide variety of usage scenarios within different domains. This is achieved by combining the visualization and keyboard, mouse interactions of a variety of sources onto an operator desk and/or display wall in Control Rooms used in Transportation, Industry, Government, and other domains like Health Services. These sources can be physical computers or equivalent devices using KVM technology, networked based desktops using RDP or VNC, HTML content and IP video sources.

## 2.2 Components of a Barco CTRL system

A Barco CTRL system consists of various hardware and software components that work together to provide the best experience possible.

In case you want to use OpSpace devices in Barco CTRL, you first need to prepare them for migration (see the OpSpace Migration Guide (R5919691)) as well as lower the device security control in CTRLsystem.

For more information, please refer to “Device security control”, page 243.

### Hardware

A Barco CTRL system typically consists of the following hardware devices:

- Multiple encoders
Such as the Barco NGS-D440.
- Multiple decoders / gateways
Such as the Barco SAN-050.
- A server / servers
Such as the Barco SAS-050. Three are needed for Server redundancy.
- Video walls
Typically connected to one or more SAN-050 decoders.
- Operator desks
Typically connected to one or more SAN-050 decoders.

### Software

A Barco CTRL system typically consists of the following software components:

- CTRLsystem
The central place from where you can manage and configure your complete Barco CTRL setup.
- CTRLwall
A simple to use UI to easily manage your content on all your walls from a single place.
- CTRLdesk
An operator workplace providing personal, ergonomically optimized, secure, integrated visualization and interaction space integrating multiple information sources across multiple locations and systems.

12

R591969 /22 Barco CTRL--- Page 13 ---

# CTRLsystem setup

# 3

3.1 Essential information 14
3.2 How to set up CTRLsystem 15

R591969 /22 Barco CTRL

13--- Page 14 ---

CTRLsystem setup

## 3.1 Essential information

### 3.1.1 Prerequisites

Before following this guide you need to complete some prerequisite steps:

- Read the Barco CTRL Network Design Guide (R591966) and set up your network accordingly.
- Set up and power on all of your servers within 20 minutes of each other.
  Please refer to the respective guides on the SAS-050 and SAS-500 product pages.
- Set up and power on at least one of your NGS-D440 encoders (if you have any).
  Please refer to the respective guides on the NGS-D440 product page.
  Make sure a valid input signal is connected to the NGS-D440s to prevent them from going into sleep mode.
  For more information, please refer to “NGS-D440 sleep / standby mode”, page 14.
- Set up and power on at least one of your SAN-050 controllers.
  Please refer to the respective guides on the SAN-050 product page.

CAUTION: If you are going to use Server redundancy, you must make sure that all of your servers are running the same version of Barco CTRL and that this version supports Server redundancy!

CAUTION: Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

In case you want to use OpSpace devices in Barco CTRL, you first need to prepare them for migration (see the OpSpace Migration Guide (R5919691)) as well as lower the device security control in CTRLsystem.

For more information, please refer to “Device security control”, page 243.

### 3.1.2 NGS-D440 sleep / standby mode

# Before activation

By default and before activation, NGS-D440 encoders go into a sleep or standby mode after not receiving a signal for 5 minutes.

CAUTION: This is not configurable!

This will lead to the encoders not being shown in some software systems, such as Barco CTRL. The encoders will then not show up as devices to be added to the system.

You can delay your encoders going into sleep mode by 8 hours by pressing the identify button.

Additionally, during the following scenarios the NGS-D440 encoders will also not go into sleep mode:

- USB host connection
  If a source machine is connected via USB, to enable interactive sources.
- Installation process
  During firmware upgrades of the encoder.
- HDMI cable connected with no signal but 5V
  For example when the source machine goes into sleep mode itself.

# After activation

Once an NGS-D440 encoder has been activated in Barco CTRL, the standby mode will be permanently disabled.

14

R591969 /22 Barco CTRL--- Page 15 ---

CTRLsystem setup

CAUTION: This is not configurable!

You can also apply this change by upgrading NGS-D440 encoders to the latest version.

### 3.2 How to set up CTRLsystem

When you access CTRLsystem for the first time or after you executed a factory reset of the server, you will need to complete the following steps:

#### 3.2.1 Access CTRLsystem

You can access CTRLsystem running in your system by following these steps:

1. Open your internet browser.

Note: Barco CTRL supports Google Chrome, Microsoft Edge, and Mozilla Firefox. Make sure your browser is updated to the latest version.

Tip: CTRLsystem works in full HD resolution at a zoom level of 100%.

2. Enter the DNS name you have configured in your network setup to access the server where CTRLsystem is running on.

The loading screen of CTRLsystem opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–1

3. Wait until CTRLsystem is ready.

This may take between 3 to 5 minutes.

Caution: Do NOT restart the system while Barco CTRL is loading!

The Sign In page opens.

R591969 /22 Barco CTRL

15--- Page 16 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–2

4. Log in with valid credentials.

- Default user name: admin
- Default password: admin

Note: CTRLsystem comes with a login timeout feature that requires a refresh of the page after a time of inactivity before a login is possible again.

Note: The default password has to be changed after your first login.

### 3.2.2 Change the default password

Before you can set up your CTRLsystem system, you need to change the default admin password.

[Abbildung nur im Original-PDF enthalten]

Image 3–3

1. Enter a new password for the admin user.

Note: The password must meet the following criteria:

- Minimum of 12 characters.
- At least one (1) special character (e.g. !@#$%&*).
- At least one (1) upper case letter (A-Z).
- At least one (1) lower case letter (a-z).

2. Click the Submit button to save the new password and continue.

### 3.2.3 Choose your language

The Language page opens.

16

R591969 /22 Barco CTRL--- Page 17 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–4

1. Select your desired interface language from the drop-down list.
2. Click the Set language button to continue.

### 3.2.4 Upgrade the server to the latest version

The Upgrade page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–5

This step can be skipped.

1. Click the Skip this step button to continue.

Please continue with “Restore the system from a local backup file”, page 19.

If you want to upgrade your server to the latest version, you can do that here.

1. Click the Upload file button and select the desired upgrade file.

The upgrade file is being uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 3–6

2. Wait for the file to be uploaded and verified.

The interface will show that the upload was successful.

R591969 /22 Barco CTRL

17--- Page 18 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–7

3. Click the **Next** button to continue.

The current server situation will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 3–8

4. Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 3–9

Note: Barco CTRL will reboot and you will need to log in again.

After a successful login, the set up will start from the **Language** page again..

18

R591969 /22 Barco CTRL--- Page 19 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–10

5. Select your desired interface language from the drop-down list again.
6. Click the **Set language** button to continue.

The **Upgrade** page opens again, with the upgrade file still uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 3–11

7. Click the **Skip this step** button to continue.

### 3.2.5 Restore the system from a local backup file

The **Restore Backup** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–12

If this is your first time setting up the system and no backups exist yet, this step can be skipped.

1. Click the **Skip this step** button to continue.

Please continue with “Set the desired time zone and clock format”, page 20.

If you executed a factory reset of your CTRLsystem server and have an existing backup file, you can restore it here.

1. Drag & drop your backup file into the upload box, or click the box to browse to your file.
2. Click the **Restore backup** button.

R591969 /22 Barco CTRL

19--- Page 20 ---

CTRLsystem setup

The backup will be restored and the rest of the set up will be skipped.

### 3.2.6 Set the desired time zone and clock format

The **Date & Time** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–13

1. Select the desired time zone from the drop-down list.
2. Activate the Use 24 hours format checkbox if desired.
3. Click the **OK** button to save the settings and continue.

### 3.2.7 Complete the product activation

The **License & Activation** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–14

Here you have two options to activate your product:

- If you have an active internet connection, you can complete the online activation. See the procedure **Online activation** (step #1) below.
- If you don't have a connection to the internet, you can complete the offline activation. See the procedure **Offline activation** (step #1) below.

#### Online activation

To complete the standard online activation, follow these steps:

1. Enter a valid Entitlement ID.

*Note:* The Entitlement ID is a unique string of characters that came as part of your Barco CTRL purchase, which identifies your purchased license and its components to the Barco License portal.

2. Click the **Create identification file** button.

This opens the external Barco License portal.

20

R591969 /22 Barco CTRL--- Page 21 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–15

3. Log in with the credentials of your myBarco account.

Note: If you do not yet have a myBarco account, you can easily create one on this log in page.

4. Follow the instructions on screen to complete the activation of Barco CTRL.

The system will show you that the activation was successful.

[Abbildung nur im Original-PDF enthalten]

Image 3–16

5. Click the Next button to continue.

Please continue with “Install your public certificate”, page 30.

## Offline activation

In case you have no internet connection, you can complete the alternate offline activation:

1. Enter a valid Entitlement ID.
2. Click the Create identification file button.

The system will let you know about the missing internet connection.

[Abbildung nur im Original-PDF enthalten]

Image 3–17

3. Click the Continue with offline steps button.

R591969 /22 Barco CTRL

21--- Page 22 ---

CTRLsystem setup

This opens the Download identification page.

[Abbildung nur im Original-PDF enthalten]

Image 3–18

4. Click the Download identification file button.

The identification file will be downloaded to your local file system.

This also opens the Activate product page.

Caution: Do not close or refresh this page!

[Abbildung nur im Original-PDF enthalten]

Image 3–19

5. Transfer the identification file to a system with internet access.
6. On that same system, open the URL (https://www.activate.barco.com) shown on the Activate product page.

This opens the external Barco License portal.

[Abbildung nur im Original-PDF enthalten]

Image 3–20

7. Follow the instructions on screen to create and download your activation file.
8. Transfer this activation file back to the system where you are performing the CTRLsystem setup.
9. On the Activate product page (see step 4), click the Next button.

The Upload activation page opens.

22

R591969 /22 Barco CTRL--- Page 23 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–21

10. Drag & drop your activation file into the upload box, or click the box to browse to your file.

The system will show you that the activation was successful.

[Abbildung nur im Original-PDF enthalten]

Image 3–22

11. Click the Next button to continue.

### 3.2.8 Set up Server redundancy

This section will not be visible if you have activated a license without support for Server redundancy. In this case, please continue with “Extreme fabric integration”, page 28.

For more detailed information, please refer to “Server redundancy”, page 155.

The Server redundancy page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–23

CAUTION: Do NOT skip this step!

You must set up Server redundancy before adding any other devices (encoders/decoders) to your system.

R591969 /22 Barco CTRL

23--- Page 24 ---

CTRLsystem setup

While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

The following flow is only an example!

The interface will guide you through all the necessary steps to set up Server redundancy.

To successfully set up Server redundancy, follow these steps:

1. As the three servers are not on the same version, you need to upgrade them first.

Tip: The server cards will show device details, such as the IP and MAC addresses as well as the installed Barco CTRL version.

a) Click the Upgrade servers button.

The Upload file page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–24

b) Click the Upload file button and select the desired upgrade file.

The upgrade file is being uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 3–25

c) Wait for the file to be uploaded and verified.

The interface will show that the upload was successful.

24

R591969 /22 Barco CTRL--- Page 25 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–26

d) Click the Next button to continue.

The current server situation will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 3–27

Note: First we will upgrade the current primary server.

e) Click the Upgrade to X button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 3–28

Note: As this was the primary server, the Barco CTRL will reboot and you will need to log in again.

After a successful login, the set up will start from the Language page again.

R591969 /22 Barco CTRL

25--- Page 26 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–29

f) Select your desired interface language from the drop-down list again.
g) Click the **Set language** button to continue.
h) Skip though the next pages to arrive back at the **Server redundancy** page.

[Abbildung nur im Original-PDF enthalten]

Image 3–30

i) Click the **Upgrade servers** button to resume.

The interface will confirm that the upgrade file is still uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 3–31

j) Click the **Next** button to continue.

The current server situation will be shown.

26

R591969 /22 Barco CTRL--- Page 27 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–32

k) Click the Upgrade to X button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 3–33

The interface will show that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 3–34

l) Click the Done button to complete the server upgrades.

The interface will show that all servers are running the same version and Server redundancy is ready to be activated.

[Abbildung nur im Original-PDF enthalten]

Image 3–35

R591969 /22 Barco CTRL

27--- Page 28 ---

CTRLsystem setup

2. Click the **Edit arbiter selection** button to choose which server should act as the Arbiter of the Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 3–36

Note: The Arbiter does not contain any data of the Barco CTRL system itself and is only in charge of the redundancy.

3. When you have set your server roles as desired, click the **Activate** button.
4. Wait for the system to activate Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 3–37

The system will show you that the activation was successful.

Caution: Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

Note: If you see the **Reactivate redundancy** message three times along with a **red error banner** after configuring Server redundancy you need to follow these steps:

- Refresh the page 2–3 times.
If you still see the same situation:
- Power off all three servers and start over.

### 3.2.9 Extreme fabric integration

This section will not be visible if you have activated a license without support for Extreme fabric integration.

In this case, please continue with “Install your public certificate”, page 30

For more detailed information, please refer to “Extreme fabric integration”, page 285.

28

R591969 /22 Barco CTRL--- Page 29 ---

CTRLsystem setup

The Fabric Attach page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–38

1. Enable or disable Extreme fabric integration via the toggle button.
2. Select the desired protocol:

- Basic: Connection without authentication via security key.
- Secure: Connection with authentication via security key.

3. In case of Secure:

a) Enter the security authentication key provided by Extreme networks.

Warning: The Extreme Fabric passkey is owned and managed by the customer or their network partner.

Barco does not generate or distribute this passkey. Customers must obtain the passkey from their Extreme Fabric administrator and enter it into CTRLsystem. CTRLsystem provides a secure input field for this purpose and validates that the entry is a correctly formatted 64-character hexadecimal string. Customers are fully responsible for ensuring the passkey entered into CTRLsystem matches the one configured on their Extreme Fabric infrastructure. An incorrect or mismatched passkey will result in CTRL devices being denied network access by the Extreme switch.

[Abbildung nur im Original-PDF enthalten]

Image 3–39

Note: The key must consist of 64 hex characters.

b) Click the Next button to continue.
c) Confirm that the key is correct.

[Abbildung nur im Original-PDF enthalten]

Image 3–40

The setup flow will continue.

R591969 /22 Barco CTRL

29--- Page 30 ---

CTRLsystem setup

4. In case of Basic: Click the Next button to continue.

The setup flow will continue.

### 3.2.10 Install your public certificate

The Public certificate wizard opens on page 1 Public certificate type.

[Abbildung nur im Original-PDF enthalten]

Image 3–41

You can also choose to do this later. In this case you can skip this section and continue with “Add devices to CTRLsystem”, page 31.

1. Select the type of certificate you want to install.

Tip: In this example we will install a CA-signed certificate.

Page 2 Download CSR opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–42

2. Enter your fully qualified domain name.
3. Click the Download CSR file button.

The certificate signing request (CSR) file will be downloaded to your local file system.

4. Create your signed certificate using the CSR file.

Caution: Barco cannot describe how to do this in detail as this is fully dependent on the individual customer and on the CA they have/use!

Note: The certificate file needs to meet the following requirements:

- PEM file format.
- X.509 certificate.
- Include the certificate signed by a trusted CA.
- Include any intermediate certificates in case of a trust chain to reach trusted CA.

5. Click the I already have a certificate button.

30

R591969 /22 Barco CTRL--- Page 31 ---

CTRLsystem setup

This opens the **Upload public certificate** page.

[Abbildung nur im Original-PDF enthalten]

Image 3–43

6. Drag & drop your certificate file into the upload box, or click the box to browse to your file.

The system will show you that the upload was successful.

7. Click the **Next** button to continue.

### 3.2.11 Add devices to CTRLsystem

The **Add devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–44

This page shows all the devices that were automatically discovered.

Please note that you should only add devices in batches of 5 devices maximum.

Your NGS-D440 encoders may go into sleep mode after not receiving a signal for 5 minutes.
In this case they will not show up on this page.

For more information, please refer to “NGS-D440 sleep / standby mode”, page 14.

You can edit the selection of devices by clicking the **Edit selection** button.

You can also edit the Encoder network properties (multicast range, TTL, MTU) by clicking the **Edit multicast range** link.

Please be aware that Barco CTRL needs a total of five (5) multicast IP addresses **per** encoder!
For more information, please refer to “Encoder network properties”, page 149.

1. Click the **Next** button to continue.

The CTRLsystem dashboard opens.

R591969 /22 Barco CTRL

31--- Page 32 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–45

### 3.2.12 Upgrade CTRLsystem

For information on how to upgrade a high availability system as a whole to the latest version, please refer to:

- High availability system running Barco CTRL version 1.6.0 or below: “Upgrade a high availability system”, page 177
- High availability system running Barco CTRL version 1.7.0 or above: “How to upgrade CTRLsystem (Server redundancy)”, page 78

To upgrade CTRLsystem to the latest version, follow these steps:

1. Download the latest Barco CTRL upgrade file from the secured Barco website: https://www.barco.com/en/support/barco-ctrl
2. Select Settings from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 3–46

The Settings menu opens with the Upgrade page already selected.

[Abbildung nur im Original-PDF enthalten]

Image 3–47

3. Click the Upgrade button.

The Upload file page opens.

32

R591969 /22 Barco CTRL--- Page 33 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–48

4. Click the **Upload file** button.
5. Browse to and select the desired upgrade file on your local file system.
6. Wait for the upgrade file to be uploaded and verified.

[Abbildung nur im Original-PDF enthalten]

Image 3–49

The system will show that the upgrade file was successfully uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 3–50

7. Click the **Next** button to upgrade CTRLsystem.

The **Upgrade server** page opens.

R591969 /22 Barco CTRL

33--- Page 34 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–51

8. Click the **Upgrade to X** button.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 3–52

9. Wait for the installation to complete.

CTRLsystem will reboot after the upgrade.

*Caution:* If the upgrade also included a new BIOS version the reboot will take longer than usual.
Do **NOT** reboot the system or any of its devices during this time!

For more information, please refer to the Barco CTRL Release Notes (R591983).

The **loading screen** of CTRLsystem opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–53

10. Wait until CTRLsystem is ready.

The **Sign In** page opens.

34

R591969 /22 Barco CTRL--- Page 35 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–54

#### 3.2.13 Automatic device upgrade

After you complete the initial setup and potential upgrade of CTRLsystem, your devices may complete an automatic upgrade sequence indicated by a blue input status (on encoders) and respective status messages (all devices).

This does only apply to newly added devices (for example after the initial setup)! Already configured devices need to be upgraded manually.

1. Wait for the devices to finish the upgrade.

This may take up to 90 seconds.

#### 3.2.14 Create your first wall

After you completed the initial setup of CTRLsystem and upgraded the system to the latest version, you can continue by creating your first video wall.

For more detailed information on wall creation as well as loop-through support, please refer to "Walls", page 115..

1. Click the Walls button on the CTRLsystem dashboard.

The CTRLsystem Walls page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 3–55

2. Click the Create wall button in the top right.

The wall creation page opens.

R591969 /22 Barco CTRL

35--- Page 36 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–56

3. Enter a name for the new video wall.

Once a name has been entered, the **Wall technology** can be selected.

[Abbildung nur im Original-PDF enthalten]

Image 3–57

Note: This cannot be changed later!

To change the Wall technology, you will need to delete the wall and create it again from scratch.

Note: Loop-through cabling is supported on LCD/RPC walls only!

4. Select the correct **Wall technology** for the video wall.

Once the wall technology has been selected, the **Wall geometry** and the **Display orientation** can be set.

[Abbildung nur im Original-PDF enthalten]

Image 3–58

5. Select the physical geometry of the video wall as well as the orientation of your display panels.

In the following example steps, the landscape orientation is used.

6. Click the **Next** button to continue.

The **Initial display check** page opens.

36

R591969 /22 Barco CTRL--- Page 37 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–59

7. Confirm that the Barco logo is visible on all displays of the video wall.

The **Output assignment** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–60

8. Assign the numbered outputs to each decoder as shown on the wall:

a) Select the SAN-050 decoder by the number visible on the wall.

The available outputs of that decoder will show up, and one is already highlighted automatically.

[Abbildung nur im Original-PDF enthalten]

Image 3–61

b) On the Output configuration canvas, click the display on which the highlighted output is shown on the physical wall.

R591969 /22 Barco CTRL

37--- Page 38 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–62

c) Choose the next output and place it adjacent to the last placed output.

Note: All decoder output areas need to be rectangular in shape!

[Abbildung nur im Original-PDF enthalten]

Image 3–63

d) Repeat step (c) until all outputs of the decoder are used.

Note: All decoder output areas need to be rectangular in shape!

[Abbildung nur im Original-PDF enthalten]

Image 3–64

e) Repeat steps (a) to (c) for all remaining decoders (if any).

Note: Please note that all outputs of a SAN-050 decoder, that are connected to the wall, must be used.

When all outputs have successfully been assigned, the system will show that the wall has been completed.

38

R591969 /22 Barco CTRL--- Page 39 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–65

9. Click the Next button to continue.

The Audio page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–66

10. Select the audio master (if any) for your wall.

Note: On a single decoder wall, there is only one device to choose from.

11. Select the desired audio output from the dropdown list.

Tip: Any output that has audio playing is indicated by a speaker icon ( ).

[Abbildung nur im Original-PDF enthalten]

Image 3–67

If no audio is needed, you can select the No audio option.

12. Click the Next button to continue.

The Wall details page opens, showing you all settings of the newly created wall.

R591969 /22 Barco CTRL

39--- Page 40 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–68

Here you can also change the following settings:

- Scale

Adjust the size for all source names on this wall.

- Keep output signal

Wall will continue to operate even if the display cable is not detected.

This helps avoid situations where walls or desks unexpectedly stop showing content due to intermittent or non-standard hotplug behavior in the cabling chain.

13. Click the Finish button to complete the setup.

The new wall is now shown on the CTRLsystem Walls page and available in CTRLwall.

### 3.2.15 Create your first desk

After you completed the setup of your first video wall, you can continue by creating your first operator desk. In this example we are creating a desk with a single SAN-050 decoder and multiple displays.

For information about other desk types, please refer to “Create desks”, page 129.

1. Click the Desks button on the CTRLsystem dashboard.

The CTRLsystem Desks page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 3–69

2. Click the Create Desk button in the top right of the interface.

The desk creation page opens.

40

R591969 /22 Barco CTRL--- Page 41 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–70

3. Enter a name for the new operator desk.
4. Click the **Next** button to continue.

The **Initial display check** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–71

5. Confirm that the Barco logo is visible on all displays of the desk.

The **Output configuration** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–72

6. Select the output number at the bottom that corresponds with the number shown on a respective display of the desk and place it.

R591969 /22 Barco CTRL

41--- Page 42 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–73

Tip: When you select a second output of a SAN-050 decoder you can choose where in relation to output #1 it is located (left, right, top, or bottom).

[Abbildung nur im Original-PDF enthalten]

Image 3–74

7. Recreate the physical setup of your desk.

Caution: The following restrictions on the layout of a desk apply:

- No displays on the same SAN-050 decoder placed diagonally from each other.
- Multiple displays of the same SAN-050 decoder must always be in contact with each other.
- Multiple displays of the same SAN-050 decoder must always have the same size and resolution.

Tip: A minimap in the bottom right helps you navigate larger desk setups.

[Abbildung nur im Original-PDF enthalten]

Image 3–75

8. Adjust the screen orientation and EDID as desired.

Note: CTRLsystem will prevent the creation of desks with timing combinations unsupported by the used decoders.

Note: All displays connected to any single SAN-050 decoder need to be in the same orientation. To mix display orientations on a desk, you need to make use of multiple SAN-050 decoders.

42

R591969 /22 Barco CTRL--- Page 43 ---

CTRLsystem setup

Tip: The physical size of the screen (in inches) can be manually set if it cannot be automatically detected.

9. Click the Next button to continue.

The Audio and interaction page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–76

10. Select the correct interaction or audio master for the desk.

Note: On a single SAN-050 desk, there is only one device to choose from.

Tip: CTRLdesk supports touch screen interaction for RDP sources.

- Only one touch screen per desk.
- The touch screen must be the main display of the primary SAN-050 decoder.

Note: Microphone and camera are only supported on UC&C sources.

11. Select the desired audio output from the dropdown list.

Tip: Any output that has audio playing is indicated by a speaker icon ( ).

[Abbildung nur im Original-PDF enthalten]

Image 3–77

If no audio is needed, you can select the No audio option.

12. Click the Next button to continue.

The Desk details page opens, showing you all settings of the newly created desk.

R591969 /22 Barco CTRL

43--- Page 44 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–78

Here you can also toggle the following settings:

- CTRLdesk UI

Turn the CTRLdesk interface off to use a custom API-controlled interface.

CTRLdesk operators can still work with their current sources/perspectives but will be unable to open the CTRLdesk console to open more sources/perspectives.

- Stay signed in

Keeps the session active until a manual logout is performed.

CTRLdesk operators do not need to sign in again manually after these events:

- Token expiration
- Desk reboot
- HDMI disconnect (single device desks)
- Output configuration page opened in CTRLsystem

- Keep output signal

Desk will continue to operate even if the display cable is not detected.

This helps avoid situations where walls or desks unexpectedly stop showing content due to intermittent or non-standard hotplug behavior in the cabling chain.

13. Click the Finish button to complete the setup.

The new desk will appear on the CTRLsystem Desks page.

### 3.2.16 Create your first source

After creating your first wall and desk, you can now create your first source.

In this example we are creating a singlehead Barco encoder source.

For information about other source types, please refer to “Source types overview”, page 83.

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 3–79

44

R591969 /22 Barco CTRL--- Page 45 ---

CTRLsystem setup

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–80

3. Select **Encoder** from the source type selection page.

The source creation wizard opens on page 1 “*Name*”.

[Abbildung nur im Original-PDF enthalten]

Image 3–81

4. Enter a name for the new source.
5. Select the **Singlehead** option.
6. Click the **Next** button to continue.

Page 2 “*Composition*” opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–82

7. Select a device for your source.

You can press a device’s identify button to have it be highlighted in the list or you can search for a device’s serial number via the search field.

Thumbnails of the available outputs of the device will be shown.

R591969 /22 Barco CTRL

45--- Page 46 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–83

8. Select which output of the device should be used for this source.

A thumbnail of the selected output will be placed on the canvas.

[Abbildung nur im Original-PDF enthalten]

Image 3–84

Tip: You can change the output's resolution and orientation, identify its device, or remove it from the canvas via the kebab menu (R) in the top right corner of the thumbnail.

Caution: Make sure to only select resolutions that are supported by the source machine!

Note: Make sure to set the correct orientation on your source device first.

a) To set custom encoder timings, select the Custom timing option from the drop-down list.

The Custom encoder timing dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–85

b) Set the Width, Height, and Refresh rate as desired.
c) Click the Save button to apply the custom timing.

46

R591969 /22 Barco CTRL--- Page 47 ---

CTRLsystem setup

Tip: Custom timings also get saved to the list of timings, so you can easily select the same custom timing for future sources.

Note: If an encoder does not support a custom timing, an error will be shown and the timing will not be applied. It will still be saved to the list of timings, though.

9. Click the Next button to continue.

Page 3 "Interaction" opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–86

10. Toggle interaction on or off and select the desired audio output from the drop-down list.

Note: Interaction on encoder sources is only supported in CTRLdesk.

Note: CTRLdesk supports touch screen interaction for encoder sources.

- Mouse emulation must be disabled on the source machine.
- Multihead is not supported.

Tip: The interface will show whether or not the device has keyboard and mouse connected.

11. Click the Next button to continue.

The Source details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–87

12. Check the source details and edit them as needed.

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 3–88

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

R591969 /22 Barco CTRL

47--- Page 48 ---

CTRLsystem setup

For more information on **Source exclusivity**, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

**For NGS-D320 only:** Select the **Stream profile** from the drop-down list.

[Abbildung nur im Original-PDF enthalten]

Image 3–89

**13.** Click the **Create another** button to create another encoder source.

or

Click the **Finish** button to complete the setup.

The new source will appear on the CTRLsystem **Sources** page as well as in CTRLwall & CTRLdesk.

### 3.2.17 Set up external user management

There is only one local user per default: **admin**

This user does **not** have the operator role by default, so cannot access CTRLwall & CTRLdesk unless the role is manually assigned!

Please read the following information carefully:

- Only users of the **admin** group can access the user management.
- User credentials are stored **encrypted**.
- Admins **can** see a user’s email address or phone number but **no** passwords.
- While users are only able to change their passwords, admins are able to **remove** or **reset** user accounts.
- When a user account has been removed, the user will have **no access** to the system.

For more detailed information, please refer to “User management”, page 180.

For information on other external user management options, please refer to “External user management”, page 192.

Barco CTRL also comes with local user management. For more information, please refer to “Local user management”, page 180.

### How to add an external LDAP provider

1. Select **Settings** from the hamburger menu (🖨️).

48

R591969 /22 Barco CTRL--- Page 49 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–90

The **Settings** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–91

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–92

3. Click the **Connect LDAP** button in the *User federation* section.

The **LDAP connection** wizard opens on page one: *LDAP connection*.

R591969 /22 Barco CTRL

49--- Page 50 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–93

4. Select the desired encryption and fill out the fields as needed.

Please check the following screenshot on where to find the user DN (distinguishedName) in Microsoft AD:

[Abbildung nur im Original-PDF enthalten]

Image 3–94 This is an example configuration, the configuration of your own AD may look different.

For a detailed list of all the various fields, please refer to “LDAP user management”, page 192.

5. Click the **Next** button to continue.

Page 2 *User import* opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–95

6. Fill out the fields as needed.

*Tip:* You can hover over the little info icons (🖼️) to get more information about the various fields.

*Note:* You can manually import all users from the active directory by clicking the **Import users** button.

7. Click the **Next** button to continue.

Page 3 *Group import* opens.

50

R591969 /22 Barco CTRL--- Page 51 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–96

8. Fill out the fields as needed.

Tip: You can hover over the little info icons (🖼️) to get more information about the various fields.

Note: You can manually import all groups from the active directory by clicking the Import groups button.

9. Click the Next button to continue.

Page 4 Synchronization settings opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–97

10. Enable/Disable periodic synchronization and set the desired interval.
11. Click the Finish button to complete the LDAP configuration.

The external LDAP connection will be shown on the Users page.

[Abbildung nur im Original-PDF enthalten]

Image 3–98

# How to manually sync users and groups from an external LDAP provider

1. Select Settings from the hamburger menu (🖼️).

R591969 /22 Barco CTRL

51--- Page 52 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–99

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–100

2. Navigate to the Users tab on the left.

The Users page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–101

3. Select one of the following options from the kebab menu (ⓘ) of the external LDAP connection.

- Select to sync only the users and groups that have been changed (added/edited/removed) since the last sync: Sync changes
- Select to sync all users and groups: Sync all users

[Abbildung nur im Original-PDF enthalten]

Image 3–102

The system will show that the sync was successful.

52

R591969 /22 Barco CTRL--- Page 53 ---

CTRLsystem setup

### 3.2.18 Create your first permission

For more detailed information, please refer to “Source permissions”, page 227.

#### How to create and assign attributes

This example shows attributes for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 3–103

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–104

This page shows you all existing sources and the attributes from the various categories assigned to them.

3. Click the **Manage attributes** button.

The **Manage source attributes** page opens.

R591969 /22 Barco CTRL

53--- Page 54 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–105

This page shows your existing source attributes in their respective categories.

4. Click the plus icon (🖱️) after a category to create a new attribute.

Tip: You can also create nested attributes by clicking the plus icon (🖱️) after an existing attribute. The icon will appear when you hover over an existing attribute.

Tip: You can expand existing nested attributes by clicking the arrow (🖱️) in front of them.

The attribute name field opens.

5. Enter a name for the new attribute.
6. Either hit the Enter key or click outside the name field to finish creating the attribute.

The new attribute is shown on the Manage source attributes page.

7. Navigate back to the Organize tab of the Sources page via the breadcrumb navigation in the top left.

The Organize tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–106

This page now shows you all existing sources and the attributes from the various categories assigned to them.

8. Click the cell of a category column on a source that you want to assign an attribute.

The Assign attribute dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–107

54

R591969 /22 Barco CTRL--- Page 55 ---

CTRLsystem setup

9. Select the attribute from this category that you want to assign to this source.
10. Click the **Save and close** button.

The dialog closes and the source will now show the assigned attribute.

[Abbildung nur im Original-PDF enthalten]

Image 3–108

A source can only have one attribute in each category. If you select a different attribute, the original one will get replaced.

To un-assign attributes, simply open the **Assign attribute** dialog again and **uncheck** the attribute you want to remove from the source.

## How to create and assign permissions

This example shows the steps for groups, but roles and users follow the same principle:

1. Click the **Permissions** button on the CTRLsystem dashboard.

The **Permissions** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–109

This page shows all current groups, roles, or users with their respective permissions.

2. Click the **Create permission** button in the top right.

The permission creation page opens.

R591969 /22 Barco CTRL

55--- Page 56 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–110

3. Select **Groups** to create and assign permissions to user groups.
The list of current groups opens.
4. Select the group you want to create a permission for.
Tip: You can search for specific groups via the search field.
5. Click the **Next** button to continue.
The **Add permission** wizard opens on page 1 “*Action*”.

[Abbildung nur im Original-PDF enthalten]

Image 3–111

6. Select the desired **Action** of the new permission:
- **View:**
  - View sources on a desk.
  - Publish sources on a wall.
- **Interact:**
  - View sources on a desk.
  - Publish sources on a wall.
  - Interact with sources.
7. Click the **Next** button to continue.
Page 2 “*Sources*” opens.

56

R591969 /22 Barco CTRL--- Page 57 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–112

8. Select all desired source attributes to add to this new permission.

Tip: OR logic is used when you select multiple attributes from the same category. AND logic is used when you select attributes from different categories.

Note: When you select an attribute that has child attributes, those will also be added to the permission.

9. Select the All sources button in the top left to give the group unrestricted access to all current and future sources.
10. Click the Next button to continue.

Page 3 "Workplaces" opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–113

11. Select all desired workplace attributes (walls/desks) to add to this new permission.

Tip: OR logic is used when you select multiple attributes from the same category. AND logic is used when you select attributes from different categories.

Note: When you select an attribute that has child attributes, those will also be added to the permission.

or

Select the All workplaces button in the top left to give the group unrestricted access to all current and future walls and desks.

12. Click the Finish button to save the new permission.

The list of current permissions for this group opens.

R591969 /22 Barco CTRL

57--- Page 58 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–114

13. Click the + Add permission button to create another permission for the same group.

or

Click the Save button to save any changes made to the permissions.

### 3.2.19 Take your first server backup

1. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 3–115

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–116

2. Navigate to the Maintenance tab on the left.

The Maintenance page opens.

58

R591969 /22 Barco CTRL--- Page 59 ---

CTRLsystem setup

[Abbildung nur im Original-PDF enthalten]

Image 3–117

3. Click the **Create backup** button.

The backup will be saved on the server and shown in the list.

[Abbildung nur im Original-PDF enthalten]

Image 3–118

4. Select **Download** from the kebab menu (⊞) of the backup.

The **Download backup** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–119

5. Enter a password to secure the backup file.
6. Click the **Download** button.

The backup will be downloaded as a *.tar archive.

7. Transfer the backup file to a secure location.

Congratulations, you successfully set up CTRLsystem!.

R591969 /22 Barco CTRL

59--- Page 60 ---

CTRLsystem setup

60

R591969 /22 Barco CTRL--- Page 61 ---

# CTRLsystem interface

# 4

4.1 CTRLsystem pages 62
4.2 CTRLsystem menus 64
4.3 Change CTRLsystem interface language 66

R591969 /22 Barco CTRL

61--- Page 62 ---

CTRLsystem interface

## 4.1 CTRLsystem pages

### Dashboard

The dashboard of CTRLsystem lets you access all the devices in your system and shows you the respective statuses.

[Abbildung nur im Original-PDF enthalten]

Image 4–1

### Sources page

The Sources page of CTRLsystem lets you access all the input sources in your system and shows you the respective statuses.

Hovering over an item on the list will show additional information or menu options, while the Search & Filter bar lets you quickly find exactly the source you are looking for.

[Abbildung nur im Original-PDF enthalten]

Image 4–2

### Walls page

The Walls page of CTRLsystem lets you access all the video walls in your system and shows you the respective statuses.

Hovering over an item on the list will show additional information or menu options, while the Search & Filter bar lets you quickly find exactly the wall you are looking for.

[Abbildung nur im Original-PDF enthalten]

Image 4–3

62

R591969 /22 Barco CTRL--- Page 63 ---

CTRLsystem interface

## Desks page

The Desks page of CTRLsystem lets you access all the operator desks in your system and shows you the respective statuses.

Hovering over an item on the list will show additional information or menu options, while the Search & Filter bar lets you quickly find exactly the desk you are looking for.

[Abbildung nur im Original-PDF enthalten]

Image 4–4

## Users page

The Users page of CTRLsystem lets you access the user management.

[Abbildung nur im Original-PDF enthalten]

Image 4–5

## Permissions page

The Permissions page of CTRLsystem lets you access the permission system.

[Abbildung nur im Original-PDF enthalten]

Image 4–6

## Status icons

|  Icon | Description  |
| --- | --- |
|   | Device offline or source disabled.  |
|   | No cable connected.  |

R591969 /22 Barco CTRL

63--- Page 64 ---

CTRLsystem interface

|  Icon | Description  |
| --- | --- |
|  Ⓜ | Online.  |
|  Ⓜ | Error.  |
|  Ⓜ | Device offline.  |
|  Ⓜ | Manual upgrade required.  |
|   | Source / Wall / Desk unavailable.  |
|   | Source / Wall / Desk available.  |
|   | Source / Wall / Desk action required Hover over the status to find out what action is required.  |

## 4.2 CTRLsystem menus

Hamburger menu

[Abbildung nur im Original-PDF enthalten]

Image 4–7

The hamburger menu (≡) in the top right of the interface consists of the following entries:

|  Menu entry | Description  |
| --- | --- |
|  User | Shows the currently logged in user.  |
|  CTRLwall | Opens the CTRLwall application that lets you populate your walls with sources and compositions. Please note that CTRLwall is only accessible for users with the **operator** role. The default *admin* user does **not** have this role (See “User management”, page 180).  |
|  Settings | Opens the CTRLsystem Settings menu that offers a variety of options such as Upgrade, or Security, among others. For more information, please refer to the section below.  |
|  Language | Opens the Language Selection dialog to change the CTRLsystem interface language. For more information, please refer to “Change CTRLsystem interface language”, page 66.  |
|  Logout | Logs the current user out of the system and brings up the Log In page again.  |

64

R591969 /22 Barco CTRL--- Page 65 ---

CTRLsystem interface

## Settings menu

[Abbildung nur im Original-PDF enthalten]

Image 4–8

The Settings menu consists of the following pages:

|  Settings page | Options  |
| --- | --- |
|  **Upgrade** | - **Upgrade Barco CTRL** For more information, please refer to “Upgrade”, page 74. - **View Release history**  |
|  **Devices** | - **Server management** For more information, please refer to “Server reboot”, page 291. For more information, please refer to “Factory reset”, page 299. - **Server redundancy** For more information, please refer to “Server redundancy”, page 155. - **Gateway management** For more information, please refer to “Gateway management”, page 281. - **Add new devices** For more information, please refer to “Add devices”, page 139. - **Encoder network properties** For more information, please refer to “Encoder network properties”, page 149. - **Fabric Attach** For more information, please refer to “Extreme fabric integration”, page 285.  |
|  **CTRLdesk** | - **Locked layout** For more information, please refer to “Lock layouts on CTRLdesk”, page 287. - **Shortcuts** For more information, please refer to “CTRLdesk keyboard shortcuts”, page 289.  |
|  **Maintenance** | - **Backup** For more information, please refer to “Server backups”, page 292. - **Support file & Detailed logging** For more information, please refer to “Download support files”, page 150. - **System event logging** For more information, please refer to “System event log streaming”, page 266. - **Diagnostics** For more information, please refer to “System supervision via the Diagnostics page”, page 247.  |
|  **Security** | - **Change your password** For more information, please refer to “Change password”, page 71. - **Public certificate** For more information, please refer to “Public certificates”, page 248. - **User trust store certificates** For more information, please refer to “User trust store certificates”, page 255.  |

R591969 /22 Barco CTRL

65--- Page 66 ---

CTRLsystem interface

|  Settings page | Options  |
| --- | --- |
|   | - **Audit event logging** For more information, please refer to “Audit event logging”, page 257. - **Brute force detection & Password policy** For more information, please refer to “General user management operations”, page 218. - **Encoder encryption** For more information, please refer to “Encoder encryption”, page 241. - **Only allow devices with factory-installed certificates** For more information, please refer to “Device security control”, page 243.  |
|  API | - **Documentation** For more information, please refer to “API documentation”, page 308. - **API clients** For more information, please refer to “API client management”, page 309.  |
|  Users | - **User federation** For more information, please refer to “LDAP user management”, page 192.  |
|  Regional | - **Date & Time** For more information, please refer to “Date & time settings”, page 72.  |
|  License & Activation | - **Update entitlement** - **Software coverage** - **Overview** For more information, please refer to “Licensing”, page 301.  |
|  About | - **Legal information** For more information, please refer to “View legal information”, page 73.  |

### 4.3 Change CTRLsystem interface language

Per default, the language is set to match the current browser language, if possible.

CTRLsystem supports a number of different interface languages that can be easily selected:

1. Select **Language** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 4–9

The **Language Selection** dialog opens.

66

R591969 /22 Barco CTRL--- Page 67 ---

CTRLsystem interface

[Abbildung nur im Original-PDF enthalten]

Image 4–10

2. Select the desired language from the drop-down list.

Tip: The following languages are available: German, English, Spanish, French, Italian, Dutch.

3. Click the Save button to apply the selected language.

R591969 /22 Barco CTRL

67--- Page 68 ---

CTRLsystem interface

68

R591969 /22 Barco CTRL--- Page 69 ---

# CTRLsystem
standard operations

# 5

5.1 CTRLsystem ... 70
5.2 Sources ... 83
5.3 Walls ... 115
5.4 Desks ... 129
5.5 Devices ... 139
5.6 Download support files ... 150

R591969 /22 Barco CTRL

69--- Page 70 ---

CTRLsystem standard operations

## 5.1 CTRLsystem

### 5.1.1 Access

You can access CTRLsystem running in your system by following these steps:

1. Open your internet browser.

Note: Barco CTRL supports Google Chrome, Microsoft Edge, and Mozilla Firefox. Make sure your browser is updated to the latest version.

Tip: CTRLsystem works in full HD resolution at a zoom level of 100%.

2. Enter the DNS name you have configured in your network setup to access the server where CTRLsystem is running on.

The loading screen of CTRLsystem opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–1

3. Wait until CTRLsystem is ready.

This may take between 3 to 5 minutes on the first launch or after a factory reset of the server.

Caution: Do NOT restart the system while Barco CTRL is loading!

The Sign In page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–2

4. Log in with valid credentials.

Note: Only users with the admin role can access CTRLsystem.

Note: CTRLsystem comes with a login timeout feature that requires a refresh of the page after a time of inactivity before a login is possible again.

5. If this is your first time accessing CTRLsystem or you just executed a factory reset of the server:

- The First Time Setup wizard will guide you through the necessary steps.

70

R591969 /22 Barco CTRL--- Page 71 ---

CTRLsystem standard operations

For more information, please refer to “CTRLsystem setup”, page 13.

- If not, The CTRLsystem dashboard opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–3

CTRLsystem comes with an auto-logout feature that kicks in after a time of inactivity.
For detailed information on the auto-logout, please refer to the Barco CTRL Features &
Specifications document (R591954).

### 5.1.2 Change password

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 5–4

The **Settings** menu opens on the **Upgrade** page.

[Abbildung nur im Original-PDF enthalten]

Image 5–5

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

R591969 /22 Barco CTRL

71--- Page 72 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–6

3. Click the **Change password** button in the *Change your password* section.

The re-authentication page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–7

4. Re-authenticate yourself with the current valid credentials.

*Tip:* The username **admin** is already filled in.

The **Update password** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–8

5. Set and confirm a new password.
6. Click the **Submit** button to confirm your change.

The password will be updated.

### 5.1.3 Date & time settings

1. Select **Settings** from the hamburger menu (🖼️).

72

R591969 /22 Barco CTRL--- Page 73 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–9

The Settings menu opens on the Upgrade page.

[Abbildung nur im Original-PDF enthalten]

Image 5–10

2. Navigate to the Regional tab on the left.

The Regional page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–11

3. Set the time zone and the clock format as desired.

#### 5.1.4 View legal information

1. Select Settings from the hamburger menu (☐).

R591969 /22 Barco CTRL

73--- Page 74 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–12

The Settings menu opens on the Upgrade page.

[Abbildung nur im Original-PDF enthalten]

Image 5–13

2. Navigate to the About tab on the left.

The About page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–14

- Click the link End-user license agreement to read the Barco CTRL EULA.
- Click the link Product privacy statement to read the Barco CTRL privacy information.

### 5.1.5 Upgrade

Generally versions can be skipped in Barco CTRL.

For detailed upgrade path information, always refer to the latest Release Notes (R591983).

Before attempting an upgrade it is recommended to take a backup of your system.

For more information on how to take and restore backups, please refer to “Server backups”, page 292.

74

R591969 /22 Barco CTRL--- Page 75 ---

CTRLsystem standard operations

For information on how to upgrade a high availability system running version 1.6.0 or below, please refer to “Upgrade a high availability system”, page 177.

CAUTION: If the upgrade also included a new BIOS version the reboot once the upgrade is complete will take longer than usual.

Do NOT reboot the system or any of its devices during this time!

For more information, please refer to the Barco CTRL Release Notes (R591983).

### 5.1.5.1 How to upgrade CTRLsystem (single server)

To upgrade CTRLsystem to the latest version, follow these steps:

1. Download the latest Barco CTRL upgrade file from the secured Barco website: https://www.barco.com/en/support/barco-ctrl
2. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 5–15

The Settings menu opens with the Upgrade page already selected.

[Abbildung nur im Original-PDF enthalten]

Image 5–16

3. Click the Upgrade button.

The Upload file page opens.

R591969 /22 Barco CTRL

75--- Page 76 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–17

4. Click the **Upload file** button.
5. Browse to and select the desired upgrade file on your local file system.
6. Wait for the upgrade file to be uploaded and verified.

[Abbildung nur im Original-PDF enthalten]

Image 5–18

The system will show that the upgrade file was successfully uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 5–19

7. Click the **Next** button to upgrade CTRLsystem.

The **Upgrade server** page opens.

76

R591969 /22 Barco CTRL--- Page 77 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–20

8. Click the **Upgrade to X** button.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 5–21

9. Wait for the installation to complete.

CTRLsystem will reboot after the upgrade.

**Caution:** If the upgrade also included a new BIOS version the reboot will take longer than usual.
Do **NOT** reboot the system or any of its devices during this time!

For more information, please refer to the Barco CTRL Release Notes (R591983).

The **loading screen** of CTRLsystem opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–22

10. Wait until CTRLsystem is ready.

The **Sign In** page opens.

R591969 /22 Barco CTRL

77--- Page 78 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–23

After CTRLsystem has been upgraded you can manually upgrade the devices within the system as well.

After completing an upgrade it is recommended to take a backup of your system.
For more information on how to take and restore backups, please refer to “Server backups”, page 292.

### 5.1.5.2 How to upgrade CTRLsystem (Server redundancy)

These steps will only work for systems and servers running Barco CTRL version 1.7 or later.
The interface will let you know if a server is running a version below 1.7 and will guide you on how to upgrade them manually.
For more information, please refer to “Upgrade a high availability system”, page 177.

To upgrade CTRLsystem to the latest version, follow these steps:

1. Download the latest Barco CTRL upgrade file from the secured Barco website: https://www.barco.com/en/support/barco-ctrl
2. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 5–24

The Settings menu opens with the Upgrade page already selected.

78

R591969 /22 Barco CTRL--- Page 79 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–25

3. Click the **Upgrade** button.

The **Upload file** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–26

4. Click the **Upload file** button.
5. Browse to and select the desired upgrade file on your local file system.
6. Wait for the upgrade file to be uploaded and verified.

[Abbildung nur im Original-PDF enthalten]

Image 5–27

The system will show that the upgrade file was successfully uploaded.

R591969 /22 Barco CTRL

79--- Page 80 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-28

7. Click the **Next** button to start upgrading your Barco CTRL servers.

The **Upgrade servers** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-29

8. Click the **Upgrade to X** button on the first server to upgrade (usually the Arbiter).

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 5-30

The interface will show that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 5-31

80

R591969 /22 Barco CTRL--- Page 81 ---

CTRLsystem standard operations

9. Click the **Upgrade to X** button on the next server to upgrade (usually the Secondary server).

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 5–32

The interface will show that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 5–33

10. Click the **Upgrade to X** button on the last server to upgrade (usually the Primary server).

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 5–34

11. Wait for the installation to complete.

CTRLsystem will reboot after the upgrade.

**Caution:** If the upgrade also included a new BIOS version the reboot will take longer than usual.

Do **NOT** reboot the system or any of its devices during this time!

For more information, please refer to the Barco CTRL Release Notes (R591983).

The **loading screen** of CTRLsystem opens.

R591969 /22 Barco CTRL

81--- Page 82 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–35

12. Wait until CTRLsystem is ready.

The Sign In page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–36

After CTRLsystem has been upgraded you can manually upgrade the devices within the system as well.

After completing an upgrade it is recommended to take a backup of your system.
For more information on how to take and restore backups, please refer to “Server backups”, page 292.

### 5.1.5.3 How to upgrade devices

For systems being upgraded from version 1.5.0 or earlier, a monitor must be connected to SAN-050 devices during the upgrade!

For systems being upgraded from version 1.6.0 or later, a monitor is not required for the upgrade

The notification bell (🔗) in the top right will show that devices are ready to be upgraded.

1. Click the notification to open the corresponding page (Source / Wall / Desk).

The devices that can be upgraded will show an Upgrade (🔗) button.

2. Click the Upgrade button to manually start the upgrade process of the devices.

Note: Desks and walls can only be upgraded as a single entity.

Wait for the devices to come back online.

82

R591969 /22 Barco CTRL--- Page 83 ---

CTRLsystem standard operations

## 5.2 Sources

### 5.2.1 Source types overview

[Abbildung nur im Original-PDF enthalten]

Image 5–37

The following source types are available in Barco CTRL:

- Encoder

AV cabled source. Supports single- and multihead encoding.

- Web

Source from a web URL.

- Camera

3rd party encoded source.

- Desktop

Virtual Desktop Infrastructure (VDI) source.

Divided into RDP and VNC sources.

These source types are divided into two categories:

|  Category | Description | Available sources | Restrictions  |
| --- | --- | --- | --- |
|  Common sources | Content for a common view that works with a generic account and shared data. | Encoder, Web, Camera, Desktop | Can be used in CTRLdesk & CTRLwall.  |
|  Personal sources | Content for a personal environment with user specific passwords, browser history, cookies, etc. | Web, RDP | Can only be used in CTRLdesk.  |

Personal web sources feature UC&C support for CTRLdesk.

# Example of a personal web source in CTRLdesk:

The system contains a personal web source of an online video platform.

Operator A opens the source on their desk and starts playing a video.

Operator B now also opens the source but will not see the video being played by operator A, instead they will see the base URL as configured in the web source.

Operator B can now interact with the same source completely independent of operator A.

The operator's browser profile will follow the operator for personal web sources.

The category of a source is shown in the Sources panel of CTRLdesk.

R591969 /22 Barco CTRL

83--- Page 84 ---

CTRLsystem standard operations

Please note that in order to make use of Common web sources and RDP sources within Barco CTRL, you need to have a gateway set up.

For more information, please refer to “Gateway management”, page 281.

### 5.2.2 Exclusive sources (for CTRLdesk only)

Exclusive sources are not available in CTRLwall!

As a CTRLsystem administrator you can designate the type of Source exclusivity for interactive Barco encoder sources, common web sources, or VDI sources.

- Not exclusive

The source can be viewed and used by multiple operators at the same time. This is the default setting for all sources.

Visible in CTRLwall.

- Exclusive without observer mode

Only one operator can view and interact with a source at any point in time.

Not visible in CTRLwall.

- Exclusive with observer mode

Only one operator can interact with the source at any point in time. The operator that has exclusive access can decide whether to allow observers or not.

Not visible in CTRLwall.

Observers are operators that cannot interact with the source, but are able to view it.

### 5.2.3 Create sources

#### 5.2.3.1 Create Barco encoder sources

In case you want to utilize NGS-D440 sources in external, non Barco CTRL systems (such as Barco TransForm N), you first need to disable Encoder encryption before creating sources.

For more information, please refer to “Encoder encryption”, page 241.

This is not needed for NGS-D320 sources!

In case you want to use OpSpace devices in Barco CTRL, you first need to prepare them for migration (see the OpSpace Migration Guide (R5919691)) as well as lower the device security control in CTRLsystem.

For more information, please refer to “Device security control”, page 243.

### How to create singlehead encoder sources

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

84

R591969 /22 Barco CTRL--- Page 85 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–38

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–39

3. Select **Encoder** from the source type selection page.

The source creation wizard opens on page 1 “*Name*”.

[Abbildung nur im Original-PDF enthalten]

Image 5–40

4. Enter a name for the new source.
5. Select the **Singlehead** option.
6. Click the **Next** button to continue.

Page 2 “*Composition*” opens.

R591969 /22 Barco CTRL

85--- Page 86 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-41

7. Select a device for your source.

You can press a device's identify button to have it be highlighted in the list or you can search for a device's serial number via the search field.

Thumbnails of the available outputs of the device will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 5-42

8. Select which output of the device should be used for this source.

A thumbnail of the selected output will be placed on the canvas.

[Abbildung nur im Original-PDF enthalten]

Image 5-43

*Tip:* You can change the output's resolution and orientation, identify its device, or remove it from the canvas via the kebab menu (B) in the top right corner of the thumbnail.

*Caution:* Make sure to only select resolutions that are supported by the source machine!

*Note:* Make sure to set the correct orientation on your source device first.

a) To set custom encoder timings, select the **Custom timing** option from the drop-down list.

The **Custom encoder timing** dialog opens.

86

R591969/22 Barco CTRL--- Page 87 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–44

b) Set the Width, Height, and Refresh rate as desired.
c) Click the Save button to apply the custom timing.

Tip: Custom timings also get saved to the list of timings, so you can easily select the same custom timing for future sources.

Note: If an encoder does not support a custom timing, an error will be shown and the timing will not be applied. It will still be saved to the list of timings, though.

9. Click the Next button to continue.

Page 3 “Interaction” opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–45

10. Toggle interaction on or off and select the desired audio output from the drop-down list.

Note: Interaction on encoder sources is only supported in CTRLdesk.

Note: CTRLdesk supports touch screen interaction for encoder sources.

- Mouse emulation must be disabled on the source machine.
- Multihead is not supported.

Tip: The interface will show whether or not the device has keyboard and mouse connected.

11. Click the Next button to continue.

The Source details page opens.

R591969 /22 Barco CTRL

87--- Page 88 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–46

12. Check the source details and edit them as needed.

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–47

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

For more information on Source exclusivity, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

For NGS-D320 only: Select the Stream profile from the drop-down list.

[Abbildung nur im Original-PDF enthalten]

Image 5–48

13. Click the Create another button to create another encoder source.

or

Click the Finish button to complete the setup.

The new source will appear on the CTRLsystem Sources page as well as in CTRLwall & CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

## How to create multihead encoder sources

Multihead support with Barco CTRL requires the host PC, connected to the Barco encoder, to run one of the following operating systems:

- Windows 10 (with the Barco multihead filter driver (R330821) installed.
- Ubuntu 24.04 LTS

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

88

R591969 /22 Barco CTRL--- Page 89 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–49

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–50

3. Select **Encoder** from the source type selection page.

The source creation wizard opens on page 1 “*Name*”.

[Abbildung nur im Original-PDF enthalten]

Image 5–51

4. Enter a name for the new source.
5. Select the **Multihead** option.
6. Click the **Next** button to continue.

Page 2 “*Composition*” opens.

R591969 /22 Barco CTRL

89--- Page 90 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–52

7. Select devices for your source.

Caution: You cannot mix NGS-D320 and NGS-D440 devices in multihead sources!

You can press a device's identify button to have it be highlighted in the list or you can search for a device's serial number via the search field.

Thumbnails of the available outputs of the devices will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 5–53

8. Select which output of the devices should be used for this source.

Thumbnails of the selected outputs will be placed in the carousel at the bottom.

[Abbildung nur im Original-PDF enthalten]

Image 5–54

9. Click a thumbnail in the carousel to place it on the canvas.

90

R591969 /22 Barco CTRL--- Page 91 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–55

Tip: You can change the output's resolution and orientation, identify its device, or remove it from the canvas via the kebab menu (8) in the top right corner of the thumbnail.

Caution: Make sure to only select resolutions that are supported by the source machine!

Note: Make sure to set the correct orientation on your source device first.

a) To set custom encoder timings, select the Custom timing option from the drop-down list.

The Custom encoder timing dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–56

b) Set the Width, Height, and Refresh rate as desired.
c) Click the Save button to apply the custom timing.

Tip: Custom timings also get saved to the list of timings, so you can easily select the same custom timing for future sources.

Note: If an encoder does not support a custom timing, an error will be shown and the timing will not be applied. It will still be saved to the list of timings, though.

10. Arrange the thumbnails on the canvas as desired for your source using drag & drop.

R591969 /22 Barco CTRL

91--- Page 92 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–57

Tip: The sources snap together and feature guide lines as well.

11. Click the Next button to continue.

Page 3 “Interaction” opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–58

12. Select the audio and interaction master device for your source.

Note: Interaction on encoder sources is only supported in CTRLdesk.

Tip: The interface will show whether or not the device has keyboard and mouse connected.

13. Toggle interaction on or off and select the desired audio output from the drop-down list.

14. Click the Next button to continue.

The Source details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–59

15. Check the source details and edit them as needed.

92

R591969 /22 Barco CTRL--- Page 93 ---

CTRLsystem standard operations

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–60

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

For more information on Source exclusivity, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

For NGS-D320 only: Select the Stream profile from the drop-down list.

[Abbildung nur im Original-PDF enthalten]

Image 5–61

16. Click the Create another button to create another encoder source.

or

Click the Finish button to complete the setup.

The new source will appear on the CTRLsystem Sources page as well in CTRLwall & CTRLdesk as individual sources.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

### 5.2.3.2 Create 3rd party IP sources

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–62

2. Click the Create Source button in the top right.

The source type selection page opens.

R591969 /22 Barco CTRL

93--- Page 94 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–63

3. Select Camera from the source type selection page.

The source creation page opens.

4. Select which way of creating the source to use:

- Use the Camera Template mode: Continue with step #5.
- Use the Advanced mode: Continue with step #6.

5. Use the Camera Template mode:

[Abbildung nur im Original-PDF enthalten]

Image 5–64

a) Enter a name for the new source.
b) Select the Brand and Model of your camera.
c) Enter the IP-address and port of your camera.
d) Select the Protocol, Profile, and Channel to use.
e) Click the Next button to continue.

6. Use the Advanced mode:

[Abbildung nur im Original-PDF enthalten]

Image 5–65

a) Enter a name for the new source.
b) Enter the Stream URL.
c) Enter the desired Decoder options (optional).
For more information about decoder options, please refer to the KB article: 11920
d) Click the Next button to continue.

94

R591969 /22 Barco CTRL--- Page 95 ---

CTRLsystem standard operations

The **Authentication** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–66

7. Enter authentication details in case your camera supports this feature.

The **Source details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–67

8. Check the source details and edit them as needed.

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–68

Adjust the **pixel-based** crop as needed and click the **Apply** button to confirm the changes.

9. Click the **Create another** button to create another 3rd party IP source right away.

The wizard will refresh with the name cleared. The details will remain.

or

Click the **Finish** button to finish.

The new source will appear on the CTRLsystem **Sources** page as well as on CTRLwall & CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default *admin* user does not have this role (See “User management”, page 180).

### 5.2.3.3 Create web sources

#### How to create common web sources

1. Click the **Sources** button on the CTRLsystem dashboard.

R591969 /22 Barco CTRL

95--- Page 96 ---

CTRLsystem standard operations

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–69

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–70

3. Select **Web** from the *Common sources* category.

*Note:* Please note that in order to make use of **Common** web sources within Barco CTRL, you need to have a gateway set up.

For more information, please refer to “Gateway management”, page 281.

For more information on the different source categories, please refer to “Source types overview”, page 83.

The source creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–71

4. Enter a **name** for the new source.
5. Enter the source **URL**.

The **Performance level** selection appears.

96

R591969 /22 Barco CTRL--- Page 97 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–72

6. Select the type of web content this source will include.

- Low: Simple webpages, static content, limited interactions
- Medium: Occasional interactions
- High: Resource demanding webpages, fluent content, regular interactions

Note: The maximum amount of sources per gateway is higher for lower end web sources. For detailed information on the respective limits, please refer to the Barco CTRL Features & Specifications document (R591954)

7. Click the Next button to continue.

The source details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–73

8. Check the source details and edit them as needed.

Tip: Here you can also adjust the Inactivity timeout.

This controls the time of inactivity before a source will be closed on its respective gateway to free up space for other sources.

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–74

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

For more information on Source exclusivity, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

9. Click the Create another button to create another web source right away.

The page will refresh with the name cleared. The URL will remain.

or

R591969 /22 Barco CTRL

97--- Page 98 ---

CTRLsystem standard operations

Click the **Finish** button to finish.

The new source will appear on the CTRLsystem **Sources** page and on CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default *admin* user does not have this role (See “User management”, page 180).

## How to create personal web sources

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–75

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–76

3. Select **Web** from the **Personal sources** category.

*Tip:* The operator’s browser profile will follow the operator for personal web sources.

For more information on the different source categories, please refer to “Source types overview”, page 83.

The source creation page opens.

98

R591969 /22 Barco CTRL--- Page 99 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–77

4. Enter a name for the new source.
5. Enter the source URL.

Note: Microphone and camera access is only supported on UC&C web sources (see below).

Note: CTRLdesk supports touch screen interaction for personal web sources.

- Common web sources are not supported.

6. Click the Create another button to create another web source right away.

The page will refresh with the name cleared. The URL will remain.

or

Click the Finish button to finish.

The new source will appear on the CTRLsystem Sources page and on CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

### How to create UC&C sources for CTRLdesk

On multi device desks, UC&C sources can only be used on the master decoder.

Make sure that microphone and camera are correctly connected to the master decoder.

For more information, please refer to “Create desks”, page 129.

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–78

2. Click the Create Source button in the top right.

The source type selection page opens.

R591969 /22 Barco CTRL

99--- Page 100 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–79

3. Select Web from the Personal sources category.

Tip: The operator's browser profile will follow the operator for personal web sources.

For more information on the different source categories, please refer to "Source types overview", page 83.

The source creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–80

4. User the following settings:

a) Enter a Name for the source.
b) Enter the following source URL: https://teams.live.com/v2/
c) Enable the Microphone and camera access toggle.

Note: Microphone and camera access is only supported on the above URL.

5. Click the Finish button to finish.

The new source will appear on the CTRLsystem Sources page and on CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See "User management", page 180).

### 5.2.3.4 How to create RDP (Remote Desktop Protocol) sources

#### How to create singlehead RDP sources

Please note that in order to make use of RDP sources within Barco CTRL, you need to have a gateway set up.

For more information, please refer to "Gateway management", page 281.

The following two group policies must be enabled in Windows:

- Prioritize H.264/AVC444 graphics mode for Remote Desktop Connections
- Configure H.264/AVC hardware encoding for Remote Desktop Connections

100

R591969 /22 Barco CTRL--- Page 101 ---

CTRLsystem standard operations

CTRLdesk supports touch screen interaction for RDP sources.

- Multihead is not supported.

Some information about credentials on personal RDP sources:

- The credentials will be stored after successful login; no need to login again afterwards.
- The credentials remain stored as long as they are valid.
- The Login dialog will show a history of previously used credentials (username & source name).
- The credentials do **not** get saved to Barco CTRL backups!

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–81

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–82

3. For **common RDP sources**: Select **Desktop** from the *Common sources* section.

The desktop protocol selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–83

R591969 /22 Barco CTRL

101--- Page 102 ---

CTRLsystem standard operations

Select the **RDP** (Remote Desktop Protocol) option.

or

**For personal RDP sources:** Select **Desktop - RDP** from the *Personal sources* section.

The source creation page opens on the **PC connection** step.

[Abbildung nur im Original-PDF enthalten]

Image 5-84

4. Enter a name for the new source.
5. Enter the hostname or IP address of the virtual desktop source.

*Note:* By default the port 3389 is used. In case you need a different one, you can enter it here as well.

6. Click the **Next** button to continue.

**For common RDP sources:** The **Authentication** step opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-85

**For personal RDP sources:** The **Security** step opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-86

7. **For common RDP sources only:** Enter the username and password for the virtual desktop source.

102

R591969 /22 Barco CTRL--- Page 103 ---

CTRLsystem standard operations

Note: In case the source will use a machine local user (e.g. Test), it is important to note that either localhost\Test or $hostname\Test (where $hostname is the hostname of the windows machine) must be used!

Using Test or .\Test, is not sufficient in Barco CTRL!

No restrictions apply to domain users (except for those applied by Windows itself).

8. Select the desired encryption.

Note: In order to use TLS encryption on your RDP source, a user trust store certificate must be installed first.

For more information, please refer to "User trust store certificates", page 255.

9. Click the Next button to continue.

The Composition step opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–87

10. Click the Add display button to add your singlehead stream to the composition.

A default display with 1080p resolution will be added to the composition.

[Abbildung nur im Original-PDF enthalten]

Image 5–88

11. Optional: You can change the display resolution to match the host PC.

a) Click the display in the composition to show the list of available resolutions.

[Abbildung nur im Original-PDF enthalten]

Image 5–89

R591969 /22 Barco CTRL

103--- Page 104 ---

CTRLsystem standard operations

b) Select the desired resolution from the dropdown list.

You can also set a custom resolution by scrolling to the bottom of the list and selecting **Custom resolution**.

The **Custom resolution** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–90

c) Enter the desired resolution.
d) Click the **Save** button to confirm the custom resolution.

12. Click the **Next** button to continue.

The source details will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 5–91

13. Check the source details and edit them as needed.

RDP sources support the following audio settings:

- No audio
- Play on remote PC
- Play on workplace

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–92

Adjust the **pixel-based** crop as needed and click the **Apply** button to confirm the changes.

Common RDP sources also support source exclusivity.

For more information on **Source exclusivity**, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

14. Click the **Create another** button to create another virtual desktop source right away.

The page will refresh with the details cleared.

or

Click the **Finish** button to complete the setup.

The new source will appear on the CTRLsystem **Sources** page as well as in CTRLwall & CTRLdesk.

104

R591969 /22 Barco CTRL--- Page 105 ---

CTRLsystem standard operations

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default *admin* user does not have this role (See “User management”, page 180).

## How to create multihead RDP sources

Please note that in order to make use of RDP sources within Barco CTRL, you need to have a gateway set up.

For more information, please refer to “Gateway management”, page 281.

The following two group policies must be enabled in Windows:

- Prioritize H.264/AVC444 graphics mode for Remote Desktop Connections
- Configure H.264/AVC hardware encoding for Remote Desktop Connections

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5-93

2. Click the **Create Source** button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-94

3. For common RDP sources: Select **Desktop** from the *Common sources* section.

The desktop protocol selection page opens.

R591969/22 Barco CTRL

105--- Page 106 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–95

Select the **RDP** (Remote Desktop Protocol) option.

or

**For personal RDP sources:** Select **Desktop - RDP** from the *Personal sources* section.

The source creation page opens on the **PC connection** step.

[Abbildung nur im Original-PDF enthalten]

Image 5–96

4. Select the **RDP** (Remote Desktop Protocol) option.

The source creation page opens on the **PC connection** step.

[Abbildung nur im Original-PDF enthalten]

Image 5–97

5. Enter a name for the new source.
6. Enter the hostname or IP address of the virtual desktop source.

*Note:* By default the port 3389 is used. In case you need a different one, you can enter it here as well.

7. Click the **Next** button to continue.

**For common RDP sources:** The **Authentication** step opens.

106

R591969 /22 Barco CTRL--- Page 107 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–98

For personal RDP sources: The Security step opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–99

8. For common RDP sources only: Enter the username and password for the virtual desktop source.

Note: In case the source will use a machine local user (e.g. Test), it is important to note that either localhost\Test or $hostname\Test (where $hostname is the hostname of the windows machine) must be used!

Using Test or .\Test, is not sufficient in Barco CTRL!

No restrictions apply to domain users (except for those applied by Windows itself).

9. Select the desired encryption.

Note: In order to use TLS encryption on your RDP source, a user trust store certificate must be installed first.

For more information, please refer to “User trust store certificates”, page 255.

10. Click the Next button to continue.

The Composition step opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–100

11. Click the Add display button to add the first multihead stream to the composition.

A default display with 1080p resolution will be added to the composition.

R591969 /22 Barco CTRL

107--- Page 108 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–101

12. Add further displays and arrange them to match the setup of the host PC.

[Abbildung nur im Original-PDF enthalten]

Image 5–102

Tip: The displays will snap to each other and feature guidelines to help place them correctly.

[Abbildung nur im Original-PDF enthalten]

Image 5–103

Note: Some limitations apply to the placement of displays:

- Displays cannot overlap.
- Displays cannot be placed apart from each other.

13. Optional: You can edit some display properties to match the host PC:
a) Click a display in the composition to show the display menu.

108

R591969 /22 Barco CTRL--- Page 109 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–104 Display menu of a display that is not currently the main display

b) Select the desired resolution from the dropdown list.

Note: If the display is not currently set as the main display, you can designate it as the main display by clicking the **Set as main display** button.

You can also set a custom resolution by scrolling to the bottom of the list and selecting **Custom resolution**.

The **Custom resolution** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–105

c) Enter the desired resolution.
d) Click the Save button to confirm the custom resolution.

14. Once you have recreated the host PC setup, click the **Next** button to continue.

The source details will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 5–106

15. Check the source details and edit them as needed.

RDP sources support the following audio settings:

No audio
- Play on remote PC
- Play on workplace

R591969 /22 Barco CTRL

109--- Page 110 ---

CTRLsystem standard operations

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–107

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

Common RDP sources also support source exclusivity.

For more information on Source exclusivity, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

16. Click the Create another button to create another virtual desktop source right away.

The page will refresh with the details cleared.

or

Click the Finish button to complete the setup.

The new source will appear on the CTRLsystem Sources page as well as in CTRLwall & CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

### 5.2.3.5 How to create VNC (Virtual Network Computing) sources

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–108

2. Click the Create Source button in the top right.

The source type selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–109

110

R591969 /22 Barco CTRL--- Page 111 ---

CTRLsystem standard operations

3. Select **Desktop** from the source type selection page.

The desktop protocol selection page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–110

4. Select the **VNC** (Virtual Network Computing) option.

The source creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–111

5. Enter a name for the new source.
6. Enter the hostname or IP address of the virtual desktop source.

Note: By default the port 5900 is used. In case you need a different one, you can enter it here as well.

7. Click the **Next** button to continue.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–112

8. Enter the password for the virtual desktop source and select the desired encryption.

R591969 /22 Barco CTRL

111--- Page 112 ---

CTRLsystem standard operations

Note: In order to use TLS encryption on your VNC source, a user trust store certificate must be installed first.

For more information, please refer to “User trust store certificates”, page 255.

9. Click the Next button to continue.

The source details will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 5–113

10. Check the source details and edit them as needed.

Note: You can crop the source with the Crop setting.

[Abbildung nur im Original-PDF enthalten]

Image 5–114

Adjust the pixel-based crop as needed and click the Apply button to confirm the changes.

Note: Cropped VNC sources do not support interaction.

For more information on Source exclusivity, please refer to “Exclusive sources (for CTRLdesk only)”, page 84.

11. Click the Create another button to create another virtual desktop source right away.

The page will refresh with the details cleared.

or

Click the Finish button to complete the setup.

The new source will appear on the CTRLsystem Sources page as well as in CTRLwall & CTRLdesk.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

### 5.2.4 Edit sources

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

112

R591969 /22 Barco CTRL--- Page 113 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–115

2. Click the source you want to edit.

The **Source details** page opens (shown here is the details page of a 3rd party IP source).

[Abbildung nur im Original-PDF enthalten]

Image 5–116

3. Edit the source settings as desired.

*Note:* All changes are automatically saved.

4. Close the **Source details** page by using the breadcrumb navigation in the top left to navigate back to the **Sources** page.

## 5.2.5 Delete sources

### How to delete multiple sources

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–117

2. Select all sources you want to delete with the selection buttons on the left.

The selected sources will get highlighted and the multiselect bar at the bottom will show.

R591969/22 Barco CTRL

113--- Page 114 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-118

3. Click the kebab menu (B) in the multiselect bar at the bottom.
4. Select the Delete source option from the context menu.
5. Confirm that you wish to delete the sources.

[Abbildung nur im Original-PDF enthalten]

Image 5-119

The selected sources will be deleted and, in the case of NGS-D440 encoders, show **Undefined source** once again.

## How to delete individual sources

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5-120

2. Click the source you want to delete.

The **Source details** page opens (shown here is the details page of a 3rd party IP source).

114

R591969/22 Barco CTRL--- Page 115 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–121

3. Click the Delete button in the top right.
4. Confirm that you wish to delete the source.

[Abbildung nur im Original-PDF enthalten]

Image 5–122

The selected source will be deleted and, in the case of NGS-D440 encoders, show Undefined source once again.

### 5.3 Walls

#### Information on loop-through support

Loop-through cabling is supported on LCD/RPC walls only!

The currently supported loop-through layouts are: 1x2, 2x1, 1x3, 3x1, 1x4, 2x2

Only one output of a decoder can be used in loop-through setups.

All displays in a loop-through layout need to use the same timing.

#### 5.3.1 Create walls

1. Click the Walls button on the CTRLsystem dashboard.

The CTRLsystem Walls page opens on the Setup tab.

R591969 /22 Barco CTRL

115--- Page 116 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–123

2. Click the **Create wall** button in the top right.

The wall creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–124

3. Enter a name for the new video wall.

Once a name has been entered, the **Wall technology** can be selected.

[Abbildung nur im Original-PDF enthalten]

Image 5–125

Note: This cannot be changed later!

To change the Wall technology, you will need to delete the wall and create it again from scratch.

Note: Loop-through cabling is supported on LCD/RPC walls only!

4. Select the correct **Wall technology** for the video wall.

Tip: In this example we will create a 2x3 LCD wall with some loop-through displays in landscape orientation.

Once the wall technology has been selected, the **Wall geometry** and the **Display orientation** can be set.

116

R591969 /22 Barco CTRL--- Page 117 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–126

5. Select the physical geometry of the video wall as well as the orientation of your display panels.
6. Click the Next button to continue.

The Initial display check page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–127

7. Confirm that the Barco logo is visible on all displays of the video wall.

The Output assignment page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–128

8. Assign the numbered outputs of any decoder without loop-through (if any).

Note: This guide uses non-loop-through first for ease of demonstration, but any order will achieve the same successful outcome.

In our example, that is #1.

a) Select the decoder by the number visible on the wall.

The available outputs of that decoder will show up, and one is already highlighted automatically.

R591969 /22 Barco CTRL

117--- Page 118 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–129

b) On the Output configuration canvas, click the display on which the highlighted output is shown on the physical wall.

Note: In case of a 4K output signal on FHD wall displays, CTRL will automatically choose a 2x2 loop-through layout to display the content natively.

To change that, you can manually select the Individual cabling option to have the 4K signal displayed on one single FHD display.

For more information, see step (f).

[Abbildung nur im Original-PDF enthalten]

Image 5–130

c) Choose the next output and place it adjacent to the last placed output.

Note: All decoder output areas need to be rectangular in shape!

[Abbildung nur im Original-PDF enthalten]

Image 5–131

d) Repeat step (c) until all outputs of the decoder are used.

118

R591969 /22 Barco CTRL--- Page 119 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–132

Note: Please note that all outputs of a decoder, that are connected to the wall, must be used.

e) Repeat steps (a) to (c) for all remaining decoders without loop-through (if any).
f) Optional: Click the Output details button after selecting a decoder.

The Output details panel opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–133

This panel provides information about all outputs of the selected decoder (Information tab) as well as the timings and loop-through layouts (Geometry tab).

9. Assign the numbered outputs of any decoder with loop-through next.

In our example, that is #2.

a) Click the button Output details.

The output details panel opens on the Information tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–134

This tab shows details about all outputs on the currently selected device.

b) Switch to the Geometry tab.

R591969 /22 Barco CTRL

119--- Page 120 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–135

This tab shows information about the timings and also lets you set up your loop-through displays.

c) Set the Output timing to match the total timing of the loop-through displays.

Tip: This is only needed if the automatic detection fails.

Note: In case of a 4K output signal on FHD wall displays, CTRL will automatically choose a 2x2 loop-through layout to display the content natively.

To change that, you can manually select the Individual cabling option to have the 4K signal displayed on one single FHD display.

d) Select the correct loop-through layout for the displays of the current device.

In our example, that is 2x1.

Note: Layouts that are not supported by the number of displays, the empty tiles on the canvas, or the selected output timing, are greyed out.

e) Assign the loop-through displays to correct location on the canvas.

[Abbildung nur im Original-PDF enthalten]

Image 5–136

f) Repeat steps (a) to (e) for all remaining decoders with loop-through (if any).

When all outputs have successfully been assigned, the system will show that the wall has been completed.

120

R591969 /22 Barco CTRL--- Page 121 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–137

10. Click the **Next** button to continue.

The **Audio** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–138

11. Select the correct audio master (if any) for the wall.

*Note:* On a single decoder wall, there is only one device to choose from.

12. Select the desired audio output from the dropdown list.

*Tip:* Any output that has audio playing is indicated by a speaker icon ( ).

[Abbildung nur im Original-PDF enthalten]

Image 5–139

If no audio is needed, you can select the **No audio** option.

13. Click the **Next** button to continue.

The **Wall details** page opens, showing you all settings of the newly created wall.

R591969 /22 Barco CTRL

121--- Page 122 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–140

Here you can also change the following settings:

- Scale

Adjust the size for all source names on this wall.

You can select the desired scale from the dropdown list or manually enter a custom scale (up to a maximum of 1600%).

- Keep output signal

Wall will continue to operate even if the display cable is not detected.

This helps avoid situations where walls or desks unexpectedly stop showing content due to intermittent or non-standard hotplug behavior in the cabling chain.

14. Click the Finish button to complete the setup.

The new wall will appear on the CTRLsystem Walls page as well as in CTRLwall.

Only users with the operator role can access CTRLwall & CTRLdesk.

Please note that the default admin user does not have this role (See “User management”, page 180).

### 5.3.2 Edit walls

1. Click the Walls button on the CTRLsystem dashboard.

The CTRLsystem Walls page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–141

2. Click the wall you want to edit.

The Wall details page opens.

122

R591969 /22 Barco CTRL--- Page 123 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–142

3. Choose which settings to edit:

- Click the **Output assignment** button to edit the output configuration of the wall: Step 4
- Click the **Audio** button to change the selection of the audio master: Step 7
- Adjust the **Scale** for all source names on this wall: *You can select the desired scale from the dropdown list or manually enter a custom scale (up to a maximum of 1600%)*.
- Enable or disable **Keep output signal**: Wall will continue to operate even if the display cable is not detected.

4. Click the **Output assignment** button.

The **Output assignment** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–143

5. Edit the name or the output configuration as desired.

- *Note*: Please note that all outputs of a decoder, that are connected to the wall, **must** be used.
- *Note*: All decoder output areas need to be rectangular in shape!
- *Note*: In order to create different layouts and/or change the orientation of the display panels, you need to delete and re-create the wall!
For more information on how to delete walls, please refer to “Delete walls”, page 124.

6. Click the **Done** button to save the changes and return to the **Wall details** page.

7. Click the **Audio** button.

The **Audio** page opens.

R591969 /22 Barco CTRL

123--- Page 124 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–144

8. Select the desired audio master for the wall.

Note: On a single decoder wall, there is only one device to choose from.

The following states can be shown on this page:

- Grey
No audio detected
- Green
Audio master, audio detected
- Orange
Non-audio master, audio detected

9. Select the desired audio output from the dropdown list.

Tip: Any output that has audio playing is indicated by a speaker icon ( ).

[Abbildung nur im Original-PDF enthalten]

Image 5–145

If no audio is needed, you can select the No audio option.

10. Click the Done button to save the changes and return to the Wall details page.
11. Close the Wall details page by using the breadcrumb navigation in the top left to navigate back to the Walls page.

### 5.3.3 Delete walls

#### How to delete multiple walls

1. Click the Walls button on the CTRLsystem dashboard.

The CTRLsystem Walls page opens on the Setup tab.

124

R591969 /22 Barco CTRL--- Page 125 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–146

2. Select all walls you want to delete with the selection buttons on the left.

The selected walls will get highlighted and the multiselect bar at the bottom will show.

[Abbildung nur im Original-PDF enthalten]

Image 5–147

3. Click the kebab menu in the multiselect bar at the bottom.
4. Select the Delete walls option from the context menu.
5. Confirm that you wish to delete the walls.

[Abbildung nur im Original-PDF enthalten]

Image 5–148

The selected walls will be deleted and all their SAN-050 decoders will be unassigned and available again.

## How to delete individual walls

1. Click the **Walls** button on the CTRLsystem dashboard.

The CTRLsystem **Walls** page opens on the Setup tab.

R591969 /22 Barco CTRL

125--- Page 126 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–149

2. Click the wall you want to delete.

The Wall details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–150

3. Click the Delete button in the top right.
4. Confirm that you wish to delete the wall.

[Abbildung nur im Original-PDF enthalten]

Image 5–151

The wall will be deleted and the respective devices are available for creation of a new wall again.

### 5.3.4 Barco CTRL with LED walls

#### 5.3.4.1 Introduction

Barco CTRL will not only support standard LCD displays but also LED tile-based displays, commonly referred to as LED video wall solutions in the industry.

In a large LED display wall, several tiles are grouped and connected to a single display controller, such as Barco INP-100. The display controller receives the input feed via HDMI cable and distributes it to each connected tile. For Barco CTRL, the interfacing point with such an LED wall is the HDMI-out from SAN-050 devices, which serve as the input for the display controller. Consequently, a large LED wall may require multiple SAN-050 devices, each driving a display controller via HDMI-out, which in turn drive multiple tiles.

126

R591969 /22 Barco CTRL--- Page 127 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–152

### 5.3.4.2 Key considerations when designing an LED wall

1. Choose the same LED tile model to form a large wall, ensuring the same pixel pitch. This guarantees that content displayed across the tiles appears seamless and smooth.
2. Display controllers for LED tiles should provide EDID with the correct preferred timing based on the number of tiles, their grouping, and arrangement. For example, a display controller connected to two tiles, each measuring 640x360 and positioned horizontally adjacent to each other, should have an EDID with a preferred timing of 1280x360.
- When LED tiles are grouped together, the display controller's preferred timing should represent any rectangular size within a 4K timing rectangular size.
3. Display controllers for LED tiles should offer the option to render the video signal natively from the top-left corner. For instance, if an HD-sized LED panel receives a 4K video signal, it will display the top-left HD-sized portion of the video.

# Why?

Typically, when a video signal source device (such as the SAN-050) receives EDID, it generates a video signal with a resolution that matches the preferred resolution in the EDID by default. This occurs for the supported resolutions listed in X.

Due to hardware limitations (such as graphics chipsets and HDMI chipsets), the SAN-050 hardware may only generate video signals for a limited number of resolutions. For other custom resolutions, the SAN-050 employs a fallback strategy to generate a higher supported resolution. When the LED panel renders in native mode, the Barco CTRL software implementation ensures that all content is within the visible area.

For example, if the display controller's EDID has a preferred resolution of 900x900@60, matching the number of grouped tiles, the SAN-050 will select 1280x960@60 as the nearest higher resolution from X.

[Abbildung nur im Original-PDF enthalten]

Image 5–153 Normal vs. fallback scenario

### 5.3.4.3 How to configure Barco LED (Truepix series) with Barco CTRL

Please refer to the Video wall Manager user guide (R5912698).

R591969 /22 Barco CTRL

127--- Page 128 ---

CTRLsystem standard operations

Key aspects to focus on:

1. Ensure the preferred resolution matches the number of tiles attached to the display controller INP-100.
It is not possible to configure an LED panel below 640x480 because the Video-wall-manager does not allow preferred resolutions below this threshold.

Note: For more details, please refer to the section Preferred resolution in the Video wall Manager user guide.

2. Use presets with the Render to Native option.

Note: For more details, please refer to the section LED presets in the Video wall Manager user guide.

### 5.3.4.4 How to create a large wall

The most effective way to create a large wall is to have one SAN-050 connected to one display controller (such as the INP-100), with both devices capable of 4K resolution.

This is recommended because the fallback mechanism can only be used on one HDMI output per SAN-050.

### Quick and easy approach

The easiest way to build a large wall with many LED tiles is to group the tiles into a 4K-sized panel, starting from the top-left corner towards one SAN-050. For the remaining sections at the bottom and right edges, which may not form a perfect 4K size, you can group them so that either the width or height matches the 4K size.

[Abbildung nur im Original-PDF enthalten]

LED tile boundary
4K panel boundary
Non-4K panel boundary

Image 5–154

### Optimal approach

This approach utilizes equal load sharing for pixel processing.

This approach improves upon the previous method by maintaining the same number of SAN-050 devices and display controllers while equally distributing the pixel-processing load among the devices.

[Abbildung nur im Original-PDF enthalten]

LED tile boundary
4K panel boundary
Non-4K panel boundary

Image 5–155

128

R591969 /22 Barco CTRL--- Page 129 ---

CTRLsystem standard operations

## 5.4 Desks

### 5.4.1 Create desks

In case you want to use OpSpace devices in Barco CTRL, you first need to prepare them for migration (see the OpSpace Migration Guide (R5919691)) as well as lower the device security control in CTRLsystem.

For more information, please refer to “Device security control”, page 243.

#### How to create single device desks

1. Click the Desks button on the CTRLsystem dashboard.

The CTRLsystem Desks page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–156

2. Click the Create Desk button in the top right of the interface.

The desk creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–157

3. Enter a name for the new operator desk.

4. Click the Next button to continue.

The Initial display check page opens.

R591969 /22 Barco CTRL

129--- Page 130 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–158

5. Confirm that the Barco logo is visible on all displays of the desk.

The **Output configuration** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–159

6. Select the output number at the bottom that corresponds with the number shown on a respective display of the desk and place it.

[Abbildung nur im Original-PDF enthalten]

Image 5–160

*Tip:* When you select a second output of a SAN-050 you can choose where in relation to output #1 it is located (left, right, top, or bottom).

130

R591969 /22 Barco CTRL--- Page 131 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–161

7. Recreate the physical setup of your desk.

Caution: The following restrictions on the layout of a desk apply:

- No displays on the same SAN-050 placed diagonally from each other.
- Multiple displays of the same SAN-050 must always be in contact with each other.
- Multiple displays of the same SAN-050 must always have the same size and resolution.

Tip: A minimap in the bottom right helps you navigate larger desk setups.

[Abbildung nur im Original-PDF enthalten]

Image 5–162

8. Adjust the screen orientation and EDID as desired.

Note: CTRLsystem will prevent the creation of desks with timing combinations unsupported by the used decoders.

Note: All displays connected to any single SAN-050 decoder need to be in the same orientation. To mix display orientations on a desk, you need to make use of multiple SAN-050 decoders.

Tip: The physical size of the screen (in inches) can be manually set if it cannot be automatically detected.

9. Click the Next button to continue.

The Audio and interaction page opens.

R591969 /22 Barco CTRL

131--- Page 132 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–163

10. Select the correct interaction or audio master for the desk.

Note: On a single SAN-050 desk, there is only one device to choose from.

Tip: CTRLdesk supports touch screen interaction for RDP, encoder, and personal web sources.

- Only one touch screen per desk.
- The touch screen must be connected to the HDMI-1 port of the primary SAN-050 decoder.

Note: Microphone and camera are only supported on UC&C sources.

11. Select the desired audio output from the dropdown list.

Tip: Any output that has audio playing is indicated by a speaker icon (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 5–164

If no audio is needed, you can select the **No audio** option.

12. Click the **Next** button to continue.

The **Desk details** page opens, showing you all settings of the newly created desk.

[Abbildung nur im Original-PDF enthalten]

Image 5–165

132

R591969 /22 Barco CTRL--- Page 133 ---

CTRLsystem standard operations

Here you can also toggle the following settings:

- CTRLdesk UI

Turn the CTRLdesk interface off to use a custom API-controlled interface.

CTRLdesk operators can still work with their current sources/perspectives but will be unable to open the CTRLdesk console to open more sources/perspectives.

- Stay signed in

Keeps the session active until a manual logout is performed.

CTRLdesk operators do not need to sign in again manually after these events:

- Token expiration
- Desk reboot
- HDMI disconnect (single device desks)
- Output configuration page opened in CTRLsystem

- Keep output signal

Desk will continue to operate even if the display cable is not detected.

This helps avoid situations where walls or desks unexpectedly stop showing content due to intermittent or non-standard hotplug behavior in the cabling chain.

13. Click the Finish button to complete the setup.

The new desk will appear on the CTRLsystem Desks page.

# How to create multi device desks

1. Click the Desks button on the CTRLsystem dashboard.

The CTRLsystem Desks page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 5–166

2. Click the Create Desk button in the top right of the interface.

The desk creation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–167

3. Enter a name for the new operator desk.
4. Click the Next button to continue.

The Initial display check page opens.

R591969 /22 Barco CTRL

133--- Page 134 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–168

5. Confirm that the Barco logo is visible on all displays of the desk.

The Output configuration page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–169

6. Select the output number at the bottom that corresponds with the number shown on a respective display of the desk and place it.

[Abbildung nur im Original-PDF enthalten]

Image 5–170

Tip: When you select a second output of a SAN-050 you can choose where in relation to output #1 it is located (left, right, top, or bottom).

When you select another SAN-050 entirely, you can freely place it on the canvas.

The displays will snap together if they are in close proximity.

7. Recreate the physical setup of your desk.

Caution: The following restrictions on the layout of a desk apply:

- No displays on the same SAN-050 placed diagonally from each other.
- Multiple displays of the same SAN-050 must always be in contact with each other.
- Multiple displays of the same SAN-050 must always have the same size and resolution.

Tip: A minimap in the bottom right helps you navigate larger desk setups.

134

R591969 /22 Barco CTRL--- Page 135 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–171

8. Adjust the screen orientation and EDID as desired.

Note: All displays connected to any single SAN-050 decoder need to be in the same orientation.

Tip: The physical size of the screen (in inches) can be manually set if it cannot be automatically detected.

9. Click the Next button to continue.

The Audio and interaction page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–172

10. Select the correct interaction or audio master for the desk.

Tip: CTRLdesk supports touch screen interaction for RDP, encoder, and personal web sources.

- Only one touch screen per desk.
- The touch screen must be connected to the HDMI-1 port of the primary SAN-050 decoder.

Note: Microphone and camera are only supported on UC&C sources.

11. Select the desired audio output from the dropdown list.

Tip: Any output that has audio playing is indicated by a speaker icon (🗑).

R591969 /22 Barco CTRL

135--- Page 136 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–173

If no audio is needed, you can select the **No audio** option.

12. Click the **Next** button to continue.

The **Desk details** page opens, showing you all settings of the newly created desk.

[Abbildung nur im Original-PDF enthalten]

Image 5–174

Here you can also toggle the following settings:

- **CTRLdesk UI**

Turn the CTRLdesk interface off to use a custom API-controlled interface.

CTRLdesk operators can still work with their current sources/perspectives but will be unable to open the CTRLdesk console to open more sources/perspectives.

- **Stay signed in**

Keeps the session active until a manual logout is performed.

CTRLdesk operators do not need to sign in again manually after these events:

- Token expiration
- Desk reboot
- HDMI disconnect (single device desks)
- Output configuration page opened in CTRLsystem

- **Keep output signal**

Desk will continue to operate even if the display cable is not detected.

This helps avoid situations where walls or desks unexpectedly stop showing content due to intermittent or non-standard hotplug behavior in the cabling chain.

13. Click the **Finish** button to complete the setup.

The new desk will appear on the CTRLsystem **Desks** page.

### 5.4.2 Edit desks

1. Click the **Desks** button on the CTRLsystem dashboard.

The CTRLsystem **Desks** page opens on the Setup tab.

136

R591969 /22 Barco CTRL--- Page 137 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–175

2. Click the desk that you want to edit.

The Desk details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–176

3. Choose which settings to edit:

- Click the Output configuration button to place the displays in the correct position or change the orientation, resolution, and size.
- Click the Audio and interaction button to select the master device where audio, camera, microphone, keyboard, mouse, and/or touch screen are plugged in and choose the desired audio output.
- Enable or disable the CTRLdesk UI: Operators can still work with their current sources/perspectives but will be unable to open the CTRLdesk console to open more sources/perspectives.
- Enable or disable Stay signed in: Keeps the session active until a manual logout is performed.
- Enable or disable Keep output signal: Desk will continue to operate even if the display cable is not detected.

4. Click the Done button to save the changes.

### 5.4.3 Delete desks

#### How to delete multiple desks

1. Click the Desks button on the CTRLsystem dashboard.

The CTRLsystem Desks page opens on the Setup tab.

R591969 /22 Barco CTRL

137--- Page 138 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-177

2. Select all desks you want to delete with the selection buttons on the left.

The selected desks will get highlighted and the multiselect bar at the bottom will show.

[Abbildung nur im Original-PDF enthalten]

Image 5-178

3. Click the kebab menu in the multiselect bar at the bottom.
4. Select the Delete desks option from the context menu.
5. Confirm that you wish to delete the desks.

[Abbildung nur im Original-PDF enthalten]

Image 5-179

The selected desks will be deleted and all their SAN-050 decoders will be unassigned and available again.

## How to delete individual desks

1. Click the **Desks** button on the CTRLsystem dashboard.

The CTRLsystem **Desks** page opens on the Setup tab.

138

R591969 /22 Barco CTRL--- Page 139 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–180

2. Click the desk you want to delete.

The **Desk details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–181

3. Click the **Delete** button in the top right.
4. Confirm that you wish to delete the desk.

[Abbildung nur im Original-PDF enthalten]

Image 5–182

The desk will be deleted and the respective devices are available for creation of a new desk again.

## 5.5 Devices

### 5.5.1 Add devices

To add more devices to your Barco CTRL system, after the initial setup was completed, you can start wizard again from the **Settings** menu.

1. Select **Settings** from the hamburger menu (≡).

R591969 /22 Barco CTRL

139--- Page 140 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–183

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–184

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–185

3. Click the **Add** button in the *Add new devices* section.

The **Add devices** page opens.

140

R591969 /22 Barco CTRL--- Page 141 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–186

This page shows all the devices that were automatically discovered.

Note: Please note that you should only add devices in batches of 5 devices maximum.

Note: Your NGS-D440 encoders may go into sleep mode after not receiving a signal for 5 minutes. In this case they will not show up on this page.

For more information, please refer to "NGS-D440 sleep / standby mode", page 14.

You can edit the selection of devices by clicking the Edit selection button.

Tip: You can also edit the Encoder network properties (multicast range, TTL, MTU) by clicking the Edit multicast range link.

Please be aware that Barco CTRL needs a total of five (5) multicast IP addresses per encoder!

For more information, please refer to "Encoder network properties", page 149.

#### 5.5.2 View device details

##### How to view device details of decoders & encoders

The Device details page will show details such as model name, serial number, MAC address, and more of the selected device:

1. Open either the Sources, Desks, or Walls pages from the CTRLsystem dashboard.
2. Hover over a device in your system (encoder or SAN-050) to show its kebab menu (1).

To see the individual devices of a desk or a wall, click the expand button (☑) to see all assigned devices.

[Abbildung nur im Original-PDF enthalten]

Image 5–187

3. Select the Details option from the kebab menu.

The Device details page opens (shown here from an NGS-D440 encoder).

R591969/22 Barco CTRL

141--- Page 142 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-188

Additionally this page allows the following actions:

- Download support file
Collects device-specific data for Barco support to help solve problems.
- Unassign device
Removes this device from the source/wall/desk.
Factory Reset
Removes the device from the system and resets it to factory settings.

4. Close the **Device details** page by using the breadcrumb navigation in the top left to navigate back.

## How to view device details of servers

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 5-189

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-190

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

142

R591969/22 Barco CTRL--- Page 143 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-191

3. Click the kebab menu (B) of the desired server.
4. Select the Details option.

The **Device details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-192

## How to view device details of gateways

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 5-193

The **Settings** menu opens.

R591969 /22 Barco CTRL

143--- Page 144 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-194

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-195

3. Click the **Manage** button in the *Gateway management* section.

The **Gateways** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-196

4. Hover over a gateway to show its kebab menu (8).
5. Click the kebab menu and select the Details option.

The **Device details** page opens.

144

R591969 /22 Barco CTRL--- Page 145 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–197

### 5.5.3 Reboot devices

Desks can only be rebooted as a single entity!

Walls can be rebooted as a single entity or each SAN-050 decoder individually.

For information on how to reboot your Barco CTRL server(s), please refer to “Server reboot”, page 291.

### How to reboot multiple devices

In this example we will reboot multiple NGS-D440 encoder sources (the steps are the same for walls, desks, and gateways).

1. Select all devices you want to reboot with the selection buttons on the left.

Note: You can only multiselect whole walls, not individual SAN-050 decoders within multiple walls.

The selected devices will get highlighted and the multiselect bar at the bottom will show.

[Abbildung nur im Original-PDF enthalten]

Image 5–198

2. Click the kebab menu (🗑) in the multiselect bar at the bottom.
3. Select the Reboot option from the context menu.
4. Wait for the devices to reboot.

The devices will show a status message such as this: Rebooting

### How to reboot individual devices

1. Open either the Sources, Desks, Walls, or Gateways pages in CTRLsystem.
2. Hover over a device in your system (shown here with an encoder source) to show its kebab menu (🗑). To see the individual devices of a wall, click the expand button (🖼) to see all assigned devices.

R591969 /22 Barco CTRL

145--- Page 146 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–199

3. Click the kebab menu and select the Reboot option.
4. Wait for the device to reboot.

The device will show a status message such as this: Rebooting

### 5.5.4 Unassign devices

1. Hover over a device in your system (encoder or SAN-050) to show its kebab menu (🗑).

To see the individual devices of a wall or desk, click the expand button (🖱️) to see all assigned devices.

[Abbildung nur im Original-PDF enthalten]

Image 5–200

2. Select the Details option from the kebab menu.

The Device details page opens (shown here from an NGS-D440 encoder).

[Abbildung nur im Original-PDF enthalten]

Image 5–201

3. Click the Unassign button.

Note: For SAN-050 gateways you can skip steps 3 and 4.

4. Confirm that you want to unassign the device.

146

R591969 /22 Barco CTRL--- Page 147 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–202

The device will be unassigned from its source, desk, or wall.

[Abbildung nur im Original-PDF enthalten]

Image 5–203

### 5.5.5 Reset devices to factory settings

In this example we will reset an NGS-D440 encoder (the steps are essentially the same for SAN-050 decoders & gateways).

CAUTION: Resetting devices to factory settings will completely remove them from your Barco CTRL system!

You can add them again by using the **Add new devices** wizard as described in “Add devices”, page 139.

Devices assigned to a source, wall, or desk need to first be unassigned from their respective sources/walls/desks before they can be reset!

For more information, please refer to “Unassign devices”, page 146.

For information on how to factory reset your Barco CTRL server(s), please refer to “Factory reset”, page 299.

1. Hover over a device in your system (encoder or SAN-050) to show its kebab menu (🗑).

To see the individual devices of a wall or desk, click the expand button (🖼️) to see all assigned devices.

[Abbildung nur im Original-PDF enthalten]

Image 5–204

2. Select the **Details** option from the kebab menu.

R591969 /22 Barco CTRL

147--- Page 148 ---

CTRLsystem standard operations

The **Device details** page opens (shown here from an NGS-D440 encoder).

[Abbildung nur im Original-PDF enthalten]

Image 5-205

3. Click the **Unassign** button.

Note: For SAN-050 gateways you can skip steps 3 and 4.

4. Confirm that you want to unassign the device.

[Abbildung nur im Original-PDF enthalten]

Image 5-206

The device will be unassigned from its source, desk, or wall.

[Abbildung nur im Original-PDF enthalten]

Image 5-207

5. Click the **Factory Reset** button.
6. Confirm that you want to reset the device.

[Abbildung nur im Original-PDF enthalten]

Image 5-208

The device will be reset to factory settings and reboot.

148

R591969 /22 Barco CTRL--- Page 149 ---

CTRLsystem standard operations

### 5.5.6 Encoder network properties

This lets you define the network parameters, such as multicast range, TTL, and MTU, that will be assigned to encoders during configuration.

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 5–209

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–210

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–211

3. Click the **Configure** button in the *Encoder network properties* section.

The **Encoder network properties** page opens.

R591969 /22 Barco CTRL

149--- Page 150 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–212

4. Change the properties as desired.

Note: Please be aware that Barco CTRL needs a total of five (5) multicast IP addresses per encoder!

Note: The default TTL is 5.

This change is system-wide and will affect all current and future encoders.

A custom TTL will not be affected by a reboot of the CTRL servers.

A custom TTL will revert back to the default value after a factory reset of the CTRL servers.

Note: The default MTU is 1500.

The minimum MTU is 1100.

The maximum MTU is 1500.

Any value outside of that range will automatically get reset to the nearest value within the range.

Note: Changing the MTU will cause a brief loss of ethernet connectivity (approximately 10–30 seconds) while the setting is applied.

5. Click the Save button to apply your changes.

### 5.6 Download support files

The support files contain every information that can be accessed via the Diagnostics page from the last 7 days, broken up into 4 hour segments.

For more information about the Diagnostics page, please refer to "System supervision via the Diagnostics page", page 247.

#### 5.6.1 Download a complete system support file

To help service personnel with solving any problems, you can download the support files of CTRLsystem and its connected devices.

1. Select Settings from the hamburger menu (☐).

150

R591969/22 Barco CTRL--- Page 151 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–213

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–214

2. Navigate to the Maintenance tab on the left.

The Maintenance page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5–215

3. Select whether you want to include the log files of your devices as well.

4. Click the Download button.

The support file (in *.tar format) will be created and downloaded.

To get more detailed log files, you can enable Detailed Logging. This may impact system performance!

Please note that this option does not work retroactively!

#### 5.6.2 Download support files of walls/desks/sources

Downloading support files of sources is only supported on encoder sources.

R591969 /22 Barco CTRL

151--- Page 152 ---

CTRLsystem standard operations

You can also download the support files for whole walls/desks or created encoder sources:

### How to download support files of individual walls/desks/sources

In this example we download the support files from a wall, the steps for desks and encoder sources are the same.

1. Click the **Walls** button on the CTRLsystem dashboard.

The CTRLsystem **Walls** page opens on the Setup tab.

2. Hover over a wall in your system to show its kebab menu (ⓘ).

[Abbildung nur im Original-PDF enthalten]

Image 5–216

3. Select the **Download support file** option from the kebab menu.

The support file (in *.tar format) will be created and downloaded.

### How to download support files of multiple walls/desks/sources

In this example we download the support files from multiple walls, the steps for desks and encoder sources are the same.

1. Click the **Walls** button on the CTRLsystem dashboard.

The CTRLsystem **Walls** page opens on the Setup tab.

2. Select all walls from which you want to download the support files.

The selected walls will get highlighted and the multiselect bar at the bottom will show.

[Abbildung nur im Original-PDF enthalten]

Image 5–217

3. Select the **Download support file** option from the kebab menu on the multiselect bar at the bottom.

The support files will be created and downloaded as a single archive (in *.tar format).

### 5.6.3 Download device-specific support files

Additionally you can download the support file of specific devices only:

1. Hover over a device in your system (encoder or SAN-050) to show its kebab menu (ⓘ).

To see the individual devices of a wall or desk, click the expand button (Ⓞ) to see all assigned devices.

152

R591969 /22 Barco CTRL--- Page 153 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5–218

2. Select the Details option from the kebab menu.

The Device details page opens (shown here from an NGS-D440 encoder).

[Abbildung nur im Original-PDF enthalten]

Image 5–219

3. Click the Download button.

The support file (in *.tar format) will be created and downloaded.

#### 5.6.4 Download server support files in a high availability system

To download support files from the individual servers in a high availability system, follow these steps:

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 5–220

The Settings menu opens.

R591969 /22 Barco CTRL

153--- Page 154 ---

CTRLsystem standard operations

[Abbildung nur im Original-PDF enthalten]

Image 5-221

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-222

3. Choose the **Details** option from the kebab menu (⊞) of the server you want to download the support file from.

The **Device details** page of the server opens.

[Abbildung nur im Original-PDF enthalten]

Image 5-223

4. Click the **Download** button.

The support file (in ***.tar** format) will be created and downloaded.

154

R591969 /22 Barco CTRL--- Page 155 ---

# Server redundancy

# 6

6.1 Server redundancy information ... 156
6.2 Server redundancy requirements ... 157
6.3 Set up Server redundancy from scratch ... 161
6.4 Convert a single-server system to a high availability system ... 166
6.5 Convert a single-server system with already existing license to a high availability system ... 169
6.6 Reactivate Server redundancy ... 172
6.7 Upgrade a high availability system ... 177

R591969 /22 Barco CTRL

155--- Page 156 ---

Server redundancy

## 6.1 Server redundancy information

**Server redundancy:** A Barco CTRL feature that allows a system to utilize multiple servers for redundancy.

**High availability system:** A Barco CTRL system that makes use of the *Server redundancy* feature.

Here are a few insights that are good to be aware of:

- Always access the system using the domain name in your browser, do not use the IP address of the server.

**CAUTION:** Using the IP address of the server may compromise proper functionality and configuration, as it may be unclear which is the active server. Pointing to the secondary server in such cases may lead to unsaved configurations and operational issues.

- If one of the servers in a high availability system is reset: Server redundancy becomes unavailable and needs to be re-activated.

Only one server in a high availability system can be reset.

To do a full system reset you need to perform hard resets of all three servers!

For more information, please refer to “Hard reset of Barco CTRL devices”, page 318.

If the license activation fails after a full system reset, you need to contact Barco support to have your entitlement ID released!

- If the Secondary or Arbiter servers gets rebooted: It will show its status in the **Devices** page as *Rebooting*...

In rare cases the server will show as *Offline* during the reboot. It will return to show as *Online* as soon as the reboot is complete!

- If the Primary server is rebooted or goes offline for any other reason: Server redundancy will trigger a failover to the Secondary server.

CTRLsystem will show the message “Connection lost. Trying to reconnect”, after which the page will auto-refresh and be available again. The failover itself will take around 2-3 minutes.

- Backups taken on a single-server system are incompatible with high availability systems.

It is recommended to take a new backup once Server redundancy is configured.

After a factory reset of all servers in a high availability system, restoring a backup is only possible during the first time setup flow!

**CAUTION:** Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

If the Server redundancy configuration fails, you can either perform a hard reset of your **new** servers and try again, or you can continue in single-server mode and set up Server redundancy later.

If, during the Server redundancy configuration, not all three servers are detected over the network, an "Incomplete server cluster" message is displayed when accessing the servers for the first time or after a factory reset. This informs the user of the issue, allowing them to make an informed decision about either continuing with a single-server setup or ensuring all servers are available to complete the high availability system.

156

R591969 /22 Barco CTRL--- Page 157 ---

Server redundancy

During operation, if 2 out of 3 servers become unavailable, the user will see a "Multiple servers offline" notification when trying to access CTRLsystem. The system will guide the user through troubleshooting options, allowing them to either continue as a single-server setup or activate Server redundancy to restore full operation.

## 6.2 Server redundancy requirements

**CAUTION:** You need to make sure that all of your Barco CTRL servers are upgraded to the latest firmware version before activating Server redundancy.
This can be done from the UI and will be explained in the chapters below.

For information on how to upgrade a high availability system as a whole to the latest version, please refer to:

- High availability system running Barco CTRL version 1.6.0 or below: "Upgrade a high availability system", page 177
- High availability system running Barco CTRL version 1.7.0 or above: "How to upgrade CTRLsystem (Server redundancy)", page 78

All of your Barco CTRL servers need to be either fresh from Barco or factory reset.

### Upgrade Barco CTRL servers running versions 1.6.0 and below

To upgrade the firmware of your servers to the latest version, follow these steps:

1. Perform a hard reset of all of your (new) Barco CTRL servers.
   For more information, please refer to "Hard reset of Barco CTRL devices", page 318.
2. Connect all of your (new) Barco CTRL servers to power.

*Note:* Do not connect the new servers to your network yet.

3. Download the upgrade debian package from the Barco website (R330960).
4. Prepare the upgrade USB stick with rufus:

a) Download rufus from the developer's website: rufus.ie
b) Use rufus to format the USB stick as NTFS.

Set the **Boot selection** to *Non bootable*.

**Note:** Rufus will put some files on the newly formatted USB stick. These files need to be removed before continuing!

c) Transfer the debian package to the root folder of the USB stick.

5. Upgrade the servers to the latest version:

a) Connect a display to a server.

The Barco logo and the current version running on the server will be displayed on the screen.

b) Plug the USB stick into the server.

The server will automatically start upgrading.

c) Wait for the server to finish upgrading.

A message about the server shutting down will be shown on the display.

After the server has successfully rebooted, the new version will now be displayed on the screen.

d) Repeat steps a) to c) for the rest of the servers.

6. Wait until the display shows the Barco logo and the current version number.
7. Set up your servers within the network as described in the *Barco CTRL Network Design Guide* (R591966).

R591969 /22 Barco CTRL

157--- Page 158 ---

Server redundancy

## Upgrade Barco CTRL servers running versions 1.7.0 and above

Starting with Barco CTRL 1.8.0 you can upgrade servers running version 1.7.0 and above directly from CTRLsystem during the Server redundancy activation flow.

The following flow is only an example!

The interface will guide you through all the necessary steps to set up Server redundancy.

The interface will inform you about a possible version mismatch of your servers:

[Abbildung nur im Original-PDF enthalten]

Image 6–1

1. Click the **Upgrade servers** button.

The **Upload file** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–2

2. Click the **Upload file** button and select the desired upgrade file.

The upgrade file is being uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 6–3

3. Wait for the file to be uploaded and verified.

The interface will show that the upload was successful.

158

R591969 /22 Barco CTRL--- Page 159 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–4

4. Click the **Next** button to continue.

The current server situation will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 6–5

Note: First we will upgrade the current primary server.

5. Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 6–6

Note: As this was the primary server, the Barco CTRL will reboot and you will need to log in again. After a successful login, you access the *Server redundancy* activation via the **Devices** page again.

R591969 /22 Barco CTRL

159--- Page 160 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6-7

6. Click the **Upgrade servers** button to resume.

The interface will confirm that the upgrade file is still uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 6-8

7. Click the **Next** button to continue.

The current server situation will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 6-9

8. Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

160

R591969 /22 Barco CTRL--- Page 161 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–10

The interface will show that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 6–11

9. Click the Done button to complete the server upgrades.

The interface will show that all servers are running the same version and Server redundancy is ready to be activated.

[Abbildung nur im Original-PDF enthalten]

Image 6–12

### 6.3 Set up Server redundancy from scratch

CAUTION: This procedure can only be completed during the first time setup flow as described in "CTRLsystem setup", page 13

This section will not be visible if you have activated a license without support for Server redundancy.

While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

R591969 /22 Barco CTRL

161--- Page 162 ---

Server redundancy

The **Server redundancy** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–13

**CAUTION:** Do **NOT** skip this step!

You must set up Server redundancy **before** adding any other devices (encoders/decoders) to your system.

While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

The following flow is only an example!

The interface will guide you through all the necessary steps to set up Server redundancy.

To successfully set up Server redundancy, follow these steps:

1. As the three servers are not on the same version, you need to upgrade them first.

*Tip:* The server cards will show device details, such as the IP and MAC addresses as well as the installed Barco CTRL version.

a) Click the **Upgrade servers** button.

The **Upload file** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–14

b) Click the **Upload file** button and select the desired upgrade file.

The upgrade file is being uploaded.

162

R591969 /22 Barco CTRL--- Page 163 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–15

c) Wait for the file to be uploaded and verified.

The interface will show that the upload was successful.

[Abbildung nur im Original-PDF enthalten]

Image 6–16

d) Click the **Next** button to continue.

The current server situation will be shown.

[Abbildung nur im Original-PDF enthalten]

Image 6–17

*Note*: First we will upgrade the current primary server.

e) Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

R591969 /22 Barco CTRL

163--- Page 164 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6-18

Note: As this was the primary server, the Barco CTRL will reboot and you will need to log in again.

After a successful login, the set up will start from the **Language** page again.

[Abbildung nur im Original-PDF enthalten]

Image 6-19

f) Click the **Upgrade servers** button to resume.

The interface will confirm that the upgrade file is still uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 6-20

g) Click the **Next** button to continue.

The current server situation will be shown.

164

R591969 /22 Barco CTRL--- Page 165 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–21

h) Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 6–22

The interface will show that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 6–23

i) Click the **Done** button to complete the server upgrades.

The interface will show that all servers are running the same version and Server redundancy is ready to be activated.

[Abbildung nur im Original-PDF enthalten]

Image 6–24

R591969 /22 Barco CTRL

165--- Page 166 ---

Server redundancy

2. Click the **Edit arbiter selection** button to choose which server should act as the Arbiter of the Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 6–25

Note: The Arbiter does not contain any data of the Barco CTRL system itself and is only in charge of the redundancy.

3. When you have set your server roles as desired, click the **Activate** button.
4. Wait for the system to activate Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 6–26

The system will show you that the activation was successful.

Caution: Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

Note: If you see the **Reactivate redundancy** message three times along with a **red error banner** after configuring Server redundancy you need to follow these steps:

- Refresh the page 2–3 times.
If you still see the same situation:
- Power off all three servers and start over.

## 6.4 Convert a single-server system to a high availability system

1. Get a new license from Barco that includes Server redundancy.
2. Update your license as described in “How to update licenses”, page 304.
3. Take a backup of your system as described in “Server backups”, page 292.
4. Upgrade your existing Barco CTRL server to the latest version.

166

R591969 /22 Barco CTRL--- Page 167 ---

Server redundancy

For more information, please refer to “Upgrade”, page 74.

5. Take another backup of your system as described in “Server backups”, page 292.
6. CTRLsystem will automatically detect the new servers and show a notification ( ).
7. Choose how to access the Server redundancy activation page:

▶ Click the notification to directly open the Server redundancy activation page: Step 11
▶ Open the Server redundancy activation page via the Settings menu: Step 8

8. Select Settings from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 6–27

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–28

9. Navigate to the Devices tab on the left.

The Devices page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–29

10. Click the button Activate in the Server redundancy section.

Note: While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

R591969 /22 Barco CTRL

167--- Page 168 ---

Server redundancy

The Server redundancy activation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–30

In case your servers are not on the same version, the interface will tell you so.

For more information on how to upgrade the servers, please refer to “Server redundancy requirements”, page 157.

11. Click the Edit arbiter selection button to choose which Barco CTRL server should act as the Arbiter of the Server redundancy.

Note: The Arbiter does not contain any data of the Barco CTRL system itself and is only in charge of the redundancy.

12. To find out which server is which, you can make use of the Identify function:

Note: The Identify function only works with SAS-050 servers.

Note: The Identify LED on the currently selected server will blink, helping you to distinguish between the servers.

The UI also reflects the activity of the Identify LED.

13. When you have set your server roles as desired, click the Activate button.

14. Wait for the system to activate Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 6–31

The Server redundancy configuration will be shown on the Devices page.

Note: If the Server redundancy configuration fails, you can either perform a hard reset of your new servers and try again, or you can continue in single-server mode and set up Server redundancy later.

168

R591969 /22 Barco CTRL--- Page 169 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–32

The Server redundancy has been successfully activated and will now trigger an automatic failover to the Secondary server in case of a failure on the Primary server.

Caution: Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

Note: If you see the Reactivate redundancy message three times along with a red error banner after configuring Server redundancy you need to follow these steps:

- Refresh the page 2–3 times.
If you still see the same situation:
- Power off all three servers and start over.

15. Please create a backup of your new high availability system.

For more information, please refer to "Server backups", page 292.

## 6.5 Convert a single-server system with already existing license to a high availability system

1. Take a backup of your system as described in "Server backups", page 292.
2. Upgrade your existing Barco CTRL server to the latest version.

For more information, please refer to "Upgrade", page 74.

Note: Wait for 30 minutes before accessing the server again.

3. Take another backup of your system as described in "Server backups", page 292.
4. CTRLsystem will automatically detect the new servers and show a notification ( ).
5. Choose how to access the Server redundancy activation page:

▶ Click the notification to directly open the Server redundancy activation page: Step 9

▶ Open the Server redundancy activation page via the Settings menu: Step 6

6. Select Settings from the hamburger menu ( ).

R591969 /22 Barco CTRL

169--- Page 170 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–33

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–34

7. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–35

8. Click the button **Activate** in the Server redundancy section.

Note: While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

The Server redundancy activation page opens.

170

R591969 /22 Barco CTRL--- Page 171 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–36

In case your servers are not on the same version, the interface will tell you so.

For more information on how to upgrade the servers, please refer to “Server redundancy requirements”, page 157.

9. Click the Edit arbiter selection button to choose which Barco CTRL server should act as the Arbiter of the Server redundancy.

Note: The Arbiter does not contain any data of the Barco CTRL system itself and is only in charge of the redundancy.

10. To find out which server is which, you can make use of the Identify function:

Note: The Identify function only works with SAS-050 servers.

Note: The Identify LED on the currently selected server will blink, helping you to distinguish between the servers.
The UI also reflects the activity of the Identify LED.

11. When you have set your server roles as desired, click the Activate button.
12. Wait for the system to activate Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 6–37

The Server redundancy configuration will be shown on the Devices page.

Note: If the Server redundancy configuration fails, you can either perform a hard reset of your new servers and try again, or you can continue in single-server mode and set up Server redundancy later.

R591969 /22 Barco CTRL

171--- Page 172 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–38

The Server redundancy has been successfully activated and will now trigger an automatic failover to the Secondary server in case of a failure on the Primary server.

**Caution:** Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

**Note:** If you see the **Reactivate redundancy** message three times along with a **red error banner** after configuring Server redundancy you need to follow these steps:

- Refresh the page 2–3 times.
If you still see the same situation:
- Power off all three servers and start over.

13. Please create a backup of your new high availability system.

For more information, please refer to “Server backups”, page 292.

## 6.6 Reactivate Server redundancy

Server redundancy may get deactivated due to a faulty server or a factory reset.

The following flow is only an example!

The interface will guide you through all the necessary steps to set up Server redundancy.

You can reactivate Server redundancy by following these steps:

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 6–39

The **Settings** menu opens.

172

R591969 /22 Barco CTRL--- Page 173 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–40

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–41

Note: The interface will inform you about the deactivated Server redundancy.

3. Click the button **Reactivate redundancy** button in the Server management section.

Note: While configuring Server redundancy, red error banners may be encountered. Please refresh the page as and when requested by the banners.

The Server redundancy reactivation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6–42

Note: In case your servers are all on the same version, you can skip ahead to step 5.

4. As the three servers are not on the same version, you need to upgrade them first.

Tip: The server cards will show device details, such as the IP and MAC addresses as well as the installed Barco CTRL version.

a) Click the **Upgrade servers** button.

R591969 /22 Barco CTRL

173--- Page 174 ---

Server redundancy

The **Upload file** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 6-43

b) Click the **Upload file** button and select the desired upgrade file.

The upgrade file is being uploaded.

[Abbildung nur im Original-PDF enthalten]

Image 6-44

c) Wait for the file to be uploaded and verified.

The interface will show that the upload was successful.

[Abbildung nur im Original-PDF enthalten]

Image 6-45

d) Click the **Next** button to continue.

The current server situation will be shown.

174

R591969 /22 Barco CTRL--- Page 175 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6-46

e) Click the **Upgrade to X** button on the server to upgrade.

The interface will inform you about the status of the upgrade (Downloading, Upgrading, Rebooting).

[Abbildung nur im Original-PDF enthalten]

Image 6-47

f) Wait for the server to be upgraded.

The interface will confirm that the upgrade was successful.

[Abbildung nur im Original-PDF enthalten]

Image 6-48

g) Click the **Done** button to continue.

The Server redundancy reactivation page opens.

R591969 /22 Barco CTRL

175--- Page 176 ---

Server redundancy

[Abbildung nur im Original-PDF enthalten]

Image 6–49

5. Click the **Reactivate** button.
6. Wait for the system to reactivate Server redundancy.

[Abbildung nur im Original-PDF enthalten]

Image 6–50

The Server redundancy configuration will be shown on the Devices page.

*Note:* If the Server redundancy configuration fails, you can either perform a hard reset of your **new** servers and try again, or you can continue in single-server mode and set up Server redundancy later.

[Abbildung nur im Original-PDF enthalten]

Image 6–51

The Server redundancy has been successfully reactivated and will now trigger an automatic failover to the Secondary server in case of a failure on the Primary server.

*Caution:* Ensure that there is no failover event within five (5) minutes of configuring your high availability system!

In case a failover event does happen within the first five (5) minutes after configuration, you will need to re-configure the system from scratch again.

176

R591969 /22 Barco CTRL--- Page 177 ---

Server redundancy

Note: If you see the Reactivate redundancy message three times along with a red error banner after configuring Server redundancy you need to follow these steps:

- Refresh the page 2–3 times.
If you still see the same situation:
- Power off all three servers and start over.

## 6.7 Upgrade a high availability system

CAUTION: This chapter only applies to Barco CTRL systems running version 1.6.0 or below!

Barco CTRL systems with Server redundancy running version 1.7.0 or later can be upgraded directly from within CTRLsystem.

For more information, please refer to “Upgrade”, page 74.

To upgrade a high availability system to the latest version of Barco CTRL, follow these steps:

1. Download the upgrade debian package from the Barco website (R330960).
2. Prepare the upgrade USB stick with rufus:

a) Download rufus from the developer's website: rufus.ie
b) Use rufus to format the USB stick as NTFS.

Set the Boot selection to Non bootable.

Note: Rufus will put some files on the newly formatted USB stick. These files need to be removed before continuing!

c) Transfer the debian package to the root folder of the USB stick.

3. Connect a display to the Arbiter server.

To find out which server is which, you can make use of the Identify function:

Note: The Identify function only works with SAS-050 servers.

a) Select Settings from the hamburger menu ( ) in CTRLsystem.
b) Navigate to the Devices tab on the left.
c) Click the kebab menu ( ) of the server you want to identify.
d) Select the Identify option.
e) The Identify LED on the respective server will start to blink.

The Barco logo and the current version running on the server will be displayed on the screen.

4. Plug the USB stick into the Arbiter server.

The server will automatically start upgrading.

5. Wait for the server to finish upgrading.

Note: The upgrade will take about 15 minutes maximum.

A message about the server shutting down will be shown on the display.

After the server has successfully rebooted, the new version will now be displayed on the screen.

6. Remove the USB stick from the server.
7. Connect a display to the Secondary server.
8. Plug the USB stick into the Secondary server.

The server will automatically start upgrading.

9. Wait for the server to finish upgrading.

A message about the server shutting down will be shown on the display.

R591969 /22 Barco CTRL

177--- Page 178 ---

Server redundancy

After the server has successfully rebooted, the new version will now be displayed on the screen.

10. Remove the USB stick from the server.
11. Connect a display to the Primary server.
12. Plug the USB stick into the Primary server.

The server will automatically start upgrading.

13. Wait for the server to finish upgrading.

A message about the server shutting down will be shown on the display.

Note: This will cause the system to failover to the previously upgraded Secondary server. During the failover, there will be error messages shown on CTRLsystem and CTRLdesk.

After the server has successfully rebooted, the new version will now be displayed on the screen.

14. Remove the USB stick and the display from the server.

Your high availability system servers have been upgraded to the latest version.

178

R591969 /22 Barco CTRL--- Page 179 ---

# CTRLsystem
advanced
operations

# 7

7.1 User management 180
7.2 Source permissions 227
7.3 Encoder encryption 241
7.4 Device security control 243
7.5 System supervision via the Diagnostics page 247
7.6 Certificate management 248
7.7 Audit event logging 257
7.8 System event log streaming 266
7.9 SNMP monitoring 274
7.10 Gateway management 281
7.11 Extreme fabric integration 285
7.12 Lock layouts on CTRLdesk 287
7.13 CTRLdesk keyboard shortcuts 289
7.14 Server reboot 291
7.15 Server backups 292
7.16 Factory reset 299
7.17 Licensing 301
7.18 Barco CTRL APIs 308

R591969 /22 Barco CTRL

179--- Page 180 ---

CTRLsystem advanced operations

## 7.1 User management

There is only one local user per default: admin

This user does not have the operator role by default, so cannot access CTRLwall & CTRLdesk unless the role is manually assigned!

Please read the following information carefully:

- Only users of the admin group can access the user management.
- User credentials are stored encrypted.
- Admins can see a user's email address or phone number but no passwords.
- While users are only able to change their passwords, admins are able to remove or reset user accounts.
- When a user account has been removed, the user will have no access to the system.

Changes in the user management will be automatically reflected in CTRLdesk within 10 minutes. Changes will not be automatically reflected in CTRLwall and only take effect once a user takes action, such as switching the selected wall or refreshing the page.

Users that have access to CTRLwall can change their own password directly from within the app via the hamburger menu.

### 7.1.1 Local user management

# How to create a local user

1. Click the Users button on the CTRLsystem dashboard.

The Users page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–1

2. Click the Add user button.

The Create user wizard opens on page 1 User info.

[Abbildung nur im Original-PDF enthalten]

Image 7–2

180

R591969 /22 Barco CTRL--- Page 181 ---

CTRLsystem advanced operations

3. Fill in the fields as desired.

Tip: Fields marked with a red asterisk (*) are mandatory.

Note: Please note that there can never be two users with the same username!

In case you have already synced external users, you will **not** be able to create local users using the same username.

In the same way external users with the same username as already existing local users will **not** be synced.

You can also directly add the user to groups from this page or do it later.

a) Click the **Join Groups** button.

The **Edit group membership** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-3

b) Select the groups you want to add this user to.
c) Click the Save button.

The selected groups will show on the *User info* page.

[Abbildung nur im Original-PDF enthalten]

Image 7-4

4. Click the **Next** button.

The *Password* page opens.

R591969 /22 Barco CTRL

181--- Page 182 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–5

5. Enter and confirm a password for the user.

Tip: You can also require the password to be changed upon initial login.

Tip: You can navigate to the password policy page and adjust it as needed by clicking the Edit password policy link.

For more information, please refer to “General user management operations”, page 218.

6. Click the Finish button.

The user is created and the User details are shown.

[Abbildung nur im Original-PDF enthalten]

Image 7–6

7. Choose to either assign roles to the user or add them to groups:

- Add to groups: Navigate to the tab Groups (step 8)
- Assign roles: Navigate to the tab Roles (step 9)

8. Add the user to groups:

[Abbildung nur im Original-PDF enthalten]

Image 7–7

a) Click the Edit memberships button.

The Edit group membership dialog opens.

182

R591969 /22 Barco CTRL--- Page 183 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–8

b) Select all groups you want to add the user to.
c) Click the Save button.

The user will be added to the selected groups.

[Abbildung nur im Original-PDF enthalten]

Image 7–9

9. Assign roles to the user:

[Abbildung nur im Original-PDF enthalten]

Image 7–10

Note: **Assigned roles** are roles directly assigned to the user.
**Inherited roles** are roles the user “inherited” via group membership.

a) Click the **Edit roles** button.

The **Assign roles** dialog opens.

R591969 /22 Barco CTRL

183--- Page 184 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-11

b) Select all roles you want to assign to the user.

Note: CTRLsystem comes with two roles by default.

- admin: Can access CTRLsystem.
- operator: Can access CTRLwall & CTRLdesk.

c) Click the **Save** button.

The selected roles will be assigned to the user.

[Abbildung nur im Original-PDF enthalten]

Image 7-12

Note: **Assigned roles** are roles directly assigned to the user.

**Inherited roles** are roles the user “inherited” via group membership.

## How to change user credentials

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-13

2. Select a user to manage.

184

R591969/22 Barco CTRL--- Page 185 ---

CTRLsystem advanced operations

The **User details** open.

[Abbildung nur im Original-PDF enthalten]

Image 7–14

3. Click the **Reset password** button.

The **Reset password** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–15

4. Enter and confirm a new password for the user.

*Tip:* You can also require the password to be changed upon initial login.

*Tip:* You can navigate to the password policy page and adjust it as needed by clicking the **Edit password policy** link.

For more information, please refer to “General user management operations”, page 218.

5. Click the **Reset** button to complete the change.

### How to create a local group

Please note that there can never be two groups with the same name!

In case you have already synced external groups, you will **not** be able to create local groups using the same name.

In the same way external groups with the same name as already existing local groups will **not** be synced.

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

R591969 /22 Barco CTRL

185--- Page 186 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-16

2. Switch to the **Groups** page at the top.

The **Groups** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-17

3. Click the **Create group** button.

The **Create group** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-18

4. Enter a name for the new group.

*Tip:* You can also directly add users to the group from this page or do it later.

a) Click the **Add members** button.

The **Add members** dialog opens.

186

R591969 /22 Barco CTRL--- Page 187 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-19

b) Select all users you want to add to the group.

Tip: You can also search for users.

c) Click the **Save** button.

The selected users will be shown on the **Create group** page.

[Abbildung nur im Original-PDF enthalten]

Image 7-20

5. Click the **Create** button.

The group is created and the **Group details** are shown.

[Abbildung nur im Original-PDF enthalten]

Image 7-21

## How to manage a local group

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

R591969 /22 Barco CTRL

187--- Page 188 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-22

2. Switch to the **Groups** page at the top.

The **Groups** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-23

3. Select a local group to manage.

The **Group details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-24

4. Here you can perform a number of operations:

Rename the group: Step 5
Add members to the group: Step 6
Assign roles to the group: Step 7
Assign permissions to the group: Step 8
Delete the group: Step 9

5. Rename the group:

a) Enter a new name for the group.

188

R591969 /22 Barco CTRL--- Page 189 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-25

The **Save** button becomes available.

b) Click the **Save** button.

The group will be renamed.

[Abbildung nur im Original-PDF enthalten]

Image 7-26

6. Add members to the group:

a) Navigate to the **Members** tab.

The members section opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-27

b) Click the **Edit members** button.

The **Edit group members** dialog opens.

R591969 /22 Barco CTRL

189--- Page 190 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-28

c) Select all the users you want to add to the group.

Tip: You can also search for users.

d) Click the **Save** button.

The users will be added to the group and shown in the members section.

[Abbildung nur im Original-PDF enthalten]

Image 7-29

7. Assign roles to the group:

a) Navigate to the **Roles** tab.

The **Roles** section opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-30

b) Click the **Edit roles** button.

The **Assign roles** dialog opens.

190

R591969 /22 Barco CTRL--- Page 191 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-31

c) Select all the roles you want to assign to this group.
d) Click the Save button.

The roles will be assigned to the group and shown in the role mapping section.

[Abbildung nur im Original-PDF enthalten]

Image 7-32

8. Assign permissions to the group:

a) Navigate to the **Permissions** tab.

The **Permissions** section opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-33

b) Click the **Create permission** button.

The **Add permission** wizard opens on page 1 *Action*.

R591969 /22 Barco CTRL

191--- Page 192 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–34

c) Follow the instructions on screen to create the permission.

For more information, please refer to “Create permissions”, page 234.

d) Navigate back to the Permissions section of the Group details to see the permission.

[Abbildung nur im Original-PDF enthalten]

Image 7–35

9. Delete the group:

a) Click the Delete group button.

[Abbildung nur im Original-PDF enthalten]

Image 7–36

b) Confirm that you want to delete the group.

The group is deleted.

#### 7.1.2 External user management

##### 7.1.2.1 LDAP user management

Barco CTRL currently supports Microsoft AD in read only mode! It is not possible to sync local users and groups back to Microsoft AD.

##### How to add an external LDAP provider

1. Select Settings from the hamburger menu (☐).

192

R591969 /22 Barco CTRL--- Page 193 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-37

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-38

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-39

3. Click the **Connect LDAP** button in the *User federation* section.

The **LDAP connection** wizard opens on page one: *LDAP connection*.

R591969 /22 Barco CTRL

193--- Page 194 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-40

4. Select the desired encryption and fill out the fields as needed.

Please check the following screenshot on where to find the user DN (distinguishedName) in Microsoft AD:

[Abbildung nur im Original-PDF enthalten]

Image 7-41 This is an example configuration, the configuration of your own AD may look different.

For a detailed list of all the various fields, please refer to “LDAP user management”, page 192.

5. Click the **Next** button to continue.

Page 2 *User import* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-42

6. Fill out the fields as needed.

*Tip:* You can hover over the little info icons (🖼️) to get more information about the various fields.

*Note:* You can manually import all users from the active directory by clicking the **Import users** button.

7. Click the **Next** button to continue.

Page 3 *Group import* opens.

194

R591969 /22 Barco CTRL--- Page 195 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–43

8. Fill out the fields as needed.

Tip: You can hover over the little info icons (🖼️) to get more information about the various fields.

Note: You can manually import all groups from the active directory by clicking the **Import groups** button.

9. Click the **Next** button to continue.

Page 4 *Synchronization settings* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–44

10. Enable/Disable Periodic sync of changed users and groups and set the desired interval.
11. Click the Finish button to complete the LDAP configuration.

The external LDAP connection will be shown on the **Users** page.

[Abbildung nur im Original-PDF enthalten]

Image 7–45

R591969 /22 Barco CTRL

195--- Page 196 ---

CTRLsystem advanced operations

## Overview of LDAP settings

These settings are also explained via tooltips, simply click on the help icon (🔗) of a setting to find out more.

|  Setting | Importance | Description | Examples (mandatory fields)  |
| --- | --- | --- | --- |
|  **Connection and authentication settings**  |   |   |   |
|  Connection URL | **Mandatory** | Connection URL to your LDAP server. | ldap://192.168.1.1 or ldaps://<host>.<domain_name>  |
|  Bind DN | **Mandatory** | DN of the LDAP admin, which will be used by Keycloak to access LDAP server. Syntax: cn=<bind user>,<user DN> | CN=Administrator, CN=Users,DC= domain_name,DC= com  |
|  Bind credentials | **Mandatory** | Password of LDAP admin. This field is able to obtain its value from vault, use ${vault.ID} format. | ***  |
|  **LDAP searching and updating**  |   |   |   |
|  Users DN | **Mandatory** | Full DN of LDAP tree where your users are. This DN is the parent of LDAP users. It could be for example 'ou=users,dc=example,dc=com' assuming that your typical user will have DN like 'uid='john', ou=users,dc=example,dc=com'. | ou=users,dc= example,dc=com  |
|  Username LDAP attribute | **Mandatory** | Name of the LDAP attribute, which is mapped as Keycloak username. For many LDAP server vendors it can be 'uid'. For Active directory it can be 'sAMAccountName' or 'cn'. The attribute should be filled for all LDAP user records you want to import from LDAP to Keycloak. | sAMAccountName  |
|  RDN LDAP attribute | **Mandatory** | Name of the LDAP attribute, which is used as RDN (top attribute) of typical user DN. Usually it's the same as the Username LDAP attribute, however it is not required. For example for Active directory, it is common to use 'cn' as RDN attribute when username attribute might be 'sAMAccountName'. | cn  |
|  Groups DN | **Mandatory** | Full DN of LDAP tree where your groups are. This DN is the parent of LDAP groups. | CN=Users,dc=lux, dc=ctrl  |
|  Preserve group inheritance | Optional | Flag whether group inheritance from LDAP should be propagated to Barco CTRL. If turned off, then all LDAP groups will be mapped as flat top-level groups in Barco CTRL. Otherwise group inheritance is preserved into Barco CTRL, but the group sync might fail if LDAP structure contains recursions or multiple parent groups per child groups. | N/A  |
|  Group name LDAP attribute | **Mandatory** | Name of LDAP attribute, which is used in group objects for name and RDN of group. It is common to use 'cn'. In this | cn  |

196

R591969 /22 Barco CTRL--- Page 197 ---

CTRLsystem advanced operations

|  Setting | Importance | Description | Examples (mandatory fields)  |
| --- | --- | --- | --- |
|   |  | case typical group/role object may have DN like 'cn=Group1,ou= groups,dc= example,dc=org' |   |
|  Synchronization settings  |   |   |   |
|  Periodic sync of changed users and groups | Optional | Whether periodic synchronization of changed or newly created LDAP users and groups should be enabled or not. | N/A  |
|  Sync interval | Optional | Period for synchronization of changed or newly created LDAP users and groups in minutes/hours/days. | N/A  |

#### How to edit LDAP settings

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 7–46

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–47

2. Navigate to the Users tab on the left.

The Users page opens.

R591969 /22 Barco CTRL

197--- Page 198 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-48

3. Select the **Edit** option from the kebab menu (⊞) of the external LDAP connection.

[Abbildung nur im Original-PDF enthalten]

Image 7-49

The **LDAP settings** open on page 1 *LDAP connection*.

[Abbildung nur im Original-PDF enthalten]

Image 7-50

4. Edit all settings as desired.

For more information, check the section **How to add an external LDAP provider** above.

5. Click the **Finish** button to confirm your changes.

## How to disable an LDAP connection

1. Select **Settings** from the hamburger menu (⬛).

[Abbildung nur im Original-PDF enthalten]

Image 7-51

The **Settings** menu opens.

198

R591969/22 Barco CTRL--- Page 199 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–52

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–53

3. Toggle the **On/Off** switch (☐) of the external LDAP connection to the *Off* position.
4. Confirm that you want to disable the external LDAP connection.

[Abbildung nur im Original-PDF enthalten]

Image 7–54

The LDAP connection will be disabled.

[Abbildung nur im Original-PDF enthalten]

Image 7–55

## How to enable an LDAP connection

1. Select **Settings** from the hamburger menu (☐).

R591969 /22 Barco CTRL

199--- Page 200 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–56

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–57

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–58

3. Toggle the **On/Off** switch (🖼️) of the disabled LDAP connection to the *On* position.

The LDAP connection will be enabled.

200

R591969 /22 Barco CTRL--- Page 201 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-59

# How to delete an LDAP connection

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-60

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-61

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

R591969 /22 Barco CTRL

201--- Page 202 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-62

3. Select the **Delete connection** option from the kebab menu (Ⓡ) of the external LDAP connection.

[Abbildung nur im Original-PDF enthalten]

Image 7-63

4. Confirm that you want to delete the external LDAP connection.

[Abbildung nur im Original-PDF enthalten]

Image 7-64

The LDAP connection will be removed.

[Abbildung nur im Original-PDF enthalten]

Image 7-65

## How to sync users via LDAP

Please note that there can never be two users/groups with the same name!

In case you have already synced external users/groups, you will **not** be able to create local users/groups using the same name.

In the same way external users/groups with the same name as already existing local users/groups will **not** be synced.

## How to automatically sync users/groups:

1. Make sure the **Periodic sync of changes users and groups** option in your LDAP settings is enabled.

*Note:* The setting is enabled by default.

202

R591969/22 Barco CTRL--- Page 203 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-66

The Sync interval option appears.

2. Enter the time between syncs in minutes/hours/days.
3. Click the Finish button to confirm your changes.

How to manually sync users/groups:

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-67

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-68

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

R591969 /22 Barco CTRL

203--- Page 204 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–69

3. Select one of the following options from the kebab menu (≡) of the external LDAP connection.

▶ Select to sync only the users/groups that have been changed (added/edited/removed) since the last sync: Sync changes
▶ Select to sync all users/groups: Sync all users

[Abbildung nur im Original-PDF enthalten]

Image 7–70

The system will show that the sync was successful.

### How to delete groups imported via LDAP

1. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–71

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–72

2. Navigate to the Users tab on the left.

204

R591969 /22 Barco CTRL--- Page 205 ---

CTRLsystem advanced operations

The Users page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–73

3. Select the Delete group settings option from the kebab menu (≡) of the external LDAP connection.

[Abbildung nur im Original-PDF enthalten]

Image 7–74

Caution: This will delete all imported groups and clear the fields on page 3 Group import of the LDAP settings.

4. Confirm that you want to delete the group settings.

[Abbildung nur im Original-PDF enthalten]

Image 7–75

##### 7.1.2.2 SAML IDP user management

##### How to add an external IDP provider

Barco CTRL supports a maximum of four IDP providers at the same time.

IDP provider connections can only be configured when public certificates are configured correctly. For more information, please refer to "Public certificates", page 248.

1. Select Settings from the hamburger menu (≡).

R591969 /22 Barco CTRL

205--- Page 206 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-76

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-77

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-78

3. Click the **Connect IDP** button in the *Identity providers* section.

The **IDP connection** wizard opens on page one: *Metadata import*.

206

R591969 /22 Barco CTRL--- Page 207 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-79

4. Select the desired way to import your **SAML configuration settings**:

URL
XML file

Then click the **Next** button to continue.

or

Click the button **Skip this step** to manually set up your SAML configuration.

Page 2 *Identity provider connection* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-80

5. Fill out the fields as needed.

*Note*: If you imported the SAML settings in step 4, all fields except the **Button label on login page** will be filled in already.

[Abbildung nur im Original-PDF enthalten]

Image 7-81

6. Click the **Next** button to continue.

Page 3 *Signature and encryption* opens.

R591969 /22 Barco CTRL

207--- Page 208 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-82

7. Select the options as needed.

*Note:* If you imported the SAML settings in step 4, all options will be set already.

8. Click the **Next** button to continue.

Page 4 *Certificates* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-83

9. Enter the metadata URL to import the certificates.

*Note:* If you imported the SAML settings in step 4, this will be filled in already.

or

Disable the **Use metadata URL** toggle to manually enter your certificate.

[Abbildung nur im Original-PDF enthalten]

Image 7-84

10. Click the **Next** button to continue.

Page 5 *Authentication context requirements* opens.

208

R591969 /22 Barco CTRL--- Page 209 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-85

11. Select the options as needed.

*Note:* If you imported the SAML settings in step 4, all options will be set already.

12. Click the **Next** button to continue.

Page 6 *Principal configuration* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-86

13. Select the options as needed.

*Note:* If you imported the SAML settings in step 4, all fields will be set already.

14. Click the **Next** button to continue.

Page 7 *User attribute mapping* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-87

15. Enter the fields as needed.

*Note:* The **username** field is mandatory.

R591969/22 Barco CTRL

209--- Page 210 ---

CTRLsystem advanced operations

Caution: If the username mapper is incorrectly configured during SAML setup and points to an attribute that does not exist in the SAML response, the system will automatically use the IdP ID as the username. Updating the username mapping in the SAML configuration alone will not update the existing username, as the username mapping is only applied during the user's first login. To correct the username, administrators must remove the user from the CTRL Admin UI. The username will then be updated according to the new mapping the next time the user logs in.

16. Click the Next button to continue.

Page 8 Copy metadata opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–88

Tip: You can hover over the little info icons (🖼️) to get more information about the various fields.

17. Copy the Barco CTRL metadata to your identity provider to complete the configuration.
18. Click the Finish button to close the IDP connection wizard.

The IDP provider will be shown on the Users page.

[Abbildung nur im Original-PDF enthalten]

Image 7–89

Note: The interface will show that the IDP provider does not have any role mappers yet.

19. To make the IDP provider usable, you need to set up role mappers as described below.

### How to set up IDP role mappers

Mappers will overwrite existing groups / roles on users.

1. Select Settings from the hamburger menu (🖼️).

210

R591969 /22 Barco CTRL--- Page 211 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-90

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-91

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-92

*Note*: The interface will show that the IDP provider does not have any role mappers yet.

3. Select **Edit mappers** from the kebab menu (⇧) of the desired IDP provider.

The **mappers** page of the IDP provider opens.

R591969 /22 Barco CTRL

211--- Page 212 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-93

4. Click the **Add mapper** button in the top right.

The **Add mapper** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-94

5. Fill in the fields as needed:

a) Enter a Name for the new mapper.
b) Set the desired Mapper type.

- Attribute to group: For group mappers
- Attribute to role: For role mappers

c) Enter *key* and *value* of the desired **Attributes**.

*Note*: With the option Allow regex attribute values you can bulk assign mappers to multiple users.

For example **everybody that has an email address with @barco.com** would use the following attribute:

*Attribute key*: `email`

*Attribute value*: `@barco.com`

*Allow regex attribute values*: `On`

The exact key and value data is highly dependent on the respective IDP provider.

[Abbildung nur im Original-PDF enthalten]

Image 7-95

6. Click the **Select role** button to assign a role to the mapper.

212

R591969/22 Barco CTRL--- Page 213 ---

CTRLsystem advanced operations

The **Select role** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-96

7. Select which role to assign to the mapper.
8. Click the Save button to confirm the selection.

The selected role is shown on the **Add mapper** page.

[Abbildung nur im Original-PDF enthalten]

Image 7-97

9. Click the **Add** button to save the new mapper.

The new mapper will be shown on the **mappers** page.

[Abbildung nur im Original-PDF enthalten]

Image 7-98

10. Navigate back to the **Users** page using the breadcrumb navigation in the top left.

The Users page opens.

R591969 /22 Barco CTRL

213--- Page 214 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–99

The IDP provider is shown without the mapper warning and is now usable on Barco CTRL login pages.

[Abbildung nur im Original-PDF enthalten]

Image 7–100 Example of IDP provider option on CTRLsystem login

Note: IDP provider login options will not be visible in CTRLdesk unless the public certificates are configured correctly.

For more information, please refer to “Public certificates”, page 248.

# Overview of IDP settings

|  Setting | Description  |
| --- | --- |
|  **Identity provider connection settings**  |   |
|  Button label on login page | Label to be shown on the button in the login page.  |
|  Identity provider entity ID | Unique entity ID from the IDP.  |
|  Single sign-on service URL | Endpoint to send the auth request.  |
|  Response binding | SAML binding protocol the IDP will use to send back the *SAMLresponse*.  |
|  Authentication request binding | SAML binding protocol the service provider will use to send the *AuthnRequest* to the IDP.  |
|  Single logout service URL | Endpoint to handle logout requests  |
|  Logout binding | SAML binding protocol for sending logout requests  |
|  Backchannel logout | Send logout directly to service provider (skip browser). • Barco CTRL must be reachable. • URL must be public.  |

Signature and encryption settings

214

R591969 /22 Barco CTRL--- Page 215 ---

CTRLsystem advanced operations

|  Setting | Description  |
| --- | --- |
|  Signature requirement (Sign requests and assertions) | Algorithm to encrypt communication between service provider and IDP.  |
|  SAML signature key | Define which part of the SAML exchange to sign.  |
|  Assertion encryption | Algorithm to sign SAML assertions from IDP.  |
|  **Certificates**  |   |
|  Certificate | Certificate used by the IDP to sign the *SAMLresponse* with. Can be URL, file, or manual.  |
|  **Authentication context requirements**  |   |
|  Authentication class comparison | Defines how the service provider compares the requested vs. actual authentication context.  |
|  Authentication context classes | A list of URIs specifying the authentication methods the service provider will accept. E.g. *urn:oasis:names:tc:SAML:2.0:ac:classes:Password*  |
|  Authentication context declarations | Similar to classes but references full authentication context declarations (XML documents) rather than well-known class URIs. Less commonly used.  |
|  Force authentication | Force the user to re-authenticate every time.  |
|  **Principal configuration**  |   |
|  NameID policy format | Format to use for the *NameID* element in the SAML assertion. If unspecified: IDP can choose.  |
|  Principal type | Defines what part pf the SAML assertion is used to identify the user. If Principal type is attribute based: A field appears to fill it in.  |
|  Case sensitive username | Username matching against local accounts is case-sensitive.  |
|  **User attribute mapping**  |   |
|  All fields | User mappers (IDP fields to service provider user) Groups and roles mappers need to be defined separately.  |

### How to edit an external IDP provider

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–101

The **Settings** menu opens.

R591969 /22 Barco CTRL

215--- Page 216 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-102

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-103

3. Select **Edit connection** from the kebab menu (🗑) of the IDP provider you want to edit.

The IDP connection setup opens on page 1 *Identity provider connection*.

[Abbildung nur im Original-PDF enthalten]

Image 7-104

4. Edit the settings on all pages as needed.
5. Click the Cancel button to discard the changes.

or

Click the **Save** button to confirm the changes.

## How to delete an external IDP provider

1. Select **Settings** from the hamburger menu (🗑).

216

R591969 /22 Barco CTRL--- Page 217 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-105

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-106

2. Navigate to the **Users** tab on the left.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-107

3. Select Delete connection from the kebab menu (E) of the IDP provider you want to remove.
4. Confirm that you want to remove the IDP provider.

[Abbildung nur im Original-PDF enthalten]

Image 7-108

The IDP provider is removed from the **Users** page.

R591969 /22 Barco CTRL

217--- Page 218 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-109

## How to sync users via external IDP providers

Users will get added to the CTRLsystem users list once they log in via the IDP provider for the first time.

### 7.1.3 General user management operations

#### How to manage user authentication

This does not apply to IDP providers.

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-110

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-111

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

218

R591969/22 Barco CTRL--- Page 219 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-112

3. Click the **Configure** button in the *Password policy* section.

The **Password policy** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-113

4. Here you can configure any of the following options for the passwords of local and external users:

# General requirements:

Minimum Length
- Lowercase Characters
- Uppercase Characters
Special Characters
NotUsername
Numeric Characters

# Local user requirements:

Not recently used
- Password expiry period

*Note:* The local user requirements apply to local users **only**!

5. Click the **Save** button to confirm any changes.

The **Security** page opens.

R591969 /22 Barco CTRL

219--- Page 220 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-114

6. Click the **Configure** button in the *Brute force detection* section.

The **Brute force detection** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-115

7. Set the maximum allowed number of login failures before a user gets locked and the time in minutes until they can try to login again.
8. Click the Save button to confirm any changes.

## How to delete users

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-116

2. Select the user you want to delete.

The **User details** open.

220

R591969/22 Barco CTRL--- Page 221 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-117

3. Click the **Delete user** button.

The **Delete local user** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-118

4. Confirm that you wish to delete the user.

The user will be deleted.

## How to lock users

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-119

2. Select the user you want to lock.

The **User details** open.

[Abbildung nur im Original-PDF enthalten]

Image 7-120

R591969 /22 Barco CTRL

221--- Page 222 ---

CTRLsystem advanced operations

3. Click the **Lock user** button.

The **Lock user** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-121

4. Confirm that you wish to lock the user.

The user will be locked.

[Abbildung nur im Original-PDF enthalten]

Image 7-122

This has the same effect as deleting a user but can easily be reversed.

## How to unlock locked users

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-123

2. Select the locked user(s) you want to unlock.

222

R591969 /22 Barco CTRL--- Page 223 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–124

3. Click the **Unlock user(s) (x)** button.

*Tip:* **X** represents the number of selected locked users.

The selected user(s) will be unlocked.

## How to assign groups and roles to users

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–125

2. Select the user that you want to assign roles or add to a group.

*Note:* Groups are collections of permissions.

The **User details** page will open.

[Abbildung nur im Original-PDF enthalten]

Image 7–126

3. Choose to either assign roles to the user or add them to groups:

Add to groups: Navigate to the tab Groups (step 4)
Assign roles: Navigate to the tab Roles (step 5)

R591969/22 Barco CTRL

223--- Page 224 ---

CTRLsystem advanced operations

# 4. Add the user to groups:

[Abbildung nur im Original-PDF enthalten]

Image 7-127

a) Click the **Edit memberships** button.

The **Edit group membership** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-128

b) Select all groups you want to add the user to.
c) Click the Save button.

The user will be added to the selected groups.

[Abbildung nur im Original-PDF enthalten]

Image 7-129

# 5. Assign roles to the user:

224

R591969 /22 Barco CTRL--- Page 225 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-130

a) Click the **Edit roles** button.

The **Assign roles** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-131

b) Select all roles you want to assign to the user.

*Note*: CTRLsystem comes with two roles by default.

- admin: Can access CTRLsystem.
- operator: Can access CTRLwall & CTRLdesk.

c) Click the **Save** button.

The selected roles will be assigned to the user.

[Abbildung nur im Original-PDF enthalten]

Image 7-132

## How to assign permissions to users

1. Click the **Users** button on the CTRLsystem dashboard.

The **Users** page opens.

R591969 /22 Barco CTRL

225--- Page 226 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-133

2. Select the user that you want to assign roles or add to a group.

*Note:* Groups are collections of permissions.

The **User details** page will open.

[Abbildung nur im Original-PDF enthalten]

Image 7-134

3. Navigate to the **Permissions** tab.

The *Permissions* section opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-135

4. Click the **Create permission** button.

The **Add permission** wizard opens on Page 1 *Action*.

226

R591969 /22 Barco CTRL--- Page 227 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–136

5. Follow the instructions on screen to create a new permission.

For more information, please refer to “Create permissions”, page 234.

6. Navigate back to the Permissions section of the User details to see the permission.

[Abbildung nur im Original-PDF enthalten]

Image 7–137

## 7.2 Source permissions

The Barco CTRL source permission system is attribute based. You can create a list of attributes that get then assigned to your various sources, walls, and desks. Based on those attributes you can create permissions for users and groups, which sources they can and cannot access on the respective walls and desks.

CAUTION: After you upgrade to Barco CTRL 1.4.0 an operator role-based permission with access to all sources on all walls and desks will be automatically created to prevent breaking changes. On fresh installations of Barco CTRL 1.4.0 you must create and assign permissions in order for your users and groups to have access to any sources on the various walls and desks as Barco CTRL follows the “secure by default” mindset!

### 7.2.1 Attributes and categories

Attributes are used to categorize your sources and workplaces (walls and desks) and make it easier to give users and groups access to similar sources on respective walls and desks quickly.

Attributes are sorted into categories to make managing and assigning them easier.

By default, Barco CTRL comes with one (1) attribute category (Location) already configured and four (4) placeholder categories that you can rename as desired. You can then add up to 1,500 attributes overall (between sources and workplaces).

R591969 /22 Barco CTRL

227--- Page 228 ---

CTRLsystem advanced operations

### 7.2.1.1 Rename categories

You cannot create new categories, instead you can rename the existing four placeholder categories as you see fit.

You can also not delete categories, but empty categories (categories that do not have any child attributes) will not be shown in the Organize tab.

This example shows categories for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 7–138

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–139

As no attributes have been created yet, this tab shows you the current sources and their type.

3. Click the **Manage attributes** button.

The **Manage source attributes** page opens.

228

R591969 /22 Barco CTRL--- Page 229 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-140

This page shows your existing source attributes in their respective categories.

4. Hover over a category to show its kebab menu (E).
5. Select the Rename option from the context menu.

The category name field opens.

6. Enter a new name for the category.
7. Either hit the Enter key or click outside the name field to finish renaming the category.

The renamed category is shown on the **Manage source attributes** page.

8. Navigate back to the **Organize** tab of the Sources page via the breadcrumb navigation in the top left.

### 7.2.1.2 Create attributes

This example shows attributes for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 7-141

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

R591969 /22 Barco CTRL

229--- Page 230 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–142

This page shows you all existing sources and the attributes from the various categories assigned to them.

3. Click the **Manage attributes** button.

The **Manage source attributes** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–143

This page shows your existing source attributes in their respective categories.

4. Click the plus icon (🖼️) after a category to create a new attribute.

*Tip:* You can also create nested attributes by clicking the plus icon (🖼️) after an existing attribute. The icon will appear when you hover over an existing attribute.

*Tip:* You can expand existing nested attributes by clicking the arrow (🖼️) in front of them.

The attribute name field opens.

5. Enter a name for the new attribute.
6. Either hit the Enter key or click outside the name field to finish creating the attribute.

The new attribute is shown on the **Manage source attributes** page.

7. Navigate back to the **Organize** tab of the Sources page via the breadcrumb navigation in the top left.

### 7.2.1.3 Rename attributes

This example shows attributes for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

230

R591969 /22 Barco CTRL--- Page 231 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-144

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-145

This page shows you all existing sources and the attributes from the various categories assigned to them.

3. Click the **Manage attributes** button.

The **Manage source attributes** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-146

This page shows your existing source attributes in their respective categories.

4. Hover over an attribute to show its kebab menu (I).
5. Select the Rename option from the context menu.

The attribute name field opens.

6. Enter a new name for the attribute.
7. Either hit the Enter key or click outside the name field to finish renaming the attribute.

The renamed attribute is shown on the **Manage source attributes** page.

8. Navigate back to the **Organize** tab of the Sources page via the breadcrumb navigation in the top left.

R591969 /22 Barco CTRL

231--- Page 232 ---

CTRLsystem advanced operations

### 7.2.1.4 Delete attributes

This example shows attributes for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 7–147

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–148

This page shows you all existing sources and the attributes from the various categories assigned to them.

3. Click the **Manage attributes** button.

The **Manage source attributes** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–149

This page shows your existing source attributes in their respective categories.

4. Hover over an attribute to show its kebab menu (E).

*Tip:* You can expand nested attributes by clicking the arrow (X) in front of them.

5. Select the **Delete** option from the context menu.

232

R591969 /22 Barco CTRL--- Page 233 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-150

6. **Confirm** that you wish to delete the attribute.

The attribute is removed from the **Manage source attributes** page.

7. Navigate back to the **Organize** tab of the Sources page via the breadcrumb navigation in the top left.

### 7.2.1.5 Assign attributes

This example shows attributes for sources, but walls and desks use the same steps.

1. Click the **Sources** button on the CTRLsystem dashboard.

The **Sources** page opens on the Setup tab.

[Abbildung nur im Original-PDF enthalten]

Image 7-151

2. Navigate to the **Organize** tab of the Sources page.

The **Organize** tabs opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-152

This page shows you all existing sources and the attributes from the various categories assigned to them.

3. Click the cell of a category column on a source that you want to assign an attribute.

The **Assign attribute** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-153

R591969 /22 Barco CTRL

233--- Page 234 ---

CTRLsystem advanced operations

4. Select the attribute from this category that you want to assign to this source.
5. Click the Save and close button.

The dialog closes and the source will now show the assigned attribute.

[Abbildung nur im Original-PDF enthalten]

Image 7–154

A source can only have one attribute in each category. If you select a different attribute, the original one will get replaced.

To un-assign attributes, simply open the **Assign attribute** dialog again and **uncheck** the attribute you want to remove from the source.

## 7.2.2 Permissions

Permissions are used to link the source and workplace attributes to groups, roles, or users, essentially controlling what sources or workplaces a group/role/user has access to.

Permissions also work with API clients. They are featured in the list of users as `service-account-[clientname]`.

For more information on API clients, please refer to “API client management”, page 309.

### 7.2.2.1 Create permissions

This example shows the steps for groups, but roles and users follow the same principle:

1. Click the **Permissions** button on the CTRLsystem dashboard.

The **Permissions** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–155

This page shows all current groups, roles, or users with their respective permissions.

2. Click the **Create permission** button in the top right.

The permission creation page opens.

234

R591969 /22 Barco CTRL--- Page 235 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-156

3. Select **Groups** to create and assign permissions to user groups.

The list of current groups opens.

4. Select the group you want to create a permission for.

*Tip:* You can search for specific groups via the search field.

5. Click the **Next** button to continue.

The **Add permission** wizard opens on page 1 “*Action*”.

[Abbildung nur im Original-PDF enthalten]

Image 7-157

6. Select the desired **Action** of the new permission:

**View:**

View sources on a desk.
- Publish sources on a wall.

**Interact:**

View sources on a desk.
- Publish sources on a wall.
Interact with sources.

7. Click the **Next** button to continue.

Page 2 “*Sources*” opens.

R591969 /22 Barco CTRL

235--- Page 236 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–158

8. Select all desired source attributes to add to this new permission.

Tip: OR logic is used when you select multiple attributes from the same category.
AND logic is used when you select attributes from different categories.

Note: When you select an attribute that has child attributes, those will also be added to the permission.

9. Select the All sources button in the top left to give the group unrestricted access to all current and future sources.
10. Click the Next button to continue.

Page 3 “Workplaces” opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–159

11. Select all desired workplace attributes (walls/desks) to add to this new permission.

Tip: OR logic is used when you select multiple attributes from the same category.
AND logic is used when you select attributes from different categories.

Note: When you select an attribute that has child attributes, those will also be added to the permission.

or

Select the All workplaces button in the top left to give the group unrestricted access to all current and future walls and desks.

12. Click the Finish button to save the new permission.

The list of current permissions for this group opens.

236

R591969 /22 Barco CTRL--- Page 237 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–160

13. Click the + Add permission button to create another permission for the same group.

or

Click the Save button to save any changes made to the permissions.

In CTRLdesk the changes will take effect automatically after around 10 seconds without any active input from the operator.

In CTRLwall the changes will only take effect once there is active input from the operator (such as refreshing the page).

In both applications, sources that the operator does no longer have permission to access, will show an error message but already published content in CTRLwall will remain published.

### 7.2.2.2 Edit permissions

This example shows the steps for groups, but roles and users follow the same principle:

1. Click the Permissions button on the CTRLsystem dashboard.

The Permissions page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–161

This page shows all current groups, roles, or users with their respective permissions.

2. Hover over the group of which you want to edit a permission.

The Edit and Delete buttons show.

R591969 /22 Barco CTRL

237--- Page 238 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-162

3. Click the **Edit** button.

The list of current permissions for this group opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-163

4. Select **Edit** from the kebab menu (🔒) of the permission you want to edit.

The **Edit permission** wizard opens on page 1 “*Action*”.

[Abbildung nur im Original-PDF enthalten]

Image 7-164

5. Edit the permission as desired.
6. Click the Finish button to save the changes.

The edited permission is shown in the list of permissions for this group.

238

R591969 /22 Barco CTRL--- Page 239 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–165

7. Click the **Save** button to confirm any changes made to the permissions of this group.

The changes will take effect after around 10 seconds.

Users do not need to re-open a source or login again.

If a user loses permission to access a source, the source will show an error message.

### 7.2.2.3 Delete permissions

These examples shows the steps for groups, but roles and users follow the same principle.

#### How to delete individual permissions

1. Click the **Permissions** button on the CTRLsystem dashboard.

The **Permissions** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–166

This page shows all current groups, roles, or users with their respective permissions.

2. Hover over the group of which you want to edit a permission.

The **Edit** and **Delete** buttons show.

[Abbildung nur im Original-PDF enthalten]

Image 7–167

3. Click the **Edit** button.

R591969 /22 Barco CTRL

239--- Page 240 ---

CTRLsystem advanced operations

The list of current permissions for this group opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-168

4. Select **Delete** from the kebab menu (||) of the permission you want to delete.

[Abbildung nur im Original-PDF enthalten]

Image 7-169

5. **Confirm** that you wish to delete the permission.

The permission is removed from the list.

6. Click the **Save** button to confirm any changes made to the permissions of this group.

The changes will take effect after around 10 seconds.

Users do not need to re-open a source or login again.

If a user loses permission to access a source, the source will show an error message.

## How to delete all permissions of a group/role/user

1. Click the **Permissions** button on the CTRLsystem dashboard.

The **Permissions** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-170

This page shows all current groups, roles, or users with their respective permissions.

2. Hover over the group of which you want to edit a permission.

The **Edit** and **Delete** buttons show.

240

R591969 /22 Barco CTRL--- Page 241 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–171

3. Click the Delete button.

[Abbildung nur im Original-PDF enthalten]

Image 7–172

4. Confirm that you wish to delete the permissions.

The group and its permissions are removed from the list.

The changes will take effect after around 10 seconds.

Users do not need to re-open a source or login again.

If a user loses permission to access a source, the source will show an error message.

## 7.3 Encoder encryption

Barco CTRL utilizes encoder encryption for the NGS-D440 encoders by default.

To be able to use these encoders in an external (non Barco CTRL) system, the encryption needs to be turned off and the source URLs need to be exported.

This is not needed for NSG-D320 encoders!

You can always export the source URLs for sources using this encoder as explained below.

### Disable encoder encryption

1. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–173

The Settings menu opens.

R591969 /22 Barco CTRL

241--- Page 242 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-174

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-175

3. Toggle the Encoder encryption switch ( ) to turn the encryption off.

[Abbildung nur im Original-PDF enthalten]

Image 7-176

4. Confirm that you want to turn the encryption off.

Encoder encryption is now disabled.

## Export individual encoder source URLs

1. Click the **Sources** button on the CTRLsystem dashboard.

The CTRLsystem **Sources** page opens on the Setup tab.

2. Hover over the source you want to export.

The source information, as well as the Copy URL button appear.

242

R591969 /22 Barco CTRL--- Page 243 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–177

3. Click the Copy URL button (Enter URL) to copy the source URL into your clipboard.

# Export multiple encoder source URLs

1. Click the Sources button on the CTRLsystem dashboard.

The CTRLsystem Sources page opens on the Setup tab.

2. Select all sources you want to export with the selection buttons on the left.

The selected sources will get highlighted and the multiselect bar at the bottom will show.

[Abbildung nur im Original-PDF enthalten]

Image 7–178

3. Click the Download source URL(s) button on the multiselect bar at the bottom.

The source URLs will be exported and downloaded as a *.csv file.

# Modifying source URLs for use in non-Barco systems

The source URLs will be exported in the following format: nwwmgs://path2=(rtsp://ngs-d440-0808098086838287-prod.barco.internal/HDMIIn1/h26xstream0?mangled-uri=1&audio=0)

Before you can use these source URLs in external non-Barco systems, they need to be modified.

1. Remove all characters in front of rtsp://.
2. Remove the trailing bracket at the end of the URL.
3. Replace the encoder device name (ngs-d440-0808098086838287-prod.barco.internal in this example) with the IP adress of the encoder.

The new URL should look like this: rtsp://<ip address="" encoder="">/HDMIIn1/h26xstream0?mangled-uri=1&audio=0</ip>

### 7.4 Device security control

Barco CTRL can also make use of certain OpSpace devices.

R591969 /22 Barco CTRL

243--- Page 244 ---

CTRLsystem advanced operations

For detailed information on how to prepare the devices for migration, please refer to the **OpSpace Migration Guide** (*R5919691*).

Before you can add OpSpace devices to Barco CTRL., you need to lower the device security control in CTRLsystem.

## How to disable the device security control

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-179

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-180

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-181

3. Toggle the switch (🔊) in the *Only allow devices with factory-installed certificates* section to turn the device security control off.

244

R591969 /22 Barco CTRL--- Page 245 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–182

4. Click the **Disable** button to confirm that you want to disable the security control.

[Abbildung nur im Original-PDF enthalten]

Image 7–183

5. Wait for the security control to be disabled.

CTRLsystem will refresh once security control has been disabled.

The security control has been disabled.

[Abbildung nur im Original-PDF enthalten]

Image 7–184

You can now download the device security certificate to migrate OpSpace devices.

For more information, please refer to the **OpSpace Migration Guide** (*R5919691*).

## How to enable the device security control

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–185

The **Settings** menu opens.

R591969 /22 Barco CTRL

245--- Page 246 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-186

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-187

3. Toggle the switch ( ) in the *Only allow devices with factory-installed certificates* section to turn the device security control **on**.

[Abbildung nur im Original-PDF enthalten]

Image 7-188

4. Click the **Enable** button to confirm that you want to enable the security control.

[Abbildung nur im Original-PDF enthalten]

Image 7-189

5. Wait for the security control to be enabled.

CTRLsystem will refresh once security control has been enabled.

The security control has been enabled.

246

R591969 /22 Barco CTRL--- Page 247 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-190

## 7.5 System supervision via the Diagnostics page

Please note that the Diagnostics page is only accessible for users with the **admin** role.

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-191

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-192

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

R591969 /22 Barco CTRL

247--- Page 248 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–193

3. Click the Open button in the Diagnostics (Beta) section.

The Diagnostics page will open in a new browser tab.

[Abbildung nur im Original-PDF enthalten]

Image 7–194

4. Select the device you wish to observe from the Host drop-down list.

You can now view the following tabs, depending on the selected device type:

- Overview: General information about a device and its status
- Services: Detailed information about services currently running on a device.
- Gateway Data: Detailed information about gateways connected to a server.
- Interfaces: Information about the display layout and video outputs.
- Layout & Content: Detailed information about content currently running on a device.
- Gateway Sessions: Information about the sessions running on a gateway.
- API Statistics: Detailed information about API calls.
- Log: Detailed live logging.

You can also view and/or download the device configuration data in JSON format by clicking the Details button.

Please note that the live log feature will only show the current runtime values and will provide no historical data.

To access historical data, please refer to "Download a complete system support file", page 150.

## 7.6 Certificate management

### 7.6.1 Public certificates

#### 7.6.1.1 CA-signed certificates

How to create and upload a CA-signed certificate

1. Select Settings from the hamburger menu (≡).

248

R591969 /22 Barco CTRL--- Page 249 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–195

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–196

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–197

3. Click the **Install** button in the **Public certificate** section.

The **Public certificate** wizard opens on page 1 *Public certificate type*.

R591969 /22 Barco CTRL

249--- Page 250 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–198

4. Select the **CA-signed** certificate type.
5. Click the **Next** button to continue.

Page 2 *Download CSR* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–199

6. Enter your fully qualified domain name.
7. Click the **Download CSR file** button.
8. Create your signed certificate using the CSR file.

**Caution:** Barco cannot describe how to do this in detail as this is fully dependent on the individual customer and on the CA they have/use!

*Note:* The certificate file needs to meet the following requirements:

- PEM file format.
- X.509 certificate.
- Include the certificate signed by a trusted CA.
- Include any intermediate certificates in case of a trust chain to reach trusted CA.

9. Click the **I already have a certificate** button.

The **Upload public certificate** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–200

250

R591969 /22 Barco CTRL--- Page 251 ---

CTRLsystem advanced operations

10. Drag & drop your certificate file into the upload box, or click the box to browse to your file.

The system will show you that the upload was successful.

## 7.6.1.2 Self-signed certificates

### How to create and upload a self-signed certificate

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-201

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-202

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-203

3. Click the **Install** button in the **Public certificate** section.

The **Public certificate** wizard opens on page 1 *Public certificate type*.

R591969 /22 Barco CTRL

251--- Page 252 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-204

4. Select the Self-signed certificate type.
5. Click the Next button to continue.

Page 2 *Create certificate* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-205

6. Enter your fully qualified domain name.
7. Click the Create certificate button.

CTRLsystem will automatically refresh your browser.

[Abbildung nur im Original-PDF enthalten]

Image 7-206

8. Wait for the automatic browser refresh to complete.

Page 3 *Install certificate* opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-207

9. Follow the steps on screen to export and install the self-signed certificate.

*Note:* Barco cannot describe how to do this in detail as this is fully dependent on the browser that is used.

252

R591969/22 Barco CTRL--- Page 253 ---

CTRLsystem advanced operations

10. Restart your browser.

The certificate is now installed and active.

##### 7.6.1.3 General public certificate actions

##### How to renew a public certificate

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 7–208

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–209

2. Navigate to the Security tab on the left.

The Security page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–210

3. Click the Renew button of the public certificate.

The Public certificate wizard opens on page 1 Public certificate type.

R591969 /22 Barco CTRL

253--- Page 254 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–211

4. Follow the steps as described in "CA-signed certificates", page 248 or "Self-signed certificates", page 251.

### How to delete a public certificate

1. Select Settings from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7–212

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–213

2. Navigate to the Security tab on the left.

The Security page opens.

254

R591969 /22 Barco CTRL--- Page 255 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–214

3. Click the Delete (图) icon of the public certificate.
4. Confirm that you want to delete the certificate.

[Abbildung nur im Original-PDF enthalten]

Image 7–215

The certificate will be removed.

### 7.6.2 User trust store certificates

CAUTION: Barco cannot describe how to do this in detail as this is fully dependent on the individual customer and on the CA they have/use!

The certificate file needs to meet the following requirements:

- PEM file format.
- X.509 certificate.
- Be valid (now < expiration date).

# How to upload a user trust store certificate

You can have a maximum of 20 user trusted store certificates in CTRLsystem at once.

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7–216

The **Settings** menu opens.

R591969 /22 Barco CTRL

255--- Page 256 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-217

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-218

3. Click the **Install** button in the **User trust store certificates** section.

The **Install user trust store certificate** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-219

4. Drag & drop your certificate file into the upload box, or click the box to browse to your file.

The system will show you that the upload was successful.

## User trust store certificate expiration

CTRLsystem will warn you when a certificate has expired.

256

R591969 /22 Barco CTRL--- Page 257 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–220

To replace an expired certificate, follow these steps:

1. Click the Delete button (🖼️) to delete the expired certificate.
2. Confirm that you wish to delete the certificate.

[Abbildung nur im Original-PDF enthalten]

Image 7–221

Note: All Barco CTRL users will be logged out!

The expired certificate will be removed from the system.

3. Upload a new certificate as explained above.

## 7.7 Audit event logging

Barco CTRL can be configured to delivering IAM admin and user actions, and operator actions from CTRLdesk to an external syslog server as audit events.

The system will start collecting audit event logs 2-3 minutes after configuration.

Errors and warnings about the audit event logging configuration will be shown on the Security page of the CTRLsystem settings menu.

The page does not refresh automatically. A manual refresh is needed to see any warnings or errors.

### List of audit logging events

Barco CTRL currently supports logging the following audit actions:

|  Category | Audit action  |
| --- | --- |
|  CTRLsystem | CTRLsystem Login  |
|   |  Create Auth Token  |
|   |  Login Error (wrong password)  |
|   |  Create New User  |
|   |  Assign Role to user  |

R591969 /22 Barco CTRL

257--- Page 258 ---

CTRLsystem advanced operations

|  Category | Audit action  |
| --- | --- |
|   | Remove Role from user  |
|   | Update User (Enable/Disable etc)  |
|   | Group Assignment / Add User to the Group  |
|   | Remove User from Group  |
|   | Create credentials for User  |
|   | Create Group  |
|   | Delete Group  |
|   | Create SubGroup  |
|   | Update Group (Like Rename / Update attributes etc)  |
|   | Create Attribute  |
|   | Remove Attribute  |
|  CTRLdesk | CTRLdesk Login  |
|   | CTRLdesk Auto Login  |
|   | CTRLdesk Logout  |
|   | Shutdown workplace  |
|   | Reboot workplace  |
|   | Load layout (layout name)  |
|   | Clear Current layout  |
|   | Open Source  |
|   | Close Source  |
|   | Open Perspective  |
|   | Close Perspective  |
|   | Open Workarea  |
|   | Close Workarea  |
|   | Unlock Source  |
|   | Lock Source  |
|   | Unlock Perspective Tile  |
|   | Lock Perspective Tile  |
|   | Unlock Workarea  |
|   | Lock Workarea  |
|   | Change Content Workarea  |
|   | Change content Perspective (Edit Perspective)  |
|   | Load Layout content (source, perspective, workarea in the layout)  |
|   | Open Source in Perspective  |
|   | Publish Layout  |

258

R591969 /22 Barco CTRL--- Page 259 ---

CTRLsystem advanced operations

|  Category | Audit action  |
| --- | --- |
|   | Clear Layout Content from Desk  |
|  Audit Event Logs | Enable  |
|   |  Disable  |
|   |  Configure SIEM Server (Create)  |
|   |  Update SIEM Server settings  |
|   |  Disconnect / Delete SIEM Server  |

#### How to connect to a remote SIEM system

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 7-222

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-223

2. Navigate to the Security tab on the left.

The Security page opens.

R591969 /22 Barco CTRL

259--- Page 260 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-224

3. Click the **Connect** button in the **Audit event logging** section.

The **Audit logging** wizard opens on the **Product privacy statement** step.

[Abbildung nur im Original-PDF enthalten]

Image 7-225

4. Read the Barco CTRL product privacy statement and acknowledge the contents by ticking the checkbox.
5. Click the Next button to continue.

The **Connection setup** step opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-226

6. Select the desired **syslog format** (RFC 5424 or RFC 3164).

*Tip:* For more information, you can hover over the info icon (🗑) and read the tooltip.

7. Select the desired **transport protocol** (TLS, TCP, or UDP).

*Tip:* In order to use TLS, you will need to have installed user trust store certificates before.

You can see the currently installed certificates by clicking on the **Installed user trust store certificates** link.

For more information on how to install user trust store certificates, please refer to “User trust store certificates”, page 255.

8. Enter the **host name** of the remote SIEM system.

260

R591969/22 Barco CTRL--- Page 261 ---

CTRLsystem advanced operations

You can also set a custom port. Port 514 will be used by default.

Tip: You can click the Test Connection button to make sure your entries are valid and working. The test will take around 60-90 seconds.

9. Click the Finish button to complete the configuration.

The connected SIEM system will be shown on the Security page.

[Abbildung nur im Original-PDF enthalten]

Image 7–227

Note: The system will start collecting audit event logs after 2-3 minutes.

### How to edit a remote SIEM system

1. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–228

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–229

2. Navigate to the Security tab on the left.

The Security page opens.

R591969 /22 Barco CTRL

261--- Page 262 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-230

3. Select **Edit** from the kebab menu (🗑) of the remote system you want to edit.

The **Connect audit event logging SIEM server** page of the remote system opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-231

4. Change the settings as desired.

*Tip:* You can click the Test Connection button to make sure your entries are valid and working. The test will take around 60-90 seconds.

5. Click the **Save** button to confirm the changes.

The system settings have been updated.

*Note:* The system will start collecting audit event logs after 2-3 minutes.

## How to disable a remote SIEM system

1. Select **Settings** from the hamburger menu (🗑️).

[Abbildung nur im Original-PDF enthalten]

Image 7-232

The **Settings** menu opens.

262

R591969 /22 Barco CTRL--- Page 263 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–233

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–234

3. Use the toggle switch (▶) to disable the desired remote system.
4. Confirm that you wish to disable the remote system.

[Abbildung nur im Original-PDF enthalten]

Image 7–235

The connection will be interrupted and the remote system will be shown as disabled

[Abbildung nur im Original-PDF enthalten]

Image 7–236

## How to enable a remote SIEM system

1. Select **Settings** from the hamburger menu (≡).

R591969 /22 Barco CTRL

263--- Page 264 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-237

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-238

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-239

3. Use the toggle switch (🔋) to enable the desired remote system.

The connection will be resumed and the remote system will be shown as active

264

R591969 /22 Barco CTRL--- Page 265 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-240

Note: The system will start collecting audit event logs after 2-3 minutes.

## How to delete a remote SIEM system

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-241

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-242

2. Navigate to the **Security** tab on the left.

The **Security** page opens.

R591969 /22 Barco CTRL

265--- Page 266 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–243

3. Select Delete from the kebab menu (||) of the remote system you want to remove.
4. Confirm that you wish to delete the remote system.

[Abbildung nur im Original-PDF enthalten]

Image 7–244

The remote system will be disconnected and removed from the Security page.

[Abbildung nur im Original-PDF enthalten]

Image 7–245

## 7.8 System event log streaming

Barco CTRL can be configured to deliver system event logs to an external syslog server.

These logs are the same that can be viewed on the Diagnostics page.

The system will start collecting system event logs 2-3 minutes after configuration.

Errors and warnings about the system event logging configuration will be shown on the Security page of the CTRLsystem settings menu.

The page does not refresh automatically. A manual refresh is needed to see any warnings or errors.

### How to connect to a remote SIEM system

1. Select Settings from the hamburger menu (≡).

266

R591969 /22 Barco CTRL--- Page 267 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-246

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-247

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-248

3. Click the **Connect** button in the **System event logging** section.

The **Connect system event logging SIEM server** page opens..

R591969 /22 Barco CTRL

267--- Page 268 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–249

4. Select the desired syslog format (RFC 5424 or RFC 3164).

Tip: For more information, you can hover over the info icon (🖱️) and read the tooltip.

5. Select the desired transport protocol (TLS, TCP, or UDP).

Tip: In order to use TLS, you will need to have installed user trust store certificates before.
You can see the currently installed certificates by clicking on the Installed user trust store certificates link.
For more information on how to install user trust store certificates, please refer to “User trust store certificates”, page 255.

6. Enter the host name of the remote SIEM system.

You can also set a custom port. Port 514 will be used by default.

Tip: You can click the Test Connection button to make sure your entries are valid and working.
The test will take around 60-90 seconds.

7. Click the Connect button to complete the configuration.

The connected SIEM system will be shown on the Maintenance page.

[Abbildung nur im Original-PDF enthalten]

Image 7–250

Note: The system will start collecting audit event logs after 2-3 minutes.

### How to edit a remote SIEM system

1. Select Settings from the hamburger menu (🖼️).

268

R591969 /22 Barco CTRL--- Page 269 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-251

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-252

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-253

3. Select **Edit** from the kebab menu (B) of the remote system you want to edit.

The **Connect system event logging SIEM server** page of the remote system opens.

R591969 /22 Barco CTRL

269--- Page 270 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-254

4. Change the settings as desired.

*Tip:* You can click the Test Connection button to make sure your entries are valid and working. The test will take around 60-90 seconds.

5. Click the **Save** button to confirm the changes.

The system settings have been updated.

*Note:* The system will start collecting audit event logs after 2-3 minutes.

## How to disable a remote SIEM system

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-255

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-256

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

270

R591969/22 Barco CTRL--- Page 271 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-257

3. Use the toggle switch ( ) to disable the desired remote system.
4. Confirm that you wish to disable the remote system.

[Abbildung nur im Original-PDF enthalten]

Image 7-258

The connection will be interrupted and the remote system will be shown as disabled

[Abbildung nur im Original-PDF enthalten]

Image 7-259

## How to enable a remote SIEM system

1. Select **Settings** from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-260

The **Settings** menu opens.

R591969 /22 Barco CTRL

271--- Page 272 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-261

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-262

3. Use the toggle switch ( ) to enable the desired remote system.

The connection will be resumed and the remote system will be shown as active

[Abbildung nur im Original-PDF enthalten]

Image 7-263

*Note:* The system will start collecting audit event logs after 2-3 minutes.

## How to delete a remote SIEM system

1. Select **Settings** from the hamburger menu ( ).

272

R591969 /22 Barco CTRL--- Page 273 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-264

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-265

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-266

3. Select Delete from the kebab menu (i) of the remote system you want to remove.
4. Confirm that you wish to delete the remote system.

[Abbildung nur im Original-PDF enthalten]

Image 7-267

The remote system will be disconnected and removed from the **Maintenance** page.

R591969 /22 Barco CTRL

273--- Page 274 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-268

## 7.9 SNMP monitoring

CTRLsystem supports SNMPv3 monitoring, enabling health monitoring of deployed devices through standard network monitoring tools.

Only SNMPv3 is supported!

## How to configure SNMP monitoring

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-269

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-270

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

274

R591969/22 Barco CTRL--- Page 275 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-271

3. Click the **Configure** button in the *SNMP* section.

The **SNMP configuration** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-272

4. Fill in the fields as needed.

*Note*: **SNMP Auth Protocol**: SHA-96

**SNMP Privacy Protocol**: AES-128

*Tip*: **SNMP clients**: Whitelisted devices for SNMP monitoring. Only these addresses can access the service. Use commas as a separator: 192.168.1.10,192.168.1.20

5. Click the **Save** button to complete the configuration.

The configured *SNMP monitoring* will appear on the *Maintenance* page.

[Abbildung nur im Original-PDF enthalten]

Image 7-273

## How to edit SNMP monitoring

1. Select **Settings** from the hamburger menu (≡).

R591969/22 Barco CTRL

275--- Page 276 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-274

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-275

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-276

3. Select **Edit** from the kebab menu (B) of the *SNMP monitoring*.

The **SNMP configuration** page opens.

276

R591969 /22 Barco CTRL--- Page 277 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-277

4. Edit the fields as needed.

Note: SNMP Auth Protocol: SHA-96  
SNMP Privacy Protocol: AES-128

Tip: SNMP clients: Whitelisted devices for SNMP monitoring. Only these addresses can access the service. Use commas as a separator: 192.168.1.10,192.168.1.20

5. Click the **Save** button to confirm the changes.

## How to disable SNMP monitoring

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-278

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-279

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

R591969 /22 Barco CTRL

277--- Page 278 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-280

3. Use the toggle switch ( ) to disable the SNMP monitoring.
4. Confirm that you wish to disable the SNMP monitoring.

[Abbildung nur im Original-PDF enthalten]

Image 7-281

The connection will be interrupted and the SNMP monitoring will be shown as disabled

[Abbildung nur im Original-PDF enthalten]

Image 7-282

## How to enable SNMP monitoring

1. Select **Settings** from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-283

The **Settings** menu opens.

278

R591969 /22 Barco CTRL--- Page 279 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-284

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-285

3. Use the toggle switch ( ) to enable the *SNMP monitoring*.

The connection will be resumed and the SNMP monitoring will be shown as active

[Abbildung nur im Original-PDF enthalten]

Image 7-286

## How to delete SNMP monitoring

1. Select **Settings** from the hamburger menu ( ).

R591969 /22 Barco CTRL

279--- Page 280 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-287

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-288

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-289

3. Select Delete from the kebab menu (i) of the SNMP monitoring.
4. Confirm that you wish to delete the SNMP monitoring.

[Abbildung nur im Original-PDF enthalten]

Image 7-290

The SNMP monitoring will be disconnected and removed from the **Maintenance** page.

280

R591969 /22 Barco CTRL--- Page 281 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-291

## 7.10 Gateway management

### 7.10.1 Gateway information

To be able to make use of **Common** web sources and RDP sources in Barco CTRL, the sources must be routed through a dedicated SAN-050 acting as a gateway.

Each gateway has a set maximum number of sources it can handle. To find out the exact specifications for gateways, please refer to the **Barco CTRL Features & Specifications** (*R591954*) document.

If your system features multiple gateways, load balancing will make sure that new sources will always be opened via the currently least loaded gateway.

The basic Barco CTRL license comes with support for one (1) gateway.

For more information on the gateway license, please refer to “Gateway license (R9833651)”, page 302.

### 7.10.2 Create gateways

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-292

The **Settings** menu opens.

R591969/22 Barco CTRL

281--- Page 282 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-293

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-294

3. Click the **Manage** button in the *Gateway management* section.

The **Gateways** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-295

4. Click the **Create Gateway** button in the top right.

The **Select gateway** page opens.

282

R591969 /22 Barco CTRL--- Page 283 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-296

5. Select a device from the list or search for a specific device by its serial number.

*Note:* As soon as you select a device its identify LED will start to blink.

6. Click the **Create Gateway** button to complete the setup.

The gateway will be created and shown in the list.

[Abbildung nur im Original-PDF enthalten]

Image 7-297

## 7.10.3 Delete gateways

The only way to delete a gateway is to factory reset the device itself.

1. Select **Settings** from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-298

The **Settings** menu opens.

R591969 /22 Barco CTRL

283--- Page 284 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-299

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-300

3. Click the **Manage** button in the *Gateway management* section.

The **Gateways** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-301

4. Select **Details** from the kebab menu (⊞) of the gateway you want to delete.

The **Device details** page opens.

284

R591969 /22 Barco CTRL--- Page 285 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–302

5. Click the Factory reset button.

[Abbildung nur im Original-PDF enthalten]

Image 7–303

6. Confirm that you wish to reset the device.

The device will be reset to its factory settings and removed from the system.

## 7.11 Extreme fabric integration

Extreme Fabric Attach functionality requires a valid Extreme Fabric Attach license. The Fabric Attach configuration options in CTRLsystem are only visible and accessible when a qualifying license is active on the system.

For more information, please refer to “Licensing”, page 301.

1. Select Settings from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7–304

The Settings menu opens.

R591969 /22 Barco CTRL

285--- Page 286 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-305

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-306

3. Click the **Configure** button in the *Fabric Attach* section.

The **Fabric Attach** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-307

4. Enable or disable Extreme fabric integration via the toggle button.
5. Select the desired protocol:

- Basic: Connection without authentication via security key.
- Secure: Connection with authentication via security key.

6. In case of **Secure**:

a) Enter the security authentication key provided by Extreme networks.

286

R591969 /22 Barco CTRL--- Page 287 ---

CTRLsystem advanced operations

**Warning:** The Extreme Fabric passkey is **owned and managed by the customer or their network partner**.

Barco does not generate or distribute this passkey. Customers must obtain the passkey from their Extreme Fabric administrator and enter it into CTRLsystem. CTRLsystem provides a secure input field for this purpose and validates that the entry is a correctly formatted 64-character hexadecimal string. Customers are fully responsible for ensuring the passkey entered into CTRLsystem matches the one configured on their Extreme Fabric infrastructure. An incorrect or mismatched passkey will result in CTRL devices being denied network access by the Extreme switch.

[Abbildung nur im Original-PDF enthalten]

Image 7–308

*Note:* The key must consist of 64 hex characters.

b) Click the **Save** button to continue.
c) Confirm that the key is correct.

[Abbildung nur im Original-PDF enthalten]

Image 7–309

The changes will be saved.

7. In case of **Basic**: Click the **Save** button to continue.

The changes will be saved.

## 7.12 Lock layouts on CTRLdesk

### Locked layouts

To prevent operators from losing sight of important sources, Barco CTRL offers the possibility to lock the current layout for all operators. They then have restricted permissions in the workplace. They cannot change the layout (opening, closing, moving sources, etc) or the way sources are displayed (zoom, mode, etc).

This applies to users that have the **operator** role only! Users that also have the **admin** role will still be able to edit their layouts.

Restricted actions in locked layouts:

- Entering and leaving full screen mode.
- Opening, closing, moving, and resizing windows.
- Z-order of windows is fixed.
- Changing perspectives.

R591969 /22 Barco CTRL

287--- Page 288 ---

CTRLsystem advanced operations

- The quick launch bar content of the workarea is fixed.
- Changing the focus point (zoom, mode, and scrollbar).
- Switch between saved layouts (depending on lock setting)

To lock the layouts on CTRLdesk follow these steps:

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7–310

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–311

2. Navigate to the **CTRLdesk** tab on the left.

The **CTRLdesk** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–312

3. Select the desired lock setting from the dropdown list.

288

R591969 /22 Barco CTRL--- Page 289 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–313

The following options are available:

- No restrictions: No restrictions apply, operators can change their layouts as usual.
- Only allow switching between layouts: Operators cannot edit their layouts but can switch between previously saved layouts.
- Locked layout: Operators cannot edit or change their layout at all.

Note: All changes are saved automatically and apply upon the next login of an operator.

### 7.13 CTRLdesk keyboard shortcuts

Barco CTRL lets you configure a keyboard shortcut to quickly open the console in CTRLdesk.

Any key that is configured as a shortcut must be double-pressed to activate the quick action.

1. Select Settings from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7–314

The Settings menu opens.

R591969 /22 Barco CTRL

289--- Page 290 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-315

2. Navigate to the **CTRLdesk** tab on the left.

The **CTRLdesk** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-316

3. Click the **Configure** button in the *Shortcuts* section.

The **Configure shortcuts** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-317

*Note:* By default, the shortcut is enabled and set to the **Ctrl** key.

*Tip:* You can disable the shortcut with the **On/Off** toggle button.

4. Select **Edit** from the kebab menu (🗑) of the action.

[Abbildung nur im Original-PDF enthalten]

Image 7-318

The **Assign shortcut** dialog opens.

290

R591969 /22 Barco CTRL--- Page 291 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-319

5. Select which **key** should be used as a shortcut for the action.

The following keys are supported:

- Ctrl
- Shift
- Alt
- Caps lock
- Shift lock
- Num lock
- Scroll lock

*Note:* Any key that is configured as a shortcut must be double-pressed to activate the quick action.

6. Click the **Save** button to confirm your change.

The action will show the new key selection: In this case, we changed it to the *Shift* key.

[Abbildung nur im Original-PDF enthalten]

Image 7-320

*Note:* You can reset the action back to its default configuration with the Reset to default option in the kebab menu (⊞).

[Abbildung nur im Original-PDF enthalten]

Image 7-321

## 7.14 Server reboot

1. Select **Settings** from the hamburger menu (⬛).

R591969/22 Barco CTRL

291--- Page 292 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-322

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-323

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-324

3. Click the kebab menu (B) of the server you want to reboot.
4. Select the Reboot option to initiate a reboot of the CTRLsystem server.

The server will reboot.

This does not affect other devices in your CTRLsystem.

## 7.15 Server backups

There can be a total of four (4) backups stored on the server at a time.

292

R591969/22 Barco CTRL--- Page 293 ---

CTRLsystem advanced operations

Backups can only be restored on a Barco CTRL system running the same or a higher software version!

After a reset on systems with multiple servers (for Server redundancy), a backup can only be restored **before** activating Server redundancy!

## How to create a server backup

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-325

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-326

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-327

3. Click the **Create backup** button.

The backup will be saved on the server and shown in the list.

R591969 /22 Barco CTRL

293--- Page 294 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-328

## How to download a server backup

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-329

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-330

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

294

R591969 /22 Barco CTRL--- Page 295 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-331

3. Select **Download** from the kebab menu (🗑) of the backup you want to download.

The **Download backup** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-332

4. Enter a password to secure the backup file.
5. Click the Download button.

The backup will be downloaded as a *.tar archive.

## How to upload a server backup

1. Select **Settings** from the hamburger menu (🗑).

[Abbildung nur im Original-PDF enthalten]

Image 7-333

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-334

R591969 /22 Barco CTRL

295--- Page 296 ---

CTRLsystem advanced operations

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–335

3. Click the **Upload backup** button.
4. Browse to the location of the desired backup file and select it.

The **Upload backup** dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–336

5. Enter the password of the backup file.
6. Click the **Upload** button.

The backup will be uploaded to the server and shown in the list.

[Abbildung nur im Original-PDF enthalten]

Image 7–337

## How to restore a backup

After a reset on systems with multiple servers (for Server redundancy), a backup can only be restored **before** activating Server redundancy!

1. Select **Settings** from the hamburger menu (🖼️).

296

R591969 /22 Barco CTRL--- Page 297 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-338

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-339

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-340

3. Click the **Restore** button of the backup you want to restore.

The backup will be restored and CTRLsystem will reboot.

The system will show that the backup was successfully restored.

R591969 /22 Barco CTRL

297--- Page 298 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-341

After restoring a backup, a refresh of the browser page may be required.

After CTRLsystem is back online, you need to manually reboot your server, walls, desks, and gateways!

For more information, please refer to “Server reboot”, page 291 & “Reboot devices”, page 145

## How to delete a backup

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-342

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-343

2. Navigate to the **Maintenance** tab on the left.

The **Maintenance** page opens.

298

R591969 /22 Barco CTRL--- Page 299 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-344

3. Select Delete from the kebab menu (i) of the backup you want to delete.
4. Confirm that you wish to delete the backup.

[Abbildung nur im Original-PDF enthalten]

Image 7-345

The backup will be removed from the server.

## 7.16 Factory reset

Only one server in a high availability system can be reset.

To do a full system reset you need to perform hard resets of all three servers!

For more information, please refer to “Hard reset of Barco CTRL devices”, page 318.

If one of the servers in a high availability system is reset: Server redundancy becomes unavailable and needs to be re-activated.

For more information, please refer to “Reactivate Server redundancy”, page 172.

1. Select **Settings** from the hamburger menu (🖼️).

[Abbildung nur im Original-PDF enthalten]

Image 7-346

The **Settings** menu opens.

R591969/22 Barco CTRL

299--- Page 300 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-347

2. Navigate to the **Devices** tab on the left.

The **Devices** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-348

3. Click the kebab menu (B) of the server you want to reset.
4. Select the Details option.

The **Device details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-349

5. Click the Factory reset button.
6. Confirm that you wish to reset the server to factory settings and that you have a current backup.

300

R591969 /22 Barco CTRL--- Page 301 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–350

The server will reset to factory settings and reboot.

[Abbildung nur im Original-PDF enthalten]

Image 7–351

This does not affect other devices in your CTRLsystem.

## 7.17 Licensing

### 7.17.1 License types

#### 7.17.1.1 Basic license (R9833645)

This is the basic license needed to activate and use Barco CTRL at all.

The basic license currently comes with 16 source views, 8 HD outs, and 1 gateway.

#### 7.17.1.2 HD out license (R9833640)

Number of HD resolutions configured for a wall or desk.

How is the **In use** amount calculated?

- The system uses the total number of pixels consumed on both walls and desks and divides that number by HD (1080p) to get the amount of currently used HD outputs:

`[total # of pixels on walls & desks] / 2,073,600 = [# of currently used HD outputs]`

The amount of in use licenses is rounded up to two decimals.

#### 7.17.1.3 Source view license (R9833641)

Number of sources that can be viewed simultaneously across walls and desks.

R591969/22 Barco CTRL

301--- Page 302 ---

CTRLsystem advanced operations

How is the **In use** amount calculated?

- A source instance, no matter if spanned over multiple screens or not, counts as **one** license.
- Multiple instances of the same source count as **multiple** licenses (e.g. opening a source from the source list twice).
- Perspectives: Each tile with a source counts as **one** license.
- Sources with *No permission* or *Does not exist anymore* errors **don't** count as a license.
- Sources with *Signal error* do count as **one** license.

When the maximum number of Source view licenses is used up, no new sources can be opened / viewed and an error message will be shown.

In CTRLdesk perspectives and CTRLwall compositions, the sources get counted on a first come, first serve basis.

All sources in a perspective / composition that still have a license available will be shown. All others will show an error message.

When a source is closed, the license becomes available again.

#### 7.17.1.4 Server redundancy (R9833642)

This license allows multiple servers to work together as a high availability system to provide fault tolerance via automatic failovers.

#### 7.17.1.5 Gateway license (R9833651)

This license allows dedicated SAN-050 decoders to act as gateways in order to make RDP sources available in CTRLdesk and CTRLwall as well as allow web sources to be used in CTRLwall.

The basic license already comes with support for one (1) gateway.

#### 7.17.1.6 Standard term support (R9833643)

This license enables the Barco CTRL system to be upgraded to the latest version and allows the customer to create support tickets.

The following upgrade actions remain available even after a standard term support (STS) license has expired:

- Upgrade encoder/decoder/gateways to match the existing CTRLsystem version.
- Re-activate Server redundancy (if present) and upgrade new servers to the existing CTRLsystem version.

Make sure to always have an active STS license to receive the latest feature and security upgrades, as well as full customer support.

#### 7.17.1.7 Compliance reporting (R9833653)

This license is needed to fully utilize the **Maintain API**.

The Maintain API allows you to read the state and configuration of your Barco CTRL setup. You will typically use this API to either retrieve any compliance or security related information or to update the system based on the current state information.

More information on the Barco CTRL API page.

The following endpoints within the Maintain API need the **Compliance reporting** license:

- api/maintain/v1/audit/settings
- api/maintain/v1/devices
  - Requires license only when ?embed[]=listeningPorts and/or ?embed[]=multicastIPs is used.
- api/maintain/v1/iam/settings/password-policy
- api/maintain/v1/iam/settings/brute-force
- api/maintain/v1/iam/federation/ldap

302

R591969 /22 Barco CTRL--- Page 303 ---

CTRLsystem advanced operations

##### 7.17.1.8 Fabric Attach (R9833646)

This license allows multi-site Barco CTRL deployments by extending network connectivity across geographically dispersed locations through an Extreme Networks Fabric infrastructure.

#### 7.17.2 How to view license information

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 7–352

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–353

2. Navigate to the License & Activation tab on the left.

The License page contains the following sections:

- Update entitlements
You can copy the entitlement IDs into your clipboard and update your entitlements.
- Software coverage
Shows the expiry date of your support coverage.
- Overview
Shows the currently active licenses and gives an overview over how many licenses are available and in use.

[Abbildung nur im Original-PDF enthalten]

Image 7–354

R591969 /22 Barco CTRL

303--- Page 304 ---

CTRLsystem advanced operations

3. Click the Details button of a license to see which devices currently use how many licenses.

[Abbildung nur im Original-PDF enthalten]

Image 7–355

### 7.17.3 How to update licenses

# Online procedure

1. Select Settings from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7–356

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–357

2. Navigate to the License & Activation tab on the left.

The License page opens.

304

R591969 /22 Barco CTRL--- Page 305 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-358

3. Click the **Update** button in the *Update entitlement* section to activate licensed features or change your contact details.

The external Barco License portal opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-359

4. Log in with valid credentials.
5. Follow the instructions on screen to complete the process.

The **License** page will open again and show the updated license information.

## Offline procedure

1. Select **Settings** from the hamburger menu (≡).

[Abbildung nur im Original-PDF enthalten]

Image 7-360

The **Settings** menu opens.

R591969 /22 Barco CTRL

305--- Page 306 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-361

2. Navigate to the **License & Activation** tab on the left.

The **License** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-362

3. Click the **Update** button to activate licensed features or change your contact details.

The system will let you know about the missing internet connection.

[Abbildung nur im Original-PDF enthalten]

Image 7-363

4. Click the **Continue with offline steps** button.

This opens the **Download identification** page.

306

R591969 /22 Barco CTRL--- Page 307 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-364

5. Click the **Download identification file** button.

The identification file will be downloaded to your local file system.

This also opens the **Activate product** page.

*Caution:* Do not close or refresh this page!

[Abbildung nur im Original-PDF enthalten]

Image 7-365

6. Transfer the identification file to a system with internet access.
7. On that same system, open the URL (https://www.activate.barco.com) shown on the Activate product page.

This opens the external Barco License portal.

[Abbildung nur im Original-PDF enthalten]

Image 7-366

8. Follow the instructions on screen to create and download your activation file.
9. Transfer this activation file back to the system where you are performing the CTRLsystem license update.
10. On the Activate product page (see step 5), click the Next button.

*Note:* In case you have closed or refreshed this page, you will need to repeat steps 1 to 4 and select **I already have an activation file** in order to reach this page again.

R591969/22 Barco CTRL

307--- Page 308 ---

CTRLsystem advanced operations

The Upload activation page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-367

11. Drag & drop your activation file into the upload box, or click the box to browse to your file.

The system will show you that the update was successful.

# 7.18 Barco CTRL APIs

## 7.18.1 API overview

Barco CTRL offers built-in APIs that allow you to configure and operate your control room programmatically. These APIs follow the REST (over HTTPS) paradigm, with JSON-encoded request and response bodies. For authentication and authorization, OIDC with JWT access tokens is used.

An application that wants to interface with the Barco CTRL APIs needs to be authenticated. As an administrator you grant access to the Barco CTRL APIs by creating an API Client in CTRLsystem. The application will use the credentials linked with an API Client to authenticate and retrieve an OIDC access token.

The following sections explain where to find more information about the Barco CTRL APIs and how to manage the API Clients.

## 7.18.2 API documentation

### Access the Barco CTRL API documentation

Full documentation and specification for the Barco CTRL APIs can be found online via the Barco CTRL API Quick Start Guide (R591984) or the dedicated Barco CTRL API page on barco.com.

Barco CTRL also comes with built-in API documentation that is accessible offline via CTRLsystem as described below:

1. Select Settings from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-368

The Settings menu opens.

308

R591969/22 Barco CTRL--- Page 309 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–369

2. Navigate to the API tab on the left.

The API page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–370

3. Click the Open button in the Documentation section.

The Barco CTRL API Documentation page opens.

#### 7.18.3 API client management

##### 7.18.3.1 Add API clients

1. Select Settings from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7–371

The Settings menu opens.

R591969 /22 Barco CTRL

309--- Page 310 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-372

2. Navigate to the **API** tab on the left.

The **API** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-373

3. Click the **Add** button in the *API clients* section.

The **Add API client** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-374

4. Enter a **Client ID** and set a name for the client (optional).

The **Client ID** is a unique handle for your application. It is part of the client credentials that need to be sent to the server for authentication before you can access any protected API resources.

The **Client name** is used to more easily differentiate multiple clients and is shown under the client ID in the list of clients on the API page.

5. Select the desired **Role** of the client (Admin/Operator).

Clients with the **Admin** role can read and change the configuration of your Barco CTRL system.

Clients with the **Operator** role can control the content being shown via your Barco CTRL system.

6. Click the **Next** button to continue.

The **Copy client credentials** page opens.

310

R591969/22 Barco CTRL--- Page 311 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7–375

7. Copy and use the Client ID and the Client secret In order to authenticate with the Barco CTRL APIs.

Note: For more information on how to authenticate with the Barco CTRL APIs, please refer to the Barco CTRL API Quick Start Guide (R591984).

You can also generate a new secret by clicking the Generate new client secret button.

8. Click the Finish button to close the page and return to the API page.

The newly added API client will be shown in the list.

[Abbildung nur im Original-PDF enthalten]

Image 7–376

##### 7.18.3.2 Edit API clients

##### How to edit API clients

1. Select Settings from the hamburger menu (☐).

[Abbildung nur im Original-PDF enthalten]

Image 7–377

The Settings menu opens.

R591969 /22 Barco CTRL

311--- Page 312 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-378

2. Navigate to the **API** tab on the left.

The **API** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-379

3. Select **Edit** from the kebab menu (🔒) of the client you want to edit.

The **Edit API client** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-380

4. Edit the settings as desired.
5. Click the Next button to continue.

The **Copy client credentials** page opens.

312

R591969 /22 Barco CTRL--- Page 313 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-381

6. Copy and use the Client ID and the Client secret In order to authenticate with the Barco CTRL API. You can also generate a new secret by clicking the Generate new client secret button.
7. Click the Finish button to close the page and return to the API page.

### 7.18.3.3 Delete API clients

#### How to delete API clients

1. Select **Settings** from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-382

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-383

2. Navigate to the **API** tab on the left.

The **API** page opens.

R591969 /22 Barco CTRL

313--- Page 314 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-384

3. Select Delete from the kebab menu (B) of the client you want to delete.
4. Confirm that you wish to delete the client.

[Abbildung nur im Original-PDF enthalten]

Image 7-385

The client will be removed from the system.

### 7.18.3.4 Additional API client actions

How to turn API clients off/on:

1. Select **Settings** from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7-386

The **Settings** menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7-387

314

R591969 /22 Barco CTRL--- Page 315 ---

CTRLsystem advanced operations

2. Navigate to the API tab on the left.

The API page opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–388

3. Use the toggle switch ( ) to turn the desired API client on or off.

How to copy client ID and/or secret from existing API clients:

1. Select Settings from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 7–389

The Settings menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 7–390

2. Navigate to the API tab on the left.

The API page opens.

R591969 /22 Barco CTRL

315--- Page 316 ---

CTRLsystem advanced operations

[Abbildung nur im Original-PDF enthalten]

Image 7-391

3. Select **Copy client ID** or **Copy client secret** from the kebab menu (E) of the desired client.

316

R591969 /22 Barco CTRL--- Page 317 ---

# Troubleshooting

# 8

8.1 Troubleshooting on-screen display (OSD) 318
8.2 Hard reset of Barco CTRL devices 318
8.3 Recovery in case of SAS-050 hardware failure/replacement 319
8.4 Recovery in case of SAN-050 hardware failure/replacement 322

R591969 /22 Barco CTRL

317--- Page 318 ---

Troubleshooting

### 8.1 Troubleshooting on-screen display (OSD)

Barco CTRL features a troubleshooting display that can help Barco support when tracking down issues.

Usually this OSD appears on a display when there is an issue with the connected device or the network settings.

You can also manually access the OSD for the primary Barco CTRL server:

- https://[hostname of your system]/system/troubleshooting

[Abbildung nur im Original-PDF enthalten]

Image 8-1

### 8.2 Hard reset of Barco CTRL devices

#### 8.2.1 Hard reset of SAN-050

Devices assigned to a source, wall, or desk need to first be unassigned from their respective sources/walls/desks before they can be reset!

For more information, please refer to "Unassign devices", page 146.

1. Turn off your device.
2. While holding the function button, turn on your device.
3. Keep holding the function button until the LED inside the button blinks once.
4. Wait for the reset to be complete.

#### 8.2.2 Hard reset of SAS-050

1. Turn off your device.
2. While holding the function button, turn on your device.
3. Keep holding the function button until the LED inside the button blinks once.
4. Wait for the reset to be complete.

#### 8.2.3 Hard reset of SAS-500

1. Connect a keyboard and a monitor to your SAS-500 server.
2. During the boot sequence, keep pressing the TAB and F1 keys repeatedly.
The display will inform you that the server is performing the factory reset.

The server will reset and reboot.

3. Remove the keyboard and monitor from your server.

318

R591969 /22 Barco CTRL--- Page 319 ---

Troubleshooting

### 8.2.4 Hard reset of NGS-D440

Devices assigned to a source, wall, or desk need to first be unassigned from their respective sources/walls/desks before they can be reset!

For more information, please refer to “Unassign devices”, page 146.

1. Unplug the PoE+ cable or USB-C power supply (or both) from the device.
2. While holding the function button, plug the PoE+ cable or USB-C power supply (or both) back in.
3. Keep holding the function button until the Identify LED turns blue.
4. Wait for the reset to be complete.

### 8.2.5 Hard reset of migrated OpSpace devices

For information on how to perform a hard reset on migrated OpSpace devices such as OPS-110/210/220 and NGS-D320, please refer to the respective Hardware Reference User Guides.

Devices assigned to a source, wall, or desk need to first be unassigned from their respective sources/walls/desks before they can be reset!

For more information, please refer to “Unassign devices”, page 146.

In case of a hard reset on NGS-D320 encoders, you will need to manually install the device security certificate on the encoder again.

For more information on how to do add the device security certificate to an encoder, please refer to the OpSpace to Barco CTRL Migration Guide (R5919691).

A factory reset performed from CTRLsystem will make sure that the certificate remains installed on the encoder.

## 8.3 Recovery in case of SAS-050 hardware failure/ replacement

A backup is required for these procedures to work!

In case one or more of your SAS-050 servers suffered a critical hardware failure or you wish to replace them for another reason, follow these steps:

### 8.3.1 Single server replacement in a single server system

1. Call Barco Support to release your license.
2. Unplug the faulty device and get an RMA via the standard support flows.
3. Replace the existing MAC address of the faulty SAS-050 server with the new MAC address of the spare server against the old server IP address in your DHCP settings.
Please see the Barco CTRL Network Design Guide (R591966) for more information.
4. Connect the spare server to power.
5. Complete a factory reset of the spare server as described in “Hard reset of Barco CTRL devices”, page 318.
6. Download the debian package that matches the version you were running from the Barco website (R330960).
7. Prepare an upgrade USB stick with rufus:
a) Download rufus from the developer’s website: rufus.ie

R591969 /22 Barco CTRL

319--- Page 320 ---

Troubleshooting

b) Use rufus to format the USB stick as NTFS.

Set the Boot selection to Non bootable.

Note: Rufus will put some files on the newly formatted USB stick. These files need to be removed before continuing!

c) Transfer the debian package to the root folder of the USB stick.

8. Upgrade the spare server to the latest version:

a) Connect a display to the spare server.

The Barco logo and the current version running on the server will be displayed on the screen.

b) Plug the USB stick into the server.

The server will automatically start upgrading.

c) Wait for the server to finish upgrading.

A message about the server shutting down will be shown on the display.

After the server has successfully rebooted, the new version will now be displayed on the screen.

9. Wait until the display shows the Barco logo and the current version number.

10. Disconnect the display from the spare server.

11. Connect the spare server to your network.

12. Start the initial Barco CTRL setup again and restore your backup during the first step.

Please see "CTRLsystem setup", page 13 for more information.

CAUTION: Take a fresh backup after the server replacement has been completed.

For more information, please refer to "Server backups", page 292.

### 8.3.2 Single server replacement in a high availability system

1. Unplug the faulty device and get an RMA via the standard support flows.

2. Use the factory reset function in CTRLsystem to remove the faulty server from the system.

For more information, refer to "Factory reset", page 299.

3. Replace the existing MAC address of the faulty SAS-050 server with the new MAC address of the spare server against the old server IP address in your DHCP settings.

Please see the Barco CTRL Network Design Guide (R591966) for more information.

4. Connect the spare server to power.

5. Complete a factory reset of the spare server as described in "Hard reset of Barco CTRL devices", page 318.

6. Connect the spare server to your network.

7. The further steps depend on the Barco CTRL version running on the servers:

▶ The Primary server is running Barco CTRL 1.8 or later & the spare is running Barco CTRL 1.7 or later: See step 13.

▶ The Primary server is running Barco CTRL 1.8 or later & the spare is running Barco CTRL 1.6 or below: See step 8.

▶ The primary server is running Barco CTRL 1.7 or earlier: See step 8.

8. Download the debian package that matches the version you were running from the Barco website (R330960).

Note: In case your Primary server is running Barco CTRL 1.8 or later & the spare is running Barco CTRL 1.7, you can skip ahead to step 13.

9. Prepare an upgrade USB stick with rufus:

a) Download rufus from the developer's website: rufus.ie

b) Use rufus to format the USB stick as NTFS.

320

R591969 /22 Barco CTRL--- Page 321 ---

Troubleshooting

Set the Boot selection to Non bootable.

Note: Rufus will put some files on the newly formatted USB stick. These files need to be removed before continuing!

c) Transfer the debian package to the root folder of the USB stick.

10. Upgrade the spare server to the latest version:

a) Connect a display to the server.

The Barco logo and the current version running on the server will be displayed on the screen.

b) Plug the USB stick into the server.

The server will automatically start upgrading.

c) Wait for the server to finish upgrading.

A message about the server shutting down will be shown on the display.

After the server has successfully rebooted, the new version will now be displayed on the screen.

11. Wait until the display shows the Barco logo and the current version number.
12. Disconnect the display from the spare server.
13. Wait for the notification bell in CTRLsystem to notify you about the new server.
14. Configure and activate Server redundancy again.

Please see "Server redundancy", page 155 for more information.

CAUTION: Take a fresh backup after the server replacement has been completed.

For more information, please refer to "Server backups", page 292.

### 8.3.3 Multiple server replacement in a high availability system

1. Call Barco Support to release your license.
2. Unplug the faulty devices and get an RMA via the standard support flows.
3. Replace the existing MAC address of the faulty SAS-050 servers with the new MAC address of the spare server against the old server IP address in your DHCP settings.

Please see the Barco CTRL Network Design Guide (R591966) for more information.

4. Connect the spare servers to power.
5. Complete a factory reset of the spare servers as described in "Hard reset of Barco CTRL devices", page 318.
6. Download the debian package that matches the version you were running from the Barco website (R330960).
7. Prepare an upgrade USB stick with rufus:

a) Download rufus from the developer's website: rufus.ie
b) Use rufus to format the USB stick as NTFS.

Set the Boot selection to Non bootable.

Note: Rufus will put some files on the newly formatted USB stick. These files need to be removed before continuing!

c) Transfer the debian package to the root folder of the USB stick.

8. Upgrade the spare servers to the latest version:

a) Connect a display to a server.

The Barco logo and the current version running on the server will be displayed on the screen.

b) Plug the USB stick into the server.

The server will automatically start upgrading.

c) Wait for the server to finish upgrading.

R591969 /22 Barco CTRL

321--- Page 322 ---

Troubleshooting

A message about the server shutting down will be shown on the display.

After the server has successfully rebooted, the new version will now be displayed on the screen.

d) Repeat steps a) to c) for the rest of the spare servers.

9. Wait until the display shows the Barco logo and the current version number.
10. Disconnect the display from the spare servers.
11. Connect the spare servers to your network in the same way the faulty ones were connected.
12. Start the initial Barco CTRL setup again and restore your backup during the first step.

Please see “CTRLsystem setup”, page 13 for more information.

13. Configure and activate server redundancy again.

Please see “Server redundancy”, page 155 for more information.

CAUTION: Take a fresh backup after the server replacement has been completed.

For more information, please refer to “Server backups”, page 292.

## 8.4 Recovery in case of SAN-050 hardware failure/ replacement

1. Unplug the faulty device.
2. If the SAN-050 was used as a decoder for a wall or a desk: Unassign the device from the respective wall or desk.

For more information, please refer to “Unassign devices”, page 146.

This will turn the wall or desk into an incomplete configuration.

or

If the SAN-050 was used as a gateway: Delete the gateway from your system.

For more information, please refer to “Delete gateways”, page 283.

3. Add the replacement device to your Barco CTRL system.

For more information, please refer to “Add devices”, page 139.

4. If the faulty SAN-050 was used as a decoder for a wall or a desk: Add the newly added device to the now incomplete configuration of the wall or desk.

For more information, please refer to “Edit walls”, page 122 or “Edit desks”, page 136.

or

If the SAN-050 was used as a gateway: Create a new gateway with the newly added device.

For more information, please refer to “Create gateways”, page 281.

5. Complete a factory reset of the already unplugged, faulty device to permanently remove it from your Barco CTRL system.

For more information, please refer to “Reset devices to factory settings”, page 147.

322

R591969 /22 Barco CTRL--- Page 323 ---

--- Page 324 ---

R591969 /22 | 2026-10-01

www.barco.com