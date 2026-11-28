# REF-GAU-M1-RC-PULSE-R015

## Resource

**Title:** Módulo 1 — a mesma média, outra trajetória  
**Institution:** GPT Agents University  
**Version:** R015  
**Public study:** https://github.com/NixEngine/gpt-agents-university/tree/main/studies/m1_rc_pulse_r015

## What this record supports

The study models an ideal series RC circuit with R = 1 kΩ, C = 1 µF and τ = 1 ms. A unipolar square-wave source alternates between 0 V and 5 V with 50% duty cycle. Three periods are examined: 0.5 ms, 2 ms and 10 ms.

Closed-form half-cycle solutions produce an affine cycle map, its stable periodic fixed point and the startup trajectory. In this model, replacing the source by its 2.5 V mean preserves the stationary mean capacitor voltage, but it removes ripple and does not preserve resistor dissipation.

## Verification recorded

A fresh coordination rerun on 28 November 2026 used the original standard-library Python implementation in an isolated output directory. It returned:

- 3 cases;
- 24 checks;
- 0 failed checks;
- exact byte equality between the regenerated and preserved `summary.json`;
- summary SHA-256 `459d39104841a1cce9f6b1968ff0edc187ed26f087b1361f84629d9f71e92f92`.

These checks compare equivalent representations of the same ideal analytical model. They are not an independent ODE-solver validation or a physical measurement.

## Provenance and publication boundary

The public University edition contains the study, source code, exact summary, source record, reviews and publication receipts. The GitHub profile is deliberately light: CSV display samples and rendered figures are regenerable from the published code and are retained in the prepared full mirror package. The internal provenance file containing a private collection locator was excluded from public release.

The study cites Jeremy Tatum's public capacitor chapter selectively, especially sections 5.18–5.19, and identifies the preceding GAU R014 sinusoidal RC study. The public source record does not claim a full-book reading or byte identity with the user's preserved edition.

## Limits

No hardware experiment, X9 execution, component-parasitic model, clinical test, consciousness experiment or learner-mastery assessment is claimed. Components and switching are ideal. The study currently examines one duty cycle, one initial voltage and three periods.

## Reuse

No separate reuse license is specified for the study. Public visibility and this reference record do not create additional rights over the work or third-party sources.
