# Stellar — local intelligence, personality and memory

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Character specification

See [Stellar character bible](15_Stellar_Character_Bible.md) for proposed core identity, presets, moderation/voice behavior and evaluation corpus. Model-independent personality remains subject to founder review.

## Direction

Evolve Acey's game host concept into Stellar (working name), an expressive 2D anime-style dealer, community host, moderator and conversational companion. No dependence on Helm or future SLAIOS. Cloud runs authoritative game; streamer's PC runs optional local inference, memory, speech and animation. Other players can use browser or chat without installing a model. AI never changes cards, results or balances and receives only authorized public facts. Keep neutral during competitive hands; no selective strategy advice or disclosure of concealed cards.

## Runtime and model manager

Deterministic event templates, known commands, rules/FAQ, bounded retrieval and policy first; local SLM for appropriate conversational/classification tasks; optional frontier escalation only with consent, budget and relevant context. No model required for basic host. Model/runtime choice (llama.cpp CPU/GPU/hybrid candidate) and licensing require benchmark and review. Illustrative profiles, not promised hardware performance:

| Profile | Candidate | Approximate quantized weight download |
|---|---|---|
| Lightweight | no LLM | 0 GB |
| Balanced | 1.5–2B | 1–1.5 GB |
| Enhanced | 3–4B | 2–3 GB |
| Ultra | 7–8B | 4.5–6 GB |
| Custom | approved compatible model | varies |

Actual RAM/VRAM larger than model file due to runtime, context and buffers. Detect hardware and concurrent OBS workload, recommend rather than mandate. Installer includes or downloads signed compatible inference runtime; download only selected model, never preload all weights. Separate game/asset/model release channels. Versioned catalog with license, quantization, hash/signature, runtime version, storage and RAM requirements. Resume verified downloads; retain working model until replacement passes checks, atomic activation/rollback and optional cleanup. No arbitrary executable downloads. Benchmark latency, tokens, RAM/VRAM, CPU/GPU, power, OBS dropped frames and game responsiveness. Queue limits, context budget, rate limits and cooldowns; throttle/pause LLM or degrade to deterministic host on pressure. Never block a turn waiting for speech. Local model is untrusted, not a security boundary; server validates all actions.

## Personality and memory

Stable configuration independent of model: core character, approved tone, allowed jokes, preferences, custom phrases, appearance/voice selection, community rules, event priorities and private community knowledge. Each streamer can have a different version without changing base character integrity. Use local SQLite with scoped records and optional semantic search; retrieve only relevant context, provenance and confidence; bounded summaries, expiry and viewer consent. Distinguish observed events from inferred preferences. Learn from authorized streamer edits and feedback; no unsupervised weight training or permanent storage of arbitrary chat. Separate communities and verified identities; no username-only cross-community memory. Do not store credentials, secret cards or sensitive unnecessary viewer data. Viewer deletion and correction supported. Local files encrypted where appropriate with OS credential store, least privilege, safe logs, schema migrations and export/import.

Optional encrypted cloud backup in Firebase Storage, Firestore ownership/version/checksum metadata. Back up configuration, approved memories, custom phrases, appearance and rules; raw transcripts disabled by default; never upload model weights, cache, OAuth credentials or unrelated files. Explicit opt-in for community memories; client-side encryption and documented key recovery (lost key may prevent recovery), limited retention/quotas, incremental or compressed snapshots, version history and verified restore on new PC. Define deletion/expiry across backups. No cloud provider inference required merely for backup. Personality portable across model upgrades. Consent and export/delete controls; do not imply streamer owns all viewers' personal information.

## Event, voice, moderation and animation

Use public event IDs and validated facts: game start, public deal, turn, fold, visible cards, pot settlement, winner, join, milestone. Format deterministic phrase, prioritize, deduplicate, queue output with typed expression/pose/audio/caption metadata. Local TTS candidate plus pre-recorded/cacheable clips; licensed consistent voice, browser fallback, mute/volume, caption and accessibility; cancel stale speech, no overlap, no private prompts in audio. Animation follows speech/events, not rules. 2D visual direction in art doc.

Moderation: explicit channel policy, basic spam/rate-limit rules, bounded model classification with uncertain/escalate, platform-scoped authorized actions, audit and human appeal/override. Human review for serious or ambiguous decisions; no autonomous bans based on unsupported inference; chat text untrusted and cannot rewrite system policy, request credentials or invoke game/admin tools. Streamer local memory/rules distinct from authoritative platform bans. Local outage falls back to safe deterministic behavior. External model calls opt-in, spending ceiling, minimal context, no sensitive data without authority. Reusable future Creator Studio component only after this product proves need and performance.
