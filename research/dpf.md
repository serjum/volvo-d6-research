# Diesel particulate filter: observed behavior

**Scope:** one MY2016 V60 D6 PHEV, recorded during ordinary use. All displayed soot values are decoded estimates; none is a weighed mass or ash measurement.

## Hot drawdowns: two strong observations, not ECU confirmations

Two separately recorded episodes show a coherent hot exhaust period and a large reduction in reported soot, consistent with regeneration. The earlier offline analyses describe:

| Quantity | Historical diagnostic CSV | Collector recording |
|---|---:|---:|
| Peak recorded DPF temperature | ~675 °C | ~649 °C |
| Soot decrease using recorded classifier bounds | ~15.4 g | ~16.3 g |
| Samples at or above 550 °C | 574 | 17 |
| Strict complete thermal episode qualified | No | No |

The temperature value of 550 °C is an analytical selection boundary, not an OEM activation threshold. In the first observation one invalid temperature breaks the strict continuous hot sequence. In the second, accepted hot samples are approximately 46–51 seconds apart, failing the earlier strict continuity requirement of at most ten seconds. No ECU regeneration-active signal was authenticated. Timing and soot decrease are bounded by observations, not actual start/end transitions.

Volvo describes automatic DPF regeneration after normal engine temperature is reached and temporary HV battery charging during the process; see the [MY2016 DPF owner documentation](https://www.volvocars.com/uk/support/car/v60-plug-in-hybrid/2016/article/284391c5f78e8c4fc0a801e800e0aed2/). The observed temperatures and soot decreases therefore support a plausible interpretation rather than an independent calibration.

## Driving-mode association

A separate exploratory analysis selected six owner-labelled journeys and qualified 42 non-overlapping ten-minute windows. Sources were kept separate by diagnostic export type. Rates are distance-weighted net changes in modeled soot divided by displayed combustion-engine distance.

| Source / declared mode | Journeys | Windows | ICE km | Net change (g) | g/100 ICE km |
|---|---:|---:|---:|---:|---:|
| Collector / POWER | 3 | 27 | 284 | 2.00 | 0.70 |
| Collector / HYBRID | 1 | 3 | 26 | 1.08 | 4.15 |
| Diagnostic CSV / HYBRID | 2 | 12 | 84 | 3.75 | 4.46 |

These windows exclude observed hot/drawdown behavior and require bounded soot, temperature, distance and running context. They are exploratory, not the stricter continuous thermal or soot qualification. A window without observed heat does not establish that no oxidation took place.

The within-Collector comparison suggests lower modeled net soot accumulation in the sampled POWER-labelled passages. The HYBRID group contains only one journey; no qualifying cross-mode joint-context or pressure cohort was available. Differences in load, RPM, ambient temperature, SOC, transitions and sampling remain possible confounders. The separate CSV group must not be pooled with Collector or treated as an independent matched mode effect.

Earlier exploratory trip-level analysis was directionally similar, with different qualifying sections and context. It may overlap the later selection, so it is not independent replication. Neither comparison establishes a universal benefit of POWER, a fuel-grade effect, a hardware fault, or a driving recommendation.

## Differential pressure

In two predominantly electric short urban recordings, modeled soot remained near 15.4 g. Observed pressure was around 2 hPa while the engine was off and 7–8 hPa during brief low-RPM running; coolant reached only about 32 °C. The displayed ICE-distance counter did not advance. This is cold, sparse context, not a warm-flow DPF test or a meaningful soot accumulation rate.

A later offline before/after analysis of the two hot drawdown observations produced 45/5 eligible pressure/MAF context pairs for the historical source and 0/0 for the recent Collector source. **Neither yielded a matched before/after pressure bin.** Warm pressure should be compared with contemporaneous flow, RPM, temperature and load at sufficiently similar operating conditions. Unmatched pressure averages do not identify restriction.

## Research questions

- Can more naturally observed recordings support mode comparisons matched by warm running context, including EGR command and engine transitions?
- Can distinct episodes be established with sufficient continuity, without assuming every event was recorded?
- Can comparable warm pressure/flow observations be used to study residual pressure at similar displayed soot levels?

There is no established active-regeneration flag, verified event-to-event interval, ash estimate, D6-specific alarm threshold, or physical DPF-health diagnosis in this release of the notes. Analysis does not authorize forced regeneration, new polling or emissions-system changes.
