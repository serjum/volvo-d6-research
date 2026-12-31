# Public research data

These small CSV tables contain numerical aggregates from the accompanying research notes. They are derived from real private vehicle observations, rather than simulated or artificial observations. They are **not raw telemetry**, and are deliberately not organized as a linked per-journey or per-event time series.

## Files

| File | Grain and interpretation |
| --- | --- |
| [dpf_mode_aggregates.csv](dpf_mode_aggregates.csv) | One row per source type and owner-declared driving mode; 42 eligible exploratory windows across six journeys. Each rate equals net modeled soot change / displayed combustion-engine distance × 100. No qualifying cross-mode matched-context cohort. |
| [dpf_episode_aggregates.csv](dpf_episode_aggregates.csv) | Rounded aggregate descriptions of two previously analyzed hot drawdowns, separated by source type. Their bounds are observational; neither episode met strict completion gates or supplied a confirmed regeneration-active flag. The 550 °C boundary is an analysis choice, not a factory trigger. |
| [dpf_pressure_coverage.csv](dpf_pressure_coverage.csv) | Counts of individual qualified pressure/MAF pairs around the separate observations, not measured pressure values or evidence of matched before/after conditions. |
| [hv_energy_aggregates.csv](hv_energy_aggregates.csv) | Two distinct reference summaries, not continuous ICE-off range or a heater or battery-capacity test. Distances, durations and powers are approximate. The stationary metrics cover all HV load, not a separately metered heater. |
| [rail_context_aggregates.csv](rail_context_aggregates.csv) | Two historic source cohorts. Source counts are distinct CSV contents or complete Collector archives, not necessarily independent journeys. Zero eligible pairs means inadequate comparable evidence, not zero rail-pressure error. |

Column names include units where applicable. Empty numeric cells mean unavailable, inapplicable or unsupported; never interpret them as zero. The Boolean value `false` denotes a criterion not established by the reported analysis, not physical proof of the inverse. The mode labels are owner declarations, not continuous measured ECU state. The displayed soot estimate is not physical particulate mass. Read [the methodology](../methodology.md) and linked research notes for the definitions, provenance limits and exclusions.

## Disclosure controls

Only allowlisted quantities and non-identifying summaries may be exported. Do not publish raw sample rows, original archive files, trip or attempt IDs, absolute dates and times, GPS or route traces, distances from absolute odometer counters, VIN, adapter or phone information, fuel purchase details, private evidence paths, source digests, or exact diagnostic frames. Removing obvious columns from a raw log is not enough: ordering, event timings, combinations of measured values and linkage to another dataset may still identify a recording.

Keep the public tables independent of any private identifiers or lookup keys. Future larger tables should aggregate or bin observations across multiple distinct sources, suppress rare combinations, avoid joinable cross-table identifiers, and document coverage and exclusions. Release any additional derived values only after reviewing the actual proposed table and possible linkage risk. Genuine summaries and synthetic data must be explicitly distinguished.

No public dataset of one known research vehicle can guarantee absolute anonymity against all external information. Original recordings and richer privately linked evidence remain private. These summaries permit aggregate arithmetic checks but do not permit independent verification of the underlying receipt-level evidence.
