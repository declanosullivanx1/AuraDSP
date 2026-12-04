# Nominal End-to-End User Journeys

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Flow 1: Engine Initialization & AudioContext Unlock

```text
[Operator]                 [Main UI Thread]             [AudioWorklet DSP]            [Visualizer Worker]
    │                              │                             │                             │
    ├── 1. Click "Start Engine" ──>│                             │                             │
    │                              ├── 2. new AudioContext()     │                             │
    │                              ├── 3. audioWorklet.addModule()                             │
    │                              │      (Transfer WASM bytes)─>│                             │
    │                              │                             ├── 4. WebAssembly.instantiate│
    │                              │                             │      (Link SIMD clamp)      │
    │                              │<── 5. Post 'WASM_CONFIRMED'─┤                             │
    │                              ├── 6. transferControlToOffscreen()                        │
    │                              │      (Transfer Canvas)───────────────────────────────────>│
    │                              │                             │                             ├── 7. Init 60 FPS Loop
    │<── 8. Update UI: "Online" ───┤                             │                             │
```

1. **Trigger**: Operator clicks the `▶ Start Engine` button in the top navigation bar.
2. **Context Creation**: The main thread instantiates an `AudioContext` with an interactive latency hint ($48\text{ kHz}$).
3. **Module Injection**: Inlined AudioWorklet code is loaded via a dynamic Blob URL.
4. **WASM Compilation**: Raw WebAssembly bytecode is transferred to the audio thread and compiled directly in `AudioWorkletGlobalScope`.
5. **Confirmation**: The worklet confirms WASM linking, enabling SIMD vector operations.
6. **Canvas Hand-Off**: The master visualizer canvas transfers rendering control to the dedicated background worker via `transferControlToOffscreen()`.
7. **Telemetry Initialization**: The visualizer worker begins its 60 FPS render loop using the un-aliased circular audio ring buffer.
8. **UI State Update**: The start button transitions to its active running state: `● Engine Online`.

## Flow 2: Continuous fBm Noise Modulation & Alpha Sweeping

1. **Trigger**: Operator drags the continuous noise slope slider on Channel Strip 03 from $\alpha = 0.0$ (White) to $\alpha = +1.0$ (Pink).
2. **Main Thread Action**:
   * Evaluates slider pointer delta and updates the inline label: `alphaTxt_03 = "+1.00"`.
   * Redraws the local spectral line canvas, transitioning the slope from horizontal ($0\text{ dB/oct}$) to tilted ($-3\text{ dB/oct}$).
3. **Thread Transport**: Sends an update message through the communications channel:
   ```javascript
   workletNode.port.postMessage({
     type: 'UPDATE_TRACK',
     index: 2,
     params: { targetAlpha: 1.0 }
   });
   ```
4. **Worklet Processing**:
   * The audio processor applies per-sample exponential smoothing to the active alpha exponent ($\alpha_{\text{current}} \to \alpha_{\text{target}}$) with a $40\text{ Hz}$ smoothing filter.
   * Crossfades output between white noise and the Paul Kellet 7-stage pinking filter.
   * Adjusts the RMS normalization multiplier to prevent sudden volume jumps.
5. **Telemetry Feedback**: The visualizer worker receives the transformed audio frames and displays the updated $-3\text{ dB/oct}$ energy profile on the master spectrum analyzer.

## Flow 3: Interactive Bezier LFO Modulation & Cross-Channel Routing

1. **Trigger**: Operator drags control handle $P_1$ on the Channel Strip 01 Bezier canvas editor to coordinates $(0.35, 0.85)$.
2. **Main Thread Action**:
   * Captures pointer movements (`setPointerCapture`) and updates the Bezier curve view in real time.
   * Stores normalized control points in the channel block: `track.p1x = 0.35`, `track.p1y = 0.85`.
3. **Worklet Evaluation**:
   * The AudioWorklet recalculates the third-order Bezier polynomial for the active phase position:
     $$B(t) = 3(1-t)^2 t (0.85) + 3(1-t) t^2 (1.0) + t^3$$
   * Applies the resulting modulation value to the Channel Strip 02 biquad filter cutoff, scaling it smoothly across the configured frequency range.

## Flow 4: Master Brickwall Limiter Clamping & True-Peak Protection

1. **Trigger**: High polyphonic summing across all 32 active noise tracks pushes signal levels to $+14.0\text{ dBFS}$ on the master summing bus.
2. **AudioWorklet Processing**:
   * The summed signal enters the $D = 240$ sample circular audio delay buffer.
   * The sidechain detector tracks peak levels: $p[n] = \max(|x_L[n]|, |x_R[n]|) = 5.01\text{ FS}$.
   * The target gain follower calculates required attenuation:
     $$g_{\text{target}} = \frac{0.99}{5.01} \approx 0.1976 \quad (-14.08\text{ dB})$$
   * The lookahead hold buffer applies attenuation smoothly over the $5\text{ ms}$ window, preventing transient spikes from reaching the output unattenuated.
   * Clamps the final delayed output to a safe ceiling ($\le 0.0\text{ dBFS}$).
3. **Telemetry Streaming**: Real-time gain reduction measurements flow to the visualizer worker, driving the scrolling gain-reduction history graph.
