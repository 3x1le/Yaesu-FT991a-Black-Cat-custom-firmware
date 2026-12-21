# Black Cat v1.0 R5.3 · Yaesu FT-991A

**English** · [Русский](README.ru.md)　|　[Download and installation](#installation) · [Display reference](docs/interface.md) · [Research](docs/research.md) · [Validation](docs/validation.md)

**Independent display firmware for the FT-991A by R3NB.** See up to **122 waterfall rows with the spectrum** or **151 rows without it** across the full width of the display. The main frequency stays the same size.

[![Watch the Black Cat waterfall demo on a Yaesu FT-991A](https://i.ytimg.com/vi/sX5F8vswQIk/maxresdefault.jpg)](https://www.youtube.com/watch?v=sX5F8vswQIk)

**[▶ Watch the demo on YouTube](https://www.youtube.com/watch?v=sX5F8vswQIk)** · English · 5:16

The video shows Black Cat R5.2 on my FT-991A. The [download below](#installation) is R5.3.

*English is my second language. Sorry if I stumble over a few words, and thanks for watching! 73, R3NB*

> [!WARNING]
> **Unofficial firmware. Install and use it entirely at your own risk.** Yaesu did not develop or endorse Black Cat. I took that same risk when I tested it on my own FT-991A. A failed update can leave the display unusable. USB recovery has not been demonstrated for a damaged TFT application. Repair may require opening the radio. — R3NB

## What’s new since R4

- **Three waterfall heights.** Tap once to hide the bottom keys, again to use the S-meter area, and a third time to restore the normal view. In combined mode you can also tap the spectrum.
- **WF REF and WF GRID controls.** Press and hold the waterfall to adjust the display level and colour saturation. History keeps scrolling behind the opaque control panel.
- **RX and TX markers** follow the edges of the waterfall. In the largest view, arrows for off-screen frequencies move up with the top edge.

> [!TIP]
> **Does the waterfall fill with colour when you switch on the preamp?** The noise floor can rise along with the signals, making weak traces hard to pick out on the stock waterfall. Leave **WF GRID at 8**, select **WF REF** and tap **−** a step at a time until the background darkens and traces stand out. The preamp stays on.

## Why I built it

On a 320 × 240 display, every border competes with the signal for space. I wanted a cleaner interface and more waterfall history without shrinking the main frequency readout. Black Cat removes the heavy outlines around the meter and scope, replaces the solid VFO background with spaced gradient lines, and adds a choice of two ways to view the waterfall. The main VFO starts with modern FT-710-style digits. The original FT-991A digits are one tap away.

The changes are confined to the **TFT display firmware**, based on AH067M V02-00. MAIN, DSP and C4FM were left unchanged. This publication contains technical documentation, screen captures and a photograph. The Black Cat TFT image is included. Yaesu provides the updater. The research emulator remains private.

## Installation

**[Download Black Cat v1.0 R5.3 for the FT-991A](https://raw.githubusercontent.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/main/firmware/Black-Cat-v1.0-R5.3-TFT-V0200.bin)** · [View the BIN on GitHub](firmware/Black-Cat-v1.0-R5.3-TFT-V0200.bin)

Previous release · [Black Cat v1.0 R4](firmware/Black-Cat-v1.0-R4-TFT-V0200.bin)

> [!CAUTION]
> **FT-991A only. Do not use this file on the FT-991.** This is an unofficial replacement for the TFT image based on V02-00. Only one radio was tested. If the model, update mode or file is uncertain, stop before clicking **Update**.

### Prepare Windows and the radio

1. Save your settings and note the installed versions. From [Yaesu’s FT-991A downloads](https://www.yaesu.com/product-detail.aspx?CatName=HF+Transceivers%2FAmplifiers&Model=FT-991A), obtain **TFT Firmware Version 02-00** and the **Virtual COM Port Driver**. Read the [TFT chapter of the Yaesu upgrade manual](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=7) (pages 7–8). Yaesu describes its own images. The steps here use Black Cat as the selected TFT file.
2. Install the USB driver before connecting the radio. Enable **.NET Framework 3.5** for TFW. Extract the Yaesu package and keep an untouched copy. Put a copy of **TFW.exe** and the downloaded **Black-Cat-v1.0-R5.3-TFT-V0200.bin** in a separate folder. Make sure the file is a BIN, not a saved web page. The updater is supplied by Yaesu.
3. Close CAT, logging and digital-mode applications. Prevent the PC from sleeping. Ensure stable power throughout the update. With the radio off, follow the TFT chapter for cable and power preparation. It starts with DC and other cables disconnected, then the USB data cable connected to the PC. If power connections are unclear, stop and confirm them with Yaesu before proceeding.

### Write the TFT image

1. Hold **F (M-LIST) + BAND + MODE** and press and hold **POWER**. Check for the **red right-hand VFO-A bar** and a blank main screen. If the bar is green or the normal display appears, do not start the update.
2. Run **TFW.exe**. In Windows Device Manager find the radio’s **Enhanced COM Port** and select that number in TFW. Do not select the Standard port.
3. Click **FileSelect**, choose **Black-Cat-v1.0-R5.3-TFT-V0200.bin** and click **Open**. Check the full filename and port again. Click **Update once**.
4. **Do not interrupt power, disconnect USB, close TFW or press any keys during the write.** The counter can change or the displayed transfer rate can drop to zero near the end. Wait for **TFT firmware update complete.** If TFW reports an error, record the message and consult the TFT troubleshooting instructions before retrying.
5. After the success message, click **OK**, hold **POWER** to turn the radio off, click **End** in TFW and disconnect USB. Restore the normal connections with power off, then start the radio normally.

**How to confirm installation.** At startup, the version **Black Cat v1.0 R5.3** and the author’s callsign **by R3NB** appear in the upper-right corner of the YAESU splash screen. Both disappear with the splash screen as the receiver display opens.

Check the main VFO font and the menu 115 waterfall toggle. No MAIN, DSP or C4FM update is part of this procedure.

## How much history fits on screen

The stock waterfall shows **29 rows**. The largest layout temporarily hides the S-meter.

| View | Bottom keys | Waterfall rows | Extra rows | Relative to stock |
|---|---|---:|---:|---:|
| Stock WATER FALL | Shown | 29 | — | 1.00× |
| WATER FALL | Shown | 39 | +10 | **1.34×** |
| WATER FALL | Hidden | 74 | +45 | **2.55×** |
| WATER FALL | Keys and S-meter hidden | 122 | +93 | **4.21×** |
| F.WATER FALL | Shown | 68 | +39 | **2.34×** |
| F.WATER FALL | Hidden | 103 | +74 | **3.55×** |
| F.WATER FALL | Keys and S-meter hidden | 151 | +122 | **5.21×** |

The comparison counts visible waterfall rows only. It excludes the spectrum trace. The measurement rate stays the same.

## Using Black Cat

These emulator captures use a simulated signal. The controls and largest layouts show R5.3. The other captures illustrate features carried over from R4.

### 1. Choose what appears above the waterfall

Open **MENU → 115 · SCP DISPLAY MODE**. Select **WATER FALL** using the normal menu controls. With row 115 selected, tap the **value on the right** to switch to **F.WATER FALL**. Tap the same value again to switch back. Return to the receiver screen to see the result.

| WATER FALL · spectrum and history | F.WATER FALL · history only |
|---|---|
| ![Selected row 115 showing WATER FALL on the right](screens/menu-combined.png) | ![The same row after tapping the value, now showing F.WATER FALL](screens/menu-full.png) |
| ![29 rows of spectrum and 39 waterfall rows above four keys](screens/combined-keys.png) | ![68 waterfall rows with the same four keys](screens/full-keys.png) |

**F.WATER FALL** is a local variation of WATER FALL. It does not appear as a third choice when turning the dial. The original **SPECTRUM** mode remains available.

### 2. Choose the height

Tap anywhere across the waterfall. In **WATER FALL** you can also tap the spectrum above it. Both views follow the same cycle.

**Keys visible → keys hidden → keys and S-meter hidden → keys visible.**

| WATER FALL · keys hidden | F.WATER FALL · keys hidden |
|---|---|
| ![Spectrum retained above 74 rows of waterfall](screens/combined.png) | ![103 rows of waterfall extending to the bottom edge](screens/full.png) |
| 29 spectrum rows + **74 waterfall rows** | **103 waterfall rows** |

| With spectrum · 122 waterfall rows | Waterfall only · 151 rows |
|---|---|
| ![Largest combined view](screens/r53-combined.png) | ![Largest waterfall view](screens/r53-full.png) |

For repeated taps, aim near the middle. Once the keys reappear, tapping a key activates its function. Opening a stock menu restores normal height. The standalone **SPECTRUM** mode ignores waterfall gestures.

### 3. Adjust the signal display

Press and hold the waterfall or the spectrum above it for about **0.6 seconds**. Repeat to close the panel. Tap a control to select it. It stays visibly pressed. Tap the on-screen **−** and **+** keys to adjust, or hold either key to repeat. The **MULTI** knob keeps its normal radio function.

| WF REF · display level | WF GRID · waterfall saturation |
|---|---|
| ![WF REF at the bottom of its range](screens/r53-ref.png) | ![WF GRID at the default setting of 8](screens/r53-grid.png) |

- **WF REF** shifts the spectrum and waterfall display level from **−20.0 to +20.0** in **0.5** steps. Negative values darken the background. Positive values brighten it. Tap the selected **WF REF** again to reset to **0.0**. The scale uses relative units without dB calibration. It leaves receiver gain and AGC unchanged and cannot correct front-end overload.
- **WF GRID** affects only waterfall colour. Lowering it from **8** toward **1** makes weak signals brighter and colours saturate sooner. Hold **WF GRID** to restore **8**.

Changes apply to new rows. Existing history retains its colours.

### 4. Switch the main VFO font

Tap the **large frequency digits**. Tap again to restore the previous font. Both examples show 145.840 MHz with the same signal.

| FT-710 style · default | Original FT-991A |
|---|---|
| ![Angular main VFO digits](screens/combined-keys.png) | ![Original rounded digits after a tap](screens/classic.png) |

## Known issues and limitations

- **A ghost spectrum trace can appear on the waterfall.** When you switch between the combined view and **F.WATER FALL**, a copy of the spectrum trace may remain on the waterfall. It scrolls down with the signal history until it disappears off the bottom of the screen.
- **Black Cat settings reset after a power cycle.** The **MAIN** firmware handles saving the radio’s settings. Black Cat changes only the **TFT** display firmware, so the VFO font, **F.WATER FALL** selection, waterfall height, **WF REF** and **WF GRID** settings last only until you turn off the radio.

On startup, the bottom keys reappear and the display uses the FT-710-style font. If menu 115 is set to **WATER FALL**, the spectrum appears above the waterfall.

## Future plans

I plan to add a display customisation menu with several S-meter styles, more colours and fonts for the main VFO digits, and a wider choice of backgrounds for the frequency readout.

## Checks before the first writes

- **Before reinstalling factory firmware**, we checked the radio’s versions and the original Yaesu files, kept a factory package and saved accessible settings. We tested TFT update mode, the return to CAT and capture reliability.
- **Before the first modified image**, we reinstalled the factory version, confirmed startup, compared settings and checked the transferred data against the source file. We tested build reproducibility, the scope of the modifications, scrolling and palettes.
- **Before releasing Black Cat**, we tested mode transitions, touches at the waterfall edges, repeated taps, font switching and removal of the version label after startup.

**R5.3 ran on the author’s FT-991A.** The updater reported success for the final release. The transmitted data matched the selected image. Testing covered one radio. We did not independently read back flash memory or test recovery from damaged firmware.

## Technical documentation · R4

| Document | What it covers |
|---|---|
| [Display reference](docs/interface.md) | Rendering, memory layout, history, fonts, touch handling and the startup image |
| [Research history](docs/research.md) | Independent reverse engineering, the test bench, MAIN and CAT, prototypes and discarded approaches |
| [Validation record](docs/validation.md) | Checks before the first writes, outcomes, regressions and recovery limits |

**Independent work.** R3NB carried out the reverse engineering and built the research emulator independently, without using implementations from other radio firmware or emulator repositories. The work drew on the original device images, local measurements, Ghidra and technical references from Yaesu and Renesas. The new digit shapes come from FT-710 display assets.

## Support Black Cat

I develop and test Black Cat on my own FT-991A. If the project has made your radio more enjoyable to use, you can leave a tip to help fund test equipment and further research into the display and waterfall.

**Black Cat is free to download and use.** Tips are entirely optional. Sharing your experience with the firmware helps, too.

**[Support Black Cat on Hipolink](https://hipolink.net/r3nb/tips)**

73, R3NB
