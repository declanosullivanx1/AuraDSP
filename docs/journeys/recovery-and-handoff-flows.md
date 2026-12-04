# Recovery, Conflict & Handoff Flows

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Flow R1: Audio Device Disconnection & Driver Interruption

```text
[Audio Hardware Engine]       [AudioContext Driver]       [Main UI Thread]       [AudioWorklet DSP]
          │                            │                         │                       │
          ├── 1. USB DAC Unplugged ───>│                         │                       │
          │                            ├── 2. state -> 'suspended'                       │
          │                            │      (or 'interrupted') │                       │
          │                            │                         ├── 3. onstatechange    │
          │                            │                         ├── 4. Show Warning HUD │
          │                            │                         │      "Output Lost"    │
          ├── 5. DAC Reconnected ─────>│                         │                       │
          │                            ├── 6. state -> 'running' │                       │
          │                            │                         ├── 7. Restore UI State │
          │                            │                         ├── 8. Sync Memory Map ─>│
          │                            │                         │                       ├── 9. Clear Rings
```

1. **Trigger**: The physical audio interface is unplugged while the engine is actively running.
2. **Driver Event**: The underlying Web Audio context switches state: `audioCtx.state === 'suspended'`.
3. **Application Detection**: The `onstatechange` listener flags the interruption.
4. **UI Safe Mode**:
   * Displays a warning banner: `"Audio Output Interrupted. Check Interface Connection."`
   * Freezes visualizer animations to prevent canvas rendering errors while the audio device is unavailable.
5. **Re-connection**: The audio interface is re-attached, and the user clicks to re-engage the context.
6. **Engine Recovery**:
   * Calls `audioCtx.resume()` to re-open the audio output device.
   * Re-synchronizes channel block configurations and resets circular buffers to prevent playback clicks.

## Flow R2: Dynamic Voice Stealing Under Polyphony Saturation

1. **Pre-Condition**: All 32 channel strips are active. The user adds another noise voice via an external automation trigger.
2. **Priority Evaluation**: The voice allocator iterates across active voices to calculate priority scores:
   $$\text{Score}_i = (\text{Volume}_i \times \text{Weight}_i) \times (1.0 - \text{MuteStatus}_i)$$
3. **Voice Selection**: Identifies Channel Strip 28 as having the lowest priority score ($\text{Score} = 0.08$).
4. **Linear De-Click Attenuation**:
   * Sets the channel status flag: `track[27].isStolen = true`.
   * The AudioWorklet applies a 480-sample linear gain ramp down ($10.0\text{ ms}$ at $48\text{ kHz}$):
     $$y[n] = y[n] \times \max\left(0.0, 1.0 - \frac{n}{480}\right)$$
5. **Channel Reassignment**: Once the ramp reaches zero, the voice reassigns its synthesis parameters to the new sound profile without audible clicks.
6. **UI Notification**: Channel Strip 28 pulses briefly with a yellow warning border to indicate the voice reassignment.

## Flow R3: Preset JSON Parsing Conflict & State Rollback

```text
[Operator]                 [File System]            [Main UI Engine]         [IndexedDB Store]
    │                             │                        │                         │
    ├── 1. Drop Preset JSON ─────>│                        │                         │
    │                             ├── 2. Read File Text ──>│                         │
    │                             │                        ├── 3. JSON.parse()       │
    │                             │                        ├── 4. Schema Validation  │
    │                             │                        │      (FAILED: Bad Bins) │
    │                             │                        ├── 5. Abort Import       │
    │                             │                        ├── 6. Query Last Snapshot───>│
    │                             │                        │<── 7. Restore Pristine ─────┤
    │<── 8. Show Error Dialog ────┼────────────────────────┤                         │
```

1. **Trigger**: An operator drags and drops a corrupted or malformed `.json` preset patch into the application window.
2. **Schema Validation**: The parser validates structure, requiring matching array lengths for all 32 channel blocks.
3. **Error Trap**: The validator rejects the file due to an invalid filter cutoff definition: `cutoff: "NaN"`.
4. **State Rollback**: The import routine halts before applying settings to the AudioWorklet. It queries the local IndexedDB snapshot store and restores the last verified workspace state.
5. **Operator Alert**: Displays an error modal explaining the issue: `"Invalid Preset Structure. Active session preserved without changes."`
