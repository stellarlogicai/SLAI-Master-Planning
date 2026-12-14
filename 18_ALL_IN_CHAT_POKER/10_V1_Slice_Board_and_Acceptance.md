# Stellar Poker V1 — controlled slice board and release gates

Document Status: Complete planning draft — founder acceptance pending  
Implementation Status: Parked / not authorized for coding  
Last Updated: 2026-12-13  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Related Commits: recovery archive `57b42508f4f431f002212a12fe96440be1b0a36c`; original source `3da6541ea6fa9c0e142f32bef072acda7c96cae8`; ServicesOS reference `e01db4e3537f3f574afbc074b40d3bc6206f527c`  
Validation: Source-based planning only; no application tests, builds or deployments  
Remaining Follow-Ups: activation approval, final V1 delta audit, rights/secret review, executable recovery, stack and rules decisions.

## Current state and first task

All slices below BLOCKED — parked until Jamie authorizes. Historical archive integrity verified, not executable. Read the game repo AGENTS, current state, master planning and nearest future nested instructions. First task eligible for separate founder authorization is SP-00 only: read-only source audit and backup/sandbox plan; execution or creation of a backup/sandbox requires explicit bounded authorization. No task is authorized now. No task scheduling, coding-agent delegation or branch creation now. A slice is accepted only after founder review, validation, documented state and approved commit; no automatic next slice. Recommended Codex model labels follow Jamie's task convention: Luna (docs/read-only audit), Terra (ordinary implementation/UI/tests), Sol (security, identity, rules/settlement, production/release, payments). Labels are workflow recommendations, not claims about available model menu. Use actual model capability at execution.

## Dependency-ordered finish board

| ID / suggested tier | Narrow deliverable | Depends on | Acceptance / stop condition |
|---|---|---|---|
| SP-00 Luna | Reconcile original snapshots, remaining assets/dependencies, rights/secrets, independent backup, capability inventory and source-pin manifest | Founder activation | Full audit report, backup verified, no real services; stop on missing rights/secret uncertainty |
| SP-01 Terra | Minimal workspace, package/toolchain pin, strict TS, lint/test/build/CI, synthetic fixtures, root/nested agents and test instructions | 00 | Clean build/tests, CI blocks failures, no app behavior or dependencies from legacy admin/Helm |
| SP-02 Sol | Typed card/deck/hand evaluators and game-mode contracts | 01 | Independent golden cases, unbiased secure shuffle, invalid deck tests, injected RNG; no network |
| SP-03 Sol | Hold'em pure state machine, turns, pot settlement incl side pots/short all-ins/ties | 02 | Exact deterministic transitions and conservation/replay/fuzz tests, no rank-multiplier payout |
| SP-04 Sol | Blackjack engine + mode-specific virtual payouts | 02 | Approved rules fixtures incl ace/split/double/push/dealer, no cross-mode behavior |
| SP-05 Luna/Terra | Video/draw forensic rules decision then separate engine only if approved | 00/02 | Evidence of intended mode, explicit rules and fixtures; defer if ambiguous |
| SP-06 Sol | Firebase auth, exact account links, room membership/role contracts + isolated emulators | 01 | Auth/roles allow/deny, two communities, revoked membership, no default fallback |
| SP-07 Sol | Authoritative game commands, private/public projections, transaction versioning and free-chip ledger | 03/06 | Concurrent/replayed/stale action, unauthorized private reads, no negative/duplicate balance, no client writes to authority |
| SP-08 Sol | Durable deadlines, event outbox, restart/reconnect/refund recovery | 07 | Crash/retry/order tests, next hand not affected by old timer, stale UI state honest |
| SP-09 Terra | Art bible + one polished table/Stellar/OBS reference, UI tokens and responsive prototype | 00 | Founder approves scene and character design; check readability and hardware before mass art |
| SP-10 Terra | Web lobby/room/play/companion and public-safe spectator view | 07–09 | Full free-play hand across two clients, accessible keyboard/mobile, reconnect, no secret data in spectator |
| SP-11 Sol | Discord linked commands/room integration | 06–10 | Verified signature/identity/replay/rate limits, voice night works with private browser hands |
| SP-12 Sol | Twitch chat integration + OBS projection | 06–10 | Mixed inputs, one canonical command processor, no hidden cards/chat leaks; platform validation |
| SP-13 Terra | Desktop shell shared renderer and isolated IPC | 09–10 | Packaging prototype, renderer isolation, no arbitrary shell, mock local service, no live auto-update |
| SP-14 Terra | Stellar skill registry, event adapter, evidence/typed context, templates | 07–10 | Deterministic facts/recap/host with zero model calls, no cross-room scope, no authority |
| SP-15 Terra | Local model provider abstraction + selected-model manager | 13–14 | Mock/real opt-in bench, hashes/licenses, canceled install/update/rollback, no game blocking |
| SP-16 Sol | Scoped local memory, approved personality settings and deletion/export | 14–15 | Isolation, retention, prompt-injection tests, model swap preserves persona, no secret cards |
| SP-17 Terra | 2D Stellar layered animation, local/browser voice and caption queue | 09/13–15 | Approved rig, event/viseme timing, mute/reduced-motion/fallback, OBS load benchmark |
| SP-18 Sol | Optional encrypted personality backup | 16 | Consent, versioned restore/delete/keys/quotas, deny other communities, no raw chat/weights default |
| SP-19 Terra | Profiles, friends, leaderboard/stats, seat management and supported modes UI | 04/10 | Canonical IDs, verified completed rounds, privacy, no inflated/misleading records |
| SP-20 Sol/Terra | Cosmetic catalog/entitlements/loadouts, AIC separation, asset sets | 09/10/17 | Authorized item ownership, separate ledgers, zero gameplay effect, free test grants only; no purchases |
| SP-21 Terra/Sol | Tournament framework (free-only, scoped after normal games) | 07–08/19 | Exact bracket/table/advancement/recovery; no valuable prizes or paid entry |
| SP-22 Sol | Integrated readiness for the explicitly selected beta or public candidate subset | accepted slices required by that candidate | full applicable test/CI/build/security evidence, backups, rollback, environment approval; installer, integrations and hardware evidence when included |
| SP-23 Terra | Founder/friend private beta and bug stabilization | SP-22 beta-subset gate | Consent, complete real poker nights, usability/OBS feedback; all P0/P1 resolved, explicit acceptance of beta subset |
| SP-24 Sol | Public free-play V1 release candidate / separate release approval | accepted SP-23 beta and all approved public-scope slices; refreshed SP-22 public-candidate gate | final versioned evidence for entire approved public scope, no unresolved release blockers; exact staging/prod target approval |
| SP-C1 Sol | AIC purchase commerce, only after legal/provider approval | 20/24 | independent reviewed payment design, webhook idempotency, refund and ledger tests; defer if prohibited |
| SP-C2 Terra | Creator packs/partnership controls and free-entry charity tools | 20/24 | rights/agreements, verified fundraising labels, no donation-required access, review before outreach/spend |

