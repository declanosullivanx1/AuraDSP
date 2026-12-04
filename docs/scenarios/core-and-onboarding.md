# Core Operation & Onboarding Scenarios

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Scenario SCEN-CORE-01: First-Run Clean Initialization & DAC Engagement

* **Test Objective**: Verify clean system initialization, AudioContext unlocking, WASM module compilation, and telemetry worker binding on a fresh browser launch.
* **Target Environment**: Clean browser instance without cached localStorage settings.
* **Execution Procedure**:
  1. Open `index.html` via a secure localhost server (`http://localhost:8080`).
  2. Inspect the header bar to verify initial state: start button displays `▶ Start Engine`, and the telemetry badge reports `DSP: 0.0%`.
  3. Verify that the master visualizer displays a resting baseline and the 32-channel mini-map shows 8 active default channels.
  4. Click `▶ Start Engine`.
* **Expected Results**:
  * The browser prompts for user interaction approval if needed, unlocking the `AudioContext`.
  * The WASM binary compiles on the AudioWorklet thread, posting confirmation back to the UI.
  * The start button transitions to `● Engine Online` with a green indicator border.
  * Initial acoustic output plays smoothly without pops or clicks at approximately $-14\text{ LUFS}$.

## Scenario SCEN-CORE-02: Fractional Noise Modulation Across Color Anchors

* **Test Objective**: Verify continuous $\alpha$-slope morphing across all standard noise color anchors with balanced RMS loudness.
* **Target Environment**: Engine running nominal audio output on Channel Strip 01.
* **Execution Procedure**:
  1. Solo Channel Strip 01 by clicking its `SOLO` button.
  2. Move the color slider through each anchor point, pausing for 3 seconds at each stop:
     * Violet ($\alpha = -2.00$)
     * Blue ($\alpha = -1.00$)
     * White ($\alpha = 0.00$)
     * Pink ($\alpha = +1.00$)
     * Brown ($\alpha = +2.00$)
  3. Sweep the slider rapidly back and forth between extremes ($-2.0$ to $+2.0$) for 10 seconds.
* **Expected Results**:
  * The spectrum analyzer reflects the changing spectral tilt (from $+6\text{ dB/oct}$ down to $-6\text{ dB/oct}$).
  * Measured output levels remain stable across color transitions, varying by less than $\pm 1.0\text{ dB RMS}$.
  * Rapid slider sweeps adjust frequencies smoothly without zipper noise or clicks.

## Scenario SCEN-CORE-03: Channel Fader Navigation & Direct Numeric Entry

* **Test Objective**: Verify that 100mm faders scale logarithmically and accept unit-aware direct keyboard input.
* **Target Environment**: Active multi-track console with audio running.
* **Execution Procedure**:
  1. Drag the Channel Strip 01 volume fader down to roughly half its physical travel.
  2. Verify that the floating tooltip reads approximately $-6.0\text{ dBFS}$ ($\pm 0.5\text{ dB}$).
  3. Double-click the fader readout label to open the inline text input.
  4. Type `-12.5dB` and press `Enter`.
  5. Double-click the filter cutoff readout, type `1.5kHz`, and press `Enter`.
* **Expected Results**:
  * The volume fader smoothly moves to the $-12.5\text{ dBFS}$ position.
  * The biquad filter cutoff updates to $1500\text{ Hz}$, adjusting the knob pointer position accordingly.
  * Audio output updates immediately without clicks, distortion, or NaN parameter errors.
