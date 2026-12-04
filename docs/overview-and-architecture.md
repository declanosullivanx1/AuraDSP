# System Architecture & Signal Flow

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Problem Statement & Industry Gap

Browser-based digital audio workstations (DAWs) and web synthesizers often struggle with audio engine stability, architectural modularity, and deployment simplicity:
* **Audio Thread Instability**: Heavy UI frameworks trigger garbage collector (GC) runs on the main thread, leading to buffer underruns and audio dropouts when parameter updates are transferred.
* **Approximated Synthesized Noise**: Web implementations often simulate colored noise using static lookup tables or uncalibrated white noise filters, causing major volume jumps across frequency bands.
* **Safety Limiter Deficiencies**: Web Audio limiters often rely on standard `DynamicsCompressorNode` implementations, which allow inter-sample peaks to exceed $0.0\text{ dBFS}$ and introduce pre-echo artifacts.
* **Deployment Fragility**: Multi-megabyte bundlers and runtime asset graphs complicate air-gapped field deployments and edge hosting.

`AuraDSP` provides a deterministic, zero-dependency, single-file workstation using zero-allocation DSP algorithms, real-time WebAssembly integration, dynamic voice stealing, and an un-aliased worker visualizer.

## 2. Multi-Thread Topology

The application environment operates across three distinct browser runtime execution contexts:

```text
+--------------------------------------------------------------------------------------------------------+
|                                        BROWSER ENVIRONMENT (HTML5)                                     |
|                                                                                                        |
|  +-----------------------------------+             SharedArrayBuffer / Atomics                         |
|  |       MAIN UI THREAD (DOM)        | <================================================+              |
|  |  - DOM Tree & Layout Geometry     |                                                  |              |
|  |  - Dynamic CSS Token Engine       |        MessagePort Transferable Buffer           |              |
|  |  - Web MIDI Access & CC Mapping   | <------------------------------------------+     |              |
|  |  - IndexedDB Snapshot Timeline    |                                            |     |              |
|  |  - Voice Stealing Allocator       |             OffscreenCanvas                |     |              |
|  |  - WAI-ARIA State Announcer       | -------------------+                       |     |              |
|  +-----------------------------------+                    |                       |     |              |
|                   │                                       ▼                       |     |              |
|                   │                        +----------------------------+         |     |              |
|                   │ AudioWorklet Module    |  OFFSCREENCANVAS WORKER    |         |     |              |
|                   └──────────────────────> |  - Zero-Crossing Scope     |         |     |              |
|                                            |  - 48-Band RTA Peak-Hold   |         |     |              |
|                                            |  - Bark Waterfall Spec     |         |     |              |
|                                            |  - Stereophonic Goniometer |         |     |              |
|                                            |  - Analog Ballistic VU     |         |     |              |
|                                            +----------------------------+         |     |              |
|                                                                                   |     |              |
|                                            +--------------------------------------+     |              |
|                                            |  AUDIOWORKLET THREAD (Real-Time DSP) <─────┘              |
|                                            |  - 32-Track Voice Matrix Pool                             |
|                                            |  - Calibrated Fractional Brownian Motion ($1/f^\alpha$)   |
|                                            |  - WebAssembly Vector Mathematics ($clamp$, math kernels)  |
|                                            |  - Overlap-Add (OLA) STFT Thinning Engine                 |
|                                            |  - True Lookahead Circular Limiter ($\le 0.0\text{ dBFS}$)  |
|                                            +-----------------------------------------------------------+
+--------------------------------------------------------------------------------------------------------+
```

## 3. SharedArrayBuffer Ring Buffer Memory Layout

When cross-origin isolation is verified (`window.crossOriginIsolated === true`), the system allocates a contiguous byte slab for inter-thread state and telemetry exchange:

