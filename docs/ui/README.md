# UI Architecture & Design System

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Design System Tokens & Theming Engine

`AuraDSP` includes a CSS custom property token system supporting four themes. Theme selection updates interface tokens instantly without triggering layout recalculations or canvas rebuilds:

```css
/* Core Design Tokens */
:root {
  --font-mono: 'SF Mono', 'Fira Code', 'Roboto Mono', Menlo, monospace;
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --app-scale: 1.0;
  --strip-width: 200px;
  --trans-speed: 0.15s;
}

/* Theme 1: Cyberpunk Dark (Default Production Theme) */
[data-theme="dark"] {
  --bg-base: #06080d;
  --bg-surface: #0e121a;
  --bg-surface-elevated: #161c28;
  --bg-surface-sunken: #090c12;
  --border-subtle: #1c2434;
  --border-strong: #2c3850;
  --text-main: #edf2f9;
  --text-muted: #7b8ea6;
  --accent-cyan: #00f0ff;
  --accent-magenta: #ff0077;
  --accent-amber: #ffaa00;
  --meter-green: #00e676;
  --meter-red: #ff3366;
  --knob-cap: #182030;
  --fader-rail: #040609;
  --shadow-elevation: 0 8px 24px rgba(0, 0, 0, 0.6);
}

/* Theme 2: Minimal Daylight (High-Ambient Glare Resistance) */
[data-theme="light"] {
  --bg-base: #e4eaf2;
  --bg-surface: #ffffff;
  --bg-surface-elevated: #d6e0ee;
  --bg-surface-sunken: #cad5e5;
  --border-subtle: #aec0d6;
  --border-strong: #889ec1;
  --text-main: #0a101d;
  --text-muted: #495e7e;
  --accent-cyan: #00828f;
  --accent-magenta: #b80053;
  --accent-amber: #d97706;
  --meter-green: #059669;
  --meter-red: #dc2626;
  --knob-cap: #e1e7f0;
  --fader-rail: #cbd5e1;
  --shadow-elevation: 0 4px 16px rgba(10, 16, 29, 0.1);
}

/* Theme 3: OLED Black (True Black Studio Console) */
[data-theme="oled"] {
  --bg-base: #000000;
  --bg-surface: #050505;
  --bg-surface-elevated: #101010;
  --bg-surface-sunken: #000000;
  --border-subtle: #222222;
  --border-strong: #404040;
  --text-main: #ffffff;
  --text-muted: #888888;
  --accent-cyan: #00f0ff;
  --accent-magenta: #ff0055;
  --accent-amber: #ffbb00;
  --meter-green: #00ff66;
  --meter-red: #ff2222;
  --knob-cap: #161616;
  --fader-rail: #000000;
  --shadow-elevation: none;
}

/* Theme 4: Vintage Neve Console Warm Slate */
[data-theme="slate"] {
  --bg-base: #202328;
  --bg-surface: #2a2e35;
  --bg-surface-elevated: #353a43;
  --bg-surface-sunken: #181a1e;
  --border-subtle: #3e4450;
  --border-strong: #586070;
  --text-main: #f5eedc;
  --text-muted: #9aa2b0;
  --accent-cyan: #48cae4;
  --accent-magenta: #d62828;
  --accent-amber: #f77f00;
  --meter-green: #52b788;
  --meter-red: #e63946;
  --knob-cap: #3c414a;
  --fader-rail: #141618;
  --shadow-elevation: 0 6px 18px rgba(0, 0, 0, 0.4);
}
```

## 2. Accessibility & Typography Standards

* **Tabular Lining Figures**: Applied globally via `font-variant-numeric: tabular-nums` to ensure numerical frequency readouts, decibel badges, and gain reduction meters update without horizontal text jitter.
* **WCAG 2.2 AAA Dual Focus Outlines**: All interactive controls feature high-contrast dual-layer focus rings:
  ```css
  :focus-visible {
    outline: 2px solid var(--accent-cyan) !important;
    outline-offset: 2px !important;
    box-shadow: 0 0 0 4px #000000 !important;
  }
  ```
* **Expanded Touch-Target Padding**: Controls use CSS pseudo-elements to expand touch hit targets to a minimum of $44\text{px} \times 44\text{px}$ (compliant with Apple HIG and Android Material standards) while maintaining a dense visual layout.
