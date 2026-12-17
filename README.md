# Crestron Automate VX – ATEM Integration

This guide covers configuration, switching behaviour, layouts and setup scenarios for integrating Blackmagic Design ATEM video switchers with Crestron Automate VX.

## 1. Getting started

### 1.1. Requirements

#### 1.1.1. Automate VX
Download the latest Automate VX software from the [Crestron Resource Library](https://www.crestron.com/support/search-results?c=0&m=10&q=Automate%20VX "Crestron Resource Library") and install on the Automate VX.

| Version | Supported functionality |
| --- | --- |
| 6.3.0.34 and earlier | Full-screen switching only |
| 6.4.0.49 and later | Conversation Mode, layouts, and scenarios<br>Requires an ATEM model with SuperSource |

#### 1.1.2. ATEM Switchers software
Download ATEM Switchers software from the [Blackmagic Design Support Center](https://www.blackmagicdesign.com/support/ "Blackmagic Design Support Center") and install on the Automate VX.

| Version | Status |
| --- | --- |
| 10.3 | Officially tested (Automate VX 6.7.0.17 release notes) |
| 10.4.1 and 11.0.0 | Verified in use by AFSG |

#### 1.1.3. ATEM models
Use a compatible ATEM switcher.

| SuperSource support | ATEM models |
| --- | --- |
| Yes – multi-window layouts and scenarios | 2 M/E Constellation HD and 4K<br>4 M/E Constellation HD, 4K and 8K<br>Mini Extreme<br>Mini Extreme ISO G2<br>SDI Extreme ISO |
| No – full-screen switching only | 1 M/E Constellation HD and 4K<br>Mini Pro<br>Mini Pro ISO<br>SDI<br>SDI Pro ISO |

> [!NOTE]
> The list of ATEM models is not comprehensive and other models with SuperSource support may work (e.g. ATEM 2 M/E Production Studio 4K).

### 1.2. Configure the ATEM

1. Set up ATEM network settings.
   1. Connect the ATEM to your PC or Automate VX via USB.
   2. Open **ATEM Setup** and configure the ATEM with a static or reserved IP address.
      <details>
        <summary>MEDIA - ATEM Setup - Main Screen</summary>
   
        ![ATEM Setup Network](assets/screenshots/screenshot-atem-setup-01.png)
      </details>
      <details>
        <summary>MEDIA - ATEM Setup - IP Configuration</summary>
   
        ![ATEM Setup IP](assets/screenshots/screenshot-atem-setup-02.png)
      </details>

2. Reset ATEM Input and Output names.
   1. Open **ATEM Software Control**.
      <details>
        <summary>MEDIA - ATEM Software Control - Main Screen</summary>
   
        ![ATEM Software Control 01](assets/screenshots/screenshot-atem-software-control-01.png)
      </details>
   
   2. Click the settings cog in the bottom-left corner, navigate to **Sources** and click **Reset** to restore the default source names.
   3. Under **Input**, verify that Input 1 is named `Camera 1`, Input 2 is named `Camera 2`, and so on.
      <details>
        <summary>MEDIA - ATEM Software Control - Input Tab</summary>
   
        ![ATEM Software Control 02](assets/screenshots/screenshot-atem-software-control-02.png)
      </details>
   
   4. Under **Output**, verify that the SuperSource is named `SuperSource`. If the ATEM has multiple SuperSources, rename `SuperSource 1` to `SuperSource`.
      <details>
        <summary>MEDIA - ATEM Software Control - Output Tab</summary>
   
        ![ATEM Setup Network](assets/screenshots/screenshot-atem-software-control-03.png)
      </details>
   
### 1.3. Configure Automate VX

1. Enable ATEM as a production switcher.

   1. In the Automate VX web interface, open the **Advanced** tab.

      <details>
        <summary>MEDIA - Automate VX Web UI - Advanced Tab</summary>

        ![Automate VX Web UI Advanced Tab](assets/screenshots/screenshot-automatevx-01.png)
      </details>

   2. Tick the **Enable ATEM** checkbox.
   3. Enter the ATEM IP address and output number (1 for Mix Effects 1, 2 for Mix Effects 2, etc.).

2. Match each camera's physical ATEM input to its number in the **room design** (Camera 1 to Input 1, Camera 2 to Input 2, etc.).

   1. In the Automate VX web interface, open the **Cameras** tab.

      <details>
        <summary>MEDIA - Automate VX Web UI - Cameras Tab</summary>

        ![Automate VX Web UI Cameras Tab](assets/screenshots/screenshot-automatevx-02.png)
      </details>
      
   3. Select each camera and check the ATEM video output to ensure the correct camera is shown.
   4. Nudge with PTZ controls if needed to identify the unit (camera must have the correct IP address configured in the room design).

## 2. Switching behaviour

### 2.1. Understanding SuperSource

SuperSource is an ATEM input that composites up to four video windows, known as Box 1 to Box 4.

- Each box can be enabled or disabled independently.
- Box 1 is at the top of the stacking order; Box 4 is at the bottom. If Box 1 overlaps Box 2, Box 1 appears in front.
- Configure box position and size in ATEM Software Control under **Palettes → SuperSource → Presets**.
- Preview changes to box position and size by viewing the video output of the ATEM switcher (HDMI or SDI output).

<details>
  <summary>MEDIA - ATEM Software Control - Palettes - SuperSource</summary>

  ![ATEM Software Control 04](assets/screenshots/screenshot-atem-software-control-04.png)
</details>

### 2.2. SuperSource and direct switching

| Switching method | Automate VX behaviour | Usage |
| --- | --- | --- |
| SuperSource switching | Selects the input named `SuperSource` and updates the sources of the dynamic boxes used by the active layout. | Mix Effects (M/E) 1. | 
| Direct full-screen switching | Selects the corresponding camera input directly. | Mix Effects (M/E) 2/3/4.<br>ATEM models without SuperSource support.<br>[Legacy Automate VX versions.](#111-automate-vx) |

#### Example: switching to Camera 1 in full screen layout

- **SuperSource:** Selects `SuperSource` on M/E 1. In the default full-screen layout, only Box 2 is enabled, so its source changes to `Camera 1`.
- **Direct switching:** Selects `Camera 1` on the configured M/E output.
<details>
<summary>MEDIA - ATEM Software Control - SuperSource routed to output</summary>

![ATEM Software Control 08](assets/screenshots/screenshot-atem-software-control-05.png)
</details>

<details>
<summary>MEDIA - ATEM Software Control - Camera 1 routed to Box 2 of the SuperSource</summary>

![ATEM Software Control 08](assets/screenshots/screenshot-atem-software-control-06.png)
</details>

<details>
<summary>MEDIA - ATEM Software Control - Camera 1 routed to output</summary>

![ATEM Software Control 08](assets/screenshots/screenshot-atem-software-control-07.png)
</details>

> [!NOTE]
> The switching method is not configurable. Automate VX will always use SuperSource where available.

### 2.3. Multiple M/E outputs

The number of Mix Effects (M/E) outputs depends on the ATEM model. For example, 2 M/E and 4 M/E models provide two and four M/E outputs respectively.

<details>
  <summary>MEDIA - ATEM Software Control - Example of a 2 M/E model</summary>

  ![ATEM Software Control 08](assets/screenshots/screenshot-atem-software-control-08.png)
</details>

Configure the M/E output that Automate VX controls in its web interface. Typically, this is output 1. However, multiple Automate VX units can control separate M/E outputs on a single ATEM, for example in a divisible room.

**Integration limitation:** Only M/E 1 supports SuperSource switching through Automate VX. M/E 2 onwards support direct full-screen switching only and cannot use custom layouts or scenarios that require SuperSource.

#### Example: four-way divisible room

One ATEM with four M/E outputs and four IV-SAM-VX2 units:

| Room | Output configured in Automate VX | ATEM switching behaviour |
| --- | ---: | --- |
| Room 1 (primary) | 1 | M/E 1 – SuperSource; dynamically assigns Camera 1–40 to Box 1–4 as required |
| Room 2 | 2 | M/E 2 – direct switching between Camera 1–40 |
| Room 3 | 3 | M/E 3 – direct switching between Camera 1–40 |
| Room 4 | 4 | M/E 4 – direct switching between Camera 1–40 |

> [!NOTE]
> Camera capacity depends on the ATEM model.

#### Configuration tips

- Keep camera numbers consistent across room designs and room configurations. Mark unused cameras as **Generic**.
- To recall corresponding Wirecast and ATEM scenarios together, use exactly the same scenario name in both.

## 3. ATEM compared with Wirecast


| Feature | ATEM | Wirecast | Use case or limitation |
| --- | --- | --- | --- |
| Video latency | 0 ms | Approximately 400 ms | Local video feeds and self-view where latency is critical. |
| Camera capacity | Up to 40 SDI cameras | Up to 7 SDI or 12 NDI cameras, plus 1 USB camera | Larger deployments.<br><br>For SDI-based ATEM systems, a wide-angle USB camera such as the Huddly L1 requires an SDI alternative or USB-to-SDI conversion. |
| Outputs | Multiple M/E outputs, model-dependent | Single output | One ATEM can feed multiple rooms.<br><br>Only M/E 1 supports SuperSource layouts and scenarios through Automate VX. |
| Multi-camera composition | Up to 4 cameras | Up to 12 cameras | Multi-camera layouts and scenarios, including PTZ overrides.<br><br>ATEM Live View shows only the primary and secondary cameras for the selected virtual microphone; Wirecast's Z layout shows up to 12 cameras. |
| Video output preview | Physical HDMI or SDI monitor required | Preview within Wirecast | Camera verification during commissioning. |
| Titling | Not supported by the integration | Up to 2 titles in Conversation Mode | Participant names from discussion systems and **Setup Titling** during commissioning to identify the active virtual microphone. |
| Transitions | Cut only | Cut, fade/dissolve, wipe and motion effects | Alternative shot transitions.<br><br>ATEM does not natively support transitions within a single SuperSource. It requires 3rd party software that triggers a macro function to simulate a transition by animating the boxes. This method is not compatible with Automate VX (VX does not recall macros when switching box inputs within the SuperSource). |
| Non-camera sources | Physical ATEM inputs and Media Player graphics | Web pages, screen captures and other sources | Content triggered by a virtual microphone or scenario.<br><br>The ATEM integration cannot directly switch to a web page or screen capture. These would have to come from a dedicated source via one of the SDI inputs. |

## 4. Default ATEM layouts

Automate VX includes predefined ATEM layouts in `Layouts.xml` under the folder `C:\Program Files\1Beyond\ATEM Layouts`. When a layout is recalled, Automate VX sends the corresponding XML configuration to the ATEM to configure the SuperSource boxes, including their size, position and source.

The predefined layouts are ready to use out of the box. After [enabling ATEM](/README.md#13-configure-automate-vx) as a production switcher, simply recall layout A, B or C in Automate VX and start Autoswitch.

<details>
<summary>MEDIA - Example of the Layouts.xml file</summary>

```xml
﻿<?xml version="1.0" encoding="UTF-8"?>
<layouts>
  <scenario_shots>
    <Scenario_1>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="50" artGain="70" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="100" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="25">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="1" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </Scenario_1>
  </scenario_shots>
  <a_layouts>
    <A>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="50" artGain="70" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="100" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="25">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="1" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </A>
    <A_CONVERSATION>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="100" artGain="100" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="100" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="25">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="0" xPosition="8" yPosition="0" size="0.51" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="True" inputSource="0" xPosition="-8" yPosition="0" size="0.51" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </A_CONVERSATION>
  </a_layouts>
  <b_layouts>
    <B>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="50" artGain="70" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="100" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="25">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="2" xPosition="8" yPosition="0" size="0.51" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="True" inputSource="1" xPosition="-8" yPosition="0" size="0.51" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </B>
	<B_1>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="100" artGain="100" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="0" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="100">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="1" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </B_1>
  </b_layouts>
  <c_layouts>
    <C>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="50" artGain="70" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="100" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="25">
        <Boxes>
          <Box index="0" enabled="True" inputSource="2" xPosition="11" yPosition="-6" size="0.3" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="1" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </C>
	<C_2>
      <SuperSource index="0" artFillInput="0" artKeyInput="3011" artOption="Background" artPreMultiplied="False" artClip="100" artGain="100" artInvertKey="False" borderEnabled="False" borderBevel="InOut" borderHue="0" borderSaturation="0" borderLuma="0" borderWidthOut="0.5" borderWidthIn="0.5" borderSoftnessOut="0" borderSoftnessIn="0" borderBevelPosition="0.5" borderBevelSoftness="0" borderLightSourceDirection="36" borderLightSourceAltitude="100">
        <Boxes>
          <Box index="0" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="1" enabled="True" inputSource="2" xPosition="0" yPosition="0" size="1" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="2" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
          <Box index="3" enabled="False" inputSource="0" xPosition="0" yPosition="0" size="0" cropped="False" cropTop="0" cropBottom="0" cropLeft="0" cropRight="0" />
        </Boxes>
      </SuperSource>
    </C_2>
  </c_layouts>
</layouts>
```
</details>

### 4.1. Predefined layouts in detail

The tables from section [4.2](#42-layout-a--full-screen) onward describe the predefined layouts. They list the enabled SuperSource boxes, their configured starting sources, positions (X and Y) and size (scale). All unlisted boxes are disabled.

- **Static source:** Remains assigned to a specified camera. Layout B uses Camera 1; layout C uses Camera 2.
- **Dynamic source:** Changes to the selected or tracked speaker camera when Autoswitch is active.
- **Camera-specific override:** Uses an alternative composition for a particular camera to prevent duplication within a layout, for example `B_1.xml` and `C_2.xml`.

There is also a ZIP file for each layout which contains:

- `.xml` – configuration sent by Automate VX to the ATEM.
- `.txt` – configuration that can be pasted into the [H2R ATEM layout builder](https://layouts.heretorecord.com/build/) to preview the layout without a connected ATEM.<br>You can also use this file to create a macro on your ATEM unit that will configure the SuperSource for you. See [H2R instructions](https://layouts.heretorecord.com/docs/use-with/atem/) for more detail.
- `.png` – image of the H2R preview.

### 4.2. Layout A – Full-screen

#### `A.xml`

**Wirecast equivalent:** `A_Cam 1` to `A_Cam 12`

Displays the selected or tracked speaker camera full-screen.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/A.png" alt="Layout A" width="80"> | Box 2 (full-screen) | Dynamic (initially Camera 1) | 0.00 | 0.00 | 1.00 | [A.zip](assets/zip/A.zip) |


#### `A_CONVERSATION.xml` – Side-by-side

**Wirecast equivalent:** `A_Cam 1_2` to `A_Cam 11_12`

Displays the first two tracked speakers in the queue when Conversation Mode or Push to Talk (PTT) mode is enabled in layout A.


| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/A_CONVERSATION.png" alt="Layout A_CONVERSATION" width="80"> | Box 2 (right) | Dynamic (initially black) | 8.00 | 0.00 | 0.51 | [A_CONVERSATION.zip](assets/zip/A_CONVERSATION.zip) |
| | Box 3 (left) | Dynamic (initially black) | -8.00 | 0.00 | 0.51 | |


### 4.3. Layout B – Q&A

#### `B.xml`

**Wirecast equivalent:** `B_Cam 1` to `B_Cam 12`

Displays Camera 1 (typically the presenter tracking camera) on the left and the tracked speaker on the right.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/B.png" alt="Layout B" width="80"> | Box 2 (right) | Dynamic (initially Camera 2) | 8.00 | 0.00 | 0.51 | [B.zip](assets/zip/B.zip) |
| | Box 3 (left) | Static – Camera 1 | -8.00 | 0.00 | 0.51 | |

#### `B_1.xml` – Camera 1 override

**Wirecast equivalent:** `B_Cam 1`

Displays Camera 1 full-screen when selected, preventing it from appearing twice in the Q&A layout.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/B_1.png" alt="Layout B_1" width="80"> | Box 2 (full-screen) | Static – Camera 1 | 0.00 | 0.00 | 1.00 | [B_1.zip](assets/zip/B_1.zip) |

### 4.4. Layout C – Picture-in-picture (PiP)

#### `C.xml`

**Wirecast equivalent:** `C_Cam 1` to `C_Cam 12`

Displays the tracked speaker full-screen with Camera 2 in a persistent PiP window. Camera 2 is typically a room overview or tracking camera.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/C.png" alt="Layout C" width="80"> | Box 1 (bottom-right PiP) | Static – Camera 2 | 11.00 | -6.00 | 0.30 | [C.zip](assets/zip/C.zip) |
| | Box 2 (full-screen) | Dynamic (initially Camera 1) | 0.00 | 0.00 | 1.00 | |

#### `C_2.xml` – Camera 2 override

**Wirecast equivalent:** `C_Cam 2`

Displays Camera 2 full-screen when selected, preventing it from appearing both as the main image and in the PiP window.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/C_2.png" alt="Layout C_2" width="80"> | Box 2 (full-screen) | Static – Camera 2 | 0.00 | 0.00 | 1.00 | [C_2.zip](assets/zip/C_2.zip) |

## 5. Custom ATEM layouts

You can replace the default layouts or add custom layouts using letters D–Y. Layout Z is reserved.

### 5.1. Edit or replace a layout

1. Recall the layout to be modified in the Automate VX web interface. This sends its SuperSource box configuration to the ATEM.
2. In ATEM Software Control, navigate to **Palettes → SuperSource → Presets → Box Control**.
3. Enable or disable the boxes as required and adjust their source, position and size.
4. Set **Palettes → SuperSource → Art → Place In** to **Background**. This will ensure that the setup image does not overlay the camera image when a layout is recalled (if using the [native ATEM setup scenarios](#61-option-1--native-atem-setup-scenarios) described later in this guide).
5. Select **File → Save As**.
6. Enter a temporary file name, leave all items selected and click **Save**.
7. In Windows File Explorer, rename the exported XML file to match the layout, e.g. `A.xml`.
8. In the Automate VX web interface, click the settings cog and open the **General** tab.
9. Click **Upload Layout** and select the XML file. The button displays the number of selected files.
10. Click **Save Config** at the bottom of the page.

Automate VX parses each XML file and, if no errors are detected, adds its configuration to `Layouts.xml`.

<details>
<summary>MEDIA - ATEM Software Control - Exporting the XML file</summary>

![ATEM Software Control 01](assets/screenshots/screenshot-atem-software-control-09.png)
</details>

### 5.2. Edit a Conversation Mode or PTT layout

Follow the [layout editing procedure](#51-edit-or-replace-a-layout), adding the suffix `_CONVERSATION` before the `.xml` extension (e.g. `A_CONVERSATION.xml`.

#### Example: customise the side-by-side composition for layout A

1. Recall layout A and activate Conversation Mode.
2. In ATEM Software Control, adjust the size and position of Box 2 (right) and Box 3 (left).
3. Export the configuration as `A_CONVERSATION.xml`.
4. Upload it and click **Save Config**.

The custom composition is recalled when two virtual microphones are active and Conversation Mode is triggered.

### 5.3. Edit a camera-specific override

Follow the [layout editing procedure](#51-edit-or-replace-a-layout), adding an underscore and camera number before the `.xml` extension (e.g. `B_1.xml` for Camera 1 in layout B).

#### Example: change the static presenter camera in layout B

To use Camera 6 rather than Camera 1 as the static presenter camera:

1. Edit `B.xml` so that Box 3 on the left always uses Camera 6.
2. Remove the existing `B_1.xml` override so Camera 1 uses the standard Q&A layout.
   - The web interface does not support individual layout deletion. Remove layouts until the unwanted override is removed, then re-upload any required layouts that were also removed.
   - Alternatively, back up `Layouts.xml`, remove the `B_1` section in a text editor, then close and reopen `Automate VX.exe`.
3. Create and upload `B_6.xml`, with only Box 2 enabled, set to Camera 6 at X = 0.00, Y = 0.00 and size = 1.00.
4. Click **Save Config** when uploading through the web interface.

When Camera 1 is selected, Camera 6 appears on the left and Camera 1 on the right. When Camera 6 is selected, it appears full-screen.

### 5.4. Add a custom layout

1. Configure the required boxes and export the XML using the [layout editing procedure](#51-edit-or-replace-a-layout).
2. Rename the file using an available layout letter from D to Y, e.g. `D.xml`.
3. In the Automate VX web interface, enter the layout name, upload the XML file and click **Save Config**.
4. If required, upload a Conversation Mode layout (e.g. `D_CONVERSATION.xml`) with Box 2 and Box 3 configured.
5. For camera-specific overrides, upload additional files named `D_x.xml`, where `x` is the camera number.

### 5.5. Example D – Tracked speaker and room overview

#### `D.xml`

**Wirecast equivalent:** `D_Cam 1` to `D_Cam 12`

Displays the tracked speaker above Camera 5 (the room overview camera).

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/D.png" alt="Layout D" width="80"> | Box 2 (top) | Dynamic (initially Camera 2) | 0.00 | 4.50 | 0.51 | [D.zip](assets/zip/D.zip) |
| | Box 3 (bottom) | Static – Camera 5 | 0.00 | -4.50 | 0.51 | |

#### `D_5.xml` – Camera 5 override

**Wirecast equivalent:** `D_Cam 5`

Displays Camera 5 full-screen when selected, including when it is used as the default shot, preventing duplicate images.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/D_5.png" alt="Layout D_5" width="80"> | Box 2 (full-screen) | Static – Camera 5 | 0.00 | 0.00 | 1.00 | [D_5.zip](assets/zip/D_5.zip) |

### 5.6. Example E – Tracked speaker and two static cameras

#### `E.xml`

**Wirecast equivalent:** `E_Cam 1` to `E_Cam 12`

Displays the tracked speaker above two static camera images. The static cameras may be third-party cameras or Crestron cameras not used for Autoswitch in this layout. PTZ overrides can position compatible cameras for a fixed shot.

This is useful when two cameras provide separate left and right room views instead of a single wide-angle room overview.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/E.png" alt="Layout E" width="80"> | Box 2 (top centre) | Dynamic (initially Camera 1) | 0.00 | 4.50 | 0.50 | [E.zip](assets/zip/E.zip) |
| | Box 3 (bottom left) | Static – Camera 7 | -8.00 | -4.50 | 0.51 | |
| | Box 4 (bottom right) | Static – Camera 8 | 8.00 | -4.50 | 0.51 | |

#### `E_7.xml` and `E_8.xml` – Camera 7 and Camera 8 overrides

**Wirecast equivalents:** `E_Cam 7` and `E_Cam 8`, respectively.

When either static camera is selected, disable the dynamic tracked-speaker box to prevent duplication. Both overrides display Camera 7 and Camera 8 below centre, using the same configuration. Alternatively, centre the two images vertically, as in layout B.

| Preview | Box | Source | X | Y | Size | Example |
| :---: | --- | --- | ---: | ---: | ---: | --- |
| <img src="assets/screenshots/E_7.png" alt="Layout E_7" width="80"> | Box 3 (bottom left) | Static – Camera 7 | -8.00 | -4.50 | 0.51 | [E_7.zip](assets/zip/E_7.zip) / [E_8.zip](assets/zip/E_8.zip) |
| | Box 4 (bottom right) | Static – Camera 8 | 8.00 | -4.50 | 0.51 | |


## 6. ATEM setup scenarios

Three approaches are available for displaying room setup images.

| Option | Approach | Additional latency |
| --- | --- | --- |
| 1 | Native ATEM setup scenarios using SuperSource and Media Player graphics | No additional Wirecast latency |
| 2 | Wirecast setup scenarios routed through an ATEM input | Approximately 400 ms on the Wirecast source |
| 3 | Wirecast and ATEM outputs routed to a separate switcher | Approximately 400 ms on the Wirecast source |

### 6.1. Option 1 – Native ATEM setup scenarios

#### Overview

ATEM Media Players display still images from the internal Media Pool. For example, the ATEM 2 M/E Studio Production 4K has two Media Players (MP1 and MP2) and a 32-image Media Pool.

SuperSource can use Media Player 1 as a foreground art source to overlay a transparent setup image on a full-screen camera image in Box 2.

The Media Pool contents are lost when the ATEM reboots. A 3rd party utility called Room Setup Loader can be used to restore the images when the administrator or Automate VX user logs in.

#### Prepare setup images

1. Create the setup images using the standard Wirecast procedure:
   - Capture a snapshot of the camera image.
   - Add red setup lines using an image editor and save them on a transparent background.
   - Leave the camera in position, ready to save its PTZ override.

#### Install and configure Room Setup Loader

<a href="https://github.com/JSTheron/RoomSetupLoader/releases">
  <img src="https://github.com/JSTheron/RoomSetupLoader/blob/main/assets/Angular%20RSL%20Upload%20Icon.png" alt="Logo" width="150" height="150">
</a>

1. Download [Room Setup Loader](https://github.com/JSTheron/RoomSetupLoader) to the administrator account on Automate VX.
2. Run the installer and enter the ATEM IP address.
3. Configure the image folder and file name prefix, or accept the defaults:
   - Image folder: `D:\Assets\ATEM` (recommended).
   - File name prefix: `Setup_`.
4. Copy the setup images to the configured folder:
   - Use the configured prefix, e.g. `Setup_01.png`.
   - The number specifies the Media Pool slot. For example, `Setup_10.png` is uploaded to slot 10.
   - Image resolution must match the ATEM output resolution, e.g. 1920 × 1080 pixels.
5. Log in to the administrator account again or reboot into the Automate VX user account to trigger the image upload.

If the images are not uploaded, type `%PROGRAMDATA%\Room Setup Loader\Logs` into the start menu and press enter. This will open the logs folder. A new log is generated each time the application runs and identifies issues such as missing images or unsuccessful ATEM connections.

#### Configure SuperSource and export the scenario
  
In ATEM Software Control:

1. Navigate to **Palettes → SuperSource → Presets**.
   - Enable Box 2 and disable all other boxes.
   - Set **Source** to the camera used for the setup shot.
   - Set X and Y to 0.00 and **Size** to 1.00.
2. Navigate to **Palettes → SuperSource → Art**.
   - **Fill Source:** Media Player 1
   - **Key Source:** Media Player 1 Key
   - **Place In:** Foreground
   - **Pre Multiplied Key:** Enabled
3. Navigate to **Media → MP1** and select the required setup image in the Media Pool (e.g. Still 1).
4. Select **File → Save As**, then click **Select None**.
5. Select **SuperSource** and **all Media Players**, then save the XML file.
6. Rename the XML file in Windows File Explorer to match the scenario name, without spaces (e.g. `Setup_01.xml`).
7. Repeat this process for each setup image you wish to use.

> [!NOTE]
> Select all Media Players, not just Media Player 1. Otherwise, Automate VX may produce an "object reference not set" error when the scenario is recalled.

<details>
<summary>MEDIA - ATEM Software Control - Media Pool</summary>

![ATEM Software Control 01](assets/screenshots/screenshot-atem-software-control-11.png)
</details>

<details>
<summary>MEDIA - ATEM Software Control - Media Pool routing</summary>

![ATEM Software Control 01](assets/screenshots/screenshot-atem-software-control-12.png)
</details>

<details>
<summary>MEDIA - ATEM Software Control - SuperSource art configuration</summary>

![ATEM Software Control 01](assets/screenshots/screenshot-atem-software-control-13.png)
</details>

#### Configure the scenario in Automate VX

<details>
<summary>MEDIA - Automate VX Web UI - Scenario Tab</summary>

![Automate VX Web UI Scenario Tab](assets/screenshots/screenshot-automatevx-06.png)
</details>

1. Open the **Scenario Editor** (clapperboard icon) in the Automate VX web interface.
2. Give the scenario a name and select a room configuration containing the setup camera.
3. Under **Autoswitch**, select **Off**.
4. Under **Output**, select **No Action** to avoid an error.
5. Under **Layout**, select **No Action** to prevent a layout change from overriding the SuperSource art configuration.
6. In the shot configuration, clear **No Action** and click **Upload Shot**.
7. Select the exported XML file. The **Shot** field will be automatically filled in with the name of the XML file.
8. Under **Camera Aiming**, with the camera in the correct position to match the setup image, save the PTZ override. Verify that the override is shown in green.
9. Click **Save Scenario**.
10. Repeat this process for each setup image you wish to use.

> [!NOTE]
> Do not edit the shot name after uploading the XML file or else the scenario will fail to recall.

> [!NOTE]
> When using this method, ensure that all layouts use **Background** art placement as described in [section 5.1](#51-edit-or-replace-a-layout). When a layout is recalled, the setup art will be hidden.

### 6.2. Option 2 – Route Wirecast through the ATEM

This approach creates setup shots in Wirecast and routes the Automate VX video output into an SDI input on the ATEM. The receiving device continues to use the ATEM output.

1. Enable both ATEM and Wirecast in all applicable room configurations.
2. Connect the Automate VX video output to an ATEM input and assign it a camera number (e.g. Camera 15).
3. Configure a SuperSource shot using that input and export the XML file using the usual procedure.
4. Rename the XML file to the scenario shot name, without spaces or extra characters (e.g. `UShapeSetup.xml`).
5. In Wirecast, create a shot with the same name, excluding the extension (e.g. `UShapeSetup`).
6. In the Automate VX Scenario Editor, upload the ATEM shot to the setup scenario.
7. Use the PTZ controls to position the required cameras and save the scenario.
8. Capture the setup image in Wirecast and add it to the corresponding Wirecast shot using the standard setup scenario procedure.
9. Save the Wirecast project.

When the scenario is recalled, Automate VX selects the ATEM input assigned to the Wirecast feed and recalls the matching Wirecast shot. The ATEM then sends the Wirecast output on its M/E 1 output.

> [!NOTE]
> The Wirecast feed adds approximately 400 ms of latency compared with the other SDI sources.

### 6.3. Option 3 – Switch between ATEM and Wirecast externally

This approach routes both the ATEM and Automate VX (Wirecast) outputs to a separate device capable of switching between them, such as a TriCaster Prizm.

1. Connect the ATEM and Automate VX video outputs to separate inputs on the receiving device.
2. Enable both ATEM and Wirecast in all applicable room configurations.
3. Configure a room setup scenario using the standard Wirecast procedure.
4. When the setup scenario is active, switch the receiving device to the Automate VX input, manually or programmatically. Wirecast displays the setup scenario.
5. When the setup scenario is inactive, switch the receiving device back to the ATEM input.

> [!NOTE]
> The Wirecast output adds approximately 400 ms of latency compared with the ATEM SDI sources.