SP-04 can be implemented after the Hold'em vertical slice; SP-05 and SP-21 can be post-V1 if needed, but preserve all recovered behavior in roadmap. Optional encrypted backup, full store and second/third mode need explicit release scope decision. No real-money betting or donation-required/prediction wagering in this board; separate regulated planning gate. Cross-product extraction is a separate approval, not implicit SP dependency. These are proposed slices, not commitments. Re-estimate after SP-00/02/09, no deadline guarantee. Earlier 175–325 productive-hour estimate is historical and superseded as a current forecast; it was provisional and omits uncertain dependencies, third-mode depth, professional artwork and legal/platform approval; broader polished multi-game release may exceed it.

## Visual production sub-gates

GP-00–05 in [graphics production and QA](12_Graphics_Asset_Production_and_QA.md) refine SP-00, SP-09, SP-10, SP-17, SP-20 and SP-22, not extra independently activated work. Founder must accept the [art bible](11_Visual_Art_Bible_and_Interface_Design.md) and reference scene before mass asset production. Historical graphic metadata inventory is not a binary migration or visual acceptance.

## Final planning contracts and experimental backlog

See [mode contracts](13_Game_Mode_Contracts.md), [host onboarding](14_Streamer_Control_Center.md), [character bible](15_Stellar_Character_Bible.md), [economics](16_Operating_Economics.md) and [scope freeze gate](17_V1_Scope_Freeze.md). SP-X1 Sabotage, SP-X2 bounded custom preset builder, SP-X3 optional sharing/AI-assisted drafts are separately gated post-V1 proposals, not part of SP-00–24. Standard rules editions and V1 release scope need founder acceptance. No additional activation.

## Voice sub-gates

[Stellar voice adapter](18_Stellar_Voice_and_Private_Audio.md) refines SP-13/14/15/17/22; VE-01–03 proposed local PTT, recognition and verified routing, not independently activated. SP-17 owns ordinary public Stellar speech output/captions with deterministic fallback; VE-01–03 are conditional extensions for microphone recognition and separate verified private/public routes. No wake word/continuous listening before approval and measured validation.

## Engineering slice procedure

1. Read `$HOME/.codex/AGENTS.md` if present, game root AGENTS, nearest nested AGENTS, current state, current board, named contracts and source. Report HEAD/base, clean/dirty status, protected archive hash, allowed paths, exclusions and stop conditions. Never overwrite unrelated work.
2. Reproduce defect or establish failing behavior/fixture before repair. Change one bounded capability. Exact typed contracts, canonical IDs, no unsafe fallback or global state. Keep logs/fixtures synthetic.
3. Run focused tests, relevant full suites, lint/typecheck/build, emulator rules + negative paths where affected, diff check, secret scan and archive hash parity. Use real scripts, no arbitrary retries/skip or inflated timeout to hide failures. Report exact counts and warnings; no invented success. If tooling not yet exists, implement validation in approved foundation slice.
4. Founder reviews game behavior/visuals and security changes. Review diff and dependency/lock changes; no destructive changes outside scope. Capture rollback and release evidence. Update current state and board with exact SHA, status and next slice; no claims beyond tests.
5. Commit only when explicitly authorized, no force pushes/deploys/reset/rebase/merges, no live providers without exact approval. Preserve immutable historical paths and previous accepted checkpoints. If blocked, leave exact handoff, not a vague almost-done report.

