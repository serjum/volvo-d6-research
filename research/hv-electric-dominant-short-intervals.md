# Battery-terminal energy in short, electric-dominant sampled intervals

This retrospective audit considers 19 distinct Collector archive contents. Five selected nested intervals from four archives met the screening criteria below. These are not five independent full-charge range tests.

## Selection and integration

Use accepted physical samples within one nested source. Choose first and last accepted raw HV SOC observations, require a decline of at least five percentage points, and pair each endpoint with the nearest accepted displayed odometer and combustion-distance observations within 45 seconds. Require a positive relative displayed odometer change, equal combustion-distance endpoints, and no differing combustion-distance observations inside the SOC span. All accepted RPM readings inside the span must be zero, with at least two readings and no gap (including span boundaries) over 20 seconds.

For each accepted HV current observation within the span, pair the nearest accepted HV voltage within five seconds, restricting voltage to 150–500 V as an analytical plausibility filter. Use the established Collector sign convention: negative current represents discharge. Estimate discharge-positive battery-terminal power as minus current times voltage. Integrate consecutive power observations by trapezoids only for positive gaps no greater than ten seconds; split intervals at the interpolated power zero crossing when signs differ. Require integrated-time coverage of at least 90% of the SOC span. Do not bridge nested sources, extrapolate across gaps or correct the observed net energy for missing coverage.

## Aggregate

| Quantity | Observed aggregate |
| --- | ---: |
| Selected nested intervals | 5 |
| Distinct archive contents represented | 4 |
| Relative displayed odometer distance | approximately 15 km |
| Integrated battery-terminal energy out | 6.02 kWh |
| Integrated battery-terminal energy in | 0.93 kWh |
| Integrated net battery-terminal discharge | 5.10 kWh |
| Approximate net energy per displayed distance | 34 kWh/100 km |
| Individual interval energy-time coverage | 93.8–98.8% |
| Summed raw SOC decline | 59.49 percentage points |

Rounded energy components may not sum exactly. Requiring RPM gaps at most 15 seconds retains four intervals, about 11 displayed kilometres and 3.13 kWh net discharge (about 28 kWh/100 km). The comparison is sensitive to selected interval composition, coarse displayed distance, and missing power samples. The observations occurred in cool conditions; they do not isolate heating, traction, other auxiliary loads, or terrain. Charging-direction energy is not independently attributed to regenerative braking.

Dividing net discharge by raw SOC decline gives a pooled ratio of about 0.086 kWh per raw SOC percentage point, with individual ratios around 0.054–0.102. This is not calibrated battery capacity, available energy at a full charge, battery state of health or a range prediction. The SOC scale and actual usable limits cannot be inferred from these partial intervals. The displayed odometer has coarse resolution and RPM/counter observations do not rule out all unobserved engine activity.

The [aggregate data](../data/hv_short_interval_energy.csv) contain no individual interval rows, absolute counters, dates, routes or identifiers.
