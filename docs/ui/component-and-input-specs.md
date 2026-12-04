# Component & Input Specifications

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## 1. Primary Control Specifications

### 1.1 Knurled Rotary Potentiometer (`.knob-control`)
* **Geometry**: $38\text{px} \times 38\text{px}$ base dial with an active SVG progress ring and knurled metal cap.
* **Touch Target**: Expanded to $50\text{px} \times 50\text{px}$ via `.knob-control::after` (`pointer-events: auto`).
* **Interaction Physics**:
  * Linear vertical pointer capture (`setPointerCapture`).
  * Sensitivity: Standard delta multiplier $= 0.006$; `Shift` modifier (fine tuning) $= 0.001$.
  * Center Magnetic Detent: Automatically snaps to $0.5$ if $|V - 0.5| < 0.02$.
* **Keyboard Navigation**:
  * `ArrowUp` / `ArrowRight`: $+1\%$ step.
  * `ArrowDown` / `ArrowLeft`: $-1\%$ step.
  * `PageUp`: $+10\%$ coarse step.
  * `PageDown`: $-10\%$ coarse step.
  * `Home`: Snaps to minimum ($0.0$).
  * `End`: Snaps to maximum ($1.0$).
* **ARIA Mapping**:
  ```html
  <div class="knob-control" role="slider" tabindex="0"
       aria-label="Filter Cutoff Frequency"
       aria-valuemin="30" aria-valuemax="20000"
       aria-valuenow="16000" aria-valuetext="16.0 kHz">
  ```

### 1.2 100mm Logarithmic Physical Throw Fader (`.fader-rail`)
* **Geometry**: $12\text{px}$ width rail with a $28\text{px} \times 14\text{px}$ physical cap.
* **Transfer Curve**: Logarithmic volume response:
  $$V_{\text{linear}} = (\text{norm})^{2.0}, \quad \text{norm} \in [0.0, 1.0]$$
* **Decibel Scaling**: Mapped to decibel levels for user tooltips:
  $$\text{dB} = 20 \log_{10}(\max(10^{-4}, V_{\text{linear}}))$$
* **ARIA Mapping**: `role="slider"`, `aria-label="Track Volume Fader"`, `aria-valuemin="0"`, `aria-valuemax="100"`.

### 1.3 Dual 12-Segment True-Peak / RMS LED Meter (`.led-meter-ladder`)
* **Segment Allocation**: 12 discrete vertical segments:
  * Segments 0–6 (Green): Nominal range ($-60\text{ dBFS}$ to $-12\text{ dBFS}$).
  * Segments 7–9 (Amber): High headroom warning ($-12\text{ dBFS}$ to $-2\text{ dBFS}$).
  * Segments 10–11 (Red): Over-threshold / clip danger ($-2\text{ dBFS}$ to $0.0\text{ dBFS}$).
* **Ballistics**: Real-time RMS integration with an instantaneous attack and a $-1.5\text{ dB/second}$ peak-hold decay.

## 2. Direct Numeric Entry Parsing Specification

Double-clicking any parameter readout converts the text label into an inline input box. The entry is parsed using the following rules:

```typescript
function parseParamInput(input: string, paramType: string): number | null {
  const clean = input.trim().toLowerCase();

  if (paramType === 'cutoff') {
    // Matches expressions such as: "16000", "16k", "16khz", "440hz", "440"
    const match = clean.match(/^([0-9.]+)\s*(k|khz|hz)?$/);
    if (!match) return null;
    let hz = parseFloat(match[1]);
    if (match[2] === 'k' || match[2] === 'khz') hz *= 1000.0;
    hz = Math.max(30.0, Math.min(20000.0, hz));
    // Logarithmic normalization across the 30Hz - 20,000Hz range
    return Math.log(hz / 30.0) / Math.log(20000.0 / 30.0);
  }

  if (paramType === 'volume' || paramType === 'masterVolume') {
    // Matches expressions such as: "-3db", "-3", "0.75", "75%"
    if (clean.endsWith('db')) {
      const db = parseFloat(clean.replace('db', ''));
      if (isNaN(db)) return null;
      return Math.max(0.0, Math.min(1.0, Math.pow(10.0, db / 20.0)));
    }
    if (clean.endsWith('%')) {
      const pct = parseFloat(clean.replace('%', ''));
      if (isNaN(pct)) return null;
      return Math.max(0.0, Math.min(1.0, pct / 100.0));
    }
    const val = parseFloat(clean);
    return isNaN(val) ? null : Math.max(0.0, Math.min(1.0, val > 1.0 ? val / 100.0 : val));
  }

  if (paramType === 'alpha') {
    // Matches values in the range [-2.00, +2.00]
    const val = parseFloat(clean);
    return isNaN(val) ? null : Math.max(-2.0, Math.min(2.0, val));
  }

  return null;
}
```

## 3. Web MIDI Soft Takeover Implementation

To prevent parameter jumps when adjusting physical MIDI controllers whose current values differ from on-screen settings, the engine uses a soft takeover pickup threshold ($\Delta < 0.04$):

```text
Physical Controller Value:  0.20 -----------> 0.48 ──[ CROSSOVER: Delta < 0.04 ]──> 0.75
On-Screen Parameter Target: 0.52 (LOCKED) --------------------▲ (ENGAGED) ---------> 0.75 (TRACKING)
```

```typescript
interface MIDIMapping {
  trackIndex: number;
  paramName: string;
  currentValue: number;
  takenOver: boolean;
}

function handleContinuousController(ccNumber: number, rawValue: number, mapping: MIDIMapping): void {
  const incomingNormalized = rawValue / 127.0;

  if (!mapping.takenOver) {
    if (Math.abs(incomingNormalized - mapping.currentValue) <= 0.04) {
      mapping.takenOver = true;
      mapping.currentValue = incomingNormalized;
      dispatchParameterChange(mapping.trackIndex, mapping.paramName, incomingNormalized);
    }
    // Ignore input until the controller passes through the active value
    return;
  }

  // Track continuous updates once takeover is established
  mapping.currentValue = incomingNormalized;
  dispatchParameterChange(mapping.trackIndex, mapping.paramName, incomingNormalized);
}
```
