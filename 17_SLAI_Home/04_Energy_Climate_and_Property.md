# Energy, climate, environment and property operations

Document Status: Complete (concept capture; proposed details require founder review)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: This planning addition; no implementation commits
Validation: Planning review only; no hardware, integrations, safety, performance or commercial claims validated
Remaining Follow-Ups: See [activation gates and open decisions](07_Roadmap_and_Validation.md).

## Electrical and energy intelligence

Start read-only. Whole-home and circuit-level measurements, demand peaks, historical trends, cost estimation, abnormal usage, equipment efficiency, power source status and forecast. Establish equipment/zone baselines; detect sustained changes with context (weather, schedule, occupancy where authorized). A high HVAC draw plus reduced cooling is a possible maintenance indicator, not a confirmed electrical fault. Any control must use rated equipment, professional installation and native protections; no direct software replacement of breakers, transfer switches, certified controllers, inverter/battery protections or anti-islanding.

Potential sources: utility, solar, batteries, propane generator, UPS. Observe source, usable energy, available fuel, demand, charging/discharging and controller errors. Prioritize self-consumption when permitted, store surplus, schedule nonessential loads during surplus, protect an explicit reserve and coordinate compatible generator operation only via approved controller interfaces. Utility export policy and generator operation depend on equipment, installation and applicable rules. Maintain critical load tiers selected by homeowner, e.g. security/network, refrigeration, essential medical and climate equipment; never let optimization arbitrarily interrupt safety-critical loads.

Founder long-term goal: roughly 24 hours of backup at full normal operating load, with solar/battery/propane and dedicated UPS for computing. Illustrative sizing only: 1.5 kW average x 24 h = 36 kWh delivered; at 90% conversion efficiency and 20% reserved nominal capacity, nominal capacity = 36/(0.9 x 0.8) = 50 kWh. No generation, degradation or load surges assumed. Distinguish rated power (kW), energy (kWh), average load and peak/startup loads. Actual design requires measured loads, equipment-specific limits and qualified assessment. Simulator could vary reserve, weather, demand, conversion loss, generation and fuel. Do not imply any battery configuration is purchased or suitable.

## Climate

Integrate supported zoned HVAC (mini-split/heat pump), ventilation, dehumidification and alternative heating. Inputs: room/outdoor temperature, humidity, occupancy, electrical use, historical efficiency, weather, solar and battery availability, propane. Provide comfort and efficiency insight with explicit setpoints, equipment-safe ranges and user overrides. Analyze whether alternative heat sources may be more economical at measured conditions; do not assume a fixed temperature threshold or automate fuel-burning equipment outside manufacturer-approved controls. Retain thermostat/native control on hub failure.

## Property and environmental sensors

Potential observations: smoke/CO alarm state, air quality, temperature, humidity, moisture/leaks, water flow, propane level, door/window, occupancy, local weather, soil moisture, equipment temperatures. Greenhouse/garden zone may include ventilation, evaporative cooling, irrigation, lighting, soil moisture and water consumption. Share relevant energy/weather context, keep zone boundaries and local controller authority. Residential greenhouse planning is distinct from regulated commercial GrowOS; reuse integration patterns where proven, not domain-specific cultivation workflows.

## Maintenance and Universal IM

Use structured assets and maintenance history; track filters, batteries, spare parts, generator supplies, water filters, emergency supplies, gardening items, propane and other consumables where appropriate. Universal IM could own item identity, quantities, locations, movements, counts and replenishment recommendations. Home owns property topology, equipment state, maintenance interval, warranty and device history. Equipment serials/asset identities separate from fungible stock; telemetry readings such as fuel level are observations, not unverified stock transactions. Do not turn maintenance data into a purchase automatically.

Examples: HVAC filter due and replacement on hand; UPS measured runtime trending down; pump cycling abnormally; refrigerator duty cycle changes; solar output lower than weather-adjusted baseline; generator maintenance due by service hours. Provide severity, evidence, freshness, suggested check and human confirmation. Avoid certainty or unsupported remaining-life predictions. Maintain HomeBase health (CPU/GPU/NPU temperatures, storage, backup, network, camera connectivity, UPS and software update status).

## Measures

Evaluate energy baseline accuracy, false alerts, warning usefulness, comfort outcomes, measured runtime error, maintenance lead time, user corrections, and real energy savings net of hub power and maintenance. Compare against credible baselines; record weather, changes in equipment and occupancy where appropriate. No claimed savings before testing.
