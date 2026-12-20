# How Black Cat was developed

[Русский](research.ru.md) · [Black Cat](../README.md) · [Display](interface.md) · [Validation](validation.md)

## Starting with the original display

The first question was whether the waterfall could show more history while retaining readable main digits and leaving MAIN unchanged. We studied the factory TFT image, mapped its display resources and followed how the program receives radio state, draws an image and presents it on the panel.

Static analysis suggested which routines handled pictures, colour tables and communication. We checked those interpretations by executing the relevant display code and comparing the resulting frames. An early hypothesis about the waterfall was treated as provisional until it could be checked against the actual image.

## Independent test bench

We built an interpreter for the SH-2A instructions used along the studied display paths. The model covers the processor state, memory, selected peripheral functions, display transfers and serial messages needed for these experiments. Getting the original startup picture to render was the first useful check. Reaching the receive screen also required modelling parts of the startup environment and the exchanges normally supplied by the radio.

For repeatable comparisons we fed the panel synthetic signal rows and simulated radio messages. This made it possible to hold the signal constant while changing a font, colour or view. We could also compare consecutive frames and detect a failure that appeared only after new data arrived.

The model does not reproduce the entire MAIN processor, receiver, transmitter or audio path. Its timing and touch inputs are approximations. It cannot certify hardware performance or establish emergency recovery. The emulator remains a private research tool.

## What we learned from MAIN and CAT

The MAIN image available for static analysis differed from the version installed in the test radio. We used its menu tables to understand labels and likely behaviour, keeping those findings separate from observations on the unit.

MAIN supplies the standard choices for menu 115. Changing the text on the TFT alone would not create a persistent MAIN setting. Black Cat therefore offers a temporary variation of WATER FALL on the display itself. CAT keeps the original menu behaviour. Reading settings through CAT helped compare the radio before and after updates. It did not provide a complete backup.

## Decisions that shaped the release

| Experiment | Observation and decision |
|---|---|
| Palette and history | An early colour-only change helped isolate the waterfall path. The first enlarged waterfall ran on hardware, but the original grid remained visible. Background rendering had to change too. |
| Fonts and local switching | A later trial established that the display could switch the digits and waterfall view locally. The owner also confirmed palette switching. |
| Alternative layouts | We studied smaller secondary indicators, memory labels, a more compact meter and a perspective spectrum. The perspective view remained a prototype. The release preserves the large main readout and reclaims space from borders and keys. |
| Frame transfer | A different copy path reduced work in the model. The real transfer timing was unknown, so we did not claim a hardware speedup. |
| Borderless design | An early build failed when fresh data arrived in spectrum mode. We repaired the return path and added a test that delivers data after the transition. |
| Markers and touch | Hardware feedback revealed short RX/TX lines and a touch region that was hard to hit. We extended the lines, expanded the active region to the entire visible waterfall and tested both key states. |
| Current release | We restored the local font and view switches, removed the speed control and added the version signature to the startup graphic. |

## What remains open

We have not established the real measurement rate, the behaviour of every out-of-range marker combination or the available timing margin on other panels. The observed update progress does not establish a physical sector map or a protected bootloader. Updates on a working unit cannot settle how a damaged application would recover.
