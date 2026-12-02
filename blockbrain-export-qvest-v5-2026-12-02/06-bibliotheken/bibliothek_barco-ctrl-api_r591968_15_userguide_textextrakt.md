# Barco CTRL User Manual CTRLwall / CTRLdesk (R591968, rev 15)

Textextrakt des Original-PDFs (OCR). Das Original-PDF ist die verbindliche Quelle; Bilder und Layout sind hier nicht enthalten. Bereitgestellt vom Autor, Stand November 2026.

--- Page 1 ---

# Barco CTRL

CTRLwall / CTRLdesk

User Manual

[Abbildung nur im Original-PDF enthalten]--- Page 2 ---

**Barco NV**
Beneluxpark 21, 8500 Kortrijk, Belgium
www.barco.com

**Manufacturer: Barco NV**
President Kennedypark 35, 8500 Kortrijk, Belgium--- Page 3 ---

## **Trademarks**

Brand and product names mentioned in this manual may be trademarks, registered trademarks or copyrights of their respective holders. All brand and product names mentioned in this manual serve as comments or examples and are not to be understood as advertising for the products or their manufacturers.

## **Copyright ©**

All rights reserved. No part of this document may be copied, reproduced or translated. It shall not otherwise be recorded, transmitted or stored in a retrieval system without the prior written consent of Barco.

## **Warranty**

Please refer to the warranty page on the Barco website:

http://www.barco.com/en/about-barco/legal/warranty-policy--- Page 4 ---

--- Page 5 ---

# Table of contents

1 Introduction...7

1.1 How this manual is organized...8
1.1.1 Numbering...8
1.1.2 Styles and icons...8
1.2 Online manuals...8

2 CTRLwall...9

2.1 Introduction...10
2.1.1 CTRLwall access...10
2.1.2 CTRLwall interface...11
2.2 Standard CTRLwall operations...12
2.2.1 CTRLwall video walls...12
2.2.2 CTRLwall sources...13
2.2.2.1 Filter sources...13
2.2.2.2 Add sources...13
2.2.2.3 Remove sources...15
2.2.2.4 Edit sources...15
2.2.2.5 Interaction on supported sources...16
2.2.2.6 Restart a web source...18
2.2.2.7 Multihead sources...18
2.2.2.8 Source name visibility...19
2.2.3 CTRLwall compositions...20

2.3 CTRLwall advanced operations...23
2.3.1 Change CTRLwall interface language...23
2.3.2 Change your password...23
2.3.3 CTRLdesk console keyboard shortcut...24
2.3.4 CTRLwall error messages...25
2.3.4.1 “Out of ‘Source view’ licenses” error...25
2.3.4.2 “Gateway problem” error...25
2.3.4.3 “Source deleted or permission revoked” error...25

3 CTRLdesk...27

3.1 Introduction...28
3.1.1 CTRLdesk access...28
3.1.2 CTRLdesk interface...29
3.1.2.1 CTRLdesk console...29
3.1.2.2 CTRLdesk windows...32

R591968 /15 Barco CTRL

5--- Page 6 ---

3.2 Standard CTRLdesk operations ... 33
3.2.1 CTRLdesk Workarea ... 33
3.2.2 CTRLdesk sources ... 37
3.2.2.1 Sources panel ... 37
3.2.2.2 Open sources ... 38
3.2.2.3 Source window ... 38
3.2.2.4 Edit sources ... 39
3.2.2.5 Lock / unlock sources ... 39
3.2.2.6 Personal sources ... 40
3.2.2.7 UC&C sources ... 40
3.2.2.8 Exclusive sources ... 41
3.2.2.9 Multihead sources ... 42
3.2.2.10 Wake encoder sources from sleep ... 42
3.2.3 CTRLdesk perspectives ... 42
3.2.3.1 Perspectives panel ... 43
3.2.3.2 Open perspectives ... 43
3.2.3.3 Perspective window ... 44
3.2.3.4 Edit perspectives ... 44
3.2.3.5 Populate perspectives ... 45
3.2.3.6 Save perspectives ... 47
3.2.3.7 Create perspectives ... 47
3.2.3.8 Rename perspectives ... 48
3.2.3.9 Make perspectives public / private ... 48
3.2.4 CTRLdesk layouts ... 48
3.3 Advanced CTRLdesk operations ... 52
3.3.1 Lock CTRLdesk access ... 52
3.3.2 Change your password ... 54
3.3.3 International keyboard layout support ... 55
3.3.4 Keyboard shortcuts ... 56
3.3.5 Touch screen support ... 57
3.3.6 Cursor detection ... 57
3.3.7 CTRLdesk with UI turned off ... 57
3.3.8 CTRLdesk error messages ... 57

6

R591968 /15 Barco CTRL--- Page 7 ---

# Introduction

# 1

1.1 How this manual is organized ...8
1.2 Online manuals ...8

R591968 /15 Barco CTRL

7--- Page 8 ---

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

8

R591968 /15 Barco CTRL--- Page 9 ---

# CTRLwall

# 2

2.1 Introduction...10
2.2 Standard CTRLwall operations...12
2.3 CTRLwall advanced operations...23

With this simple to use UI you can easily manage your content on all your walls from a single place. It also allows you to create an overview by combining individual sources into compositions and sharing them on a wall.

R591968 /15 Barco CTRL

9--- Page 10 ---

CTRLwall

## 2.1 Introduction

### 2.1.1 CTRLwall access

You can access CTRLwall by following these steps:

1. Open your internet browser..

Note: Barco CTRL supports Google Chrome, Microsoft Edge, and Mozilla Firefox. Make sure your browser is updated to the latest version.

Tip: CTRLwall works in Full HD resolution at a zoom level of 100%.

2. Enter https://<DNS name of the Barco CTRL server>/wall.

The loading screen of Barco CTRL opens.

3. Wait until Barco CTRL is ready.

This may take between 3 to 5 minutes after a Barco CTRL system reboot or upgrade.

The Sign In page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–1

Tip: If your Barco CTRL administrator has configured it, you may also see options to sign in via external IDP providers.

4. Sign in with valid credentials.

Note: Only users with the operator role can access CTRLwall, please ask your Barco CTRL administrator to assign them accordingly!

Note: CTRLwall comes with a login timeout feature that requires a refresh of the page after a time of inactivity before a login is possible again.

The CTRLwall main page will open.

CTRLwall comes with an auto-logout feature that kicks in after a time of inactivity. For detailed information on the auto-logout, please contact your Barco CTRL administrator.

10

R591968 /15 Barco CTRL--- Page 11 ---

CTRLwall

### 2.1.2 CTRLwall interface

# Layout

[Abbildung nur im Original-PDF enthalten]

Image 2–2

On the left panel you can see all the walls available in the system. In order to manage a wall simply click on it. Upon selection, the configuration of the wall will be loaded and shown on the page.

On the bottom of the screen you can see all the sources and compositions in the system. You can scroll through the list using the arrows on the left and right.

# Hamburger menu

The hamburger menu (🖼️) of the CTRLwall main interface contains the following options:

[Abbildung nur im Original-PDF enthalten]

