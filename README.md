# Black Cat 2.1 exp · Yaesu FT-991A

**English** · [Русский](README.ru.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)　|　[Waterfall](#waterfall) · [Download and installation](#installation) · [Display reference](docs/interface.md) · [Research](docs/research.md) · [Validation](docs/validation.md)

**Black Cat** by R3NB brings up to **151 rows** of waterfall history to the Yaesu FT-991A. Use MULTI to bring out weak traces and read Morse on the radio with the experimental CW decoder.

**[SWR meter · operating guide, error codes and safeguards](docs/swr.md)**

> [!WARNING]
> **Install and use at your own risk.** Yaesu did not develop or endorse Black Cat. I took the same risk when I tested it on my FT-991A. Version 2.1 exp changes **both MAIN and TFT**. A failed update can disable the display or the radio. USB recovery is not guaranteed. Repair may require opening the radio.

[![▶ Watch the Black Cat 2.0 exp demo on YouTube](screens/exp-video-en.png)](https://www.youtube.com/watch?v=xSyH_vOo4ho)

**[▶ Watch the Black Cat 2.0 exp demo on YouTube](https://www.youtube.com/watch?v=xSyH_vOo4ho)**

## Installation

**[Download Black Cat 2.1 exp · MAIN + TFT + SHA-256 (ZIP)](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/releases/download/v2.1-exp/Black-Cat-2.1-exp.zip)**

I personally tested **Black Cat 2.1 exp with the 21-point SWR graph** on my FT-991A, along with every earlier build I received for testing. Install the matched pair even if your current display already says 2.1 exp. Earlier 18-point builds use a different protocol.

**FT-991A only.** Upgrading to 2.1 exp, including from 2.0 exp, requires both files from [the same package](firmware/2.1-exp/). Leave DSP and C4FM unchanged.

| Order | Black Cat file | Yaesu utility |
|---|---|---|
| 1. MAIN V02-07 | [AH067_V0207.SFL](firmware/2.1-exp/AH067_V0207.SFL) | YFSW024.exe |
| 2. TFT V02-00 | [Black-Cat-v2.1-exp-TFT-V0200.bin](firmware/2.1-exp/Black-Cat-v2.1-exp-TFT-V0200.bin) | TFW.exe |

1. Back up your settings and memories. Record the installed versions. The reset after the MAIN update clears memories. Get the [FT-991A driver, utilities and upgrade manual from Yaesu](https://www.yaesu.com/product-detail.aspx?CatName=HF+Transceivers%2FAmplifiers&Model=FT-991A). Keep a separate copy of the stock package.
2. Use **Download raw file** and verify both files against [SHA-256](firmware/2.1-exp/SHA256SUMS.txt). The stock and Black Cat SFL files have the same name. Keep them in separate folders. Seeing V02-07 on the radio alone does not identify a Black Cat MAIN image.
3. Use stable power, prevent PC sleep and close CAT applications. Select the **Enhanced COM Port**. Complete each procedure separately using the manual supplied with your utility. Yaesu describes its own images. Here you select the Black Cat files.
4. **MAIN.** Follow [pages 3–4 of the manual](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=3), including power preparation, TXW + SPLIT entry and the post-write reset. In YFSW024 check the port in Configure, select the SFL with Browse and check the path again before WRITE. Stop if the utility does not confirm success.
5. **TFT.** Once the MAIN procedure is complete, follow [pages 7–8](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_Firmware_Ver_Up_Manual_ENG_1612-B.pdf#page=7). Hold F (M-LIST) + BAND + MODE at power-up. Check for the red right-hand VFO-A bar and a blank display. In TFW select the port and use FileSelect to choose the BIN. Click Update once. Wait for confirmation and follow the shutdown instructions.
> During either write, keep power and USB connected, leave the utility open and do not press radio keys. At normal startup, **Black Cat 2.1 exp** and **by R3NB** appear in the upper-right corner of the YAESU splash screen. This confirms TFT startup. Check MULTI and FREE/FIX separately in receive mode.

To keep the stock MAIN, see [R5.3 and its installation guide](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/blob/d5fde1bd406dbbb923b41382e5b351229a392703/README.md). [R4 archive](firmware/Black-Cat-v1.0-R4-TFT-V0200.bin).

## Waterfall

1. Select **WATER FALL** in **MENU → 115 SCP DISPLAY MODE**. Tap the value on the right of row 115 for **F.WATER FALL**, which gives the waterfall the full height. Tap again to bring back the spectrum. Waterfall gestures are unavailable in standalone **SPECTRUM**.
2. Tap the waterfall or the spectrum above it. The first tap hides the bottom keys, the second also hides the S-meter and the third restores both.
3. Hold the same area for about 0.6 seconds. Select **WF REF** or **WF GRID** and turn **MULTI**. Hold the selected key to reset it. Tap **WF MODE** or **SPEED** to switch settings.
4. Hold the large frequency digits to switch directly to the VFO panel. Hold the waterfall to return to its panel. Hold the same area again to close its panel. A short tap outside the keys closes the panel without changing height. Leaving waterfall settings releases MULTI.

| Goal | Setting |
|---|---|
| Reduce a bright background after enabling the preamp | Leave **WF GRID** at 8 and lower **WF REF**. Range −20 to +20 in steps of 0.5. Reset to 0. These are display units. Receiver gain and AGC stay unchanged. |
| Bring out weak traces | Reduce **WF GRID** from 8 towards 1. Compare incoming rows. Reset to 8. |
| Stay within one frequency window | **FIX** holds the scale still while the cursor follows the VFO. Select **FREE** to tune past the edge. |
| Get new rows more frequently | Select **FAST**. Choose **NORMAL** to restore the usual update rate. |

Before powering off, close the panel and leave the radio in receive for a few seconds. REF, GRID, height and waterfall view persist. Select FIX and FAST again after startup.

| With spectrum | Waterfall only |
|---|---|
| ![WATER FALL](screens/combined-keys.png) | ![F.WATER FALL](screens/full-keys.png) |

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

## Frequency and markers

Hold the large VFO digits. **V FONT** switches between 710 and 991. **MARKER** cycles through **LINE** for frequency lines, **TOP** for labels only, **SCOPE** for passband shading on the spectrum and **FULL** to extend shading down the waterfall. FULL looks like TOP in SPECTRUM. Green RX takes priority over red TX. Width depends on modulation and available filter data.

[![SWR graph preview in the emulator as the VFO moves the cursor](media/SWR-GR-SEMI-VFO-full.gif)](docs/swr.md)

<a id="cw-dcd"></a>
## CW DCD · experimental Morse decoder

While receiving, hold the main VFO frequency and tap **CW DCD**. The radio selects **FREE**, a **±25 kHz** span and **CW-L** (reverse CW, shown as C-L). **These settings remain in effect after EXIT.** Check the mode before resuming operation.

![CW decoder with a simulated test signal](screens/exp-cw.png)

The green **SCP** trace shows signal level. The red dotted **THR** line is the threshold. Cyan **KEY** segments show the marks the detector picked up. Decoded text appears below the graph. **CLEAR** erases the text while the graph keeps moving. **EXIT** returns to the waterfall.

I received readable text at up to **40 WPM** from a test generator on the R7.9 prototype. On-air results depend on signal level, keying rhythm and interference. Noise can produce stray characters.

**Please help test the decoder on the air.** Reports on weak signals, fading and nearby stations are especially useful. [Open an issue](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/new) with speed, filter width, AGC, approximate signal level, expected text and actual output. A short clip showing SCP, THR and KEY helps. Please also tell me whether CLEAR and EXIT respond on the first tap.

## Fixes and known issues

| Report | Status in 2.1 exp |
|---|---|
| [#2](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/2) PTT cancelled FIX at the span boundaries | Fixed in MAIN. Regression tests cover FM at both span boundaries. |
| [#3](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/3) Passband shading was offset from the signal | Aligned with the stock marker. |
| [#4](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/4) CW errors at higher speeds | Still open. Examples are welcome. |
| [#5](https://github.com/3x1le/Yaesu-FT991a-Black-Cat-custom-firmware/issues/5) Marker style was lost on power-off | Save and restore implemented. Please check after a full power cycle. |
| VFO and waterfall panels interfered with each other | Fixed. Direct switching and release of MULTI verified in the emulator. |
| A spectrum trace remains after changing views | Known issue. The trace scrolls away with the history. |

Changing span or tuning via CAT can cancel FIX. Allow for the receive offset when CLAR is active. These statuses describe the local build. The GitHub issues remain open.

## Development philosophy

Since forks of Black Cat appeared, people have asked what this project is and what I value as its developer. I’ve owned and used my FT-991A for years. I have no ambition to build the world’s best firmware. I want to solve problems I run into on my radio and the ones you tell me about on yours.

When choosing what to work on next, I ask how often other FT-991A owners encounter the same problem. Being able to pick out a weak signal with the preamp on while keeping useful information on screen is a good example. That matters more to me than bells and whistles.

I treat Black Cat as a finished product. Every feature needs a clear place in the interface. If you already know the factory panel, the labels, colours, gestures and knob behaviour should feel familiar. That’s why I follow Yaesu’s conventions and keep visual distractions to a minimum.

## Future plans

I have two goals for the CW decoder.

- **Move CW decoding to the radio’s DSP** to work directly with the received signal and improve recognition of weak or fading signals.
- **Add manual control of decoding thresholds** so you can fine-tune the decoder when background noise or nearby stations cause false characters.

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
