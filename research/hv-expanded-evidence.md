# Expanded HV capacity and meter correlation

Follow-up to the exploratory usable-energy and charging-context studies. The results concern one vehicle and are not a manufacturer specification, SOH measurement, or validated full-cycle capacity. Original evidence is not distributed.

## Expanded Collector replay

The expanded corpus includes 103 byte-distinct complete-run archives, 685 clock-qualified nested segments, and 144,231 physically accepted non-derived samples. Original and nested ZIP CRCs and accepted transaction/sample identities and receipt clocks were checked. The earlier 50-archive corpus is a subset, not an independent replication. The same disjoint zero-observed-RPM, unchanged diesel-distance, positive odometer displacement, >=5 internal SOC-point decline, and coverage gates were retained. Pack energy integration uses current/voltage matching within 5 s, a 10 s maximum gap, and the 250 A analytical outlier screen with no bridging invalid anchors.

73 eligible intervals across 56 distinct archives: 233 displayed odometer km, 855.652 cumulative internal SOC points, 86.528 kWh discharged, 12.443 kWh recovered, and 74.085 kWh net (rounded aggregates). Scaling pooled net energy by an assumed 75 internal SOC-point full display window yields 6.49 kWh. Minimum coverage sensitivity: 6.51 kWh at 90% (65 intervals), 6.76 kWh at 95% (49), and 6.84 kWh at 98% (28). Leave-one-archive-out pooled estimates range 6.45–6.53 kWh at the 85% gate. These are descriptive sensitivities, not statistical confidence bounds. The 95% gate is a useful conservative coverage reference; ~6.7 kWh remains an illustrative analysis reference.

The longest screened interval observed 14 displayed km and approximately 159 Wh/km (98.49% power coverage); another observed 13 km and 132 Wh/km (96.51%). The latter consumption would arithmetically imply about 50 km at 6.7 kWh usable energy, but neither interval is a full-window range test. Integer odometer resolution and possible missed ICE activity remain limitations. No verified full-range distance is claimed.

SOC-midpoint strata (<40, 40–<60, >=60 internal %) yield 6.05, 7.43, and 5.76 kWh full-window extrapolations, respectively (8, 26, 39 intervals). The spread argues against interpreting a short partial SOC interval as a precise whole-pack capacity. It may reflect energy/SOC nonlinearity, driving, sampling, or other confounders. Pack-temperature strata also remain non-monotonic; no causal temperature correction is established.

## Expanded private meter evidence

Seven existing meter CSV exports (69,619 rows) were analyzed. Two out-of-year timestamp rows were excluded; 17,232 repeated minute records were removed by timestamp and matching active energy/minimum/maximum power. The remaining 52,385 unique minute records have no conflicts in these three fields. This is a union of non-contiguous observed periods, not a complete continuous history. Interpreting the active-energy field as interval Wh yields 230.043 kWh, within the aggregate minute-power bounds 224.118–232.912 kWh. The owner subsequently confirmed that the meter is dedicated exclusively to vehicle charging. This establishes owner-reported circuit identity; exact field semantics, clock alignment and the identity of individual charging episodes still require verification.

Using the previous max active power >=500 W or interval energy >=5 Wh screen and a gap split >5 minutes, with a >=0.1 kWh episode floor, identifies 40 sustained episodes, median 6.025 kWh, range 0.180–8.461 kWh, summed active-row energy 228.854 kWh. These are meter-load episodes, not proven full charges. Exports overlap and must not be summed without deduplication.

## One closely bracketed candidate

Align meter episode boundaries to original Collector UTC receipts; no interpolation across nested samples. Screen for both SOC observations within 30 minutes of episode boundaries, no observed nonzero vehicle speed or RPM inside, and no missing meter minute. One of the 40 episodes meets these gates.

- Meter episode: 3.932 kWh, 105 minutes, gap-free minute records.
- Internal SOC: 38.73% before to 72.57% after; observations approximately 0.2 and 1.7 minutes outside the respective episode boundaries.
- This is a 33.84 internal-point increase, equivalent to 45.12 display points under the empirical mapping.
- Only two accepted SOC observations occur during the episode; no observed movement or nonzero RPM inside. Telemetry is sparse and does not prove continuous stationary charging or exclude intervening activities.
- If the assumed usable energy is 6.5–7.2 kWh, the corresponding arithmetic stored-energy increment is 2.93–3.25 kWh. Dividing by meter-side energy gives an **illustrative** 74.6–82.6% ratio; at 6.75 kWh it is 77.5%. This is not measured charger or wall-to-pack efficiency: the calculation depends on the very capacity estimate being investigated, assumes linear SOC-energy mapping, and lacks continuous pack-terminal power and independently verified episode identity. The scaled meter-side energy per full display window would be 8.72 kWh if the relation were linear; not an observed full charge.

Two other meter episodes overlap recorded vehicle movement. This remains a clock-alignment or episode-attribution discrepancy despite the owner-confirmed dedicated circuit; these are excluded from the candidate screen. The other episodes lack close before/after SOC or continuous evidence. One historical OBC positive snapshot coincides with nonzero meter power only under an assumed local-clock interpretation; this is contextual, not validated synchronization. No AC-to-DC-to-pack loss decomposition is supported.

This is a better bracketed observational candidate than the earlier non-overlapping meter export, not independent capacity confirmation. Next, use a normally operated charge with confirmed dedicated active-energy meter, matched UTC bounds and before/after SOC, plus uninterrupted pack-terminal current/voltage if already safely available; then independently observe normal EV discharge to the usual availability threshold. No new physical polling, vehicle experiment or operating changes are authorized by this report.
