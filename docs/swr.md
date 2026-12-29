# Black Cat 2.1 exp SWR meter · SWR GR

[Русский](swr.ru.md) · [Project home](../README.md)

> **Sweeping transmits RF.** Check the load, C-U power setting and transmit permissions across the entire interval. Release PTT on any error.

## Running a sweep

Hold the main VFO frequency and tap **SWR GR**. The radio selects **CW-USB (C-U)** and locks the current waterfall span in FIX. You can leave your FM repeater settings alone. Exiting the graph returns the waterfall to FREE and leaves C-U selected.

1. Check the antenna or load, CW power and the full interval between the two edge frequencies. A sweep transmits RF. Only measure where you are authorised to transmit.
2. Choose **STEP**. Wait for **C-U** and **RDY**. Check both edge frequencies before pressing PTT.
3. Hold PTT to sweep. Release it to stop. After a completed sweep, release PTT before starting another.
4. Turn the VFO to read SWR at the cursor. Between measured points the display estimates SWR from adjacent readings. **MIN** shows the lowest measured value. Release PTT, wait for **RDY** and tap **MIN** to tune to that frequency. The plot stays visible. The radio ignores **MIN** during a sweep.
5. **CLEAR** cancels the sweep and clears its data while keeping STEP. **EXIT** returns to the waterfall.

The trace is green below 1.80, yellow from 1.80 through 2.50 and red above 2.50. A dashed red line at the top indicates an off-scale reading. The bottom row separates the minimum from the point counter.

## Reading the graph

The graph covers the waterfall span. Changing STEP changes the spacing between samples. For example, a 433.000 MHz centre and a ±25 kHz span give a scale from 432.975 to 433.025 MHz. The radio keeps the exact VFO centre. Tune to a round frequency first if you want round limits.

| STEP at ±25 kHz | Maximum points | At the centre |
|---|---:|---|
| 2.5 kHz | 21 | Measured |
| 5 kHz | 11 | Measured |
| 10 kHz | 6 | Estimated between adjacent samples |

Band limits can reduce the number of points. Missing sections stay blank. Values are never extrapolated.

**≈** identifies an estimate between neighbouring samples. If the readout is blank, check for samples on both sides of the cursor. Use the measured **MIN** to locate the best match.

![Moving the cursor along the trace](../media/SWR-GR-SEMI-VFO-full.gif)

*This earlier emulator animation illustrates cursor movement. Labels and spacing differ in the current build.*

**Experimental limitations.** I tested C-U on my radio with the previous build. Automatic mode selection in 2.1 exp has been tested in the emulator. If E15 or E53 appears, or CHK persists after CLEAR, release PTT and stop measuring. E53 means the radio could not confirm the power drop in time. CLEAR leaves that interlock in place.

## SWR GR status and controls

The following codes belong to the SWR meter. Viewing the waterfall alone does not start a transmit sweep.

| Status | Meaning |
|---|---|
| LNK | MAIN and TFT are synchronising. Release PTT and wait for RDY. |
| RDY | Press PTT to start a new sweep. |
| RUN | Sweep in progress. For example, 05-21 means point 5 of 21. |
| CHK | Checking power decay or waiting for readiness after CLEAR. If this persists, release PTT and stop testing. |
| RET | Returning to the original frequency and checking the result. |
| END | Sweep complete or stopped. Release PTT and check the frequency. |

**Release PTT on any error.** Record the code, point counter and numbers on the right before pressing CLEAR. Verify that transmission has stopped. If the RF output state is uncertain, stop testing. Once the cause has been resolved, CLEAR erases the plot and keeps STEP. Wait for RDY. Check the VFO frequency if the return was interrupted.

<details>
<summary>Error and stop codes</summary>

| Code | Meaning and response |
|---|---|
| E00 | No reason recorded. Capture the screen. |
| E01 | No valid starting point. Check centre, span and STEP. |
| E02–E03 | Start inhibited or synchronisation lost. Check the link, FIX and STEP. |
| E04 | Centre or span changed. Select the frequency window again. |
| E05–E08 | VFO bank, operating frequency or RX/TX profile mismatch. Check SPLIT and offsets. |
| E09–E11 | Point unavailable, invalid sweep state or PLL unlocked. Stop measuring. |
| E13–E14 | Timer stalled or a required condition was missing. |
| E15–E16 | Transmit preparation was not confirmed or the measurement lost synchronisation. Check C-U and the control source. |
| E17–E18 | TX dropped during measurement or an unexpected SEND request appeared during power decay. Check that TX is off. |
| E19–E20 | Action blocked, PTT released or competing request. E20 can follow a manual stop. |
| E32–E40 | MAIN interlock. Check radio inhibits, external control and active functions. |
| E41 | A MIN request conflicted with the sweep state. Release PTT and note the status and point number. Please report any recurrence in RDY. |
| E48–E58 | Stage timeout. E50 tuning, E51 preparation, E52 measurement, E53 power decay, E54 stop, E55 frequency return. |

**E53 05-18 003 002** means the radio did not confirm power decay in time. The last two numbers are raw forward-power ADC readings in converter counts. An early fault may omit the point counter. A reading of 255 can indicate missing data or saturation. These numbers alone cannot tell you whether RF is present at the connector.

</details>

## SWR GR safeguards

- **Before starting**, MAIN checks the display link, frequency limits from the radio’s band table, control inputs and competing requests. The band table cannot determine your local operating privileges.
- **At each point**, the controller checks VFO alignment, synthesiser lock and transmit conditions. It monitors TX state and measurement availability during sampling.
- **Between points**, the controller requests carrier removal and waits for power decay confirmation. Retuning is blocked if confirmation is missing. Individual stages have time limits. After E53, CHK can persist even after CLEAR.
- **Releasing PTT** requests a stop. The controller returns to the starting frequency when retuning conditions allow. CLEAR retains the interlocks and does not start transmission.

Trace colours are visual guides. A dashed red line alone does not stop the sweep. If **HI-SWR** appears, release PTT and check the antenna system before transmitting again. See the [Yaesu operating manual on SWR measurement](https://www.yaesu.com/Files/4CB893D7-1018-01AF-FA97E9E9AD48B50C/FT-991A_OM_ENG_EH067M205_2111A-KS-1.pdf#page=66).
