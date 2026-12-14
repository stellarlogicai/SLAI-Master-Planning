# System architecture and SLAI Intelligence

Document Status: Complete (concept capture; proposed details require founder review)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: This planning addition; no implementation commits
Validation: Planning review only; no hardware, integrations, safety, performance or commercial claims validated
Remaining Follow-Ups: See [activation gates and open decisions](07_Roadmap_and_Validation.md).

## Logical topology (proposed)

```text
Homeowner / authorized household users
  local dashboard | mobile | desktop | display | voice
                         |
             authenticated property API
                         |
                SLAI HomeBase (local)
  property registry | event bus | local persistence | media storage
  policy/permission/safety engine | automation | SLAI Intelligence
                         |
              typed integration adapters
                         |
 cameras | locks | sensors | HVAC | energy controllers | appliances
                         |
       independent device controls and certified safety systems

Optional external boundary:
 remote-access gateway | signed updates | weather | approved cloud AI
 encrypted backup | subscription | incident-scoped monitoring provider
```

HomeBase is an orchestrator, not the sole control path for life safety or access. Local devices retain native operation wherever possible; critical hardware and certified alarm pathways must work independently of HomeBase, network and AI. External service loss must degrade visibly, not disable local functions.

## Structured property model / digital twin

No 3D representation required. Proposed hierarchy: property -> building -> floor/room/zone -> assets and devices. Security zones, power circuits, HVAC zones and inventory locations are related entities, not necessarily the same hierarchy. Maintain relationships: device powered by circuit; sensor observes zone; lock protects entrance; camera covers authorized area; controller manages equipment; asset requires consumable; equipment depends on network/UPS. Track physical location separately from logical role. Use stable IDs and versioned configurations.

Potential records: Property, Building, Zone, Circuit, Device, Capability, Observation, Event, Incident, RuleVersion, ActionProposal, Authorization, CommandAttempt, StateConfirmation, UserRole, Asset, MaintenanceRecord, IntegrationHealth. Device identity and provenance are not inferred from names. State includes observed time, received time, source, unit, quality, freshness, reported vs desired status, unknown/degraded/conflicting markers. Separate high-volume media and telemetry from configuration and audit. Retention, downsampling and storage budgets are configurable.

## Intelligence responsibilities

- Deterministic rules engine: known operations, schedules and explicit automations.
- Device intelligence: capabilities, availability, state and errors.
- Context engine: authorized occupancy context, entrances, zones, weather, circuits, equipment, security mode, backup reserves.
- Event correlation: assemble evidence across devices and time; deduplicate incidents and explain why prioritized.
- Vision: purpose-built detection/classification, timestamped evidence, uncertainty and review.
- Learning: local baselines for energy, equipment, environmental patterns and homeowner preferences; retain provenance and distinguish anomaly from fault.
- Reasoning/assistant: retrieve authorized property facts; calculate or explain first with verified tools; use local models or approved external calls when beneficial.
- Permission/safety engine: deterministic enforcement of explicit policies, operating limits and human approvals; model output is never authority.

Learning is property-specific. Do not silently generalize private household behavior. Explicit instructions, certified safeguards and authorized policies take precedence over learned preferences. Proposed changes require review where consequential; show evidence, uncertainty and reversibility. Cross-property learning would require separate permission and evaluation.

## Action contract

Observe -> validate/freshness check -> correlate -> explain/recommend -> authorize under versioned policy -> execute via bounded adapter -> read back result -> record audit. For example a warm room may correlate with HVAC state, load, occupancy and outdoor conditions; missing evidence must produce uncertainty, not a diagnosis. Do not infer actual command success from an API acceptance alone. Use idempotency keys, limited retries, command expiry, rate limits and safe device-specific fallbacks. Do not replay stale commands after reconnect. Prevent feedback loops between automations and retain manual override. Untrusted text, audio, camera content and external messages are data, never permission grants.

Low-risk explicit automations may run inside approved bounds. New access grants, sensitive surveillance, emergency procedures, hazardous energy changes and security-policy changes require appropriate authorization or independently established safety procedures. No AI override of hardware interlocks.

## Reliability and lifecycle

Local camera recording, vision, compatible device control, electrical monitoring, HVAC and bounded assistant should work without internet if hardware supports local interfaces. Remote access, cloud AI and external monitoring require connectivity; clearly display outage and degraded state. Test boot recovery, network partition, clock drift, stale data, disk full, duplicate events, partial failures, failed update and backup restore. Use bounded queues, process isolation, health checks, watchdogs, resource limits, recording retention and update rollback. Prioritize certified alarm visibility and essential telemetry over nonessential inference; do not delay emergency notifications to obtain AI analysis.

Local encrypted storage, restricted secrets, secure key recovery and backups; design identity for offline use, local recovery and remote revocation tradeoffs. No direct public exposure of device interfaces. Reuse Platform Core contracts and security philosophy where appropriate; do not blindly copy a cloud-only auth/database deployment into the local environment. SLAIOS may consume scoped enterprise incident summaries, never becomes the life-safety controller.
