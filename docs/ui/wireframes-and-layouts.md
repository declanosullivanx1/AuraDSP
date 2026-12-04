# Interface Wireframes & Spatial Geometry

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Studio Desktop Viewport Layout (> 1400px Breakpoint)

```text
+------------------------------------------------------------------------------------------------------------------------+
| [AuraDSP Pro]  DSP: 4.2%  [Theme: Dark v]  [Scale: 100% v]  [Density: Norm v]  [Rack] [PiP] [Matrix] [Morph] [MIDI] [> Audio] |
+--------------------------------------------+---+-----------------------------------------------------------------------+
| MASTER INSPECTOR DOCK (W: 420px)           | | | MULTI-TRACK CONSOLE DECK                                              |
|                                            | | | [Search Tracks...       ]  [+ Strip]  [Clear Mute]        ACTIVE: 8 / 32  |
| TELEMETRY SUITE                            | | +-----------------------------------------------------------------------+
| [Scope] [Bark] [RTA*] [Gonio] [VU]         | | | CH 01: PINK    | CH 02: DEEP    | CH 03: VIOLET  | CH 04: WHITE   | ...   |
| +----------------------------------------+ | | | [#00f0ff] [•]  | [#ffaa00] [•]  | [#ff0077] [•]  | [#ffffff] [•]  |       |
| | |                                      | | | |                |                |                |                |       |
| | |/|        /\      _/\_                | | | | [===] +6 dB    | [===] +6 dB    | [===] +6 dB    | [===] +6 dB    |       |
| |/ \|_/\_/\_/  \____/    \               | | | | [===] 0 dB     | [===] 0 dB     | [===] 0 dB     | [===] 0 dB     |       |
| +----------------------------------------+ | | | | [   ] -6 dB    | [===] -6 dB    | [   ] -6 dB    | [   ] -6 dB    |       |
|                                            | | | | [   ] -18 dB   | [   ] -18 dB   | [   ] -18 dB   | [   ] -18 dB   |       |
| VOICE MINI-MAP                             | | | |                |                |                |                |       |
| [■■■■■■■■□□□□□□□□□□□□□□□□□□□□□□□□]         | | | | Fader: -3.2dB  | Fader: -0.5dB  | Fader: -6.0dB  | Fader: -1.2dB  |       |
|                                            | | | | [--O--]        | [---O-]        | [----O-]       | [--O--]        |       |
| TRUE LOOKAHEAD LIMITER (0.0 dBFS CLAMP)    | | | |                |                |                |                |       |
| (Release: 100ms)    [Gain Reduction: 0.0dB]| | | | SLOPE (a): +1.0| SLOPE (a): +2.0| SLOPE (a): -2.0| SLOPE (a): 0.00|       |
| ( (O) )             [||||||              ] | | | | [ / ] Line     | [ \ ] Line     | [ / ] Line     | [ - ] Line     |       |
|                                            | | | | [<===O======>] | [<========O=>] | [<=O========>] | [<=O========>] |       |
| STFT THINNING ENGINE (-14.2 LUFS)          | | | |                |                |                |                |       |
| [Profile: Speech Clean (200-500Hz Cut)  v] | | | | Cutoff    Res  | Cutoff    Res  | Cutoff    Res  | Cutoff    Res  |       |
| (Thinning: 6.0dB)   (Master Vol: 0.85)     | | | | ( (O) )  ( (O) ) | ( (O) )  ( (O) ) | ( (O) )  ( (O) ) | ( (O) )  ( (O) ) |       |
| ( (O) )             ( (O) )                | | | | 16.0k     1.0Q | 450Hz     2.4Q | 18.5k    0.7Q | 12.0k    1.0Q |       |
|                                            | | | |                |                |                |                |       |
| SYSTEM DIAGNOSTICS                         | | | | BEZIER LFO     | BEZIER LFO     | BEZIER LFO     | BEZIER LFO     |       |
| WASM SIMD Kernel:  Confirmed Direct Link   | | | | [.~~~/] Canvas | [/~~~\] Canvas | [S&H ] Canvas  | [Sine] Canvas  |       |
| Telemetry Mode:    Un-Aliased Ring Stream  | | | |                |                |                |                |       |
| OLA STFT Window:   1024-Point Hanning      | | | | [MUTE]  [SOLO] | [MUTE]  [SOLO] | [MUTE]  [SOLO] | [MUTE]  [SOLO] |       |
+--------------------------------------------+-+-+-----------------------------------------------------------------------+
| ◄ REAL-TIME TOUCH FREQUENCY HARMONIC SCRUBBER (Drag horizontally to sweep biquad cutoffs on selected channels)        ►|
+------------------------------------------------------------------------------------------------------------------------+
| PARAM: CH 01 Cutoff: 16,000 Hz | Calibrated: -0.2 dBFS | MIDI IN: Clock Locked (120 BPM) | AUDIO: 48 kHz (Shared Memory)|
+------------------------------------------------------------------------------------------------------------------------+
```

