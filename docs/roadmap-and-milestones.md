# Product Roadmap & Release Horizons

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Release Horizon Overview

```text
[ Horizon 0: Baseline Core ] ───────> [ Horizon 1: Real-Time Hardening ]
  - v0.1.0-alpha.1 (Current)            - v0.2.0-beta.1 (Target: Q1 2027)
  - Zero-dependency file structure      - In-worklet WASM instantiation
  - Basic 32-channel console            - True circular lookahead limiter
  - OffscreenCanvas telemetry worker     - Continuous telemetry streaming

                  │
                  ▼
[ Horizon 2: Spatial & Telemetry ] ──> [ Horizon 3: Production GA ]
  - v0.3.0-rc.1 (Target: Q2 2027)       - v1.0.0 (Target: Q3 2027)
  - OLA STFT Bark thinning              - Comprehensive WCAG AAA validation
  - 2D vector morphing joystick         - WebDAV remote storage synchronization
  - Web MIDI soft takeover              - Complete air-gapped test sign-off
```

## 2. Feature & Stability Milestone Matrix

| Milestone Index | Release Version | Target Window | Theme / Core Objective | Exit Criteria & Quality Gates |
| :--- | :--- | :--- | :--- | :--- |
| **M0** | `0.1.0-alpha.1` | Dec 2026 | Specification Baseline & Prototype Validation. | Architectural specification complete; baseline prototype functional on Chromium engines. |
| **M1** | `0.2.0-beta.1` | Feb 2027 | Core Audio Thread & Mathematical Hardening. | AudioWorklet imports and instantiates WASM kernels directly; lookahead limiter guarantees zero peaks above $0.0\text{ dBFS}$. |
| **M2** | `0.2.5-beta.2` | Apr 2027 | Telemetry Un-Aliasing & Worker Decoupling. | Visualizer ring buffer streams without sample skipping; zero-crossing edge triggering functions stably across sweeps. |
| **M3** | `0.3.0-rc.1` | Jun 2027 | Advanced Modulation & Hardware Interop. | Web MIDI API fully integrated with soft takeover; 2D vector morphing canvas smoothly blends active tracks. |
| **M4** | `0.3.5-rc.2` | Aug 2027 | Psychoacoustic STFT & Loudness Mastering. | Master Overlap-Add STFT engine cuts targeted Bark critical bands; offline WAV export matches EBU R128 specs. |
| **M5** | `1.0.0` | Oct 2027 | Production General Availability (GA). | Single-file asset passes all 67 test criteria; full cross-browser compatibility across Chrome, Firefox, and Safari. |

## 3. Backlog Categorization

### Committed Baseline Backlog (P0 Delivery)
* **WASM Worker Integration**: Direct instantiation of compiled WebAssembly modules inside `AudioWorkletGlobalScope`.
* **True Circular Lookahead Limiter**: $D=240$ audio delay line paired with forward minimum-gain envelope follower.
* **Continuous Audio Telemetry**: Full 128-sample block streaming to visualizer worker via shared memory ring buffer.
* **Web MIDI Learn Subsystem**: Complete controller binding table with persistent storage and soft pickup logic.
* **OLA STFT Mud Suppressor**: Real-time FFT analysis applying psychoacoustic suppression masks to mud bands ($200\text{ Hz} - 500\text{ Hz}$).

### Exploratory Engineering Backlog (Post-1.0 Evaluation)
* **WebGPU Fragment Shader Visualizer**: Upgrading 2D canvas visualizers to custom WebGPU fragment shaders for high-density 3D waterfall plots.
* **256-Bit WASM SIMD Pipelining**: Profiling 256-bit wide vector instructions within the AudioWorklet for higher channel counts.
* **WebTransport Remote Session Sync**: Low-latency binary session synchronization across multiple machines via WebTransport datagrams.
* **Algorithmic Biquad Synthesis Additions**: Adding state-variable and ladder filter models into the modular filter factory.
