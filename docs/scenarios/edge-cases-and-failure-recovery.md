# Edge Cases & Failure Recovery Scenarios

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Scenario SCEN-EDGE-01: Extreme Transients & Signal Influx (+48 dBFS Spike)

* **Test Objective**: Verify that the master lookahead limiter prevents clipping and distortion when exposed to extreme input spikes.
* **Target Environment**: Audio engine operating under nominal playback conditions.
* **Execution Procedure**:
  1. Using browser developer tools, send an extreme gain boost command directly to the active audio processor:
     ```javascript
     window.auraApp.workletNode.port.postMessage({
       type: 'UPDATE_TRACK',
       index: 0,
       params: { volume: 25.0 } // Boosts channel volume to approximately +28 dBFS
     });
     ```
  2. Monitor signal levels on the master output bus and listen for digital clipping or distortion.
* **Expected Results**:
  * The lookahead peak detector flags the massive signal influx within its $5\text{ ms}$ circular buffer window.
  * The limiter applies immediate gain reduction, clamping output levels cleanly below $0.0\text{ dBFS}$.
  * The gain-reduction strip chart reflects the sudden attenuation, and the output signal remains free of digital distortion.

## Scenario SCEN-EDGE-02: Corrupted Patch JSON Ingestion & Memory Isolation

* **Test Objective**: Verify that loading invalid or malicious preset files does not crash the audio engine or corrupt running session state.
* **Target Environment**: Workstation actively playing an 8-channel mix session.
* **Execution Procedure**:
  1. Prepare a corrupted preset file (`exploit_patch.json`) containing malformed parameter values:
     ```json
     {
       "version": "2.0",
       "tracks": [
         { "cutoff": "INVALID_STRING", "volume": -999999, "alpha": 999.0 }
       ]
     }
     ```
  2. Click `📂 Import` and select the corrupted file.
* **Expected Results**:
  * The preset parser flags schema validation errors and aborts the import process.
  * An operator warning is displayed: `"Corrupted Preset File. Import aborted."`
  * Active channel parameters and running audio playback continue uninterrupted with zero state corruption.

## Scenario SCEN-EDGE-03: AudioWorklet Thread Recovery Following System Sleep

* **Test Objective**: Verify clean audio engine recovery when waking a computer from system sleep during active playback.
* **Target Environment**: Laptop running the active workstation with audio playing through headphones.
* **Execution Procedure**:
  1. Start audio playback across 8 channels.
  2. Close the laptop lid to put the operating system to sleep for 30 seconds.
  3. Open the lid, wake the machine, and unlock the user session.
* **Expected Results**:
  * The engine catches the system sleep event via `AudioContext.onstatechange`.
  * Circular buffers and delay lines flush stale audio frames to avoid loud playback bursts upon waking.
  * The audio context resumes nominal processing smoothly, restoring clear playback without needing a page refresh.