## 2. Modular Rack Arrangement Mode Wireframe

```text
+------------------------------------------------------------------------------------------------------------------------+
| RACK MODE: 32-Channel Grid View                                                            [ Density: Compact | Rack ] |
+-------------------------------------+-------------------------------------+------------------------------------+-------+
| CH 01: PINK NOISE STEM              | CH 02: BROWNIAN OCEAN DOCK          | CH 03: VIOLET SIZZLE BED           | ...   |
| Vol: [===|    ] -4.2dB  Pan: [ C ]  | Vol: [=====|  ] -1.2dB  Pan: [ L ]  | Vol: [==|     ] -8.0dB  Pan: [ R ] |       |
| Slope a: +1.00  [Pinking Cascade]   | Slope a: +2.00  [Leaky Walk Walk]   | Slope a: -2.00  [Differentiator]   |       |
| Cutoff: 12.4kHz      Res: 1.2 Q     | Cutoff: 340Hz        Res: 3.2 Q     | Cutoff: 16.8kHz      Res: 0.7 Q    |       |
| LFO: 1.25 Hz [Sine] -> Cutoff (45%) | LFO: 0.10 Hz [Bezier]-> Volume (80%)| LFO: 8.00 Hz [S&H]  -> Pan (60%)   |       |
| [MUTE (OFF)]  [SOLO (OFF)]  [SEL]   | [MUTE (OFF)]  [SOLO (ON*)]  [SEL]   | [MUTE (OFF)]  [SOLO (OFF)]  [SEL]  |       |
+-------------------------------------+-------------------------------------+------------------------------------+-------+
```

## 3. Modal Dialog Wireframes

### 3.1 2D Vector Morphing Joystick (`MODAL-01`)
```text
+---------------------------------------------------+
| 2D VECTOR PRESET MORPHING JOYSTICK            [X] |
+---------------------------------------------------+
|  Preset A: Pink Ambient        Preset B: Deep Sleep|
|  [#00f0ff]                     [#ffaa00]           |
|  o---------------------------------------------o  |
|  |                                             |  |
|  |             (Joystick Puck)                 |  |
|  |                    (+)                      |  |
|  |               [Px:0.42, Py:0.35]            |  |
|  |                                             |  |
|  |                                             |  |
|  o---------------------------------------------o  |
|  [#00ff66]                     [#ff0077]           |
|  Preset C: Mud Thin Sub        Preset D: Violet Air|
|                                                   |
|  Bilinear Interpolation blends parameters across  |
|  all 32 active voices in real time.               |
+---------------------------------------------------+
```

### 3.2 Global Cross-Modulation Routing Matrix (`MODAL-02`)
```text
+-------------------------------------------------------------------------------------+
| GLOBAL CROSS-MODULATION MATRIX ROUTING                                          [X] |
+-----------------------+-----------------------+------------------+------------------+
| SOURCE LFO            | DESTINATION TARGET    | MOD DEPTH SLIDER | BIPOLAR VALUE    |
+-----------------------+-----------------------+------------------+------------------+
| Track 01 LFO (Sine)   | Track 02 Filter Cutoff| [====|====O====] | +0.45            |
| Track 02 LFO (Bezier) | Track 01 Master Volume| [==O======|====] | -0.65            |
| Track 03 LFO (S&H)    | Track 03 Stereo Pan   | [====|=======O=] | +0.80            |
| Track 04 LFO (Saw)    | Master STFT Floor     | [====|====O====] | +0.20            |
+-----------------------+-----------------------+------------------+------------------+
```