Image 2–3

- Username

Shows the username of the current user.

- CTRLsystem

Opens the CTRLsystem dashboard in a new tab.

- Language

Allows you to change the interface language.

For more information, please refer to “Change CTRLwall interface language”, page 23.

- Change password

Allows you to change your password.

For more information, please refer to “Change your password”, page 23.

- Log out

Logs out the current user and brings up the Sign In page again.

R591968 /15 Barco CTRL

11--- Page 12 ---

CTRLwall

## 2.2 Standard CTRLwall operations

### 2.2.1 CTRLwall video walls

#### Select wall

1. Select the wall you wish to work with from the list of available video walls on the left.

[Abbildung nur im Original-PDF enthalten]

Image 2–4

The selected wall is opened in the wall preview.

#### Change grids

You can add grids of different sizes to your wall to help with placing content.

1. Select the wall you wish to work with from the list of available video walls on the left.
2. Click the Grids button ( ) on the top right.
3. Select the desired grid size from the drop-down list.

[Abbildung nur im Original-PDF enthalten]

Image 2–5

The selected grid is added to the wall preview.

#### Publish content

You can publish a maximum of 100 objects (sources/compositions) to a video wall.

You can publish all the content currently on your wall preview to the actual video wall:

1. Select the wall you wish to work with from the list of available video walls on the left.
2. Arrange your content as desired.

For more information, please refer to “Filter sources”, page 13 and “CTRLwall compositions”, page 20.

3. Click the **Publish on Wall** button ( ) on the right.

All content that was on the wall preview is now being shown on the actual video wall.

#### Edit content

You can copy the content that is currently shown on a wall to the preview and edit it:

1. Select the wall you wish to work with from the list of available video walls on the left.
2. Click the **Copy from Wall** button ( ) on the right.

The current content of the actual video wall is shown on the wall preview.

3. Edit the content as desired.

For more information, please refer to “Filter sources”, page 13 and “CTRLwall compositions”, page 20.

12

R591968 /15 Barco CTRL--- Page 13 ---

CTRLwall

# Clear content

You can wipe all content from the wall preview:

1. Select the wall you wish to work with from the list of available video walls on the left.
2. Click the Clear Preview button (Start preview) on the right.

All content will be gone from the wall preview.

You can also wipe all content from the actual video wall:

1. Select the wall you wish to work with from the list of available video walls on the left.
2. Click the Clear Preview button (Start preview) on the right.

All content will be gone from the wall preview.

3. Click the Publish on Wall button (Publish on wall) on the right.

The empty wall preview will be published to the actual video wall.

# 2.2.2 CTRLwall sources

In case you do not see any sources on your selected wall, you may not have permission to access the sources of this wall.

Changes in permission will not be automatically reflected in CTRLwall. You need to refresh the page to update your source/wall list.

# 2.2.2.1 Filter sources

You can filter the source list and also search for specific sources:

1. Toggle either the Source or Composition buttons (Source Composition) to filter the source list by type.

Only the selected type will be shown.

or

Start typing into the Search Box.

[Abbildung nur im Original-PDF enthalten]

Image 2–6

The search features real time suggestions and also shows the last 5 previous searches.

# 2.2.2.2 Add sources

You can publish a maximum of 100 objects (sources/compositions) to a video wall.

You can populate your wall preview with the available sources:

1. Drag & Drop the sources you want to add from the list of available sources at the bottom to the wall preview.

R591968 /15 Barco CTRL

13--- Page 14 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–7

# a) Placing a source full screen:

Drag a source near an outside edge (left, right, top, or bottom) of the wall preview to have the source span the whole wall preview.

[Abbildung nur im Original-PDF enthalten]

Image 2–8

# b) Placing a source to fill an entire tile/panel:

Drag a source into a grid tile or display panel on the wall preview to have the source span that whole tile/panel.

[Abbildung nur im Original-PDF enthalten]

Image 2–9

# c) Placing a source to span multiple tiles/panels:

Drag a source onto the intersection between four tiles/panels to have the source span all surrounding tiles/panels.

14

R591968 /15 Barco CTRL--- Page 15 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–10

When placing new sources, they will snap to the currently selected grid.

For more information on grids, please refer to “CTRLwall video walls”, page 12.

2. Arrange the sources as desired.

Note: Overlapping sources are possible!

If a source is overlapped by 80% or more, it will be hidden on the wall preview and not published to the actual video wall to save resources.

When arranging sources you can either snap them to the currently selected grid or position them freely.

### 2.2.2.3 Remove sources

You can remove any source you have previously placed via the kebab menu:

1. Open the kebab menu (≡) of the source you want to remove.

[Abbildung nur im Original-PDF enthalten]

Image 2–11

2. Select the Remove option.

The source will be removed from the wall preview.

You can also remove any source you have previously placed via a keyboard shortcut:

1. Click on the source you want to remove.
2. Hit the DEL (delete) key on your keyboard.

The source will be removed from the wall preview.

### 2.2.2.4 Edit sources

You can edit various parameters of the sources on the wall preview:

- Size

You can re-size a source freely by dragging from any of its edges.

[Abbildung nur im Original-PDF enthalten]

Image 2–12

If you drag from a corner, the source will maintain its aspect ratio while re-sizing.

- Reset aspect ratio

R591968 /15 Barco CTRL

15--- Page 16 ---

CTRLwall

Click the **Reset aspect ratio** button (Reset aspect ratio) after you freely re-sized a source, to return its aspect ratio back to what it originally was.

- **Volume**

If a source has audio enabled, it will show a little audio icon (🔌) on the wall preview and features a volume button (🔌) on the source menu bar.

You can click the volume button to open a volume slider and adjust the source's audio volume:

[Abbildung nur im Original-PDF enthalten]

Image 2–13

The volume of a source will be saved when the source is added to a composition.

The volume slider will only affect the volume of the audio being played on the wall and does not affect the volume level on the source device.

CAUTION: On multihead sources, the volume sliders are not synced between heads!

- **Flip Order**

In case you have overlapping sources you can swap them around by clicking the **Flip Order** buttons (🖼️) to either send them to the front or the back.

The following options can be accessed from the source kebab menu (🖼️):

[Abbildung nur im Original-PDF enthalten]

Image 2–14

- **Show source name**

Adds a label with the source name at the bottom of the source on the wall preview and on the video wall..

- **Show audio indicator**

Enables or disables a red border around the source on the video wall, indicating that this source is playing audio.

If a source has the audio indicator enabled, it will show a little audio indicator icon (🖼️) on the wall preview

- **Details**

Opens the source details page.

- **Remove**

You can remove a source from the wall preview by selecting the **Remove** option.

### 2.2.2.5 Interaction on supported sources

Web sources may have interaction enabled which will allow you to pass keyboard & mouse input onto the source.

The interaction will not be shown live on the video walls. Only after a new **Publish on wall** operation will the content on a wall be updated.

16

R591968 /15 Barco CTRL--- Page 17 ---

CTRLwall

## How to open Interaction mode via the source menu bar

Sources that have interaction enabled, feature an interaction button (🖼️) on the source menu bar.

