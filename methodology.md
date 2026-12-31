# Methodology and evidence levels

## Scope

One V60 D6 plug-in hybrid, model year 2016. Historical exports from a commercial diagnostic application and a separate read-only collector are distinct source types. Their coverage, cadence, decoding provenance and clocks differ. A file, attempt, sample, window and journey are not interchangeable statistical units.

## Evidence labels

- **Manufacturer-described:** a statement grounded in the applicable owner's manual; not evidence of the trigger for a specific observed event.
- **Observed:** a measurement or aggregate reported from ordinary vehicle operation, with its source, coverage and limitations.
- **Owner-reported:** contextual observation not independently reconciled against the underlying record.
- **Exploratory association:** a pattern in selected data which is not a controlled or replicated causal comparison.
- **Hypothesis:** a possible explanation, not an established mechanism or fault.
- **Inconclusive:** insufficient evidence to make the proposed claim.

Historical offline replay, source integrity checks, synthetic regression tests, build verification and vehicle validation have different meanings. None implies the others. The figures in these notes are summaries of earlier offline analyses, not new independent raw-data replication for this publication. Vendor-decoded values are not independently calibrated OEM measurements.

## Core analytical rules

1. Keep observations tied to one source and its own recording boundaries. Reject unsupported joins across reconnects, invalid observations, conflicting records or missing intervals. Deduplicate overlapping exports before pooling; when overlap is unknown, report separately.
2. Pair dependent signals by valid units, freshness and contemporaneous context; never compare independent extrema as a matched pair. Record the available denominator and excluded observations.
3. For diesel-specific soot and fuel measures use combustion-engine distance (ICE km), not total hybrid distance. A quantized displayed distance is approximate; zero change is not proof that the engine did not run.
4. Separate the ECU-reported modeled soot estimate from physical soot mass, ash, emitted particles and regeneration state. A hot drawdown is evidence consistent with regeneration, not a confirmed ECU flag.
5. Estimate battery-terminal energy from relevant signed current and voltage within supported time windows. Explicitly disclose missing coverage and distinguish net discharge, recuperation and measured AC wall energy.
6. Compare driving conditions using temperature, RPM, load, speed, SOC, source type and mode context. A driver's declared mode is not a continuous measured ECU state. Sparse or incompatible samples do not become matched merely by widening the timing window.
7. Keep pressure and airflow context together. Fresh-air mass flow is an exhaust-flow proxy, not a direct exhaust flow measurement. Observational thresholds are analytical choices, not service limits.

## Publication boundary

Publish only original English text, reviewed non-identifying aggregates and synthetic examples. No raw captures, identifiers, coordinates, identifiable times, private links, proprietary profiles, OEM material copied into the repository, or unauthorized code. Do not use public branches, issues or draft pull requests to store unreviewed work. Every new public batch requires review before upload, including text, metadata, filenames and all included artifacts.

These notes neither instruct new physical requests nor establish their safety. No modification to the vehicle or its data collection is proposed.