```text
====================================================================================================
SHARED MEMORY OCTET SLAB MAP (Total Size: 65,536 Bytes / 64 KiB Aligned)
====================================================================================================
[0x0000 - 0x003F] (64 Bytes)   : GLOBAL CONTROL REGISTERS
  ├── 0x0000: Lockless Atomic Sequencer Counter   (uint32, 4 bytes)
  ├── 0x0004: Engine Transport State Flags        (uint32, 4 bytes) [Bit 0: Run, Bit 1: MuteAll]
  ├── 0x0008: Master Sample Rate Reference        (uint32, 4 bytes) [e.g., 48000, 96000]
  ├── 0x000C: Active Voice Allocation Bitmask     (uint32, 4 bytes) [Bits 0-31: Active Flags]
  └── 0x0010 - 0x003F: Reserved Padding / Cache Alignment Boundary

[0x0040 - 0x007F] (64 Bytes)   : TELEMETRY & SYSTEM METRICS
  ├── 0x0040: Worklet Quantum Execution Time (ns) (uint32, 4 bytes)
  ├── 0x0044: Real-Time Buffer Underrun Counter   (uint32, 4 bytes)
  ├── 0x0048: Master Limiter Gain Reduction (dB)  (float32, 4 bytes)
  ├── 0x004C: EBU R128 Momentary Loudness (LUFS)  (float32, 4 bytes)
  └── 0x0050 - 0x007F: Telemetry Padding

[0x0080 - 0x107F] (4096 Bytes) : TRACK CONTROL BLOCKS (TCB) [32 Channels × 128 Bytes/Block]
  For Track Index $i \in [0, 31]$, Base Offset = $0x0080 + (i \times 128)$:
  ├── +0x00: Target Linear Gain Volume  (float32, 4 bytes)
  ├── +0x04: Stereo Pan Position        (float32, 4 bytes) [-1.0 = L, +1.0 = R]
  ├── +0x08: Noise Exponent Slope Alpha (float32, 4 bytes) [-2.0 to +2.0]
  ├── +0x0C: Biquad Cutoff Frequency Hz (float32, 4 bytes) [20.0 to 20000.0]
  ├── +0x10: Biquad Resonance Q Factor  (float32, 4 bytes) [0.1 to 20.0]
  ├── +0x14: LFO Waveform Selector Code (uint32, 4 bytes)  [0=Sin, 1=Tri, 2=Sqr, 3=Saw, 4=SH, 5=Bez]
  ├── +0x18: LFO Cycle Rate Frequency   (float32, 4 bytes) [0.01 to 20.0 Hz]
  ├── +0x1C: LFO Modulation Depth       (float32, 4 bytes) [0.0 to 1.0]
  ├── +0x20: LFO Target Routing Matrix  (uint32, 4 bytes)  [0=Gain, 1=Cutoff, 2=Pan]
  ├── +0x24: Bezier Control Point P1X   (float32, 4 bytes) [0.0 to 1.0]
  ├── +0x28: Bezier Control Point P1Y   (float32, 4 bytes) [0.0 to 1.0]
  ├── +0x2C: Bezier Control Point P2X   (float32, 4 bytes) [0.0 to 1.0]
  ├── +0x30: Bezier Control Point P2Y   (float32, 4 bytes) [0.0 to 1.0]
  ├── +0x34: Voice Priority Weight      (float32, 4 bytes) [0.1 to 10.0]
  ├── +0x38: Track Channel Status Bitmask (uint32, 4 bytes) [B0: Active, B1: Mute, B2: Solo, B3: Stolen]
  └── +0x3C - +0x7F: Insert FX Parameters & Reserved Padding

[0x1080 - 0x507F] (16,384 Bytes): TIME-DOMAIN STEREO RING BUFFER (SWMR Lockless Ring)
  ├── 0x1080: Ring Write Head Offset Index        (uint32, 4 bytes) [0 to 2047]
  ├── 0x1084 - 0x1087: Reserved
  ├── 0x1088 - 0x3087: Channel Left Sample Buffer (Float32Array[2048], 8,192 bytes)
  └── 0x3088 - 0x5087: Channel Right Sample Buffer(Float32Array[2048], 8,192 bytes)

[0x5080 - 0x907F] (16,384 Bytes): FREQUENCY-DOMAIN MAGNITUDE SPECTRUM RING BUFFER
  ├── 0x5080: Spectrum Write Sequence Counter    (uint32, 4 bytes)
  └── 0x5084 - 0x9083: Fast Fourier Magnitude Bins (Float32Array[1024], 4,096 bytes)
====================================================================================================
```

## 4. DSP Signal Path & Mathematical Foundations

```text
[Track Voice 01..32]
  │
  ├──> 1. Xorshift128+ Uniform PRNG -> [-1.0, +1.0] White Noise
  │
  ├──> 2. Continuous Spectral Synthesis Pipeline:
  │      ├── Kellet 7-Stage Pinking Filter Cascade (-3 dB/oct, a = +1.0)
  │      ├── Leaky Integrator Random Walk (-6 dB/oct, a = +2.0)
  │      ├── First-Order Discrete Differentiator (+3 dB/oct, a = -1.0)
  │      └── Second-Order Discrete Differentiator (+6 dB/oct, a = -2.0)
  │
  ├──> 3. Dynamic RMS Normalization Stage (Perceptual Loudness Calibration)
  │
  ├──> 4. Parametric Biquad Filter (Lowpass/Bandpass/Highpass)
  │
  ├──> 5. Voice Stealing 10ms Linear Crossfade Attenuator
  │
  └──> 6. Constant-Power Panning Law (Cos/Sin Law) -> Stereo Summing Node
                                                          │
                                                          ▼
                                            [Master Summing Bus L/R]
                                                          │
                                                          ▼
                                            [OLA STFT Psychoacoustic Thinning]
                                              - 1024-Point Hanning Window (75% Hop)
                                              - Bark Critical Band Energy Classifier
                                              - Adaptive Masking Suppression Floor
                                                          │
                                                          ▼
                                            [True Lookahead Brickwall Limiter]
                                              - Circular Audio Delay Line (D = 240)
                                              - Envelope Follower with Hold Buffer
                                              - Clamped Output <= 0.0 dBFS
                                                          │
                                                          ▼
                                            [AudioDestinationNode (DAC)]
```

