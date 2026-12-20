# Black Cat v1.0 R4 · Yaesu FT-991A

**English** · [Русский](README.ru.md)　|　[Display reference](docs/interface.md) · [Research](docs/research.md) · [Validation](docs/validation.md)

**An independent TFT interface by R3NB.** Black Cat gives the waterfall the full 320-pixel width of the display. Tap it to reclaim another 35 rows from the four bottom keys. The main frequency stays the same size.

![Physical FT-991A displaying the expanded waterfall](media/ft-991a.png)

*Photograph of the author’s FT-991A. The bottom keys are hidden and the tuning marker reaches the lower edge of the waterfall.*

> [!WARNING]
> **Unofficial firmware. Install and use it entirely at your own risk.** Yaesu did not develop or endorse Black Cat. I took that same risk when I tested it on my own FT-991A. A failed update can leave the display unusable. USB recovery has not been demonstrated for a damaged TFT application. Repair may require opening the radio. — R3NB

## Why I built it

On a 320 × 240 display, every border competes with the signal for space. I wanted a cleaner interface and more waterfall history without shrinking the main frequency readout. Black Cat removes the heavy outlines around the meter and scope, replaces the solid VFO background with spaced gradient lines, and adds a choice of two ways to view the waterfall. The main VFO starts with modern FT-710-style digits. The original FT-991A digits are one tap away.

The changes are confined to the **TFT display firmware**, based on AH067M V02-00. MAIN, DSP and C4FM were left unchanged. This publication contains technical documentation, screen captures and a photograph. Firmware binaries, updater tools and the research emulator are excluded.

## How much history fits on screen

The stock FT-991A shows **29 waterfall rows**. Hide the keys and keep the spectrum to see **74 rows** (2.55× the stock height). Full waterfall with the keys hidden reaches **103 rows** (3.55×).

| View | Bottom keys | Waterfall rows | Extra rows | Relative to stock |
|---|---|---:|---:|---:|
| Stock WATER FALL | Shown | 29 | — | 1.00× |
| WATER FALL | Shown | 39 | +10 | **1.34×** |
| WATER FALL | Hidden | 74 | +45 | **2.55×** |
| F.WATER FALL | Shown | 68 | +39 | **2.34×** |
| F.WATER FALL | Hidden | 103 | +74 | **3.55×** |

The comparison counts visible waterfall rows only. It excludes the spectrum trace. The measurement rate stays the same.

## Using Black Cat

The examples below are **320 × 240 screen captures from the emulator** running the release image with a simulated signal. The photograph at the top shows the physical radio.

### 1. Choose what appears above the waterfall

Open **MENU → 115 · SCP DISPLAY MODE**. Select **WATER FALL** using the normal menu controls. With row 115 selected, tap the **value on the right** to switch to **F.WATER FALL**. Tap the same value again to switch back. Return to the receiver screen to see the result.

| WATER FALL · spectrum and history | F.WATER FALL · history only |
|---|---|
| ![Selected row 115 showing WATER FALL on the right](screens/menu-combined.png) | ![The same row after tapping the value, now showing F.WATER FALL](screens/menu-full.png) |
| ![29 rows of spectrum and 39 waterfall rows above four keys](screens/combined-keys.png) | ![68 waterfall rows with the same four keys](screens/full-keys.png) |

**F.WATER FALL** is a local variation of WATER FALL. It does not appear as a third choice when turning the dial. The original **SPECTRUM** mode remains available.

### 2. Hide or restore the bottom keys

Tap anywhere **inside the waterfall**, including its edges. Tap the waterfall again to bring the four keys back. In the combined view, the spectrum trace above the waterfall stays outside the touch area.

| WATER FALL · keys hidden | F.WATER FALL · keys hidden |
|---|---|
| ![Spectrum retained above 74 rows of waterfall](screens/combined.png) | ![103 rows of waterfall extending to the bottom edge](screens/full.png) |
| 29 spectrum rows + **74 waterfall rows** | **103 waterfall rows** |

For repeated toggles, tap near the middle of the coloured band, away from the bottom edge. Once the keys reappear, tapping their position activates the corresponding key. The extra rows show more history at the existing acquisition rate. The experimental speed selector was removed because it did not produce more independent measurements.

### 3. Switch the main VFO font

Tap the **large frequency digits**. Tap again to restore the previous font. Both examples show 145.840 MHz with the same signal.

| FT-710 style · default | Original FT-991A |
|---|---|
| ![Angular main VFO digits](screens/combined-keys.png) | ![Original rounded digits after a tap](screens/classic.png) |

The font, full-waterfall choice and hidden keys are temporary. After a restart, the new font and keys return. If the radio supplies WATER FALL, the display starts in combined view.

### 4. Read the markers and check the version

| Split frequencies | Startup |
|---|---|
| ![Green RX on the left and red TX on the right](screens/split.png) | ![YAESU boot image with Black Cat v1.0 R4 by R3NB at top right](screens/boot.png) |
| Green **R** marks receive. Red **T** marks transmit. Both lines reach the bottom of the visible history. | The version and author appear in the upper-right corner of the YAESU splash and disappear with it. |

## Checks before the first writes

- **Before reinstalling factory firmware**, we checked the radio’s versions and the original Yaesu files, kept a factory package and saved accessible settings. We tested TFT update mode, the return to CAT and capture reliability.
- **Before the first modified image**, we reinstalled the factory version, confirmed startup, compared settings and checked the transferred data against the source file. We tested build reproducibility, the scope of the modifications, scrolling and palettes.
- **Before releasing Black Cat**, we tested mode transitions, touches at the waterfall edges, repeated taps, font switching and removal of the version label after startup.

The updater reported success for the final release. The transmitted data matched the selected image. Testing covered one radio. We did not independently read back flash memory or test recovery from damaged firmware.

## Technical documentation

| Document | What it covers |
|---|---|
| [Display reference](docs/interface.md) | Rendering, memory layout, history, fonts, touch handling and the startup image |
| [Research history](docs/research.md) | Independent reverse engineering, the test bench, MAIN and CAT, prototypes and discarded approaches |
| [Validation record](docs/validation.md) | Checks before the first writes, outcomes, regressions and recovery limits |

**Independent work.** R3NB carried out the reverse engineering and built the research emulator independently, without using implementations from other radio firmware or emulator repositories. The work drew on the original device images, local measurements, Ghidra and technical references from Yaesu and Renesas. The new digit shapes come from FT-710 display assets.
