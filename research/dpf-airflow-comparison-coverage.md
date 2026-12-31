# Airflow and EGR comparison: operating-context coverage

This retrospective coverage audit reuses the same selected intervals described in the [engine-cycling comparison](dpf-engine-cycling-observation.md). The intervals are not independent replications and the observations are not independent journeys.

Within each paired-soot endpoint span, use accepted MAF samples as anchors. Select the closest accepted same-source RPM and coolant readings within the specified absolute time tolerance, requiring RPM at least 500 and coolant from 80 through 130 °C. Require additional same-span engine-load and EGR-command readings within that tolerance for a complete context; engine load must be between 0 and 100%. The strict context additionally requires the entire five-reading timestamp span to be no greater than the specified tolerance. No missing readings are interpolated. These are descriptive analysis criteria, not manufacturer diagnostic thresholds.

At the five-second anchor tolerance, the post-hot intermittent sample had 17 warm MAF observations with a median of 33.94 g/s, compared with 105 and 44.72 g/s in the predominantly running reference. This is an unadjusted distribution comparison, not a comparison at fixed load, speed or temperature. Individual MAF observations may share supporting context readings.

For a coarse comparability check, bin RPM by 250 rpm, load by ten percentage points, and coolant by 5 °C using floor division. Count bins represented in both groups among strict contexts.

| Maximum entire context timestamp span | Strict contexts, intermittent | Strict contexts, predominantly running | Shared bins |
| --- | ---: | ---: | ---: |
| 5 s | 0 | 1 | 0 |
| 10 s | 2 | 16 | 0 |
| 15 s | 7 | 42 | 1 |

The one common bin at 15 seconds contains only one MAF anchor from each group. This is insufficient for a reliable matched comparison. Expanding temporal tolerance increases coverage but also increases the risk of combining readings from different operating states, especially around engine starts.

The warm airflow medians are observations from differently sampled, selected operating conditions. EGR command does not establish actual recirculated-gas fraction. No airflow, EGR or load causation, air-system defect, soot production rate per start, or service recommendation is inferred. No physical collection parameters were changed.

The [aggregate coverage data](../data/dpf_airflow_context_coverage.csv) contain no per-sample records, timestamps or identifiers.
