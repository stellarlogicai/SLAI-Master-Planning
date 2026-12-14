# SLAI Voice Engine and Communication Intelligence

**Status:** Future shared capability — planning draft, December 14, 2026  
**Implementation:** Parked; no coding, extraction, microphone access, recording or purchases authorized.  
**Authority:** Jamie Brown; ServicesOS remains priority one.  
**First proposed proof:** Stellar Poker desktop host, when explicitly activated.  
**Validation:** Architecture specification only; no runtime or hardware tests.

## Purpose and relationship to SLAI Intelligence

Founder direction: a local speech listener makes hands-free moderation easier; Stellar should be heard only by the streamer when essential, while public game commentary can reach viewers. This applies to any SLAI assistant. Treat **SLAI Voice Engine** as a working name for a reusable communication subsystem, not a new standalone product or an expansion of locked Core V1 scope.

- Product owns facts, skills, user roles and action execution.
- SLAI Decision Intelligence Layer resolves intent, scoped context, deterministic authority, bounded classification and escalation.
- Voice Engine handles capture, recognition, conversation timing, output delivery, routing, speech and captions.
- Platform Core supplies proven identity, authorization, audit and metering contracts when available.
- Assistant persona and product-specific knowledge remain independent of audio vendor and model.

See [Decision Intelligence](SLAI_Decision_Intelligence_Layer.md), [Core V1 scope](SLAI_Core_V1_Scope_and_Contracts.md), [conversation training research](../09_FutureAI_Research/Conversation_Training_Engine/SLAI_AI_Conversation_Training_Engine_Idea.md). The latter's simulated persona/observer can later consume audio timing and speech events; its pedagogy, consent and coaching are separate. Do not start extraction before ServicesOS stability and authorized shared-platform work. Build minimal product-local adapters first; promote only after another real consumer demonstrates need and original consumer revalidation. No cross-product production credentials, customer data, memory or credit pooling.

## Logical architecture

```text
Explicit microphone permission / input device / session
  -> push-to-talk or optional local wake-word + activity gate
  -> bounded audio buffer, echo/source isolation
  -> local STT adapter -> finalized transcript + confidence
  -> authenticated product session + exact scope
  -> deterministic intent/skill registry and policy
  -> verified facts, bounded plan, clarification or confirmation
  -> product action API (only if authorized)
  -> audience-classified communication request
  -> deterministic privacy / urgency / interruption policy
  -> private output | public output | silent scoped notification
  -> optional local TTS + captions + approved animation cues
  -> verified delivery state / sanitized metrics
```

Trusted product events can enter the output stage without a microphone or model. Local-first means routine facts and actions need no paid inference; network-backed game/business operations still require authoritative backend acknowledgment. A transcript is untrusted input, not proof of identity, intent or completed action. Wake word is activation, not authentication. No arbitrary generated commands or permissions.

## Input, conversation and action controls

Default mic off; explicit opt-in per device/session. V1 candidate: push-to-talk with visible listening/transcribing state, selected mic, stop/cancel, transcript review if uncertain; no always-on recording. Wake-word detection optional later, local only with indicator and timeout; bounded follow-up conversation window, end on inactivity/cancel/lock/logout/scope change. VAD/echo cancellation/noise suppression are technical candidates, not proof of isolation. Reject playback of assistant TTS, stream, Discord or other system audio as command source. Do not mix desktop loopback into authenticated mic input. Test headset and speakers; handle audio bleed and replay, background voice and accidental activation. Do not use voice biometrics as sole authorization; no voiceprint collection in first slice. Use explicit action confirmation via trusted UI for high-impact requests, not another voice phrase alone. Other speakers/recordings and prompt injection cannot elevate access.

Local STT candidate adapter (e.g. whisper.cpp subject to license/platform/hardware review); selectable language, recognition confidence/quality where supported, input bounds, final transcript only for actions. Partial recognition can display but never execute. Recognition ambiguity, uncertain target, negation or stale session -> ask/deny. Typed commands share product's existing backend, exact actor/role/target/version and idempotency. Use one operation ID per finalized utterance and action; no duplicate from partial/final, retry or reconnection. Read-only facts and low-impact reversible local settings are candidates for direct voice action under explicit policy; consequential public moderation, financial, destructive, security, sensitive records or production actions require product's approval flow. No claim of success until backend/local setting acknowledgment. Cancel pending draft on role/scope change. Do not invent a command the product lacks.

