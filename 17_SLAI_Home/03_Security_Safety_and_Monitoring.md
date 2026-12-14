# Security, safety, privacy and professional monitoring

Document Status: Complete (concept capture; proposed details require founder review)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: This planning addition; no implementation commits
Validation: Planning review only; no hardware, integrations, safety, performance or commercial claims validated
Remaining Follow-Ups: See [activation gates and open decisions](07_Roadmap_and_Validation.md).

## Physical security

Support compatible exterior and explicitly authorized interior cameras, discreet camera lighting, door/window sensors, smart locks and access management. Potential signals: person/vehicle/animal presence, packages, perimeter activity, loitering, doorbell interactions, lock events, two-way communication and event recordings. Correlate driveway, exterior and entry events with mode and authorized access without equating presence or uncertain recognition with malicious intent. A passerby should not generate the same escalation as unexpected activity at a secured entry. Avoid invasive identification by default; biometric or audio use requires separate necessity, consent and legal review.

Access: authorized household members, temporary visitors, scoped schedules, guest PINs, revocation and event history through supported locks. Never expose PINs or keys in logs. Preserve safe manual access and emergency egress; never trap occupants. Security modes are configurable policy bundles:

| Mode | Intended behavior |
|---|---|
| Home | Perimeter protection; privacy-aware interior behavior |
| Away | Increased entry monitoring, appropriate notifications and energy policy |
| Vacation | Extended absence, equipment protection, optional professional monitoring |
| Night | Perimeter monitoring, quiet/nonessential alerts reduced |
| Lockdown | Heightened alerts and lawful entry restriction without blocking egress |
| Emergency | Incident-specific alerts, independently safe actions and approved escalation |

Mode changes are visible and auditable; do not infer that a home is empty from a single unreliable sensor. No autonomous confrontation, weapons, traps or dangerous physical intervention.

## Emergency pathways

| Incident type | Supporting evidence / authority |
|---|---|
| Unauthorized entry | Lock and door events, cameras, mode; human verification where appropriate |
| Fire | Certified smoke/fire alarms, temperature and supplementary vision |
| Carbon monoxide | Certified CO alarm; AI must not overrule |
| Electrical abnormality | Circuit readings, equipment and temperature; rated protection remains independent |
| Water leak | Moisture/flow observations; compatible approved isolation hardware only |
| Medical emergency | Explicit emergency button or authorized compatible device; no AI diagnosis |
| Severe weather | Verified alerts and property conditions |
| Power failure | Utility/UPS/battery/generator controller states |

Certified alarms and emergency procedures operate independently. Detection -> immediate applicable alarm/occupant notification -> parallel context collection -> approved safe actions -> qualified monitoring provider when enabled -> human dispatch procedures. No waiting for model confidence, no automatic cancellation of a certified alarm, no guarantee that monitoring is available during outage. Emergency contact and alternative communication paths must be explicit. Medical, fire and electrical functions require specialist review before pilots.

## Optional professional monitoring

Partner with a qualified 24/7 provider rather than building a dispatch center initially. Provider handles appropriate verification/dispatch under agreed procedures. SLAI assembles incident evidence and permission-bound context. Subscription optional; local self-monitoring must remain usable without it. Vacation or ongoing coverage are commercial hypotheses. Establish provider compatibility, service scope, response commitments, outage handling, licensing, liability, insurance, incident testing and access revocation before offering service.

Incident-specific grants: only relevant site/contact information, incident type, sensor readings and necessary footage; time-limited, least privilege, logged viewer access and explicit revocation. No default access to unrelated cameras, conversations or recordings. Do not imply that AI can independently determine when police, fire or medical services are needed.

## Cybersecurity and privacy

Threat model includes compromised devices, malicious media/voice input, credential theft, remote gateway misuse, supply-chain updates, insider/installer/monitoring abuse, cross-property leakage, ransomware, denial of service and physical theft of hub. Controls: least-privilege user/device identities; MFA for privileged remote access; encrypted transport/storage; protected secrets; network segmentation; authenticated adapters; signed updates; scoped API tokens; role separation; revocation and immutable/tamper-evident audit as appropriate. Separate camera/IoT, local management and corporate engineering networks. Remote access through an authenticated secure gateway, not raw port forwarding. Support access is explicit, scoped, expiring and recorded. Protect backups and test restoration. Design security incident response, vulnerability disclosure, patch lifecycle and end-of-support policy.

Homeowner data stays local by default: footage, routines, device histories, configurations, energy, automation and inference. External flows are purpose-limited: updates, weather, authorized remote access, optional monitoring, approved cloud AI, encrypted off-site backup, billing. No raw footage or sensitive routine data sent to providers by default; minimize/redact any approved transfer. Establish consent, retention, export/delete, access history, visitor/household privacy and secure resale/decommissioning. Do not promise zero external dependence if a chosen device requires cloud services. Audit may retain restricted security metadata under a documented policy.

Before launch: qualified privacy/legal review by jurisdiction, penetration testing, fail-safe and egress testing, update/rollback, independent alarm tests and partner drills. This is a design proposal, not compliance certification.