1. Click the **Interaction** button (🖼️) of a supported source.

The **Interaction mode** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–15

This page shows a live stream of the source and allows keyboard & mouse input to be passed onto the source.

## How to open Interaction mode via the source details page

1. Click the kebab menu (🖼️) of a supported source and select the **Details** option.

The source's **Details** page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–16

2. Click the **Open interaction mode** button in the top right.

The **Interaction mode** page opens.

R591968 /15 Barco CTRL

17--- Page 18 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–17

This page shows a live stream of the source and allows keyboard & mouse input to be passed onto the source.

### 2.2.2.6 Restart a web source

In case you need to clear capacity on a gateway, move a web source to another gateway, or a web source is suffering from issues you can restart it.

Restarting a web source will immediately restart all instances of the source shared to video walls via CTRLwall as well as all instances of the source opened on desks via CTRLdesk.

### How to restart a web source via the source menu bar

1. Click the kebab menu (🗑) of a web source and select the Restart option.

The source will restart and be available again.

### How to restart a web source via the source details page

1. Click the kebab menu (🗑) of a web source and select the Details option.

The source's Details page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–18

2. Click the Restart source button in the top right.

The source will restart and be available again.

### 2.2.2.7 Multihead sources

Your Barco CTRL administrator may create multihead sources (encoder or RDP) that utilize multiple streams within the same source.

In CTRLwall these sources get grouped together but you can expand the group to access the individual streams.

18

R591968 /15 Barco CTRL--- Page 19 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–19

Keep in mind that the numbering does not reflect their actual arrangement.

### 2.2.2.8 Source name visibility

You can show and hide the names of sources in CTRLwall and on video walls.

By default, the source names are hidden.

### Show source names

1. Add a source to your canvas.

For more information, please refer to “Add sources”, page 13.

or

Copy the current content from a wall.

For more information, please refer to Edit content in “CTRLwall video walls”, page 12.

[Abbildung nur im Original-PDF enthalten]

Image 2–20

2. Click the kebab menu (🗑) of the source and select the Show source name option.

The name of the source will now be shown on the canvas.

[Abbildung nur im Original-PDF enthalten]

Image 2–21

3. Publish your preview to a wall to also see the source name(s) there.

### Hide source names

1. Add a source with a visible source name to your canvas.

For more information, please refer to “Add sources”, page 13.

R591968 /15 Barco CTRL

19--- Page 20 ---

CTRLwall

or

Copy the current content from a wall that contains sources with visible source names.

For more information, please refer to Edit content in “CTRLwall video walls”, page 12.

[Abbildung nur im Original-PDF enthalten]

Image 2–22

2. Click the kebab menu (🗑) of a source that has its name visible and select the Hide source name option.

The name of the source will now be hidden on the canvas.

[Abbildung nur im Original-PDF enthalten]

Image 2–23

3. Publish your preview to a wall to also hide the source name(s) there.

### 2.2.3 CTRLwall compositions

Compositions are groups of sources that you can save and re-use.

Nested compositions are not possible!

CTRLwall compositions are user specific and are not shared between users!

### Create compositions

When you have two or more sources on your wall preview, you can save the arrangement as a composition:

1. Click the Save as Composition button (Add as composition) on the right.

The Save as Composition dialog opens and shows a preview of the composition.

20

R591968 /15 Barco CTRL--- Page 21 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–24

2. Enter a name for the new composition.
3. Click the Save button to save the new composition.

The new composition will be added to the list of available sources at the bottom.

The sources currently on the wall preview will remain ungrouped!

To make use of the newly created composition you will have to clear the content and re-add the composition.

### Remove compositions

You can remove any composition you have previously placed via the kebab menu:

1. Open the kebab menu (🖱) of the composition you want to remove.

[Abbildung nur im Original-PDF enthalten]

Image 2–25

2. Select the Remove option.

The composition will be removed from the wall preview.

You can also remove any composition you have previously placed via a keyboard shortcut:

1. Click on the composition you want to remove.
2. Hit the DEL (delete) key on your keyboard.

The composition will be removed from the wall preview.

### Delete compositions

You can delete compositions from the list of available sources with these steps:

1. Click the composition you want to delete in the list of available sources at the bottom.

The composition page opens.

2. Click the Delete composition button (Delete Composition) on the right to delete the composition.

The composition will be removed from the list of available sources.

Deleting a composition will not affect any walls that are currently using the composition.

R591968 /15 Barco CTRL

21--- Page 22 ---

CTRLwall

## Edit compositions

You can edit various parameters of the compositions on the wall preview:

- Size

You can re-size a composition freely by dragging from any of its edges.

[Abbildung nur im Original-PDF enthalten]

Image 2–26

If you drag from a corner, the composition will maintain its aspect ratio while re-sizing.

- Reset aspect ratio

Click the Reset aspect ratio button (Reset aspect ratio) after you freely re-sized a composition, to return its aspect ratio back to what it originally was.

- Flip Order

In case you have overlapping sources/compositions you can swap them around by clicking the Flip Order buttons (Flip) to either send them to the front or the back.

- Edit

You can open the Composition Edit Mode by selecting the Edit option from the composition's kebab menu (R).

[Abbildung nur im Original-PDF enthalten]

Image 2–27

This mode lets you re-arrange the sources within the composition, add/remove sources, and save the changes to the current composition or save them as a new composition.

[Abbildung nur im Original-PDF enthalten]

Image 2–28

- Remove

You can remove a composition from the wall preview by selecting the Remove option from the composition's kebab menu (R).

[Abbildung nur im Original-PDF enthalten]

Image 2–29

22

R591968 /15 Barco CTRL--- Page 23 ---

CTRLwall

- Ungroup

You can ungroup the composition by selecting the Ungroup option from the composition's kebab menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 2–30

This will break up the composition on your wall preview and lets you treat the sources individually again.

## 2.3 CTRLwall advanced operations

### 2.3.1 Change CTRLwall interface language

Per default the language is set to match the current browser language, if possible.

CTRLwall supports a number of different interface languages that can be easily selected:

1. Select Language from the hamburger menu ( ).

[Abbildung nur im Original-PDF enthalten]

Image 2–31

The Language Selection dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–32

2. Select the desired language from the drop-down list.

Tip: The following languages are available: Czech, German, English, Spanish, French, Italian, Dutch.

3. Click the Save button to apply the selected language.

### 2.3.2 Change your password

You can easily set a new password for yourself from within CTRLwall:

1. Select Change password from the hamburger menu ( ).

R591968 /15 Barco CTRL

23--- Page 24 ---

CTRLwall

[Abbildung nur im Original-PDF enthalten]

Image 2–33

The re-authentication page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–34

2. Re-authenticate yourself with the current valid credentials.

Note: The username is already filled in.

The Update password page opens.

[Abbildung nur im Original-PDF enthalten]

Image 2–35

3. Set and confirm a new password.
4. Click the Submit button to confirm your change.

The password will be updated.

### 2.3.3 CTRLdesk console keyboard shortcut

