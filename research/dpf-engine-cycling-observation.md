# Engine-running continuity and net modeled soot: exploratory comparison

This selected retrospective comparison revisits three previously analyzed Collector exports from the same research vehicle. It is not an independent replication dataset and must not be pooled with the previously published DPF aggregates.

## Method

In the export containing a large hot soot drawdown, identify the last accepted DPF-temperature observation at or above 500 °C and begin the remaining same-source tail after the next accepted observation at or below 350 °C. Include later nested source intervals from that export. These are analysis boundaries, not manufacturer regeneration thresholds or proof of regeneration completion.

For each nested interval, pair accepted modeled-soot readings with the nearest accepted displayed combustion-distance reading within 45 seconds. Require positive relative distance and nondecreasing paired distance. Sum first-to-last changes within each contributing interval without bridging gaps. Apply the same endpoint method to the two previously reported low-positive-net-soot exports. The reference cohorts are selected, not representative or randomized.

Count sampled OFF-to-running transitions using two consecutive accepted zero-RPM observations followed by two observations at or above 500 RPM, all within the paired-soot endpoint interval and with adjacent sample gaps no greater than 15 seconds. Never bridge nested-source boundaries. This is a conservative sampled transition count, not an exact number of engine starts. Rapid transitions, missing samples and intermediate speeds can cause missed detections.

## Findings

| Aggregate | Post-hot, more intermittent sampled operation | Predominantly running reference |
| --- | ---: | ---: |
| Contributing nested intervals | 5 | 8 |
| Relative displayed ICE distance | 43 km | 247 km |
| Net displayed modeled soot change | +1.86 g | +2.12 g |
| Descriptive rate | 4.33 g/100 ICE km | 0.86 g/100 ICE km |
| Sampled OFF-to-running transitions | 18 | 1 |
| Highest observed DPF temperature, approximate | 359 °C | 347 °C |
| Warm EGR command median, approximate | 20.5% | 19.7% |

The post-hot result is not solely a consequence of the chosen temperature boundary: changing the restart criterion to 300 °C gives approximately 4.36 g/100 ICE km; using only the later complete nested intervals gives approximately 4.53 g/100 ICE km. This sensitivity check does not establish strict non-regeneration coverage.

Warm EGR-command observations require accepted same-source RPM and coolant readings within five seconds, RPM at least 500 and coolant at least 80 °C. There were 19 and 83 individually qualified EGR readings respectively. Adding RPM 1400–2100 and a fresh engine-load reading of 20–70% leaves zero and four readings, respectively. These are not fully matched operating conditions. EGR command is not a measured exhaust-recirculation fraction.

The observed association between more sampled engine starts and greater positive net modeled soot change is a hypothesis for further matched-context investigation. The recent hot drawdown, temperature, load, HV state, combustion behavior, road conditions, sampling bias and selection may confound this comparison. DPF-temperature gaps exceeded 50 seconds; unobserved hot activity cannot be excluded. The modeled soot signal is neither directly measured soot mass nor gross soot production. Actual drive-mode state was not independently recorded. No causal effect, service threshold, or recommendation to change driving mode or collection parameters is established.

The [aggregate table](../data/dpf_engine_cycling_aggregates.csv) provides only non-identifying pooled quantities; original records remain private.