### 4.1 Fractional Brownian Motion (fBm) Slope Formulation
The procedural acoustic core generates a continuous spectral power density:

$$S(f) \propto \frac{1}{f^\alpha}, \quad \alpha \in [-2.0, +2.0]$$

To ensure constant perceptual loudness across continuous $\alpha$ modulation without zipper noise, coefficients are exponentially smoothed per sample:

$$\alpha[n] = \alpha[n-1] + (1.0 - e^{-2\pi f_c / f_s}) \times (\alpha_{\text{target}} - \alpha[n-1]), \quad f_c = 40.0\text{ Hz}$$

The output blends calibrated generators with matching RMS levels:

$$y_{\text{fBm}}[n] = \begin{cases}
(-1.0 - \alpha) y_{\text{violet}}[n] + (\alpha + 2.0) y_{\text{blue}}[n], & \alpha \in [-2.0, -1.0) \\
(-\alpha) y_{\text{blue}}[n] + (\alpha + 1.0) y_{\text{white}}[n], & \alpha \in [-1.0, 0.0) \\
(1.0 - \alpha) y_{\text{white}}[n] + \alpha y_{\text{pink}}[n], & \alpha \in [0.0, +1.0) \\
(2.0 - \alpha) y_{\text{pink}}[n] + (\alpha - 1.0) y_{\text{brown}}[n], & \alpha \in [+1.0, +2.0]
\end{cases}$$

### 4.2 Overlap-Add (OLA) STFT Thinning Engine
Incoming stereo audio frames are buffered into overlapping blocks of $N = 1024$ samples with hop size $R = 256$ samples ($75\%$ overlap) multiplied by a Hanning window:

$$w[n] = 0.5 \left(1.0 - \cos\left(\frac{2\pi n}{N - 1}\right)\right), \quad n \in [0, N-1]$$

Fast Fourier Transform (FFT) complex spectra $X(k)$ are transformed into critical band energies using the Bark psychoacoustic scale:

$$z = 13.0 \arctan(0.00076 f) + 3.5 \arctan\left(\left(\frac{f}{7500.0}\right)^2\right)$$

Bands exceeding the dynamic psychoacoustic threshold are attenuated:

$$X_{\text{thinned}}(k) = X(k) \times 10^{-\frac{\text{Suppression}(z)}{20.0}}$$

The time-domain signal is reconstructed via Inverse Fast Fourier Transform (IFFT) and added to the output stream.

### 4.3 True Lookahead Brickwall Limiter Equations
The master output path routes through an envelope follower with a circular delay buffer of length $D = 240$ samples ($5.0\text{ ms}$ at $48\text{ kHz}$):

```text
Input x[n] ──┬──> [ Circular Audio Delay Buffer: D = 240 ] ──> x[n - D] ───────┐
             │                                                                 │
             └──> [ Peak Detector: p[n] = max(|xL|, |xR|) ]                    │
                                │                                              ▼
                                ▼                                       [ Multiplier ] ──> y[n] <= 0.0 dBFS
                  [ Target Gain: g[n] = min(1.0, 0.99 / p[n]) ]                ▲
                                │                                              │
                                ▼                                              │
                  [ Lookahead Minimum Envelope Buffer: D = 240 ]               │
                                │                                              │
                                ▼                                              │
                  [ Release Filter: tau = 100ms ] ─────────────────────────────┘
```

The peak detector determines target gain:

$$g_{\text{target}}[n] = \begin{cases}
\frac{0.99}{p[n]}, & p[n] > 0.99 \\
1.0, & p[n] \le 0.99
\end{cases}, \quad p[n] = \max(|x_L[n]|, |x_R[n]|)$$

Lookahead minimum tracking buffers incoming target gains:

$$g_{\text{window}}[n] = \min_{k=0}^{D-1} \left( g_{\text{target}}[n + k] \right)$$

Release smoothing avoids harsh recovery edges:

$$g_{\text{applied}}[n] = g_{\text{applied}}[n-1] + (1.0 - e^{-1.0 / (\tau_{\text{rel}} f_s)}) \times (g_{\text{window}}[n] - g_{\text{applied}}[n-1])$$

The final signal applies this attenuation to the delayed audio, keeping peaks below $0.0\text{ dBFS}$:

$$y_L[n] = x_L[n - D] \times g_{\text{applied}}[n], \quad y_R[n] = x_R[n - D] \times g_{\text{applied}}[n]$$

## 5. In-Development Constraints & Invariants

1. **Deterministic Voice Limit**: Fixed at 32 concurrent channels. Requesting a 33rd voice triggers the lowest-priority voice stealing routine, which applies a $10.0\text{ ms}$ linear ramp down before reassignment.
2. **Zero Hot-Path Allocation**: No calls to `new Float32Array()` or memory-allocating expressions are permitted within `process()`, visualizer loops, or high-frequency telemetry intervals.
3. **WASM Fallback Parity**: If WebAssembly fails to validate or instantiate, signal evaluation routes through mathematically equivalent JavaScript kernels with identical parameter normalization.