Your Barco CTRL administrator may have configured a keyboard shortcut to quickly open the CTRLdesk console by pressing it twice.

This is enabled by default and set to the Ctrl key.

For more information on the CTRLdesk console, please refer to “CTRLdesk console”, page 29.

24

R591968 /15 Barco CTRL--- Page 25 ---

CTRLwall

### 2.3.4 CTRLwall error messages

#### 2.3.4.1 "Out of 'Source view' licenses" error

Barco CTRL features an overall maximum allotment of Source View licenses.

Once all the licenses are in use, no new sources can be opened / viewed and the following error message is displayed:

Out of 'Source view' licenses. Close other content or contact your administrator.

When a source is closed, the license it was using is available again.

#### 2.3.4.2 "Gateway problem" error

Barco CTRL requires dedicated gateways in order to provide RDP and web sources in CTRLwall.

Each gateway can only handle a certain amount of sources at once, when that capacity is reached, the following error message is displayed:

Gateway problem

Closing some RDP or web sources can resolve this issue.

To close a web source it needs to be cleared from all video walls/desks and then manually restarted. For more information on how to restart a web source in CTRLwall, please refer to "Restart a web source", page 18.

This error can also indicate a hardware issue with a gateway or the fact that a gateway has been removed from the Barco CTRL system. In this case you will need to contact your administrator for assistance.

#### 2.3.4.3 "Source deleted or permission revoked" error

Barco CTRL features a permissions system to let administrators control which sources and workplaces any operator can or cannot access.

If you see this error, your administrator may have revoked your permission to access the specific source, or the source was deleted in CTRLsystem.

R591968 /15 Barco CTRL

25--- Page 26 ---

CTRLwall

26

R591968 /15 Barco CTRL--- Page 27 ---

# CTRLdesk

# 3

3.1 Introduction...28
3.2 Standard CTRLdesk operations...33
3.3 Advanced CTRLdesk operations...52

Barco CTRL's operator workspace solution, CTRLdesk, boosts control room operators' effectiveness and efficiency. It does so by providing them with a personal, ergonomically optimized, secure, integrated visualization and interaction space integrating multiple information sources across multiple locations and systems.

R591968 /15 Barco CTRL

27--- Page 28 ---

CTRLdesk

### 3.1 Introduction

#### 3.1.1 CTRLdesk access

Make sure that all displays connected to a CTRLdesk are turned on and active (not in sleep mode) when you turn it on.

Your Barco CTRL administrator can enable persistent login for your desk. In that case, you will not have to log in again in a variety of scenarios:

- Token expiration
- Desk reboot
- HDMI disconnect (single device desks)
- Output configuration page opened in CTRLsystem

##### 1. Turn on your CTRLdesk.

The Welcome page will appear.

[Abbildung nur im Original-PDF enthalten]

Image 3–1

##### 2. Click the Sign In button (Sign In).

The Login dialog will appear.

[Abbildung nur im Original-PDF enthalten]

Image 3–2

This may take up to 2 minutes after a Barco CTRL system reboot or upgrade.

Tip: If your Barco CTRL administrator has configured it, you may also see options to sign in via external IDP providers.

28

R591968 /15 Barco CTRL--- Page 29 ---

CTRLdesk

3. Enter valid credentials.

Note: Only users with the operator role can access CTRLdesk, please ask your Barco CTRL administrator to assign them accordingly!

4. Click the Sign In button ( ).

The CTRLdesk main interface appears.

[Abbildung nur im Original-PDF enthalten]

Image 3–3

For more information, please refer to “CTRLdesk interface”, page 29.

### 3.1.2 CTRLdesk interface

#### 3.1.2.1 CTRLdesk console

The console consists of primary elements (the buttons Workarea, Sources, Perspectives, and Layouts) and secondary elements (buttons user, settings, and about) as well as the master volume button.

1. Hover the cursor over the bottom of the screen: the CTRLdesk console will pop up.

[Abbildung nur im Original-PDF enthalten]

Image 3–4

The console can be accessed from all screens of a CTRLdesk despite the fact that the primary monitor with the work area is likely to be the main screen to use the console on.

The console cannot be detached from the edge of the screen and be moved around freely.

The console is located at the bottom.

Location of the console is identical across all screens.

### Workarea button

1. Click the Workarea button to open the work area on the primary screen.

The button will be shown in the active state (purple background).

The Workarea will open.

R591968 /15 Barco CTRL

29--- Page 30 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–5

For more information, please refer to “CTRLdesk Workarea”, page 33.

### Sources button

1. Click the **Sources** button to open a panel showing the list of available sources as created by the Barco CTRL system admin.

The button will be shown in the active state (blue background).

The Sources panel will open.

[Abbildung nur im Original-PDF enthalten]

Image 3–6

For more information, please refer to “CTRLdesk sources”, page 37.

### Perspectives button

1. Click the **Perspectives** button to open a panel showing the list of available perspectives.

The button will be shown in the active state (blue background).

The Perspectives panel will open.

30

R591968 /15 Barco CTRL--- Page 31 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–7

For more information, please refer to “CTRLdesk perspectives”, page 42.

## Layouts button

1. Click the Layouts button to open a panel showing the list of layouts created by you.

The button will be shown in the active state (blue background).

The Layouts panel will open.

[Abbildung nur im Original-PDF enthalten]

Image 3–8

For more information, please refer to “CTRLdesk layouts”, page 48.

R591968 /15 Barco CTRL

31--- Page 32 ---

CTRLdesk

# User button

1. Click the user button (📁) to open the user menu.

The button will be shown in the active state (blue background).

The user menu will open with the following options:

- Change password

For more information, please refer to “Change your password”, page 54.

Sign out
- Lock screen

For more information, please refer to “Lock CTRLdesk access”, page 52.

# Settings button

1. Click the settings button (📁) to open the system settings.

The button will be shown in the active state (blue background).

The system settings will open.

2. Choose the desired language to use on your CTRLdesk.

# About button

1. Click the about button (📁) to open the CTRLdesk about page.

The button will be shown in the active state (blue background).

The about page will open.

# Keyboard configuration button

1. Click the about button (📁) to open the CTRLdesk keyboard configuration panel.

The button will be shown in the active state (blue background).

The keyboard configuration panel will open.

For more information, please refer to “Advanced CTRLdesk operations”, page 52.

# Master volume button

1. Click the master volume button (📁) to open the volume slider.

The button will be shown in the active state (blue background).

The volume slider will open.

2. Adjust the audio volume of the whole CTRLdesk as desired.

# 3.1.2.2 CTRLdesk windows

# Fade-out

The following events invoke the automatic fade-out:

Window becomes passive.
- Window has no mouse focus.
Full-screen mode initiated (menu needs to be pinned to not automatically fade-out after 2 sec. in this mode).

Full screen mode also fades-out the CTRLdesk console (after 2 sec. idle time).

Fade-out timing has a 2 sec. idle time and a 500 msec. animation time.

32

R591968 /15 Barco CTRL--- Page 33 ---

CTRLdesk

# Fade-in

The following events will invoke the automatic fade-in:

