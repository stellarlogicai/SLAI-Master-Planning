# Stellar Poker — community safety, moderation and fair play

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Validation: Existing planning contracts reviewed; no application or platform validation.  
Remaining Follow-Ups: approve community policy, retention, roles, age/platform requirements and acceptance gates before activation.

## 1. Purpose and authority

Make private poker nights and creator-led communities safe and fair without turning Stellar into an autonomous disciplinary authority. This refines [architecture](03_Game_and_Cloud_Architecture.md), [intelligence reuse](09_SLAI_Intelligence_Reuse_Contract.md), [streamer controls](14_Streamer_Control_Center.md), [character](15_Stellar_Character_Bible.md) and [voice](18_Stellar_Voice_and_Private_Audio.md). Rules and sanctions are published, understandable and applied consistently. Game authority remains separate from chat moderation. ServicesOS and Core V1 remain unchanged.

## 2. Scope and capability matrix

| Actor | Allowed scope | Explicitly denied |
|---|---|---|
| Viewer/player | Mute personal notifications, block communication where supported, report, view own sanction and appeal | Other users' case files or hidden game state |
| Community moderator | Review scoped queue; issue approved warnings, temporary chat restrictions and room actions within delegated limits | Platform-wide ban, permission changes, arbitrary chip or deck edits |
| Community owner | Publish bounded community policy, delegate/revoke roles, approve community bans and review appeals | Platform-wide sanctions, cross-community access, alteration of results |
| SLAI platform reviewer | Independently review serious abuse, platform restrictions and integrity incidents with least privilege | Unlogged access or unrestricted browsing of private content |
| Stellar | Detect deterministic spam, summarize permitted evidence, suggest actions, route private alerts | Autonomous serious sanctions, judging intent as fact, granting authority or executing arbitrary commands |

Every operation requires server-derived actor, exact target UID, community and capability; re-evaluate at execution after role changes. Discord/Twitch moderation is a separate adapter and permission check. External platform sanctions and internal game sanctions are not equivalent; no automatic propagation between communities or services. A chat timeout alone must not remove access to one's own hand or valid gameplay controls. Removing a seat during a hand follows the approved game rules and safe transition/timeout policy, never confiscation or arbitrary reassignment of chips.

## 3. Policy and response workflow

Publish baseline prohibitions on harassment, threats, hate, targeted abuse, doxxing, impersonation, spam, cheating and malicious links. Room rules may be stricter within product policy. Provide a plain-language report flow, accessible mute/block and urgent private host notices. Never ask victims to confront an alleged offender. Do not broadcast allegations, private reports or identifying evidence. Platform policy, age eligibility and jurisdiction review are prelaunch tasks; no age threshold asserted by this draft.

| Signal | Default response |
|---|---|
| Duplicate/spam/flood | Bounded deterministic rate limit, explain restriction; audit if persistent |
| Ambiguous tone or reported abuse | Queue for review; no automatic guilt finding |
| Confirmed low-severity violation | Human-approved warning or proportionate temporary restriction |
| Repeated/severe violation | Escalate to authorized reviewer; human-approved scoped ban where warranted |
| Credible immediate threat or private-data exposure | Suppress affected public content where policy allows, alert reviewer privately; use incident response path |
| Integrity anomaly | Prevent invalid commands, preserve evidence, review without public accusation |

Proposed escalation flow: report/signal → validate/deduplicate → scoped case → triage → evidence review → proposed decision → authorized human confirmation → server transaction → notify affected person and permit appeal → close or overturn. Temporary deterministic flood controls are narrowly bounded, reversible and not a substitute for serious human review. Duration thresholds and escalation rules require founder approval; no mandatory strike ladder for severe incidents. Clear expiration and review timestamps use server time.

## 4. Case and sanction contracts

Conceptual typed records (not final schema): `ModerationCase` (caseId, scope, reporter reference, target UID, category, policyVersion, source event/evidence refs, severity, status, reviewer, timestamps); `Sanction` (sanctionId, caseId, target, scope, capability restricted, reason code, start/end, decision actor, status); `Appeal` (appealId, sanctionId, claimant, submittedAt, reviewer, disposition); `ModerationAudit` (request ID, correlation, actor, authorized operation, before/after refs, result). Case states: open, triaged, reviewing, decided, appealed, closed. Sanction states: pending, active, expired, revoked, overturned. Preserve decision history while minimizing retained personal data.

Use idempotency keys and exact version checks for apply/revoke/expire; reconcile uncertain provider outcomes before retrying. Explicit UI preview names the target, scope, action and duration. Voice or model classification is never authority. If external API permissions are revoked or delivery uncertain, distinguish local success from external failure; do not claim both occurred. Private alerts follow the shared Voice Engine routing rules; unverified audio route uses private text.

Evidence access is case-scoped and audited. Store minimal relevant redacted excerpts or references, not whole chat histories or raw audio by default. No hidden hands, secrets, payment details or unrelated personal data in model context. Retention, deletion, appeal window, emergency escalation and any legal preservation exceptions require approved schedules; do not promise anonymous reporting if identities must be retained. Offer accessible review and explain reasons without exposing reporter identity or abuse detection internals. Prefer a reviewer other than the original decision maker where available; founder handles conflict escalation in a small team.

## 5. Fair-play and anti-cheat boundary

First line of defense is authoritative rules: cryptographic shuffle, exact identity/seat/version, server deadlines, legal moves, transactional settlement, duplicate rejection, server-only deck and isolated private hands. Treat local clients, OBS, chat and AI as untrusted. Test collusion-related indicators only as review signals (unusual repeated coordinated actions or account/seat abuse); never infer cheating from win rate, household/IP sharing or skill alone. Do not collect invasive device surveillance or integrate Anti-CheatOS/Helm as a V1 dependency. Do not promise detection of off-platform communication or physical screen capture. Avoid giving live individualized strategy advice. Security incident evidence and remediation follow [operations](23_Launch_and_Operational_Support.md); correction/refund of free chips only via authorized, auditable rules-based recovery.

## 6. Delivery and acceptance

Proposed moderation sub-gates MS-01 policy and scoped roles (SP-06/11/12); MS-02 report/queue/review/restrictions (SP-14/19); MS-03 integrated safety, incident and privacy tests (SP-22/23). Private beta minimum: report, host mute, verified membership controls, clear rules, manual review and an escalation channel. Public V1 candidate: expiry/revoke, scoped case trail, appeal handling and documented support coverage, subject to scope approval. Advanced classifier, cross-platform synchronization and reusable moderation module later. No new independently authorized slice.

Acceptance: duplicate reports and sanctions idempotent; expired/revoked role denied; two communities and A/B/A switching isolated; chat suspension does not corrupt hand; report/appeal only visible to proper parties; ambiguous model suggestion cannot auto-ban; injected chat or voice cannot execute action; severe case private even during OBS capture; external API denial/timeout visible; audit contains no hidden hands or tokens; blocked users cannot bypass by display name; no automated guilt from anomaly. Verify against synthetic accounts before consented friend beta. Founder accepts policy and operational capacity before public release.

## 7. Future reusable capability

Candidate SLAI moderation module: typed case, policy decision, review queue, sanction lifecycle, audit and scoped adapter interfaces. Game-seat integrity and Twitch/Discord provider policies remain product-specific. GrowthAI Creator Studio may later prove a second use case. Extract only after actual evidence, separate approval, versioned tests and no change to universal Core V1.
