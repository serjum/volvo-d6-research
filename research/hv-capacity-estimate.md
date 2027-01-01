# Exploratory usable HV battery energy and electric range

## Scope and provenance

Single-vehicle observational study; no service specification or battery state-of-health (SOH) claim. Two offline evidence sources were analyzed separately:

- Collector: 50 byte-distinct complete-run archives, 72,292 accepted non-derived physical samples reconciled against transaction identities and clocks; archive and nested ZIP CRC checks passed. 279 clock-qualified nested segments. No cross-segment interpolation. 31 historical complete-run archives were restored from the owner's private evidence store and verified against provider content hashes and byte sizes; no original evidence is published.
- Car Scanner: 196 byte-distinct historical CSV contents after file-level SHA-256 deduplication of two private ZIP bundles, both restored and CRC-checked. Overlap between the different collection methods has not been ruled out. CSV values are decoded third-party observations, not transaction-verified Collector samples. No coordinates or source identifiers are included.

## Internal SOC versus display SOC

Pair decoded internal BECM SOC and display (DIM) SOC nearest in time within 5 s, restricting each to 0–100%. From 156 CSVs, 63,985 pairs. A least-squares fit to equally weighted integer-DIM-bin medians (DIM 5–90%, at least 20 pairs per bin) gives internal SOC[%] = 15.001 + 0.74984 * DIM[%]. This empirical mapping is descriptive, not a manufacturer specification. Observed rounded-DIM median internal SOC: 15.20 at DIM 0, 29.998 at DIM 20, 52.54 at DIM 50, 74.97 at DIM 80, 82.58 at DIM 90, 86.72 at DIM 96. Empty display 0–2% had 7,219 pairs across 26 CSVs, median internal SOC 15.68, range 15.0–16.5. No paired DIM >=98% was present. A 0–100% DIM window therefore implies approximately 75 internal percentage points (15–90%), with the top end extrapolated, not observed.

## Collector energy screen

Select disjoint consecutive runs of zero observed engine RPM within a nested segment, splitting on nonzero RPM or gaps >20 s. Select first/last internal SOC within each run, decline >=5 percentage points, positive odometer delta with endpoint match within 45 s, equal diesel-distance counter endpoints within 45 s, and >=85% power-integration time coverage. This is an RPM-observed ICE-off screen, not proof of uninterrupted ICE-off behavior. Odometer resolution is coarse (integer km); no GPS distance used.

Anchor pack voltage to each current reading within 5 s, 150–500 V. Define discharge positive (-I*V/1000 kW); integrate trapezoids with current-anchor intervals <=10 s, splitting linear sign crossings into separate discharged and recuperated energy. Do not impute uncovered time. 21 intervals across 17 distinct archives: aggregate 77 displayed odometer km, 295.216 internal SOC points (not a single discharge), 30.750 kWh discharged, 4.178 kWh recovered, 26.572 kWh net; interval temperature medians 14.61–22.98 C. Aggregate net energy per internal SOC point = 0.09001 kWh; individual ratios 0.05293–0.11465, median 0.08686. Multiply the aggregate coefficient by the empirical ~75-point window for a **6.75 kWh illustrative full-display-window estimate**. Coverage thresholds yield 6.71–7.19 kWh (see CSV), excluding different subsets rather than measuring uncertainty.

## Historical CSV cross-check

Find the maximum ordered DIM decline >=10 points within each file with decoded voltage and current. Reuse nearest voltage within 5 s and trapezoids <=30 s, excluding uncovered intervals. For 17 positive-net intervals with >=90% time coverage, pooled net energy per DIM point times 100 = 6.45 kWh; >=95% coverage (12 intervals) gives 6.68 kWh. The measurement includes mixed driving where present, not guaranteed pure EV. A near-fully covered mixed interval (56.83% DIM to 0%) yielded 4.207 kWh net, equivalent to 7.40 kWh if linearly extrapolated. A covered charge-direction interval (DIM 0 to 12.11%) received 0.895 kWh at pack terminals, equivalent to 7.39 kWh on the same linear basis; this is not AC-wall charge energy. These independent processing checks support the order of magnitude, not exact capacity: data may come from overlapping trips and common sensor definitions.

Practical working estimate: approximately 6.5–7.2 kWh usable energy across the displayed SOC window, with ~6.7 kWh as an analysis reference. This span represents the central pooled-method sensitivity, not a confidence interval, a guaranteed usable value, measured SOH, or a complete 100%-to-0% cycle. Individual intervals are substantially more variable.

## Electric range implications

For four selected Collector intervals of at least five displayed odometer km, observed net consumption was approximately 207–369 Wh/km. A longer recent collection contains three qualifying intervals total 17 displayed odometer km and 3.339 kWh net (~196 Wh/km), covering 41.762 internal SOC points. They are separated by excluded gaps and must not be represented as a continuous EV trip. Historical CSV vehicle-speed integration (no GPS) identified shorter, well-covered 5.3–5.6 km ICE-off intervals at approximately 146–165 Wh/km; one context differed markedly at 452 Wh/km. These are partial observations, not full-range tests.

At illustrative 6.75 kWh usable energy, arithmetic distance at 135, 150, 180, 200, 250, and 350 Wh/km is respectively 50.0, 45.0, 37.5, 33.8, 27.0, and 19.3 km. Displayed 45–50 km range therefore implies about 135–150 Wh/km under this assumed energy budget. Range predictions depend on conditions and do not demonstrate increased capacity after Save-mode operation. Cabin heating, stationary demand, temperature, gradients, and trip length remain confounders. No causal attribution to Save mode.

## Limitations and next validation

An observed complete normal charge to stable full DIM and discharge to the normal EV availability threshold, with continuous pack current/voltage and SOC coverage, is needed for direct usable-energy measurement. Include pack and ambient temperature, cabin climate, independent vehicle distance, stationary consumption, diesel-on windows and charging energy if available; keep AC-wall and DC-pack energy separate. Do not change ECU polling, operating limits or vehicle behavior for this study. A vehicle experiment, if required, is subject to separate owner approval. Until then, no SOH percentage, degradation estimate, nominal capacity comparison, or assertion of 45–50 km achieved is supported.
