# Roadmap and validation gates

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Detailed implementation planning

For execution planning use [Modernization contract](08_Modernization_Implementation_Contract.md), [Intelligence reuse](09_SLAI_Intelligence_Reuse_Contract.md) and [slice board](10_V1_Slice_Board_and_Acceptance.md). They refine this conceptual roadmap and capture the January 9 recovery checkpoint. No activation authorized.

## Scope and execution authority

[17 — V1 scope baseline](17_V1_Scope_Freeze.md) controls the proposed release boundary; [10 — V1 slice board](10_V1_Slice_Board_and_Acceptance.md) controls sequencing, dependency and acceptance gates; [23 — launch and support](23_Launch_and_Operational_Support.md) controls stage-specific operational evidence. Earlier conceptual phases and feature lists are historical direction, not competing commitments. Final founder acceptance and implementation activation remain separate and pending. ServicesOS remains priority one.

## Activation

Parked until Jamie explicitly promotes a bounded recovery effort, ServicesOS has customer-ready stability and sufficient revenue/capacity, and no conflict with the broader roadmap. Preserve current SLAI priorities; not a new ranking. First beta candidate is founder's friend's Discord poker night, subject to consent. No code now.

| Phase | Work | Exit evidence |
|---|---|---|
| 0 Preservation/forensics | backup/history, compare deletion candidates, identify dependencies, licenses/secrets, local sandbox | Verified recovery source and independent backup; no destructive changes |
| 1 Rules engine | recover pure TS functions, select first game mode, fair shuffle, rank/settlement, deadlines | Deterministic fixtures, fuzz and invariants pass |
| 2 Firebase foundation | auth/linking, table authority, private/public views, virtual ledger, emulators | Isolation, concurrency, retry/restart, chip accounting and negative tests |
| 3 Art/UX benchmark | review old assets, art bible, 2D Stellar design, polished table/OBS scene, UI prototype | Founder visual acceptance, accessibility and performance baseline |
| 4 Browser and desktop foundation | Netlify staging, React UI, lobby, responsive gameplay, shared desktop shell prototype | Multiple players finish rounds, reconnect; no mandatory desktop install |
| 5 Community integration | Discord private night and Twitch commands, companion, OBS, scoped host controls | Mixed clients and two rooms, no private-card leak, duplicate/late events handled |
| 6 Stellar | recover Acey dialogue, public events, local runtime/model catalog, local memory, voice/moderation, animated 2D | Fallback, resource benchmark under OBS, approved character, privacy/security tests |
| 7 Cosmetic and additional features | loadout, chip skins, card faces/backs, avatar rings, frames/nameplates, effects, outfits, profiles/stats, lobbies; other modes later | ownership/readability/cross-client/asset QA; purchases remain disabled until approved |
| 8 Private beta and stabilization | approved smaller beta subset, friend/community sessions, outage tests, cost measurement and QA; packaging only if desktop included | SP-22 beta-subset readiness then SP-23 beta acceptance; SP-24 requires refreshed public-scope evidence, not automatic release |
| 9 Commercial/event expansion | approved AIC store, creator branding/partnerships, optional encrypted personality backups (may move earlier if needed), charity free-entry tools | explicit scope, legal/provider/rights review, unit economics and tests |
| Later only | 3D Stellar, Twitch Extension, tournaments, advanced creator studio, legally approved donation entry, real-money partner research | independent promotion and applicable approvals |

Superseded historical estimate (before 2D direction; not a current forecast): 220–425 productive engineering hours, rough assumption of recoverable historical source and AI-assisted work; included 30–60 hours for 3D integration and excluded bespoke character modeling, approvals and unknown recovery. Not a delivery promise. Re-estimate after Phase 0 and reference scene; 2D may reduce complexity but desktop local runtime and memory add work. No schedule or spending commitment.

## Validation matrix

- Game correctness: known winning hands, tie cases, side pots, short stacks, all-in rules, legal actions, card uniqueness, turn timeouts, abort/refund, restart and chip conservation. Define supported variants; no "complete" until real tests.
- Access: unauthenticated/other UID/other room reads denied; hidden card/deck absent from OBS, chat, logs, AI, public data; streamer roles scoped; OAuth linking/revoke/duplicate provider IDs.
- Integration: web/mobile/desktop/Discord/Twitch command parity, duplicate/out-of-order events, broadcast delay, stale action and network recovery; private companion, public OBS view; provider outage.
- Stellar: deterministic mode works; model install/checksum, interrupted download, update/rollback, memory isolation/expiry/export/delete, encrypted restore and lost-key behavior; prompt injection; moderation consent/audit; no hidden cards or authority; TTS/animation failure nonblocking.
- Art: founder reference scene, consistency, clipping, readable chips/cards, responsive UI, reduced motion/captions, memory/GPU/CPU/OBS benchmark; no forced expensive LLM.
- Commerce: separate ledgers/entitlements, refund/idempotency/role and receipt verification, no AIC wager/conversion, no real-money gameplay, disabled unapproved entry and prediction paths. Legal review and provider approval separate from engineering checks.
- Release: required CI (no silently skipped core tests), lint/typecheck/unit/integration/emulator/E2E/build, manual beta evidence, safe update/install, backups/restore, staging isolation, no exposed secrets, rollback and explicit approval.

## Risks and controls

| Risk | Mitigation |
|---|---|
| Deletion/AI scope creep | protected baseline, independent backup, branch lease, bounded task and explicit deletion review, safe checkpoints |
| Historical code not runnable | recover behavior/fixtures rather than blind port; stop and report |
| Private-card leaks, cheating | server authority, per-player projections, sanitized logs/AI, concurrency tests |
| Cloud cost/fanout | measure realistic table rates/listeners, budget and caps, no duplicate authority |
| Local model/OBS contention | opt-in selected model, resource limits, deterministic fallback |
| Character quality | canonical art bible, layered 2D, human QA; defer complex 3D |
| Viewer privacy and backup | consent, minimal context, retention, scoped identity, encrypted restore/deletion |
| Asset/AI licensing | rights and provenance inventory, commercial approval, no copied secrets |
| Fundraising and wagering liability | free-play scope, no funds custody, independent verified donations, written legal/provider/platform review |
| Creator revenue/marketing | validate demand, contract and margin before spending; no guaranteed deals |
| ServicesOS distraction | parked status, activation gate, bounded scope, no autonomous promotion |

## Engineering handoff

Read root README, index, AI_CODING_ASSISTANT_RULES and this folder; before activation ask for exact repo/branch and founder authorization. First task only forensic recovery audit (read-only or isolated sandbox), no broad cleanup or architecture rewrite. Codex prompt includes changing scope, protected paths, stop conditions, focused test/build commands from actual manifests, evidence and report. Record exact commit/tree and test results; do not claim functional restoration from planning. Recommended model tier according to project rules: security/identity/game integrity high reasoning; ordinary UI/tests implementation; low-risk docs/audit lightweight. No delegation authorized by this planning update.