- Window becomes active.
- Window has mouse focus.
- Full-screen mode being left.
- Controls on the user interface are being hovered over.

When a menu is displayed again after a fade-out, it is displayed in the condition as last shown.
When closing a window, the menu is reset and opens in default mode.
Fade-in timing has no idle time and a 200 msec. animation time.

## 3.2 Standard CTRLdesk operations

### 3.2.1 CTRLdesk Workarea

# Open the Workarea

1. Open the CTRLdesk console.

For more information, please refer to "CTRLdesk console", page 29

2. Click the Workarea button.

The Workarea will open.

[Abbildung nur im Original-PDF enthalten]

Image 3–9

# Workarea interface

The Workarea is visualized by purple edges. It is automatically named "WorkArea – <source name="">" (for whichever source is open at the time).</source>

There is only one Workarea per user.

The Workarea contains one source max. Sending a second source to the Workarea will replace the first source.

The Workarea features a menu at the top that lets you open/close the Quick Launch Bar, remove the currently displayed source, and control various source specific options.

[Abbildung nur im Original-PDF enthalten]

Image 3–10

R591968 /15 Barco CTRL

33--- Page 34 ---

CTRLdesk

If the work area is opened for the very first time, there is no source in it yet. Therefore the menu will also not have any source specific options besides the quick launch button to open the quick launch bar if desired (e.g. to customize it).

Image 3–11

All menu controls as well as the blue bar at the bottom will fade out in fullscreen mode.

The Quick Launch Bar will not fade out, it has to be manually closed via the Quick Launch Bar button in the Workarea menu.

## Quick Launch Bar

The Workarea features a Quick Launch Bar that allows you to access your most important sources with just one click:

1. Click the **Quick Launch Bar** button (🗑) in the Workarea menu.

The Quick Launch Bar will open.

2. Click the **Edit** button (🖌) to add or remove sources to and from the Quick Launch Bar as desired.

*Note:* You can also arrange the sources within the Quick Launch Bar.

or

Click the **Flip** button (🗑) to switch the position of the Quick Launch Bar between left and right.

*Note:* The Quick Launch Bar cannot be positioned freely!

3. Click the **Quick Launch Bar** button in the Workarea menu again.

The Quick Launch Bar will close.

## Populate the Workarea

You can populate the Workarea from the Sources panel:

1. Open the CTRLdesk **console**.

For more information, please refer to “CTRLdesk console”, page 29

2. Click the **Sources** button.

The Sources panel will open.

34

R591968 /15 Barco CTRL--- Page 35 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–12

3. Right click the source you want to send to the Workarea.

The context menu will open.

4. Select the **Send to Workarea** option.

[Abbildung nur im Original-PDF enthalten]

Image 3–13

The source will now be displayed inside the Workarea.

You can also populate the Workarea from Source windows:

1. Open the **Source menu** inside the Source window of the source you want to send to the Workarea.

[Abbildung nur im Original-PDF enthalten]

Image 3–14

For more information, please refer to “CTRLdesk sources”, page 37.

2. Click the **Send to Workarea** button (✕).

The source will now be displayed inside the Workarea.

You can also populate the Workarea via drag & drop:

1. Drag & drop the Source window of the desired source to the Workarea.

R591968 /15 Barco CTRL

35--- Page 36 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–15

Note: This works with standalone Source windows as well as with Sources within perspectives.

The source will now be displayed inside the Workarea.

You can also populate the Workarea from the Quick Launch Bar:

1. Click the Quick Launch Bar (🔑) button in the Workarea menu.

The Quick Launch Bar will open.

36

R591968 /15 Barco CTRL--- Page 37 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–16

2. Click the source you want to send to the Workarea.

The source will now be displayed inside the Workarea.

### 3.2.2 CTRLdesk sources

#### 3.2.2.1 Sources panel

The sources panel shows the name of all available sources (preceded by an icon which visualizes the type of the source), as well as additional source characteristics.

[Abbildung nur im Original-PDF enthalten]

Image 3–17

R591968 /15 Barco CTRL

37--- Page 38 ---

CTRLdesk

In case you do not see any sources in Sources panel, you may not have permission to access the sources of this desk.

Changes in permission will be automatically reflected in CTRLdesk after max. 10 seconds.

Here you can execute the following actions:

- Define a source as favorite.
- Display only favorite sources.
- Search for sources by name.
- Open sources in standalone Source windows or add them to perspectives.

For more information on perspectives, please refer to “CTRLdesk perspectives”, page 42.

### 3.2.2.2 Open sources

1. Open the CTRLdesk console.

For more information, please refer to “CTRLdesk console”, page 29.

2. Click the Sources button.

The Sources panel opens.

3. Double click the source you want to open.

or

Drag & drop the source you want to open to any spot on your CTRLdesk.

The source opens in a standalone Source window.

[Abbildung nur im Original-PDF enthalten]

Image 3–18

For information on how to open a source inside the Workarea or a Perspective, please refer to “CTRLdesk Workarea”, page 33 and “CTRLdesk perspectives”, page 42 respectively.

### 3.2.2.3 Source window

Clicking a Source window once or hovering over it displays the menu button as a centered round button at the top. When clicked, the Source menu is shown.

[Abbildung nur im Original-PDF enthalten]

Image 3–19

Sources can be edited in various terms or can be sent to the Workarea for direct access.

38

R591968 /15 Barco CTRL--- Page 39 ---

CTRLdesk

### 3.2.2.4 Edit sources

The following actions are available from the source menu, depending on source type and support:

- Show label (🔑)

Toggles the label of the source on or off.

- Send to workarea (✖️)

Send the current source directly to your workarea.

For more information, please refer to “CTRLdesk Workarea”, page 33.

- Lock / unlock (🔒)

Locks or unlocks the interactivity of a source.

For more information, please refer to “Lock / unlock sources”, page 39.

- Mode (📋)

Select how the source is displayed within its source window: Keep aspect ratio, Fill, Native

- Zoom (🔍)

Zoom in and out of the source using the zoom slider.

- Volume (🖐️)

Change the volume of the source using the volume slider.

On Personal Web sources, the volume button can only be used to toggle audio on or off.

You can use the CTRLdesk Master volume slider to adjust the overall volume of the desk instead:

“CTRLdesk console”, page 29

Some information on RDP sources:

- The volume button is greyed at first out when no audio is playing.
- Volume changes affect all instances of a source as well as all heads of multihead sources.

- Audio indicator (🔊/🔋)

Enables or disables a red border around the source window, indicating that this source is playing audio.

- Restart source (🔒)

Restarts the current source and reloads its original URL.

Restarting a common web source resets the session on the gateway, which affects all users accessing that source.

The source is displayed according to the combination of zoom level and selected mode.

When a source does not fit the source or perspective tile, the focus point (part of the source shown in the window) can be changed using the scroll bars.

Changing the focus point of an unlocked interactive source via mouse wheel is not possible.

To change the point of interest in that case, use the mouse to drag the scroll bar directly or lock the source and then use the mouse wheel.

### 3.2.2.5 Lock / unlock sources

