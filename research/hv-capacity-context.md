# HV capacity follow-up: data quality, temperature and charging context

This is a follow-up to the exploratory usable-energy estimate. It uses the same single-vehicle offline evidence, not additional vehicle testing. No service limits, diagnostic instructions, or SOH claim are made.

## Current outlier sensitivity

The historical decoded CSVs contain 12 BECM current values with absolute magnitude above 250 A (all negative; 10 fall within the selected >=90% coverage decline windows). Their validity is unresolved. Re-run the previously specified ordered DIM decline screen, matching voltage within 5 s and requiring 150–500 V. In this sensitivity check, reject trapezoids if either current anchor is invalid or exceeds an arbitrary absolute-current threshold, without bridging the rejected anchor. Use the original 30 s maximum integration gap; require positive net discharge. These thresholds are analytical sensitivity probes, not manufacturer thresholds or physical polling changes.

| Absolute current screen | Minimum time coverage | Eligible intervals | Full-DIM-window extrapolation (kWh) |
| --- | --- | --- | --- |
| None (no bridging invalid voltage anchors) | 90% | 17 | 6.44 |
| 250 A | 90% | 17 | 6.19 |
| 200 A | 90% | 17 | 6.19 |
| 150 A | 90% | 16 | 5.92 |
| None (no bridging invalid voltage anchors) | 95% | 12 | 6.68 |
| 250 A | 95% | 12 | 6.34 |
| 150 A | 95% | 12 | 5.97 |

The corresponding 250 A and no-bridging replay on the transaction-reconciled Collector intervals retained all 21 eligible intervals and the pooled 6.75 kWh estimate (6.71–7.19 kWh across the prior coverage thresholds). Treat approximately 6.7 kWh as a working reference, not a validated capacity. The historical check is weaker than previously apparent and should not be used to set a narrow uncertainty interval. Neither the outlier correction nor the screen is evidence of degradation.

## Battery temperature context

Group the 21 eligible Collector intervals by median pack temperature, without changing their energy method.

| Pack temperature bin (C) | Intervals | Distinct archives within bin | Aggregate net energy / SOC extrapolation (kWh) | Net Wh/km |
| --- | --- | --- | --- | --- |
| Below 18 | 8 | 6 | 6.37 | 294 |
| 18 to below 20 | 9 | 9 | 7.23 | 397 |
| 20 and above | 4 | 4 | 6.22 | 311 |

Actual eligible median temperatures extend only from 14.61 to 22.98 C. Groups differ in route, load and speed; no monotonic temperature effect or cold-weather capacity coefficient is established. A pack temperature is not ambient temperature.

## Stationary electrical demand

Within clock-qualified Collector segments, select consecutive zero observed speed samples with nearest observed RPM zero within 10 s, splitting at speed gaps above 15 s or failed RPM/speed gates. Exclude any interval with an in-window nonzero RPM, require duration at least 60 s and >=85% HV energy integration coverage using the original 10 s gap rule.

15 intervals across 15 distinct archives: 27.5 minutes, 0.322 kWh net, duration-weighted net average 0.70 kW; median interval average 0.81 kW. Individual net averages range from -1.73 to 2.11 kW. Four intervals of at least 120 s total 11.8 minutes and 0.248 kWh net (1.26 kW). Net charging observations are retained in these aggregates. This is observed battery-terminal demand, not a measured cabin heater or HVAC load; sparse RPM/speed sampling cannot prove uninterrupted stationary ICE-off operation.

## OBC and independent meter context

Historical decoded CSVs with prefixed OBC labels contain only four nonzero mains-current anchors across three files where all four positive mains/DC voltage/current readings pair within 2 s. The products span 1.51–2.22 kVA apparent AC and 1.20–3.50 kW DC; one DC product exceeds the paired apparent AC product. Paired BECM net terminal discharge spans -0.08 to +0.15 kW. One separate unprefixed snapshot also has a positive OBC product, but is not a time series. These inconsistent instantaneous observations do not establish conversion efficiency.

A separately restored private energy meter export contains 10,295 one-minute records with no missing minute between endpoints. Restored byte size and provider content hash matched; ordinary SHA-256 also matched the digest encoded in the source filename. The field interpreted as interval active energy (Wh) totals 37.09 kWh; interpretation is supported by integrated per-minute active-power min/max bounds of 36.33–37.69 kWh, although two individual minute rows exceed the upper bound by more than 1 Wh. The meter circuit/load identity and exact field semantics still require confirmation.

Select rows with max active power >=500 W or interval energy >=5 Wh, splitting at gaps greater than five minutes. Eight sustained groups (same count and group energies for 1–10 minute gap sensitivity), approximately 1.43–6.50 kWh each and peak active power up to 2.37 kW. They are meter-side load episodes, not proven full charging sessions. No accepted Collector SOC samples occur inside any group; nearby observations cannot establish exact before/after SOC or continuity of vehicle operation. No paired AC-wall/DC-pack full-cycle efficiency, usable-capacity result, or charging-loss estimate is supported.

Next: correlate an existing synchronized meter and vehicle export if available, or separately obtain approval for a normal full-window observation. Preserve normal vehicle protections; no physical changes are requested.
