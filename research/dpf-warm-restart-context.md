# Coolant temperature before sampled engine restarts

This follow-up reuses the selected post-hot intervals in the [engine-cycling comparison](dpf-engine-cycling-observation.md). It is not an independent replication or a representative set of starts.

Apply the same sampled OFF-to-running rule: two consecutive accepted zero-RPM observations followed by two accepted observations at or above 500 RPM, with all adjacent gaps no greater than 15 seconds. Restrict the events to the paired-soot endpoint spans. Take the latest accepted coolant-temperature observation at or before the last sampled zero RPM, within the same nested source and within the specified age limit. No future temperature reading or reading from a different source is substituted. The true start instant and exact coolant temperature at that instant are not observed.

| Maximum coolant age before last sampled OFF | Events with eligible coolant | Below 60 °C | 60 to below 80 °C | At least 80 °C |
| --- | ---: | ---: | ---: | ---: |
| 5 s | 4 of 18 | 0 | 1 | 3 |
| 10 s | 10 of 18 | 0 | 1 | 9 |
| 15 s | 18 of 18 | 0 | 2 | 16 |

At the 15-second limit the median qualifying coolant reading was 87 °C. The majority was at least 80 °C under all three age limits, although the stricter subsets are small and may have different sampling bias. The temperature boundaries are analytical categories, not Volvo diagnostic thresholds. Coolant temperature is not oil, cylinder-wall or exhaust temperature.

For a separate endpoint-coverage check, soot readings associated with combustion-distance readings were sought before the last sampled OFF and after the first running RPM reading, within 45 seconds on each side. All 18 events had brackets containing just one detected OFF-to-running transition, but only ten had positive displayed combustion-distance change between those endpoints. Counting a single detected start does not exclude undetected starts or establish attributable soot production. Temporal resolution, overlapping operating effects and modeled-soot update behavior prevent a reliable per-start mass estimate.

The observation indicates that the selected interval with relatively high positive net modeled soot included frequent restarts while coolant was already warm. It does not establish that warm restarting caused higher soot accumulation or that continuous operation is preferable in general. No matched load/temperature cohort, strict continuous non-regeneration coverage, or direct regeneration-active flag is established.

The [aggregate data](../data/dpf_warm_restart_context.csv) contain no event-level rows, dates, or identifiers.