An interactive source opened as standalone source or in a perspective is locked by default (a key icon is faded in when clicking anywhere on the source or hovering over the middle of the source). To allow interaction with the source, the source must be unlocked:

1. Click the key icon on the source (or click the respective icon in the source menu).

R591968 /15 Barco CTRL

39--- Page 40 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–20

When sending a source to the work area, it is automatically unlocked to give you instant access to the source if your permissions allow it.

### 3.2.2.6 Personal sources

Barco CTRL features two categories of sources: **Common** and **Personal**

While common sources work just as explained above, personal source add some expanded functionality.

Whenever a personal source is opened by an operator, it will create a dedicated session that only this operator can see/access.

# **Example:**

The system contains a personal web source of an online video platform.

*Operator A* opens the source on their desk and starts playing a video.

*Operator B* now also opens the source but will not see the video being played by *operator A*, instead they will see the base URL as configured in the web source.

*Operator B* can now interact with the same source completely independent of *operator A*.

Some information about personal RDP source credentials:

- The credentials will be stored after successful login; no need to login again afterwards.
- The credentials remain stored as long as they are valid.
- The Login dialog will show a history of previously used credentials (username & source name).

The category of a source is shown in the **Sources** panel.

### 3.2.2.7 UC&C sources

UC&C sources are personal web sources that come with camera and microphone access to allow you to join online calls/meetings right from CTRLdesk.

These sources only work on the master decoder of a multi-device desk.

Once you have signed into the UC&C web-application once, your credentials will be saved.

40

R591968 /15 Barco CTRL--- Page 41 ---

CTRLdesk

### 3.2.2.8 Exclusive sources

Your Barco CTRL administrator may have set specific sources to be exclusive, i.e. only one user can see or control the source at any time (e.g. privacy data).

These sources turn exclusive the moment they are opened inside a source window, a perspective, or the work area. Alternatively, you can gain exclusive access via the context menu of the Sources panel.

[Abbildung nur im Original-PDF enthalten]

Image 3–21

The following Source exclusivity modes are available:

- **Not exclusive**

The source is not exclusive at all and can be viewed and used by multiple operators at once.

- **Exclusive without observer mode**

This mode ensures that only one operator can view and interact with the source at any point in time. Other operators trying to view this source will instead get an error message displayed.

- **Exclusive with observer mode**

This type ensures that only one operator can interact with the source at any point in time. If you have exclusive access you can decide whether to allow observers or not (i.e., decide that other operators are allowed to view the source as well). As long as you have exclusive access for a source, you can switch between allowing/not allowing observers for this source via the context menu in the Sources panel or the menu bar of the source.

[Abbildung nur im Original-PDF enthalten]

Image 3–22

The following icons are used to show the various states of source exclusivity in the Sources panel:

|  Icon | Description  |
| --- | --- |
|   | Exclusive source currently not accessed by any user.  |
|   | Exclusive source, accessed by the current user.  |
|   | Exclusive source, currently accessed by another user. Hover over the icon to find out which user is currently having exclusive access.  |

R591968 /15 Barco CTRL

41--- Page 42 ---

CTRLdesk

# Icon

# Description

Exclusive source, accessed by the current user but allowing observers.

Exclusive source, currently accessed by another user but allowing observers.
Hover over the icon to find out which user is currently having exclusive access.

### 3.2.2.9 Multihead sources

Your Barco CTRL administrator may create multihead sources (encoder or RDP) that utilize multiple streams within the same source.

In CTRLdesk these sources get grouped together but you can expand the group to access the individual streams.

[Abbildung nur im Original-PDF enthalten]

Image 3–23

Keep in mind that the numbering does not reflect their actual arrangement.

### 3.2.2.10 Wake encoder sources from sleep

If an encoder source goes into sleep mode, you can easily wake them directly from CTRLdesk:

Encoder sources that went into sleep mode will show the error message Source Unavailable No HDMI signal.

To wake sources from sleep mode, you need permission to interact with sources.

1. Unlock the source that went into sleep mode.

For more information, please refer to “Lock / unlock sources”, page 39.

2. Perform any mouse event (move, click) to wake the source.

The source comes back from sleep mode and can be used again as normal.

### 3.2.3 CTRLdesk perspectives

Perspectives are pre-defined arrangements of sources.

Perspectives are used to not only dynamically visualize and distribute correlated data by adding specific sources together for full situational awareness; they are also being used to create more static overview panels with fixed content.

42

R591968 /15 Barco CTRL--- Page 43 ---

CTRLdesk

### 3.2.3.1 Perspectives panel

[Abbildung nur im Original-PDF enthalten]

Image 3–24

Here you can execute the following actions:

- Define a perspective as favorite.
- Display only favorite perspectives.
- Search for perspectives by name.
- Create new perspectives.
- Mark perspectives as public or private.
- Open perspectives.

### 3.2.3.2 Open perspectives

1. Open the CTRLdesk console.

For more information, please refer to “CTRLdesk console”, page 29

2. Click the Perspectives button.

The Perspectives panel will open.

3. Double click on a perspective in the Perspectives panel.

or

Drag & drop the perspective you want to open to any spot on your CTRLdesk.

The perspective opens in a Perspective window.

R591968 /15 Barco CTRL

43--- Page 44 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–25

### 3.2.3.3 Perspective window

The Perspective window shows a grid in accordance with the number of tiles of the perspective.

Clicking a Perspective window once or hovering over it displays the menu button as a centered round button at the top. When clicked, the Perspective menu is shown.

[Abbildung nur im Original-PDF enthalten]

Image 3–26

Perspectives can be edited in terms of their base grid or custom grids.

### 3.2.3.4 Edit perspectives

You can change the base grid of a perspective:

1. Open the Perspective menu.
2. Click the Change Base Grid button (田).
3. Choose the desired grid layout.

[Abbildung nur im Original-PDF enthalten]

Image 3–27

Note: CTRLdesk will keep any custom tiles as much as it is possible.

44

R591968 /15 Barco CTRL--- Page 45 ---

CTRLdesk

Note: When changing the grid of a perspective that has already been populated with sources to a smaller grid size than before (e.g. 4x3 to 2x2), some of the placed sources may be automatically removed.

Additionally, custom tiles may get split up.

You can also customize the grid of a perspective:

1. Open the Perspective menu.
2. Click the Customize Grid button (🔗).
3. Adjust the size of single tiles by dragging on the edges.

[Abbildung nur im Original-PDF enthalten]

Image 3–28

Note: When customizing the grid of a perspective that has already been populated with sources, some of the placed sources may be automatically removed.

The perspective will now show the customized grid.

### 3.2.3.5 Populate perspectives

You can easily add sources to an open perspective:

1. Open the CTRLdesk console.

For more information, please refer to “CTRLdesk console”, page 29

2. Click the Sources button.

The Sources panel will open.

3. Drag & drop the source you want to add to an empty tile within the Perspective window.

R591968 /15 Barco CTRL

45--- Page 46 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–29

The source will snap into place inside the tile.

You can also change the position of a source within the perspective:

1. Drag & drop the source you want to move to another empty tile within the Perspective window.

