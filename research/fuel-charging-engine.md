# Fuel, charging and engine telemetry

## Fuel consumption in a plug-in hybrid

Use distinct denominators and define each numerator:

| Quantity | Conceptual calculation |
|---|---|
| Diesel consumption (L/100 ICE km) | Attributed fuel litres / eligible combustion-engine km × 100 |
| Hybrid consumption (L/100 total km) | Attributed fuel litres / total km × 100, with SOC and charging context |
| HV electrical energy (kWh/100 km) | Integrated net battery-terminal kWh / eligible km × 100 |
| Mains electrical energy (kWh/100 km) | Attributed measured active AC kWh / eligible km × 100 |

A dashboard average, gauge level, pump litres and a modeled fuel-flow estimate are different measurements. Tank-gauge observations require stable, level-ground references, known intervening fills and sufficient distance. Stationary speed alone does not establish level ground, and gauge percentage is not a precision litre measurement. Separate declared fuel grades and residual mixing; do not assign a grade when history is unknown.

The existing study has no eligible matched fuel-grade cohort. No evidence supports a particular fuel recommendation or an exact effect of fuel grade on soot, rail pressure or consumption.

## Charging and battery energy

A historical charging-like snapshot included AC input of approximately 232 V / 6.5 A and DC output of approximately 377 V / 3.4 A. Their products are about 1.51 kVA apparent AC power and 1.28 kW DC power. These isolated values do not establish wall-to-battery charging efficiency: phase coverage, power factor, simultaneous alignment and actual pack current are uncertain.

Similarly, decoded fields labeled battery charge/discharge power have sometimes appeared as stable values inconsistent with current/voltage-derived instantaneous power. They may represent capability limits; that interpretation is not yet validated. Battery-terminal energy should be derived from appropriately time-aligned actual current and voltage, not from an unverified capability-like field. Separate mains input, DC charger output, battery storage and recuperation. No calibrated capacity or charging-efficiency conclusion is made here.

## Common-rail example

Historical offline analysis included 34 byte-distinct diagnostic CSV contents and 28 Collector archives, treated as separate cohorts. The older CSV set supplied 2,355 partially context-qualified warm running actual/requested rail pairs with a median absolute difference of 10.8 bar. The Collector set had 126 same-source rail pairs within five seconds but zero equivalent partial warm-context pairs.

The 10.8 bar figure is descriptive of a heterogeneous selection, not a Volvo service tolerance. Sparse context does not show fuel-grade improvement, injector health or a component fault. A communication error or a rejected diagnostic response is not a vehicle fault code.

## Research questions

- Can matched actual/requested pressure pairs be compared within stable operating strata?
- Can a complete plug-in charging session be aligned with independently measured wall active energy?
- Can comparable fuel-consumption intervals be constructed from reviewed level-ground or pump-confirmed references?

Missing measurements will remain missing rather than being filled with assumed values.
