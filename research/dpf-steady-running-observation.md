# A later, predominantly diesel-running observation

A distinct recent recording from the same research vehicle contains a later section with nearly continuous sampled engine operation and near-stable recorded raw HV state of charge. The owner reported switching from an initially electric-dominant HYBRID leg to POWER. The exact switching point and actual ECU mode were not recorded, and the outer export was interrupted. Only a single nested recording interval between its observed boundaries is summarized here.

| Quantity | Observed aggregate |
| --- | ---: |
| Relative displayed combustion-engine distance | 71 km |
| Net change in displayed modeled soot | +0.69 g |
| Descriptive endpoint rate | 0.97 g/100 ICE km |
| Running RPM observations (at least 500 rpm) | 456 of 460 |
| Accepted DPF-temperature observations | 79 |
| Highest observed DPF temperature | approximately 335 °C |
| Median observed DPF temperature sample gap | approximately 48 s |

The rate is the rounded ratio of net modeled soot change to relative displayed combustion-engine distance. Both soot endpoints were paired with nearest accepted own-source combustion-distance observations within 45 seconds, and the paired counter did not decrease. The 78 soot/ICE pairs are not independent journeys. Every accepted physical sample in the parent export reconciled to its accepted transaction by sequence, signal and receipt timestamps; the nested archive CRC checks passed.

This is a descriptive endpoint observation, not an accepted strict continuous non-regeneration segment or a matched ten-minute-window comparison. There were no adjacent accepted DPF-temperature measurements within ten seconds. Unobserved hot activity and sampling bias cannot be ruled out. The earlier exploratory mode rates use a different selection method and must not be pooled with this observation. No direct ECU regeneration flag, gross soot production, actual soot mass, causal POWER-mode advantage or fuel-grade effect has been established. No diagnostic service threshold or new collection procedure is implied.

The [machine-readable aggregate](../data/dpf_steady_running_reference.csv) is intentionally not linked to route, original recording identifiers, absolute counters or collection dates.
