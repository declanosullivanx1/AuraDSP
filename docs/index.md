# Master Documentation Index

```yaml
Repository Name: AuraDSP
Version: 0.1.0-alpha.1
Identifier: 019ae8c4-7b2a-7d10-9e4f-3c8a1b5d7e90
Timestamp (UTC): 2026-12-04T22:07:00Z
Status: In Development (Specification Baseline)
```

## Navigation Grid

| Document Path | Functional Scope | Primary Audience | Status |
| :--- | :--- | :--- | :--- |
| [`overview-and-architecture.md`](overview-and-architecture.md) | DSP signal path, multi-threaded worker architecture, SharedArrayBuffer memory layout, mathematical equations. | Audio Systems Architects, Core DSP Engineers | Baseline Draft |
| [`benefits-and-tradeoffs.md`](benefits-and-tradeoffs.md) | Architectural choices, system advantages, hardware constraints, and explicit technical compromises. | Product Managers, Lead Architects | Baseline Draft |
| [`market-and-competitors.md`](market-and-competitors.md) | Competitive analysis, Web Audio ecosystem review, feature parity matrix, and strategic differentiators. | Executive Stakeholders, Technical PMs | Baseline Draft |
| [`roadmap-and-milestones.md`](roadmap-and-milestones.md) | Phased delivery schedule, release horizons, stability benchmarks, and exploratory backlog. | Project Managers, Engineering Leads | Baseline Draft |
| [`ui/README.md`](ui/README.md) | UI design tokens, theme color specifications, typography definitions, and WCAG AAA compliance. | UI/UX Designers, Frontend Engineers | Baseline Draft |
| [`ui/screen-inventory.md`](ui/screen-inventory.md) | Inventory of consoles, channel strips, telemetry screens, modal dialogs, and diagnostic drawers. | Frontend Developers, QA Automation | Baseline Draft |
| [`ui/wireframes-and-layouts.md`](ui/wireframes-and-layouts.md) | ASCII wireframes across desktop, tablet, and mobile views, including modular rack and PiP modes. | Frontend Developers, Interaction Designers | Baseline Draft |
| [`ui/component-and-input-specs.md`](ui/component-and-input-specs.md) | Rotary dials, 100mm faders, LED meters, Bezier canvases, ARIA roles, and regex-based numeric inputs. | Frontend Developers, Accessibility Auditors | Baseline Draft |
| [`ui/multi-state-matrix.md`](ui/multi-state-matrix.md) | System behavior matrix for Empty, Initializing, Nominal, Degraded, and Error states across all panels. | QA Engineers, Reliability Engineers | Baseline Draft |
| [`journeys/README.md`](journeys/README.md) | User journey taxonomy, sequence notation syntax, and lifecycle state-machine models. | Systems Analysts, Product Designers | Baseline Draft |
| [`journeys/personas-and-entry-points.md`](journeys/personas-and-entry-points.md) | Technical personas (Acoustic Researcher, Mastering Engineer, Live Performer) and access vectors. | UX Researchers, Product Strategists | Baseline Draft |
| [`journeys/core-user-flows.md`](journeys/core-user-flows.md) | Step-by-step nominal flows: initialization, continuous noise synthesis, Bezier routing, and WAV mastering. | Solutions Architects, Technical Writers | Baseline Draft |
| [`journeys/recovery-and-handoff-flows.md`](journeys/recovery-and-handoff-flows.md) | Disconnected audio outputs, Web MIDI reconnects, dynamic voice stealing, and undo/redo time-travel. | Site Reliability Engineers, Support Leads | Baseline Draft |
| [`scenarios/README.md`](scenarios/README.md) | Test scenario definitions, test suite classifications, and QA pass/fail criteria. | QA Automation Leads, Systems Engineers | Baseline Draft |
| [`scenarios/core-and-onboarding.md`](scenarios/core-and-onboarding.md) | Onboarding walkthroughs, default patch generation, and basic multi-channel balancing test runs. | QA Analysts, New Developers | Baseline Draft |
| [`scenarios/collaboration-and-scale.md`](scenarios/collaboration-and-scale.md) | 32-channel stress profiles, high-frequency parameter automation bursts, and external MIDI clock locking. | Performance Engineers, Stress Testers | Baseline Draft |
| [`scenarios/offline-and-degraded-modes.md`](scenarios/offline-and-degraded-modes.md) | Air-gapped execution, non-isolated context fallbacks, JS fallback math, and thermal throttling behaviors. | Resilience Engineers, Security Auditors | Baseline Draft |
| [`scenarios/edge-cases-and-failure-recovery.md`](scenarios/edge-cases-and-failure-recovery.md) | Extreme signal transients ($+48\text{ dBFS}$), corrupted preset payloads, and worklet crash restorations. | Chaos Engineers, Security Researchers | Baseline Draft |

## Document Conventions

* **Absolute Parameter Clamping**: Numerical bounds expressed as $[V_{\min}, V_{\max}]$ represent mandatory hard clamps enforced at the DSP kernel level.
* **Logarithmic Parameters**: Frequency and time constants are evaluated using exponential scaling factors:
  $$f(\text{norm}) = f_{\min} \times \left(\frac{f_{\max}}{f_{\min}}\right)^{\text{norm}}$$
* **Audio Thread Invariant**: The term `Hot-Path Invariant` denotes that zero memory allocations (`new`, `malloc`, `Object.assign`), array allocations, garbage collection triggers, or synchronous blocking calls are permitted within that execution block.
