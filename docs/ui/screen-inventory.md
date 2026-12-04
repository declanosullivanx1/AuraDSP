# Screen, Surface & Dialog Inventory

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Master Surface Hierarchy

```text
SCREEN-01: Global Viewport Frame
  │
  ├── SURFACE-01: Top Application Header Bar
  │     ├── Brand Badge & System Version
  │     ├── DSP Real-Time Thread Performance Badge
  │     └── Global Workspace Configuration Controls
  │
  ├── SURFACE-02: Workspace Splitter Grid
  │     │
  │     ├── PANEL-01: Left Master Inspector Dock (Resizable: 280px - 600px)
  │     │     ├── DOCK-SUB-01: Master Telemetry Visualizer Suite
  │     │     ├── DOCK-SUB-02: Mini-Map Voice Overview Scroller
  │     │     ├── DOCK-SUB-03: True Lookahead Brickwall Limiter Panel
  │     │     └── DOCK-SUB-04: Master STFT Psychoacoustic Thinning Panel
  │     │
  │     ├── SPLITTER-01: Vertical Resize Divider Bar
  │     │
  │     └── PANEL-02: Right Multi-Track Console Deck
  │           ├── DECK-SUB-01: Channel Deck Management Toolbar
  │           └── DECK-SUB-02: Horizontal Channel Strip Scroller (Channels 01..32)
  │
  ├── SURFACE-03: Touch Frequency Harmonic Scrubber Ribbon
  ├── SURFACE-04: Persistent Telemetry & Diagnostic Status Ribbon
  │
  └── MODAL-STACK: Floating Dialogs & Diagnostic Drawers
        ├── MODAL-01: 2D Vector Preset Morphing Joystick Modal
        ├── MODAL-02: Global Cross-Modulation Matrix Routing Modal
        ├── MODAL-03: MIDI Learn Mapping Table & Soft Takeover Modal
        └── MODAL-04: Factory Preset Catalog & Diff Inspector Modal
```

## 2. Detailed Surface Descriptions

| Surface Identifier | Surface Name | Presentation Modality | Primary Functional Scope |
| :--- | :--- | :--- | :--- |
| `SURFACE-01` | Header Bar | Top Fixed Horizontal Strip | Houses system branding, DSP load metrics, theme selections, zoom scaling, density toggles, layout switching, Picture-in-Picture trigger, offline WAV mastering, and audio context power button. |
| `PANEL-01` | Master Inspector Dock | Left Vertical Column (Resizable) | Displays high-density audio telemetry, the voice allocation mini-map, master limiter controls with rolling gain-reduction history, and STFT profile management. |
| `DOCK-SUB-01` | Telemetry Visualizer | Nested Canvas Container | Renders 5 selectable visualization modes: Time-Domain Scope, Bark Critical Bands, 48-Band RTA, Stereophonic Goniometer, and Analog Ballistic VU Meter. |
| `DOCK-SUB-02` | Mini-Map Overview | Nested Canvas Strip | Shows a real-time 32-channel voice overview with mute, solo, and voice-stealing status, supporting click-to-scroll navigation. |
| `PANEL-02` | Console Deck | Right Main Viewport Area | Renders up to 32 active channel strips in horizontal console or modular rack layouts, complete with faders, meters, and slope controls. |
| `SURFACE-03` | Touch Scrubber | Bottom Interactive Ribbon | Provides a touch- and drag-sensitive strip for scrubbing harmonic filter cutoffs ($40\text{ Hz}$ to $20\text{ kHz}$) across selected channels. |
| `SURFACE-04` | Status Ribbon | Bottom Fixed Status Line | Displays parameter telemetry, MIDI controller data, incoming sample rates, and system audio driver information. |
| `MODAL-01` | 2D Morph Joystick | Centered Overlay Dialog | Contains a $280\text{px} \times 280\text{px}$ canvas that bilinearly interpolates 32 track parameters across 4 vector sound presets. |
| `MODAL-02` | Mod Matrix Router | Centered Overlay Dialog | Provides an interactive matrix grid for routing LFO modulation sources to cross-channel targets with bipolar depth sliders. |
| `MODAL-03` | MIDI Learn Inspector | Centered Overlay Dialog | Displays active MIDI CC mappings, pickup thresholds, and assignment controls for external hardware control. |
| `MODAL-04` | Preset Catalog | Centered Overlay Dialog | Presents a library of factory acoustic presets, allowing users to preview and load sound profiles into the session. |
