# Proposed roadmap, validation and open decisions

Document Status: Complete (concept capture; gates proposed)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: Planning addition only
Validation: No implementation, hardware or commercial validation performed
Remaining Follow-Ups: All activation gates and research below.

## Activation prerequisites

ServicesOS customer-ready V1 remains primary. Preserve existing canonical activation sequence in REPO_INDEX; founder's more recent broader discussion also places Universal IM migration after Platform Core extraction and before SLAIWeb. These notes do not reorder active work or resolve older roadmap differences. SLAI Home has no assigned formal position. Activate only when Jamie explicitly authorizes a bounded phase, financial/time capacity exists, actual user need and measurable scope are documented, and dependencies are revalidated. Do not create implementation issues, purchase hardware or approach partners from this planning record.

## Proposed sequential development phases

| Phase | Narrow deliverable | Exit evidence before expansion |
|---|---|---|
| 0. Discovery | Use case, device compatibility, threat model, operating constraints, cost envelope | Approved scope and realistic supported interface |
| 1. Foundation | Local runtime, registry, property graph, auth, permissions, logs, basic dashboard | Offline/reboot/recovery and access isolation tests |
| 2. Device integration | One or a few supported read-only devices, then bounded low-risk automation | State/freshness accuracy, native fallback, failed/repeated command handling |
| 3. Security | Camera recording, modes, notifications, compatible access monitoring | Local recording and outage tests, role/egress/privacy review |
| 4. Vision | Local detection, correlation and reviewable event evidence | Labeled holdout results, false alerts/missed detections, performance/soak |
| 5. Energy | Read-only whole-property/circuit telemetry, dashboard, anomaly baseline | Comparison to reference readings; qualified electrical review |
| 6. Climate/environment | Supported HVAC/sensors, monitoring and suggestions | Safe native fallback, measured comfort/energy evidence |
| 7. Assistant | Context-aware queries, bounded tool use, explanations and human-approved actions | Grounding, permissions, denial, adversarial-input and offline tests |
| 8. Renewable/backup | Read-only solar/battery/generator/UPS, runtime and scenarios; bounded control later | Measured forecast error, controller interlocks and qualified commissioning |
| 9. Monitoring | Qualified provider agreement, incident-only access and escalation drills | Independent alarm pathway, privacy, communications resilience, legal/insurance review |
| 10. Commercial readiness | Hardware tiers, setup/support/update, pilot and pricing validation | Independent security/safety review, recoverability, unit economics and founder release approval |

Phases are proposed dependency order, not dates or active tasks. Revalidate before each. Earliest useful prototype should be read-only local dashboard with one supported device and reliable state/health; not whole-house automation or emergency response. HomeBase failure must not disable independent controls. Do not attach real-world consequential actions until appropriate specialist validation and authorization.

## Evidence and acceptance matrix

- Authority: unrelated household/tenant access denied, guest/installer roles scoped, revoked credentials fail, untrusted media/voice cannot grant permission; model refuses unsupported actions.
- Offline: test internet outage, device outage, HomeBase outage, reboot, disk pressure, stale observations; local controls and certified alarms remain independent; show degraded state honestly.
- Automation: duplicate/out-of-order events, command timeout, partial result, expired command, manual override, safe retry, no unbounded control loop; audit actor/policy/evidence/result.
- Security: representative authorized scenarios and false positives, nighttime/weather changes, camera blind spots and missed detection, intrusion alert latency; no guarantee of protection.
- Energy/climate: calibrated readings, units/time alignment, representative loads, measured forecast errors, native controller interlocks, manual control, electrical and HVAC specialist review.
- Maintenance: actionable alerts vs false positives, source freshness, confirm outcomes, IM stock correctness; no inferred transactions.
- Privacy: retention, delete/export, backup restore, secure decommissioning, support grants, incident-scoped provider access and revocation; external data flows audited.
- Reliability: long-running resource usage, simultaneous feeds, storage/thermal/power stress, signed update and rollback, replacement hub restore; set measurable acceptance thresholds from requirements before running tests.
- Commercial: pilot time saved, alert burden, user trust, setup time, support effort, measured savings where applicable, willingness to pay, costs/margins and retention; no unvalidated sales claims.

## Risk register and research backlog

| Risk / open decision | Required resolution |
|---|---|
| Device compatibility, Eufy/MRCOOL and other vendors | Confirm supported local APIs/streams/events, firmware limits, cloud reliance, permissions, native fallback |
| Hardware selection | Benchmark candidate AI PC incl. AMD Ryzen AI Halo vs alternatives; choose only with evidence |
| Continuous AI and media workload | Accuracy/latency, storage retention, memory, heat, idle/peak power, long-duration stability |
| Local identity and remote access | Threat model, auth recovery, revocation, secure gateway, audit, no exposed device endpoints |
| Sensitive data and AI providers | Explicit permissions, local-first retention, allowed external data, isolation, privacy review |
| Certified safety systems and electrical control | Independent protection, egress, professional installation, equipment limits; no AI safety authority |
| Emergency monitoring | Qualified providers, permissions, communications redundancy, escalation, jurisdiction/insurance and liability |
| Property vs enterprise separation | Separate networks, credentials, site/tenant data, access policies, roles and assurance |
| Product packaging | Module names, HomeBase brand, tiers, offline entitlements, pricing, support and update lifecycle |
| Financial capacity | Founder-approved budget, total cost, customer validation, no diversion from ServicesOS |
| Field installation and support | DIY vs professional, compatibility checklist, warranty, returns, maintenance and replacement |
| Learning/model evaluation | Evidence thresholds, drift, local vs external routing, uncertainty, review and no automatic policy override |

## Handoff

Future planning assistants read this folder, related Core and Security Foundation documents and the then-current execution anchor before proposing any implementation. Recheck real status and hardware compatibility. Document decision owner, evidence, assumptions, exclusions, acceptance criteria and approvals. No roadmap promotion by documentation alone.