## Communication intelligence: audience before speech

Every request carries trusted scope, authorized facts, sensitivity, allowed audience, urgency, expiry and dedupe ID. Deterministic policy sets maximum audience from source and capability; model may recommend tone/wording but cannot widen audience or upgrade urgency to bypass mute. Default private/silent when uncertain. Public is explicitly allowlisted public-safe facts, not simply a speaker selection. Separate data projections, synthesis queues, playback routes, captions, animations, notifications, logs and caches. Do not synthesize private content into public stream buffers, OBS URL, shared caption, recording, spectator event or lip sync. Private content remains scoped even if user asks to repeat it publicly; require safe sanitized public version and explicit approval.

| Delivery | Meaning | Default |
|---|---|---|
| Private | Intended for exact authenticated user on approved private endpoint | Essential alerts and confidential answers |
| Public | Explicit audience and public-safe projection | Approved announcements, game commentary, opt-in interactions |
| Silent | Local/private UI or product notification with access control | Routine status, sensitive content when audio route uncertain |

Priority examples: critical verified event -> immediate private alert if enabled and route safe; important -> wait for natural speaking gap with deadline; routine -> silent queue/digest; entertainment -> public if enabled and no competing urgent cue. User sets quiet hours, do-not-disturb, frequency, mute and allowed urgent categories. No automatic public escalation if private audio unavailable. Respect global mute and privacy; a suppressed urgent notification remains visible in appropriate private UI. Acknowledgment, cooldown, coalescing, expiration and interruption policy prevent chatter and stale alerts. Do not infer safety-critical event from uncertain model alone. No replacement for certified safety systems or emergency services.

## Endpoint and routing contract

Enumerate approved input/output devices via platform adapter, select by stable device identity where supported, explicit channel test with synthetic phrases. Candidate desktop implementation: separate app audio endpoints/streams or virtual device routing verified against OS and OBS behavior; independent public capture source and private headset playback. Public/Private/Silent label is not a guarantee of physical privacy. Full desktop capture, monitor mix, Bluetooth profile/device changes, speakers, headset leakage, third-party software and accidental screen capture can defeat isolation. On unverified route, reconnect, default device change, permission loss, capture configuration change or headset unplug, stop private audio and use private text; never silently fall back to default speaker. Re-test after route change. App cannot guarantee external recorder settings; explain limits, avoid sensitive audible content if not verified. No automatic install of virtual audio drivers or modifications to OBS/OS settings without approval.

Private panel hidden from public scene; private captions shown only in authorized host panel. Disable private lip sync on broadcast character; public audio and animation driven by separate public cues. Public output can optionally monitor locally without capturing private mix. Per-route mute, volume, voice, status, test, pause and stop. Browser/mobile may not support independent routing; offer text or explicit private earbud output only where verified, otherwise disable private speech. Use headset where practical; microphone loopback test while public audio plays. No background listening after lock/logout or when indicator says off.

## Proposed portable contracts

Versioned exact schemas, product-owned actor and capability registry, no arbitrary paths or tools. Illustrative fields, not final API:
- VoiceInput: sessionId, productScope, deviceBinding, activationKind, utteranceId, finalizedText, confidence?, capturedAt, expiresAt. No raw audio by default.
- CommunicationRequest: requestId, authorizedRecipient, sourceRef/version, sensitivity, allowedAudience, priority, text or approved template, expiry, interruptPolicy, acknowledgmentRequired.
- DeliveryResult: routeId, state (queued / delivered / suppressed / expired / failed / unavailable), reasonCode, timestamp. Delivered means audio engine accepted/playback completed as defined, not proof human heard.
- DeviceAdapter: enumerate, request permission, start/stop, verify route, route-change event.
- STT/TTS adapters: local/mock/optional remote, timeout, cancellation, supported languages/model metadata, resource caps, output validation.
- ProductActionAdapter: read facts, propose action, confirm, execute, reconcile; independent authorization, no raw backend access from audio runtime.

