# What we checked

[Русский](validation.ru.md) · [Black Cat](../README.md)

These checks describe the work on the author’s FT-991A. The findings apply to that unit. The project makes no claim of certification or guaranteed recovery.

## Before the first factory write

**Identity and scope.** We checked the versions shown by the radio and identified the updater, image and update mode specific to the TFT. We compared the factory files from separate Yaesu packages, kept an original set and checked that we were targeting the display only.

**Starting state.** We verified communication in normal receive mode and recorded the settings accessible through CAT. This gave us a baseline for comparison. A CAT snapshot covers only the parameters exposed by the radio.

**Update mode.** We examined the PC updater to distinguish the initial exchange, image transfer and completion. We checked the radio’s physical indication, observed the initial response in TFT mode and confirmed that normal CAT operation returned afterwards. At this stage the first full write was still ahead.

**Recording and analysis.** We exercised the capture parser with simulated transfers, including incomplete and inconsistent input. A sustained CAT recording let us compare the capture with independently recorded requests and responses. We also tested starting and stopping the recorder. Immediately before writing, we checked the selected file, interface, power and absence of competing control programs.

## Why the first write used factory firmware

Reinstalling the same factory version gave us a reference for a successful update on this unit. The updater reported success. After restarting, the owner confirmed that the interface worked and CAT responded. We compared the accessible menu settings with the baseline. They matched. A frequency differed from an earlier snapshot taken at another time, so we could not attribute that difference to the update.

We reconstructed the transmitted image from USB traffic and checked block order, continuity, checksums and acknowledgements. The reconstructed bytes matched the original image. We also recorded how the radio reported progress and completion. The progress display alone could not tell us which physical sectors were being changed.

## Before the first modified write

We reproduced the candidate image and compared it with the original. We checked that its length was unchanged and that differences stayed in the intended regions. We ran the display code with simulated input, exercised the waterfall palettes and checked the direction of scrolling, history movement and memory next to the buffers. The first hardware candidate kept the original timer.

The owner confirmed that the waterfall grew. A leftover spectrum grid was visible behind it. That observation led to a separate investigation of background drawing and palette selection.

## Checks added after early trials

| Area | Check and finding |
|---|---|
| Switching modes | An early prototype looked correct on entry to SPECTRUM but failed when the next input row arrived. We reproduced the fault, fixed the return path and added a fresh input row to the transition test. |
| Display layout | We compared frames with the lower keys shown and hidden. We checked frequency labels, background lines, meter borders, restoration of the keys and both RX/TX markers. |
| Touch | We exercised every coordinate inside the modelled waterfall regions, the boundaries outside them, repeated taps and holds with movement. We also tested scaled browser input and checked that a hidden key did not receive a waterfall tap. |
| Menu and fonts | We toggled the selected value of menu 115, checked the original spectrum mode and changed fonts in both directions. Restart tests covered the local defaults. |
| Update rate | We compared incoming rows with visible redraws. The faster timer did not establish a higher rate of independent measurements. The owner also saw no clear speed improvement. We removed the selector. |
| Startup | We compared the branded splash with the preceding build and checked that subsequent simulated receive frames matched the working baseline. |

## Hardware evidence and limits

The owner confirmed operation of the base R4 interface on the radio. For the final branded image the updater reported completion and the USB reconstruction matched the selected file. The [photograph](../README.md) shows reception on the physical unit. The startup transition shown in the guide was checked in the emulator.

USB capture establishes what crossed the interface. We did not independently read the flash chip, interrupt a write to test failure recovery or demonstrate a protected bootloader. The ability to reinstall factory firmware on a working radio does not guarantee recovery from an unusable display. The model also cannot establish physical touch calibration, long-term reliability or performance on every hardware revision.