[Abbildung nur im Original-PDF enthalten]

Image 3–30

The source will be moved to and snap into place inside the new tile.

46

R591968 /15 Barco CTRL--- Page 47 ---

CTRLdesk

You can also swap two sources within a perspective:

1. Drag & drop the source you want to move onto the tile within the Perspective window currently occupied by the source you want to swap it with.

[Abbildung nur im Original-PDF enthalten]

Image 3–31

Note: This feature also works between Perspective windows.

The sources will swap places and snap into position within their respective new tiles.

### 3.2.3.6 Save perspectives

When you make any changes to an opened perspective it will become dirty, reflected by an asterisk (*) in the title bar of the Perspective window. The changes will not affect any other instances of the perspective that are currently open. When you close a dirty perspective you will be asked to save the changes as a new perspective:

1. Open the Perspective menu.
2. Click the Save button (🖼️) on the Perspective menu.
3. Enter a name for the new perspective.

[Abbildung nur im Original-PDF enthalten]

Image 3–32

4. Click the Save button to confirm and create the new perspective.

### 3.2.3.7 Create perspectives

You can also create perspectives from the Perspectives panel:

1. Open the CTRLdesk console.
For more information, please refer to “CTRLdesk console”, page 29
2. Click the Perspectives button.
The Perspectives panel will open.
3. Click the New Perspective button (🖼️).
4. Select the layout (rows & columns) as desired.

R591968 /15 Barco CTRL

47--- Page 48 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–33

The new perspective will be shown in the Perspectives panel.

### 3.2.3.8 Rename perspectives

You can rename perspectives:

1. Right-click on the perspective you want to rename in the Perspectives panel.

[Abbildung nur im Original-PDF enthalten]

Image 3–34

2. Select the option Rename from the context menu.
3. Enter a new name for the perspective.

[Abbildung nur im Original-PDF enthalten]

Image 3–35

4. Click Save to confirm your changes.

### 3.2.3.9 Make perspectives public / private

Perspectives are private by default but can be made public. A public perspective can be accessed by other users.

1. Click the crossed eye icon (🖨️).

The perspective is now public (🖨️).

### 3.2.4 CTRLdesk layouts

A layout is the saved state of all open elements on a CTRLdesk including all its user interface elements; it incorporates all arrangement details including positions and content of elements such as source windows, perspectives, workarea with quick launch bar, etc.

48

R591968 /15 Barco CTRL--- Page 49 ---

CTRLdesk

All these elements are auto saved when you log out. This ensures that all major changes are registered and that you will be able to continue exactly where you left the system when you log back in.

Additionally, CTRLdesk features a functionality called “follow me” that lets you access all your saved layouts on different desks.

“Follow me” only works on desks that share the same setup.

For example: the same number of decoders, the same number of displays in the same orientation and physical size, etc.

This functionality includes:

- Any saved layout will be available on another desk.
- Any unsaved layout changes will be loaded upon login on another desk as long as no default layout is currently set.
- Any layout set as a default layout will remain the default and be loaded upon login on another desk.

## Layouts panel

The layouts panel will be empty until you save your first layout.

Here you can execute the following actions:

- Save layouts
- Overwrite layouts
- Rename layouts
- Delete layouts
- Clear layouts
- Switch layouts
- Map layout shortcuts

## Save layouts

1. Open the CTRLdesk console.
For more information, please refer to “CTRLdesk console”, page 29
2. Click the Layouts button.
The Layouts panel will open.
3. Click the Save button (🔒).
4. Enter a name for the new layout.

[Abbildung nur im Original-PDF enthalten]

Image 3–36

5. Click the Save button to confirm and create the new layout.

R591968 /15 Barco CTRL

49--- Page 50 ---

CTRLdesk

The new layout will be shown in the Layouts panel.

## Overwrite layouts

1. Right-click the layout you want to overwrite in the Layouts panel.

[Abbildung nur im Original-PDF enthalten]

Image 3–37

2. Select the **Overwrite with current** option from the context menu.

The layout will be replaced with the current layout.

## Rename layouts

1. Right-click the layout you want to overwrite in the Layouts panel.

[Abbildung nur im Original-PDF enthalten]

Image 3–38

2. Select the **Rename** option from the context menu.
3. Enter a new name for the layout.

[Abbildung nur im Original-PDF enthalten]

Image 3–39

4. Click the **Save** button to confirm and rename the layout.

The layout will show the new name in the Layouts panel.

## Map layout shortcuts

1. Right-click the layout you want to map a shortcut to.

[Abbildung nur im Original-PDF enthalten]

Image 3–40

2. Select the **Shortcut** option from the context menu.

The **Assign Shortcut** dialog opens.

50

R591968 /15 Barco CTRL--- Page 51 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–41

3. Press the key you want to assign as a shortcut to this layout.

Note: Function keys F1 - F12 are supported.

4. Click the Save button to confirm the shortcut.

## Delete layouts

1. Click the checkbox in front of any layout in the Layouts panel you want to delete.

[Abbildung nur im Original-PDF enthalten]

Image 3–42

2. Click the Delete button (■).
3. Confirm that you want to delete the selected layouts.

The selected layouts will be removed from the Layouts panel.

## Clear layouts

1. Click the Clear layout button (⚙).

All source windows and perspectives, as well as the work area will be closed.

## Switch layouts

1. Double-click the layout you want to switch to in the Layouts panel.

Note: You can also use assigned keyboard shortcuts.

For more information, please refer to “Keyboard shortcuts”, page 56.

The layout will be loaded.

## Default layout

You can define one of your saved layouts as the default layout which will be loaded after you log in, no matter which layout you used before logging out.

R591968 /15 Barco CTRL

51--- Page 52 ---

CTRLdesk

When no default layout is defined, the layout used before you logged out will be used.

1. Right-click the layout in the Layouts panel that you want to define as your default layout.

[Abbildung nur im Original-PDF enthalten]

Image 3–43

2. Select the Set as default option from the context menu.

# Locked layouts

To prevent you from losing sight of important sources, your administrator can lock the current layout for all operators. You then have restricted permissions in the workplace. You cannot change the layout (opening, closing, moving sources, etc) or the way sources are displayed (zoom, mode, etc).

This applies to users that have the operator role only! Users that also have the admin role will still be able to edit their layouts.

Restricted actions in locked layouts:

- Entering and leaving full screen mode.
- Opening, closing, moving, and resizing windows.
• Z-order of windows is fixed.
- Changing perspectives.
- The quick launch bar content of the workarea is fixed.
- Changing the focus point (zoom, mode, and scrollbar).
- Switching between saved layouts (depending on lock setting)

### 3.3 Advanced CTRLdesk operations

#### 3.3.1 Lock CTRLdesk access

You can easily lock your CTRLdesk to avoid other users from accessing your work:

1. Click the user button ( ) in the CTRLdesk console.

The user menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–44

2. Select the Lock screen option.

The CTRLdesk is locked and the lock screen page is displayed.

52

R591968 /15 Barco CTRL--- Page 53 ---

CTRLdesk

[Abbildung nur im Original-PDF enthalten]

Image 3–45