Strict scope/version/expiration checks at capture, transcript finalization, before action, before synthesis and playback. A/B/A session switch cancels stale pending responses. Clear buffers on logout, permission revoke and device change. Separate local voice preferences and licensed persona voice from product truth/memory. Do not invent private recipient from voice recognition. Private notifications may use approved product-specific data only with exact role authorization.

## Resource, privacy and licensing

Small bounded local speech models selected by user and compatible hardware; signed/checksummed artifacts, size/license/locale review, verified resume and rollback. Model downloads independent from game installer. No automatic download of all models, arbitrary code execution, mandatory cloud, or new paid service. Budget CPU/GPU/RAM, audio processing threads and queues alongside LLM, TTS and renderer. On pressure prioritize game/business correctness and input controls, degrade animation and optional STT/TTS, retain text and deterministic skills. Benchmark actual devices, concurrent OBS, headset profiles, noise/accent/language, latency and interruption; no unsupported accuracy or hardware claim. Remote audio or transcript processing disabled by default, explicit informed opt-in, minimum data, region/retention/provider review, product-specific cost cap and metering.

Ephemeral bounded audio ring buffer only during authorized capture; no raw recordings or full transcripts persisted by default. Only approved minimal audit data (operation ID, capability, scope reference, policy/result reason, latency; avoid sensitive content). Separate consent before retaining transcript, recording session, memory or coaching. Access/export/delete/expiry, local encryption and safe backup choices. Never capture other participants without required notice/consent; review recording laws/platform terms at activation. No secret, private card, patient/customer data or credential in public output. Rights-cleared voices, no unauthorized likeness or cloning. Accessibility: keyboard/text path for every command, captions, clear listening/mute indicators, configurable timing, no requirement to speak.

## Cross-product use and boundaries

| Consumer | Example private/public use | Boundary |
|---|---|---|
| Stellar Poker | host moderation alert / public deal commentary | no hidden cards or model game authority |
| GrowthAI Creator Studio | private production cue / approved public announcement | no publishing without approval |
| ServicesOS | employee private job instructions / approved customer-safe explanation | exact assignment, no owner financial data to employee or customer |
| SLAIOS | founder approval request / approved team briefing | role, scope, no autonomous financial/production approval |
| RetailOS / Inventory Manager | hands-free count/exception | confirm item and quantity, exact count transaction, no stock writes from partial speech |
| EducationOS / Conversation Training | private feedback / consented simulated conversation | age, privacy and human educator authority |
| SLAI Home | private security notification / household announcement | verified device/person, no safety-system replacement or voice-only unlock |
| Forge | private build alert / authorized engineering update | no voice-only merge, deploy or destructive action |

## Adoption and validation gates

VE-00 design and threat model; VE-01 product-local push-to-talk + text action preview, mock adapters; VE-02 real local STT with synthetic and consented samples, exact skill/role tests; VE-03 isolated output queues and verified public/private routes with capture regression; VE-04 bounded voice scheduling/interruptions and benchmark; VE-05 later wake word/follow-up after false activation and privacy acceptance; VE-06 shared package extraction only after repeated use, versioned contracts, consumer parity and explicit approval. These are proposed sub-gates, not active work.

Acceptance: mic off truly stops capture, no raw audio persisted/transmitted by default; assistant/system audio and replay never authorize action; uncertain transcript clarifies, duplicate final event not duplicated action, stale/revoked actor blocked; high-risk UI confirmation exact target/action; backend denial displayed honestly. Test public/private routing with recorded synthetic public output and separate private endpoint, OBS desktop/mixed capture, captions/lip sync, device unplug/switch/restart, missing permission, lock/logout and unknown endpoint. No private test phrase in public capture, logs or scene; unknown route suppresses. Test priorities, quiet mode, mute, expired events, two communities/users, text fallback, cancellation, latency/resource overhead with real hardware. Record actual observed scope, device/OS/driver/OBS/model version and limits; no absolute privacy guarantee. Founder review before release. ServicesOS unchanged.
