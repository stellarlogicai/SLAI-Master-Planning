# Product vision and scope

Document Status: Complete (concept capture; proposed details require founder review)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: This planning addition; no implementation commits
Validation: Planning review only; no hardware, integrations, safety, performance or commercial claims validated
Remaining Follow-Ups: See [activation gates and open decisions](07_Roadmap_and_Validation.md).

## Definition

SLAI Home is a locally powered, AI-assisted property operating environment that unifies security, automation, energy management, climate, environmental monitoring, equipment health and emergency coordination. A structured property model and historical evidence make the assistant property-aware, rather than a generic voice interface or disconnected device dashboard. Conventional software handles predictable operations; purpose-built intelligence interprets evidence; models assist complex analysis; humans retain authority.

## Target customers and value hypotheses

- Privacy-conscious homeowners: retain local footage, routines and configuration; reduce unwanted notifications and dependence on cloud services.
- Homeowners with heterogeneous devices: unify supported device controls and status without replacing hardware that works.
- Energy-conscious/off-grid households: understand demand, generation, reserves, runtime and maintenance.
- Households needing dependable property awareness: receive prioritized, accessible alerts; do not rely on AI for medical or emergency diagnosis.
- Large properties, gardens and greenhouses: manage zones and environmental systems with safe independent controls.
- Later enterprise facilities: controlled facility access, critical infrastructure health and protection of company IP; separate assurance and procurement requirements.

These are hypotheses, not validated customer segments. Existing platforms already provide many of these capabilities; differentiation must be proven in integration quality, contextual reasoning, reliability, privacy and usability.

## Proposed module family

| Module | Responsibility |
|---|---|
| Home Core | Property model, device registry, local service runtime, permissions, audit, automation, dashboards |
| Home Security | Cameras, recording, vision, access control, security modes and incident correlation |
| Home Energy | Whole-property/circuit monitoring, solar/battery/generator/UPS context and optimization |
| Home Climate | HVAC zones, temperature, humidity, ventilation and efficiency |
| Home Safety | Hazard sensor integration, alerts and safe emergency coordination |
| Home Assistant | Natural-language queries, explanations, approved action preparation |
| Home Property | Equipment, maintenance, greenhouse, garden, water and extended sites |
| Home Monitoring | Optional qualified third-party emergency monitoring |

Names and packaging are provisional. Modules operate together or independently where feasible. A customer starting with security may later add climate and energy without replacing the hub.

## Experience

Mobile, desktop, local wall displays, TV dashboards, voice and dedicated security workstation should share permission-filtered state. Home dashboard answers: Is the property secure? Are equipment and devices healthy? How much power is available? What requires attention? What changed and why? Use a prioritized Needs Attention view, not dozens of disconnected alerts. Display evidence timestamp, source, confidence or unknown status; never call missing telemetry healthy.

Illustrative interactions: summarize electricity by circuit; explain a warm room; prepare Vacation Mode and show proposed actions for approval; retrieve an authorized door event; estimate backup runtime; review property health. Manual controls remain available even if model inference fails. Design accessible visual/audio notifications, quiet-hour preferences and household-specific privacy without suppressing certified alarms.

## Non-goals

No autonomous unrestricted control, replacement of certified smoke/CO alarms or electrical protections, medical diagnosis, guaranteed prevention of crime or emergencies, universal compatibility claim, compulsory cloud upload, proprietary safety hardware in first phases, or new product build ahead of ServicesOS. No commercial promise until tested. No merging of residential and corporate confidential data.
