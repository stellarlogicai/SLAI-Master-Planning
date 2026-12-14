# Stellar voice listener, private alerts and streamer audio

**Status:** Parked planning draft — December 14, 2026  
**Repository:** stellarlogicai/Stellar-Poker; protected 45-file archive unchanged.  
**Authority:** Founder requested local listening and streamer-only essential speech; shared capability. No coding or live microphone/OBS changes authorized.

Use the canonical [SLAI Voice Engine and Communication Intelligence](../15_SLAI_Platform_Core/SLAI_Voice_Engine_and_Communication_Intelligence.md). This document defines the game's adapter, not a second voice platform. Proposed V1: optional local push-to-talk STT and basic verified public/private TTS separation, conditional on prototype and founder scope freeze. Browser-only gameplay, text controls and deterministic host always work. Ordinary public Stellar speech/captions are owned by SP-17 and do not require microphone access or a private output route. The conditional extension covers local recognition and private/public route separation; if the private route is unverified use authorized private text, never public speech. Wake word, continuous conversation and advanced interruption scheduling later unless approved after tests. No extra active slice or change to ServicesOS/Core V1.

## Host experience

First run: choose optional microphone, explicitly enable PTT, show recording indicator, select public audio and private headset output, run synthetic public/private route test in OBS recording, confirm public-only capture and private caption exclusion. Provide text-only mode if separate route cannot be verified. Separate voice/effects/music and public/private mute, local monitoring, pause/stop listening. On source/device/capture change invalidate route, stop private playback, display private alert to retest. Do not rely on default desktop audio capture or say whispering guarantees privacy. No raw mic/Discord/stream recording by default. No command authority from wake word or voice matching.

| Host utterance | Skill and behavior |
|---|---|
| Who is waiting? | exact room queue; private factual answer |
| Explain this mode | pinned rules, approved public announcement if requested |
| Start next round | validate host/room/readiness, explicit confirmed action where required; speak success only after server |
| Check chat | scoped moderation summary, private; no sensitive message broadcast |
| Warn that player | clarify exact verified target, preview warning; confirm public/consequential action in UI |
| Timeout Alex | exact actor/target/duration/platform permission, explicit UI approval and confirmed result |
| Quiet down | bounded local commentary preference, acknowledge verified save |
| Change outfit | authorized owned item, preview/confirm where required; no purchases |

Game commands use same backend as UI/chat, no direct deck/balance/admin access. No hidden cards or selective strategy advice. Public speech only from authorized public facts. Private alert also excludes other players' hidden cards. Viewer voices, Discord audio, media clips and Stellar's speech are untrusted, not streamer command inputs. Route changes never replay stale command or leak private response.

## Output channels and scheduling

Public: deal/turn/results, greetings, verified community announcements and original-mode reactions. Capture dedicated public audio/overlay with separate public captions and lip sync. Private: moderation concern, verified disconnect/queue status, local model failure, technical/performance warning or sensitive host instruction. Streamer headset only if route verified; otherwise authorized private UI. Silent: routine counts, summaries, settings pending, suppressed notifications. Model may recommend phrasing, not channel or action authority. Host chooses private alert categories, frequency and quiet settings; critical/important alerts private and bounded, never interrupt with repeated stale cues. Do not claim OBS dropped frames unless verified telemetry; no automatic stream settings changes. Private voice never animates public character mouth or captions. No public echo of warning, ban draft or private conversation. Explicit sanitized public repeat only after approval.

## Engineering handoff and QA

Refine SP-13 desktop device/IPC, SP-14 skills/authorized facts, SP-15 local model/resource management, SP-17 speech/animation and SP-22 integrated acceptance. VE-01/02/03 are proposed scoped sub-gates, not new V1 commitment. Use mock and synthetic audio first; optional local recognition engine candidate chosen after licenses/hardware review. No third-party driver install, OS audio changes, OBS configuration write or cloud audio processing without approval. Actual route prototype before committing scope. Separate renderer and audio process, typed bounded IPC, no raw transcript in public overlay/logs. Exclude wake word and advanced listening until tested.

Tests: streamer headset, speaker bleed, public commentary into microphone, Discord/game audio and replay, OBS public-only and accidental full desktop capture, device unplug/default change/restart, lock/logout, stale scope, repeated partial/final transcript, ambiguous nickname, unverified mic, role revoked, moderation approval and cancel, no model, mute/quiet and fallback. Record synthetic private phrase absent from captured public audio/captions/animation; verify route-specific output and limitations on actual hardware. Measure latency, STT/TTS/LLM resource load and OBS frames; text path works even if voice disabled. No claims of absolute isolation or release readiness from architecture alone. 
