# AuraDSP

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Executive Summary

`AuraDSP` is a zero-dependency, single-file HTML5/ES6 web application operating as a high-performance procedural acoustic synthesizer, fractional Brownian motion noise generator, and real-time digital signal processing (DSP) mixing console. Designed to deploy to standard static web infrastructure (such as Cloudflare Pages) without external runtime dependencies, the platform addresses browser-based real-time audio bottlenecks through a decoupled multi-thread runtime architecture:

1. **Main UI Thread**: Implements a 60 FPS hardware-accelerated user interface featuring four specialized design palettes (Cyberpunk Dark, Minimal Light, OLED Black, and Vintage Neve Slate), 100mm logarithmic volume faders, dual-ballistic True-Peak/RMS ladders, and interactive Bezier envelope canvases.
2. **AudioWorklet DSP Thread**: Runs sample-accurate, zero-allocation synthesis kernels on the dedicated browser audio thread ($128\text{ samples/quantum} \approx 2.667\text{ ms}$ at $48\text{ kHz}$). Incorporates in-situ WebAssembly (WASM) mathematical kernels, calibrated Fractional Brownian Motion (fBm) noise modeling ($S(f) = 1/f^\alpha$), an Overlap-Add (OLA) Short-Time Fourier Transform (STFT) psychoacoustic thinning engine, and a guaranteed $0.0\text{ dBFS}$ true lookahead brickwall safety limiter.
3. **OffscreenCanvas Dedicated Worker**: Ingests high-throughput audio sample streams through an un-aliased circular ring buffer, plotting time-domain oscilloscopes with zero-crossing edge triggering, Bark critical band waterfall spectrograms, 48-band real-time analyzers (RTA), stereophonic goniometer vector scopes, and analog ballistic VU meters without consuming main-thread paint budget.

## Repository Layout (Hybrid Hub-and-Subfolder)

```text
AuraDSP/
├── README.md                                 # Root ledger, system summary, and navigation
└── docs/
    ├── index.md                              # Master documentation index and cross-reference table
    ├── overview-and-architecture.md          # Architecture, DSP signal paths, threading, and memory
    ├── benefits-and-tradeoffs.md             # Core benefits, technical limitations, and trade-off matrix
    ├── market-and-competitors.md             # Market positioning, competitor matrix, and defensibility
    ├── roadmap-and-milestones.md             # Release horizons, engineering milestones, and backlog
    ├── ui/
    │   ├── README.md                         # UI design system index and layout token specs
    │   ├── screen-inventory.md               # Catalog of screens, routes, modals, and ribbons
    │   ├── wireframes-and-layouts.md         # Multi-breakpoint ASCII layouts and panel geometry
    │   ├── component-and-input-specs.md      # Knobs, faders, meters, inputs, and a11y specifications
    │   └── multi-state-matrix.md             # Exhaustive state matrix across all UI surfaces
    ├── journeys/
    │   ├── README.md                         # User journey notation guide and index
    │   ├── personas-and-entry-points.md      # Personas, technical operator profiles, and entry points
    │   ├── core-user-flows.md                # Step-by-step nominal end-to-end user flows
    │   └── recovery-and-handoff-flows.md     # Cross-device handoffs, error recovery, and session repair
    └── scenarios/
        ├── README.md                         # Scenario catalog taxonomy and evaluation criteria
        ├── core-and-onboarding.md            # Daily synthesis and initial configuration scenarios
        ├── collaboration-and-scale.md        # Concurrency stress, MIDI clocking, and channel saturation
        ├── offline-and-degraded-modes.md     # Air-gap, fallback math, and thermal throttling scenarios
        └── edge-cases-and-failure-recovery.md# Audio dropouts, buffer clipping, and recovery runs
```

## Quick Start & Verification

To spin up the local development harness with strict Cross-Origin Isolation headers (mandatory for high-resolution timers and `SharedArrayBuffer` memory mapping):

```bash
# Verify local file presence
test -f index.html && test -f _headers

# Serve using Node.js local runtime enforcing COOP/COEP headers
npx serve --cors -p 8080 .
```

Verify cross-origin isolation status within the browser developer console:

```javascript
console.assert(window.crossOriginIsolated === true, "CRITICAL: Cross-Origin Isolation must be active.");
```
