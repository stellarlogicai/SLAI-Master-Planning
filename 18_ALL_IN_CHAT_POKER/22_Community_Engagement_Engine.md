# Stellar Poker — community engagement and reusable event intelligence

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Validation: Existing planning contracts reviewed; no integration or participation tests.  
Remaining Follow-Ups: approve event catalog, visibility/consent, rate budgets and scope.

## 1. Intent

Stellar should help a host create a welcoming community, not maximize time at a gaming table or pressure people to spend. Start with useful verified events, greetings and session recaps from [local intelligence](04_Stellar_Local_Intelligence.md), [reuse contract](09_SLAI_Intelligence_Reuse_Contract.md), [host controls](14_Streamer_Control_Center.md) and [character bible](15_Stellar_Character_Bible.md). Polls, challenges and scheduled community events are separate optional enhancements; they do not expand public V1 automatically. This is a candidate shared capability for GrowthAI Creator Studio and other proven consumers, not universal Platform Core V1.

## 2. Capability inventory

| Capability | Example | Recommended boundary |
|---|---|---|
| Welcome | Verified returning participant joins; one friendly greeting | Basic template in existing Stellar V1 scope; opt-out/cooldown |
| Session recap | Completed hands, verified participants and public results | Deterministic facts; no invented stats or hidden cards |
| Milestone | Community's approved event anniversary or earned title | Optional; verified fact and visibility consent |
| Poll | Choose next theme or next supported game for a future round | Post-V1 default; advisory, never changes live rules |
| Challenge | Opt-in costume theme, rules quiz or social event | Post-V1; no stake, spend, session-length or loss incentive |
| Calendar | Host-approved upcoming community night | Post-V1; no unsolicited DM, no automatic publishing |
| Birthday | User explicitly opts in to announcing a chosen month/day | Later; no inferred birthday, birth year or age exposure |

Participation and announcements remain optional; a viewer can play or watch without joining engagement activities. No purchase or donation requirement, paid votes, spectator prediction wagers, gambling prizes, manipulative streaks or private-card strategy. Community challenge rewards follow [progression](20_Player_Progression_and_Rewards.md); any charity arrangement is separately reviewed under [commerce](06_Creator_Commerce_and_Charity.md). No current platform API support is presumed.

## 3. Architecture and event routing

```text
Verified product event / approved host schedule / opted-in request
    -> normalize canonical community, actor, event, version and time
    -> policy, consent, membership, rate and freshness checks
    -> deterministic engagement skill and eligible audience
    -> verified fact packet / bounded optional phrasing
    -> review if publishing or consequential change
    -> event outbox / public, private or silent delivery
    -> verified delivery result, audit and bounded aggregate metrics
```

Use the same server-authoritative event sources as game recaps and [voice adapter](18_Stellar_Voice_and_Private_Audio.md). Stellar never derives participation from unverified usernames, model memories or claims in chat. Deduplicate by event, audience and delivery channel; expire obsolete events and recheck scope/consent immediately before output. The model can draft a poll or wording, not select recipients, grant rewards, change a room or publish without required confirmation. No provider call for simple event templates. Suppress welcomes during a turn or overload; do not replay a backlog of old greetings on reconnect. Private settings and alerts never echo on public OBS captions, voice or character animation. Host pause/mute/quiet, user opt-out and moderation override optional engagement.

Conceptual contracts: `EngagementEvent` (id, schemaVersion, productId, communityId, actorRef, kind, verifiedSourceRef, visibility, occurredAt, expiresAt); `EngagementPolicy` (enabledKinds, audience rules, quiet periods, cooldown, channel permissions, consent/version); `Activity` (id, kind, owner, rules, audience, startsAt, closesAt, status, version); `Participation` (activityId, canonical UID, approved response, eventId, timestamp); `Delivery` (idempotency key, audience scope, template version, status, provider reference). Exact schemas and limits require activation review. Raw chat is not default durable event storage. Do not create a global viewer profile across communities or products.

## 4. Host workflows and integrity

Host previews upcoming announcements, sets permitted event types/frequency and enables community features individually. Polls: create bounded options with explicit start/end and privacy, preview, authorize publish, receive authenticated eligible votes, deduplicate according to declared vote policy, close by server time, display verified tally and allow host to choose a future game. No automatic binding change, no vote weight from purchases or player levels. Ties, cancellations and edit-after-open rules disclosed before start; changes to material terms after open require cancel/recreate rather than silent replacement. Never tally Twitch and Discord identities as two voters after verified linkage.

Challenges: publish clear nonmonetary participation criteria, allow decline/leave without penalty, verify completion from bounded evidence, close and optionally recognize participants. Do not award for increased wagers, losses, extended play or recruitment volume. Calendar: host supplies time zone, start/end and audience; approved reminders are deduplicated and cancellable; do not message outside authorized channel or claim an external message was sent without receipt. Milestones and birthday messages require explicit consent and preview where necessary. Store minimum opted-in data, allow correction/deletion, recheck eligibility on revocation and never share an inferred age. All actions respect [moderation](19_Community_Safety_and_Moderation.md).

## 5. Cost, privacy and observability

Track unique consenting participants, successful deliveries, opt-outs, event completion, false/duplicate alerts and host workload; do not optimize for wagering intensity, spend, repeated losses or screen time. Use aggregate counts rather than raw tracking; avoid per-chat-line writes, cap queue and fanout, define retention and rate limits with founder. Separate event policy from provider adapters. Provider denial/rate limit stops external posting, records honest state and leaves game unaffected. No new external subscription or provider usage approved. Any paid AI path remains separately metered, disabled by default and subject to product cost governance.

## 6. Delivery, tests and promotion

CE-01 template greetings/verified recap, opt-out and cooldown (SP-14/17/19); CE-02 poll/event activity contract and host preview (post-V1); CE-03 optional challenges, calendar and milestone consent (post-V1). Public V1 candidate remains bounded existing host behavior, no mandatory full engagement engine. Test repeated/out-of-order/stale events, two communities, account link collision, role revocation, opt-out while queued, public/private routing, no model, provider failure, poll close/cancel/race, duplicate vote and replay, false facts, quiet hours and time-zone transition. Assert no game changes, financial effects, private data or unsolicited posting. Founder reviews usability and actual community feedback.

Future shared module: event normalization, audience eligibility, consent/cooldown, bounded activity lifecycle, delivery interfaces and aggregate metrics. Stellar Poker supplies gaming-specific facts; Creator Studio would supply its own authorized channel/event facts. Product owns its policies, audience permissions and storage. Prove first consumer, identify second consumer, write versioned contracts and parity tests, approve extraction separately. No direct imports from ServicesOS or shared production user database.