Note: All active sources as well as their audio will keep playing while the CTRLdesk is locked.

3. You have two options here:

- Unlock the desk to continue working: See step 4.
- Sign out the current user to free up the desk: See step 5.

4. Unlock the desk.

a) Click the Unlock button.

The Unlock dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–46

Note: The user name of the operator who locked the CTRLdesk is automatically filled in and cannot be changed.

b) Enter the correct password.
c) Click the Unlock button.

The desk is unlocked and you can continue working where you left off.

5. Sign out the current user:

Note: Every operator can use this function to free up the desk if needed.

Tip: The current layout of the logged out operator will be saved as part of the Barco CTRL 'follow me' feature.

For more information, please refer to "CTRLdesk layouts", page 48.

a) Click the Sign out button.

R591968 /15 Barco CTRL

53--- Page 54 ---

CTRLdesk

The operator who locked the CTRLdesk will be logged out and the desk can be used again by other users.

The standard Welcome page appears.

[Abbildung nur im Original-PDF enthalten]

Image 3–47

b) Sign in with valid credentials as described in “CTRLdesk access”, page 28.

### 3.3.2 Change your password

You can easily set a new password for yourself from within CTRLdesk:

1. Click the user button (🔧) in the CTRLdesk console.

The user menu opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–48

2. Select the Change password option.

The Re-authentication dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–49

54

R591968 /15 Barco CTRL--- Page 55 ---

CTRLdesk

Tip: Your username is automatically filled in.

3. Enter your current password.
4. Click the Sign In button to continue.

The Update password dialog opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–50

5. Enter and confirm a new password.
6. Click the Submit button to save the new password.

Your password was successfully changed.

### 3.3.3 International keyboard layout support

CTRLdesk features support for a wide range of keyboard layouts from which you can choose to match your physical keyboard that is connected to your desk:

- Arabic (101)
- Arabic (102) AZERTY
- Belgian (comma)
- Belgian (period)
- Belgian French
- Canadian French
- Canadian Multilingual
- Croation
- Czech
- Dutch
- English (India)
- English (Legacy, AZERTY)
- English (Standard, AZERTY)
- German (IBM)
- German
- Italian
- Japanese¹
- Latin American
- Norwegian
- Polish (Programmers)
- Portuguese (Brazil, ABNT)
- Portuguese
- Spanish
- Swedish

1. Only for Barco encoder VNC sources and RDP remote desktop sources.

R591968 /15 Barco CTRL

55--- Page 56 ---

CTRLdesk

- Swiss French
- Swiss German
United Kingdom
United States - International
US

To change your keyboard layout, follow these steps:

1. Click the **Keyboard configuration** button (🖼️) on the CTRLdesk console.

The **Keyboard configuration** panel opens.

[Abbildung nur im Original-PDF enthalten]

Image 3–51

2. Select your desired keyboard layout from the list.

*Tip:* You can also search for layouts.

3. Close the **Keyboard configuration** panel.

The new keyboard layout is now active.

### 3.3.4 Keyboard shortcuts

CTRLdesk supports various keyboard shortcuts to help streamline your workflow.

#### Open CTRLdesk interface

1. Use the shortcut `Ctrl` + `Ctrl` to quickly open the CTRLdesk interface.

*Note:* This is the default shortcut.

Check with your Barco CTRL administrator for information in case they changed the shortcut or disabled it.

#### Switch layouts

1. Use the shortcuts assigned to layouts to quickly switch between them.

For more information, please refer to “CTRLdesk layouts”, page 48.

*Note:* In case you are currently interacting with a source, you first need to open the CTRLdesk interface before the layout shortcuts can be used.

You can open the interface manually with the mouse or by using the *Open CTRLdesk interface* shortcut mentioned above.

56

R591968 /15 Barco CTRL--- Page 57 ---

CTRLdesk

### 3.3.5 Touch screen support

CTRLdesk supports touch screen interactions on singlehead RDP, singlehead encoder, and personal web sources.

For more information, please ask your Barco CTRL administrator.

### 3.3.6 Cursor detection

When you move the mouse around quickly (or shake it) or press the key combination Alt+M, the cursor emits a ripple effect on screen to help you find it.

### 3.3.7 CTRLdesk with UI turned off

Your Barco CTRL administrator can choose to toggle the CTRLdesk on or off.

With the UI turned off, you can still use and interact with all your currently open sources and perspectives, but you will not be able to access the CTRLdesk console to open new sources or perspectives.

### 3.3.8 CTRLdesk error messages

# Unresponsive display fix

On the rare occasion that the application which serves a screen is no longer responding, an error dialog is displayed which must be confirmed.

When you click the button Confirm, the application is restarted immediately. If several displays are connected to the application, a restart is done only on the related display.

If, in the meantime, the application has become responsive again or was restarted some other way, the dialog is closed.

# "Source View License unavailable" error

Barco CTRL features an overall maximum allotment of Source View licenses.

Once all the licenses are in use, no new sources can be opened / viewed and the following error message is displayed:

Source View License unavailable - [source name]

When a source is closed, the license it was using is available again.

# "Gateway problem" error

Barco CTRL requires dedicated gateways in order to provide RDP and common web sources in CTRLdesk.

Each gateway can only handle a certain amount of sources at once, when that capacity is reached, the following error message is displayed:

Gateway problem

Closing some RDP or common web sources can resolve this issue.

CAUTION: To close a web source it needs to be cleared from all video walls, closed on all desks and then manually restarted from within CTRLwall.

For more information on how to restart a web source in CTRLwall, please refer to "Restart a web source", page 18.

This error can also indicate a hardware issue with a gateway or the fact that a gateway has been removed from the Barco CTRL system.

In this case you will need to contact your administrator for assistance.

R591968 /15 Barco CTRL

57--- Page 58 ---

CTRLdesk

# **“Source deleted or permission revoked” error**

Barco CTRL features a permissions system to let administrators control which sources and workplaces any operator can or cannot access.

If you see this error, your administrator may have revoked your permission to access the specific source, or the source was deleted in CTRLsystem.

# **“You cannot see this source: This exclusive source is in use by [username]” error**

Barco CTRL supports source exclusivity which allows sources with sensitive data to only be viewed or interacted with by one operator at a time.

The error message includes the user name of the operator that is currently working with the source, as well as the source name.

For more information on exclusive sources, please refer to “Exclusive sources”, page 41.

# **“Source Unavailable No HDMI signal” error on encoder sources**

The source may have gone into sleep mode.

For more information on how to wake encoder sources from sleep mode, please refer to “Wake encoder sources from sleep”, page 42.

# **“Desk area overloaded, this will impact source interactions. Close content or move it” error**

If you reach the number of sources your desk can render at any given time, any further source that is opened will cause this error.

Any source opened after this error appears will still count towards the overall allotment of Source View Licenses.

For more information on the maximum amount of sources that can be rendered, please refer to the Barco CTRL Decoder Performance document (R591958).

58

R591968 /15 Barco CTRL--- Page 59 ---

--- Page 60 ---

R591968 /15 | 2026-10-01

www.barco.com