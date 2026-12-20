# How the display works

[Русский](interface.ru.md) · [Black Cat](../README.md) · [Research](research.md) · [Validation](validation.md)

## What changes inside the radio

Black Cat modifies the TFT application. The MAIN processor continues to supply radio state and the standard menu values. The TFT receives measurement samples through its display input path, keeps a history and renders the screen. The project leaves MAIN, DSP and C4FM unchanged. The extra view and font choices live in display memory until shutdown.

## Making room for history

The screen has 320 columns and 240 rows. The original interface reserves some of that space for borders and for a fixed strip of keys. Black Cat draws the waterfall across the entire width. Hiding the four lower keys makes 35 additional rows available without moving the frequency readout or shrinking the meter scale.

Multipliers compare visible waterfall rows with the 29 rows on the stock display.

| Menu 115 | Keys shown | Keys hidden |
|---|---|---|
| WATER FALL | 29 rows of spectrum and 39 of waterfall (1.34×) | 29 rows of spectrum and 74 of waterfall (2.55×) |
| F.WATER FALL | 68 rows of waterfall (2.34×) | 103 rows of waterfall (3.55×) |
| SPECTRUM | Standard spectrum view | Waterfall gesture inactive |

The waterfall keeps a rolling history even when only part of it is visible. The display keeps recent rows together and uses a circular buffer for older rows. When a new line arrives, the renderer saves the row that would otherwise fall off the recent history. It then draws the newest portion that fits the current layout. A larger view can therefore show earlier activity immediately, provided enough samples have arrived.

The combined view draws the current spectrum in its own area above the history. Full waterfall reuses that area for older rows. Expanding the plotted data to fill the display repeats selected columns across the width. This keeps the frequency span unchanged. It adds no new frequency measurements.

## Colours, markers and the meter

**SPECTRUM COLOR** controls the live spectrum. **WATER FALL COLOR** controls the mapping from signal level to history colour. A full waterfall has no live spectrum trace on which to see a change in spectrum colour.

The green receive and red transmit markers follow their original horizontal positions. The display chooses marker graphics sized for the visible history so their dashed lines reach the bottom edge. When both frequencies coincide, the two marks overlap. Tests covered separated frequencies inside the display span. Cases with only one marker outside the span remain a limitation of the model.

Removing the meter border preserves the scale, labels and indicators. The spaced lines behind the main frequency retain the selected background colour while leaving black space between them.

## Native graphics and fonts

The TFT stores both raw and compressed graphics. Compressed rows contain runs of repeated colour and groups of individual pixels. The project repacked selected backgrounds to make room for additional graphics and history while preserving the original image length. Simply changing the height of a short graphic would let the renderer read past its available rows. The extended marker images therefore have their own row tables.

The main frequency uses separate artwork for the large and trailing digits. Both sets switch together when the operator taps the main readout. The FT-710-style set is selected at startup. The original set remains available. The smaller VFO and clarifier readouts use their own artwork. Shared digit resources remain a reason to check other screens after changing a font.

The release signature is part of the YAESU startup picture. It disappears when the radio replaces that image with the operating screen. There is no permanent text overlay.

## How a touch is routed

- The local view switch is active only on the selected **115 · SCP DISPLAY MODE** row when the underlying value is **WATER FALL**. The TFT changes its label and presentation. MAIN and CAT retain their normal choices.
- The display decides where a touch belongs at initial contact. A press that begins inside the waterfall toggles the keys once on release. Sliding in from another control does not turn that press into a waterfall gesture.
- When the keys are hidden, the history occupies their former space. A tap there restores the keys. A second tap at the same position now operates a key. The middle of the coloured band is useful for repeated toggles.
- The live trace in the combined view and the separate SPECTRUM screen stay outside the waterfall gesture. The original menu and frequency controls retain their normal routing outside the added touch areas.

## Why there is no speed button

A refresh can display a newer frame even if no new row has arrived. In the prototype, shortening the timer allowed more frequent redraws when samples were plentiful. With a sparse input stream the extra redraws showed the same history. The hardware trial did not reveal a clear speed improvement. Black Cat retains the factory timer. Its larger history covers more past activity without inventing samples.
