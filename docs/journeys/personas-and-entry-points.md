# User Personas & Access Vectors

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Technical Operator Personas

### Persona A: The Acoustic Research Scientist (Dr. Aris Thorne)
* **Objective**: Generate precise fractional Brownian motion noise profiles to evaluate tinnitus masking curves and analyze acoustic sleep stimulation.
* **Key Requirements**: Mathematically exact $S(f) = 1/f^\alpha$ slope control, consistent RMS energy across slope sweeps, and artifact-free offline WAV exports.
* **Primary Interfaces**: Noise Slope Continuous Sliders, Master Overlap-Add STFT Thinning Engine, and the Offline WAV Mastering Normalizer.

### Persona B: The Live Electronic Sound Designer (Elena Rostova)
* **Objective**: Perform live improvised ambient and industrial sets using modular noise sources, physical MIDI controllers, and analog-style dynamic limiting.
* **Key Requirements**: Hardware Web MIDI integration with soft takeover, stable 60 FPS visual feedback, reliable voice-stealing under heavy loads, and quick touch-strip access.
* **Primary Interfaces**: 100mm Logarithmic Faders, 2D Vector Morphing Joystick, Touch Frequency Ribbon, and the Centralized MIDI Learn Inspector.

### Persona C: The Game Audio Technical Director (Marcus Vance)
* **Objective**: Rapidly design, balance, and export atmospheric background sound beds without maintaining heavy native DAW dependencies on remote travel laptops.
* **Key Requirements**: Zero-dependency single-file deployment, reliable performance across Chrome and Safari, and clean JSON preset import/export workflows.
* **Primary Interfaces**: Multi-Density Channel Strips, Modular Rack View Mode, and the Preset Difference (Diff) Inspector.

## 2. Access Vectors & Operational Contexts

```text
+----------------------------------------------------------------------------------------------------+
| CONTEXT 1: Connected Studio Rig                                                                    |
| Browser: Desktop Chrome / Edge (Cross-Origin Isolated: True)                                       |
| Hardware: Multi-channel USB DAC, Web MIDI hardware controller, dual-monitor display.               |
| Primary Surface: Full Studio Desktop (> 1400px), detached PiP Visualizer on second monitor.        |
+----------------------------------------------------------------------------------------------------+
| CONTEXT 2: Air-Gapped Field Laptop                                                                 |
| Browser: Desktop Firefox / Safari (Cross-Origin Isolated: Dependent on Local Server)               |
| Hardware: Integrated sound card, trackpad, standard keyboard shortcuts.                            |
| Primary Surface: Standard Horizontal Console Deck, Offline WAV Exporter.                           |
+----------------------------------------------------------------------------------------------------+
| CONTEXT 3: Touch Tablet / Mobile Field Setup                                                       |
| Browser: Mobile Safari / Mobile Chrome (Touch Interface)                                           |
| Hardware: Integrated mobile speakers / stereo headphones, multi-touch capacitive glass.            |
| Primary Surface: Mobile Bottom-Sheet Console Mode, Touch Frequency Harmonic Scrubber.              |
+----------------------------------------------------------------------------------------------------+
```