## V1 acceptance matrix

| Boundary | Required evidence |
|---|---|
| Rules | known independent hand/blackjack cases, mode-specific settlement, all-ins/side pots/ties, card uniqueness, chip conservation, timeout/aborted hand, property/fuzz testing |
| Authorization | exact canonical actor + room + seat, other-community/other-player denial, revocation/rejoin, A/B/A stale state, hidden cards absent from logs/AI/OBS/public data |
| Commands | two simultaneous tables, concurrent input, duplicated/out-of-order retries, stale version, unknown outcomes and restart, exact idempotency |
| UI | desktop/mobile/OBS/focus/keyboard/contrast/reduced motion, no fake success, no private hand in capture, failed model still plays |
| Intelligence | validated public facts and bounded plans, no provider call on deterministic truth, local fallback, prompt injection, unauthorized action denial, no game changes by model |
| Local system | installer integrity, signed update design, model download/checksum/rollback, IPC and loopback scope, local secret store, actual resource and OBS performance |
| Memory/backup | scope/consent/retention/export/delete, persona persists across model changes, encryption/restore and lost key behavior if enabled |
| Cosmetics/commerce | loadout validation, no benefit or AIC wager, purchase disabled unless approved, refunds/receipts and duplicate events if enabled |
| Release | green required CI, no hidden failures, exact source/target, manual beta, cost and incident response, rollback and founder acceptance |

Definition of done: an approved slice is implemented, validated and reviewed, exact evidence recorded and accepted commit linked. V1 is a coherent supported set, not every historical concept. Maintain explicit planned/implemented/validated/accepted/released statuses. A passing build alone is not beta acceptance. Record any scope reduction as founder decision.

## First Codex prompt (for later authorization only)

Recommended model: Luna — read-only forensic inventory and evidence, no code changes.

Goal: reconcile the January 9 archived 45 files against original full tree and identify exact minimum dependencies, rights and test fixtures to recover the first free-play mode plus Acey behavior. Read project/global/root/nested instructions and current-state/finish-board/modernization/intelligence docs. Inspect original repo read-only and the archive; list missing dependencies, game variants and intended payouts, later relevant changes, potential credentials by path only, assets/license provenance and old test limitations. Do not modify any repository, run legacy install/start scripts, expose secrets, use production, deploy, purchase, or edit ServicesOS. Acceptance: pinned source/manifest, gap map with evidence, proposed sandbox commands and expected outputs, stop conditions and recommended SP-01 scope. Report exact refs, files inspected, blockers and validation not run. Stop on permission or rights uncertainty. No commit or next slice without approval.

## Final planning closure sub-gates (parked)

- [Community safety, moderation and fair play](19_Community_Safety_and_Moderation.md)
- [Player progression and nonmonetary rewards](20_Player_Progression_and_Rewards.md)
- [Desktop installation, local runtime and updates](21_Desktop_Installation_and_Updates.md)
- [Community engagement and reusable event intelligence](22_Community_Engagement_Engine.md)
- [Launch, beta validation and operational support](23_Launch_and_Operational_Support.md)

MS, PR, DI, CE and OP sub-gates refine existing SP slices only. Baseline moderation, signed desktop release integrity (for distributed desktop) and operational support are applicable release gates; expanded progression and engagement remain optional/post-V1. No new activation or scope approval.

| Sub-gate | Owning slice(s) | Boundary |
|---|---|---|
| MS-01 / MS-02 / MS-03 | SP-06/11/12; SP-14/19; SP-22/23 respectively | roles, case workflow, integrated safety; private-beta baseline vs public candidate per doc 19 |
| PR-01 / PR-02 / PR-03 | SP-19; conditional after SP-19/20; post-V1 respectively | verified stats first; optional milestones/titles and later progression |
| DI-01 / DI-02 / DI-03 / DI-04 | SP-13; SP-15; SP-22; SP-23 respectively | shell, selected models, signed distribution, install experience if included |
| CE-01 / CE-02 / CE-03 | SP-14/17/19; post-V1; post-V1 respectively | bounded template greetings/recaps first; polls and broader activities later |
| OP-01 / OP-02 / OP-03 | SP-22; SP-23; SP-24 respectively | beta readiness, actual beta and public release evidence |

SP-22 is an evidence gate for each named candidate, not a requirement to finish all public features before a smaller private beta. Record included/excluded slices and exact candidate SHA, and rerun affected and full applicable gates for the expanded public candidate before SP-24. Deferred features do not bypass security: prove disabled/unreachable and no unsafe shared dependencies. No slice runs automatically.
