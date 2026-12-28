# Black Cat 2.0 exp · Yaesu FT-991A

**English** · [Русский](README.ru.md)　|　[Download and installation](#installation) · [Display reference](docs/interface.md) · [Research](docs/research.md) · [Validation](docs/validation.md)

**Black Cat 2.0 exp** is experimental firmware for the Yaesu FT-991A by R3NB. Tune across nearby signals while the waterfall stays in place, adjust the background with the MULTI knob and read CW on the radio.

[![▶ Watch the Black Cat 2.0 exp demo on YouTube](screens/exp-video-en.png)](https://www.youtube.com/watch?v=xSyH_vOo4ho)

**[▶ Watch the Black Cat 2.0 exp demo on YouTube](https://www.youtube.com/watch?v=xSyH_vOo4ho)**

> [!WARNING]
> **Install and use at your own risk.** Yaesu did not develop or endorse Black Cat. I took the same risk when I tested it on my FT-991A. Version 2.0 exp changes **both MAIN and TFT**. A failed update can disable the display or the radio. USB recovery is not guaranteed. Repair may require opening the radio.

## What’s new in 2.0 exp

| Hold the waterfall | Hold the main VFO frequency |
|---|---|
| ![WF REF, WF GRID, WF MODE and SPEED](screens/exp-free.png) | ![Font, markers and CW DCD](screens/exp-vfo.png) |
| Adjust the background, lock the span or speed up the waterfall. | Pick a font, change the markers or start the CW decoder. |

- **FREE and FIX** let you choose whether the cursor or the frequency scale stays put as you tune.
- **NORMAL and FAST** control the rate of new measurements. The waterfall now uses 64 colours.
- **MULTI** adjusts the selected WF REF or WF GRID setting. Display settings survive a power cycle.
- **Four RX and TX marker styles** include passband shading.
- **CW DCD** is an experimental Morse decoder with a live graph and text. [Help test it on the air](#cw-dcd).

**[Watch the R5.2 demo](https://www.youtube.com/watch?v=sX5F8vswQIk)** · English · 5:16

*English is my second language. Sorry if I stumble over a few words, and thanks for watching! 73, R3NB*

The video shows the earlier controls. The large frequency readout, fine lines behind the VFO and edge-to-edge waterfall carry over to 2.0 exp. The screenshots below use simulated signals.

## Installation

**FT-991A only. Do not install these files on the FT-991.** Moving from stock firmware or Black Cat 1.x requires both files in the [2.0 exp package](firmware/2.0-exp/). Leave DSP and C4FM unchanged.

| Order | Black Cat file | Yaesu utility |
|---|---|---|
| 1. MAIN V02-07 | [AH067_V0207.SFL](firmware/2.0-exp/AH067_V0207.SFL) | YFSW024.exe |
| 2. TFT V02-00 | [Black-Cat-v2.0-exp-TFT-V0200.bin](firmware/2.0-exp/Black-Cat-v2.0-exp-TFT-V0200.bin) | TFW.exe |

1. Back up your settings and memories. Record the installed versions. The reset after the MAIN update clears memories. Get the [FT-991A driver, utilities and upgrade manual from Yaesu](https://www.yaesu.com/product-detail.aspx?CatName=HF+Transceivers%2FAmplifiers&Model=FT-991A). Keep a separate copy of the stock package.
2. Use **Download raw file** and verify both files against [SHA-256](firmware/2.0-exp/SHA256SUMS.txt). The stock and Black Cat SFL files have the same name. Keep them in separate folders. Seeing V02-07 on the radio alone does not identify a Black Cat MAIN image.
3. Use stable power, prevent PC sleep and close CAT applications. Select the **Enhanced COM Port**. Complete each procedure separately using the manual supplied with your utility. Yaesu describes its own images. Here you select the Black Cat files.
4. **MAIN.** Follow [pages 3–4 of the manual](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=3), including power preparation, TXW + SPLIT entry and the post-write reset. In YFSW024 check the port in Configure, select the SFL with Browse and check the path again before WRITE. Stop if the utility does not confirm success.
5. **TFT.** Once the MAIN procedure is complete, follow [pages 7–8](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=7). Hold F (M-LIST) + BAND + MODE at power-up. Check for the red right-hand VFO-A bar and a blank display. In TFW select the port and use FileSelect to choose the BIN. Click Update once. Wait for confirmation and follow the shutdown instructions.
> During either write, keep power and USB connected, leave the utility open and do not press radio keys. At normal startup, **Black Cat 2.0 exp** and **by R3NB** appear in the upper-right corner of the YAESU splash screen. This confirms TFT startup. Check MULTI and FREE/FIX separately in receive mode.

To keep the stock MAIN, see [R5.3 and its installation guide](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/blob/d5fde1bd406dbbb923b41382e5b351229a392703/README.md). [R4 archive](firmware/Black-Cat-v1.0-R4-TFT-V0200.bin).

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

The comparison counts visible waterfall rows only. It excludes the spectrum trace. The speed setting is independent of the height.

## Using Black Cat

Menu 115 and height examples come from R4 and R5.3. The new control panels below show 2.0 exp.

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

### 3. Adjust the waterfall

Hold the waterfall or the spectrum above it for about **0.6 seconds**. Tap WF REF or WF GRID and turn **MULTI**. The selected key stays pressed. Hold the waterfall again to close the panel and return MULTI to its normal function.

| FREE · NORMAL | FIX · FAST |
|---|---|
| ![Free tuning](screens/exp-free.png) | ![Fixed scale and fast sweep](screens/exp-fix.png) |

- **WF REF** shifts the display level from −20.0 to +20.0 in steps of 0.5 relative units. Hold to reset to 0.0. If turning on the preamp floods the waterfall with colour, leave WF GRID at 8 and reduce WF REF until faint traces stand out. Receiver gain and AGC stay unchanged. This control cannot correct front-end overload.
- **WF GRID** controls colour saturation. Reducing the setting from 8 towards 1 brightens weak signals. Hold to reset to 8. New colours apply to incoming rows.
- **WF MODE** switches between FREE and FIX. In FREE the cursor stays centred and the scale moves. In FIX the scale stays put and the cursor follows the tuned frequency. The main tuning dial stops at the edges of the span. Switch back to FREE to tune beyond the window.
- **SPEED** toggles NORMAL and FAST. FAST acquires new waterfall data more frequently. The visible improvement depends on sweep conditions. The menu offers two speeds.

### 4. Set the VFO font and markers

Hold the main frequency digits to open or close the panel. **V FONT** switches between 710 and 991. A short tap on the digits no longer changes the font.

| VFO panel | Split RX and TX |
|---|---|
| ![710 digits and FULL markers](screens/exp-vfo.png) | ![Green receive and red transmit markers](screens/exp-markers.png) |

Tap **MARKER** to cycle through four styles. **LINE** shows frequency lines. **TOP** keeps the labels at the top. **SCOPE** shades the passband on the spectrum. **FULL** extends the shading down the waterfall. In standalone SPECTRUM mode, FULL looks like TOP. Green RX takes priority where it overlaps red TX. Width depends on the mode and available filter settings. USB and LSB shading starts at the tuned frequency and extends towards the selected sideband.

**Saving settings.** Close the menu and leave the receiver screen open for a few seconds. Black Cat remembers WF REF, WF GRID, height, WATER FALL or F.WATER FALL and the VFO font across power cycles. If storage is unavailable, check your settings on startup. FIX and FAST are outside this saved set.

<a id="cw-dcd"></a>
### 5. CW DCD · experimental Morse decoder

While receiving, hold the main VFO frequency and tap **CW DCD**. The radio selects **FREE**, a **±25 kHz** span and **CW-L** (reverse CW, shown as C-L). **These settings remain in effect after EXIT.** Check the mode before resuming operation.

![CW decoder with a simulated test signal](screens/exp-cw.png)

The green **SCP** trace shows signal level. The red dotted **THR** line is the threshold. Cyan **KEY** segments show the marks the detector picked up. Decoded text appears below the graph. **CLEAR** erases the text while the graph keeps moving. **EXIT** returns to the waterfall.

I received readable text at up to **40 WPM** from a test generator on the R7.9 prototype. On-air results depend on signal level, keying rhythm and interference. Noise can produce stray characters.

**Please help test the decoder on the air.** Reports on weak signals, fading and nearby stations are especially useful. [Open an issue](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/new) with speed, filter width, AGC, approximate signal level, expected text and actual output. A short clip showing SCP, THR and KEY helps. Please also tell me whether CLEAR and EXIT respond on the first tap.

## Known issues in 2.0 exp

I observed these four issues while testing my FT-991A on the air. **Keeping FIX active across PTT is my first priority.**

| Feature | What happens | GitHub |
|---|---|---|
| FIX | Pressing PTT can switch the waterfall from FIX to FREE. | [#2](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/2) |
| Passband markers | The shaded passband can appear offset from the signal in the new marker styles. | [#3](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/3) |
| CW decoder | At higher sending speeds, the decoder can misread characters. | [#4](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/4) |
| Marker settings | The radio forgets the selected marker style after a power cycle. | [#5](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/5) |

### Other limitations

- Switching waterfall views may leave a temporary copy of the spectrum trace. It scrolls off with the history.
- Changing the span or tuning via CAT can also cancel FIX. With CLAR active, check whether the receive frequency matches the VFO.
- Hardware testing of the prototypes covered one FT-991A. Emulator checks on this build covered both speeds, FIX, MULTI, marker styles, saved settings, return to receive, decoding and short taps. More reports from other radios are welcome.

## Development philosophy

Since forks of Black Cat appeared, people have asked what this project is and what I value as its developer. I’ve owned and used my FT-991A for years. I have no ambition to build the world’s best firmware. I want to solve problems I run into on my radio and the ones you tell me about on yours.

When choosing what to work on next, I ask how often other FT-991A owners encounter the same problem. Being able to pick out a weak signal with the preamp on while keeping useful information on screen is a good example. That matters more to me than bells and whistles.

I treat Black Cat as a finished product. Every feature needs a clear place in the interface. If you already know the factory panel, the labels, colours, gestures and knob behaviour should feel familiar. That’s why I follow Yaesu’s conventions and keep visual distractions to a minimum.

## Further development

I’m about **80%** happy with Black Cat. I’ll keep working until I’m fully satisfied or I reach the limits of the hardware. **I plan to make 3.0 the final version for the FT-991A.** After that I’ll move on to another transceiver, a portable radio.

## Licence and reuse

The [Black Cat terms](LICENSE.md) cover R3NB’s original work. If you distribute a project that reuses **more than 70%** of the original Black Cat implementation **or the complete implementation of any one feature**, identify your project as a derivative in its README or release documentation and link to this repository.

> This project is derived from [Black Cat for the Yaesu FT-991A](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware) by R3NB.

An independent implementation of a similar idea does not require this credit. These terms grant no rights to Yaesu firmware, graphics or trademarks.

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

**Project origins.** R3NB carried out the reverse engineering and built the research emulator independently, without using implementations from other radio firmware or emulator repositories. The work drew on the original device images, local measurements, Ghidra and technical references from Yaesu and Renesas. The new digit shapes come from FT-710 display assets.

## Support Black Cat

I develop and test Black Cat on my own FT-991A. If the project has made your radio more enjoyable to use, you can leave a tip to help fund test equipment and further research into the display and waterfall.

**Black Cat is free to download and use.** Tips are entirely optional. Sharing your experience with the firmware helps, too.

**[Support Black Cat on Hipolink](https://hipolink.net/r3nb/tips)**

73, R3NB
