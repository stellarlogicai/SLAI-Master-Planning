# Stellar Poker V1 — modernization implementation contract

Document Status: Complete planning draft — founder acceptance pending  
Implementation Status: Parked / not authorized for coding  
Last Updated: 2026-12-13  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Related Commits: recovery archive `57b42508f4f431f002212a12fe96440be1b0a36c`; original source `3da6541ea6fa9c0e142f32bef072acda7c96cae8`; ServicesOS reference `e01db4e3537f3f574afbc074b40d3bc6206f527c`  
Validation: Source-based planning only; no application tests, builds or deployments  
Remaining Follow-Ups: activation approval, final V1 delta audit, rights/secret review, executable recovery, stack and rules decisions.

## 1. Mission and authority

Jamie requested the complete game and Stellar be brought up to the new SLAI engineering, architecture and visual standards. This specification expands the existing roadmap into implementable slices; it does not activate the product. ServicesOS customer-ready V1, stability, Core extraction/revalidation and existing founder priorities remain protected. Core V1 is not broadened to include a universal Assistant because of this plan. Jamie decides when Stellar Poker may start, with a bounded first task. No code, purchase, provider account, release, migration, or outreach authorized by documentation.

Read [product vision](01_Product_Vision.md), [audit](02_Historical_Audit_and_Recovery.md), [architecture](03_Game_and_Cloud_Architecture.md), [art](05_Art_Direction_and_Cosmetics.md), [commerce](06_Creator_Commerce_and_Charity.md), [intelligence reuse](09_SLAI_Intelligence_Reuse_Contract.md), [finish board](10_V1_Slice_Board_and_Acceptance.md). Apply [SLAI engineering operating model](../03_SLAI_Company/SLAI_AI_Assisted_Engineering_Operating_Model.md), [global rules](../AI_CODING_ASSISTANT_RULES.md), [security foundation](../15_SLAI_Platform_Core/SLAI_Security_Foundation.md), [Core V1 contracts](../15_SLAI_Platform_Core/SLAI_Core_V1_Scope_and_Contracts.md). Reference ServicesOS root and nested AGENTS at the pinned commit; do not copy its product-specific roles, project IDs, production access or obsolete gates. Final stabilized ServicesOS V1 replaces the current source pin when reuse is approved.

## Scope and execution authority

[17 — V1 scope baseline](17_V1_Scope_Freeze.md) controls the proposed release boundary; [10 — V1 slice board](10_V1_Slice_Board_and_Acceptance.md) controls sequencing, dependency and acceptance gates; [23 — launch and support](23_Launch_and_Operational_Support.md) controls stage-specific operational evidence. Earlier conceptual phases and feature lists are historical direction, not competing commitments. Final founder acceptance and implementation activation remain separate and pending. ServicesOS remains priority one.

## 2. Recovery without inheriting the original architecture

Stellar-Poker main has 45 verified historical text files, plus metadata. No runnable baseline; 515 original source blobs at January 9. The January 9 parent of the destructive reduction is preferred. Independently back up full original Git history and rights-cleared assets before editing; verify restoration. Audit exact source tree, import graph, package/lock files, auth, utilities, scripts, routes, tests, license/asset attribution, actual game modes and later improvements. Compare old and new implementations by behavior, not file count. Quarantine credentials, data, payment/admin automation, Helm and all old deployment paths. Inspect install scripts and dependencies before sandbox install; no real accounts/network calls/secrets. If no runnable baseline can be established, use original behavior/fixtures as reference and report missing dependencies rather than invent success. Keep the historical directory byte-identical and never run its monolith or chat bots against live services.

Preserve mode distinctions: Hold'em and blackjack have independent modules; five-card draw/video poker has helper code, hold/draw controls and rank-based payout logic, standalone play unverified. Determine whether five-card draw is competitive, paytable-based, or both, based on historical sources and founder decision. Do not label rank-multiplier payouts as Hold'em settlement. Extract verified rules, not generic all-purpose functions with mode flags. Document for every historical capability: retained, corrected, redesigned, deferred, removed with approval, or unresolved. Include profiles/friends, private/public lobbies, seat queues, profiles/stats/leaderboard, tournament scaffold, cosmetics/shop/market, overlays, integrations, Acey, partner screens and admin tools. Preserve original assets by provenance, even if not visually reused. Never delete historical code because a cleanup tool calls it orphaned.

## 3. Proposed target architecture (confirm during foundation slice)

One small TypeScript workspace, strict types, validated schemas at trust boundaries, stable canonical IDs, explicit dependencies, deterministic functions and adapter interfaces. Suggested layout (not created):

```text
apps/web/                  React + Vite candidate; Netlify
apps/streamer-desktop/     shared renderer + isolated desktop host
apps/functions/            Firebase trusted command handlers/jobs
packages/contracts/        versioned commands/events/errors/public projections
packages/game-engine/      pure game state machine, rules per mode
packages/stellar-core/     product-neutral-ready orchestration, typed policies
packages/stellar-game/     game-specific skills, facts, persona/event adapter
packages/ui/               approved game design system and components
packages/integrations/     Twitch/Discord adapters and OBS projection client
packages/test-fixtures/    synthetic data and golden rule cases
assets/                    rights-cleared, versioned artwork/audio manifests
docs/                      state, finish board, decisions, validation evidence
historical/                immutable reference archive
```

Do not create all packages up front; begin with minimal contracts/rules tests, split when justified. No circular dependencies, client imports of server-only types containing private state, Firebase SDK in game engine, LLM in rules, raw DB in renderer or shared package importing application code. Separate trusted server, local desktop, browser, external integrations. Prefer existing SLAI Core packages only after release and compatibility proof; fallback product-local adapter behind versioned interface, not cross-app import. Product-specific environments, data, access, budgets, CI and release pipelines. A future Core change is a separately approved task with consumer tests.

Canonical authority: server-only game state, deck, turn clock and chip ledger. Clients submit typed commands; all transitions verify membership, role, table, hand/version, turn, action limits and idempotency. Accepted result commits state/event/deltas atomically. UI waits for acknowledgment, distinguishes pending, rejected, stale, unavailable and accepted. Retry identical operation returns same result; conflicting payload with reused key denied. Use transactional outbox for external effects, deterministic IDs, duplicate/reorder handling and bounded queues. No irreversible external API call inside retrying transaction. Server generates unbiased cryptographic shuffle; inject test randomness and clock for deterministic fixtures. Rules engine has no global singletons or mutable shared table state.

Proposed Firestore-first authority; RTDB only optional presence/projection after measured need. Design state/version/event retention, cost and transaction sizes before choosing document granularity. Server-scheduled durable deadlines; stale jobs cannot advance future hands. Separate deck and player-specific projections physically, never fetch shared private state then hide in UI. Public results reveal only rule-authorized cards; OBS, bots, AI and logs consume sanitized public events. Each room membership removal, disconnect/rejoin, account link/revoke, A→B→A switch tested; no DEFAULT room, first-record or display-name identity fallback. Local emulator projects and synthetic users only. No production access until explicit environment/target/command/rollback review.

## 4. Game modes and UX contracts

### Hold'em
Version rules for seats, blinds, button rotation, buy-in (free virtual chips), start conditions, preflop/flop/turn/river/showdown, allowed actions, min raises/reopening, all-in short calls, side pots, ties/odd-chip order, folds, timeout, early uncontested win, canceled hand refunds. Table chip conservation accounts for explicit issuance/sinks; never pay rank multipliers for competitive pot. Evaluate all legal best-five combos including kickers and ace-low straights, verify against independent fixtures. Test malicious duplicated commands, invalid amounts, negative/overflow values, zero eligible winners, round-end retry and mid-hand reconnect.

### Blackjack
Define dealer draw rules, soft 17 choice, blackjack payout as virtual chips only, push, bust, ace value, split limits and split aces, double, surrender, insurance, shoe/redeal, turn progression, dealer hidden card. Reconcile each mode with independent rules fixtures. Do not reuse Hold'em pot logic. No purchasable game chips. If a rule variant is ambiguous, ask founder at activation and record rules version.

### Video poker / draw
Trace historical routes, modes, config and held-card controls to identify actual intended variant. Preserve draw/hold logic; if paytable-style, define exact virtual-chip paytable, replacement-card uniqueness, final evaluation, bounds and no paid stakes. If competitive draw, use independent pot and reveal rules. Gate separate release until rules accepted and tested; no promise of playable third mode from archive.

### Shared user journey
Invite or discover room → authenticate/link Twitch or Discord → select allowed mode/seat → ready/start → private hand + public board → legal actions → verified result/next round → profile/stats/cosmetics. No requirement to broadcast. Host can manage invites, seats, pauses between hands and moderation, not change outcome/deck or override private views. Chat and UI commands enter same backend; cannot send secret cards in shared chat; private browser/mobile companion is mandatory for hidden-card games. Discord-first real-world trial, Twitch parity next; order of second mode and integrations can change by approved slice. OBS public-safe render URL, revoke/rotate tokens if private event, capture only broadcast surface. Display stale/reconnecting, expired turn, invalid action and inaccessible room honestly.

## 5. UI and art standard

Detailed visual implementation requirements: [art bible](11_Visual_Art_Bible_and_Interface_Design.md) and [graphics production/QA](12_Graphics_Asset_Production_and_QA.md). These refine the reference scene and visual acceptance; do not create all assets in one slice.

Design before widespread implementation. Founder approves a polished reference scene, 2D anime Stellar character sheet/expressions, component map and typography/palette/materials before final artwork. Use modern game style, not ServicesOS business dashboard; reuse its principles (clear primary action, consolidated status, coherent workflow, responsive and accessible). Main views: public site, sign-in/account linking, lobby/private room, play screen, hand companion, spectator/OBS, host control center, profile/friends/stats, cosmetic catalog/loadout, settings/model management and event view. Initial private beta: sign-in, room, play, host, private hand, public overlay and deterministic Stellar. No placeholder-success UI, redundant controls, nested-scroll traps, tiny touch targets, inaccessible colors or generic AI collage.

Create design tokens and reusable buttons/cards/dialogs, table positions, chips/cards, event feed, character frames, timers and error states. Semantic contrast, keyboard focus and reduced motion, captions/mute/volume, mobile tap targets. Keep game controls usable without animation or model. Asset manifest includes source/license/creator/slot/hash/version, dimensions, anchor/rig constraints and fallback. 2D layered character (face/hair/eyes/mouth/outfit/accessories) with idle/blink/mouth timing, expressions, gestures and event animation. 3D optional later. No unauthorized logo/voice likeness, no model/asset purchases without approval. Shader/rendering quality must be benchmarked on actual streaming PC; do not assume 3D or heavy scene effects are required. Screenshot references + actual desktop/mobile/OBS inspection, human acceptance.

## 6. Desktop and integration boundaries

Electron or alternative evaluated against WebView, packaging size, native inference compatibility and security; choose after small prototype. Shared renderer with sandbox/context isolation, restrictive CSP, no Node access in web content, narrow typed IPC allowlist, safe file selection, signed/versioned updates, no arbitrary shell/model execution. Credentials in OS secure storage. Local services bound to loopback and authenticated, not publicly exposed. Model manager downloads only selected signed/checksummed compatible model, license/size/RAM/disk preflight, resume, atomic switch, rollback and uninstall; no model required for game. Resource budgets for CPU/GPU/RAM/OBS, benchmark on actual machines and degrade to text/templates on failure. Local memory and backups as intelligence contract.

Twitch/Discord adapter verification: current OAuth scopes/IDs, token revocation, signed event/interaction, replay protection, rate limits, chat command parser with bounded input, active room membership and server authority. No old bot administrative commands, no arbitrary scripts/deploy controls, no public hand data. Integration disabled mode and transport outage must not stop browser gameplay. Provider/platform rules reverified at activation.

## 7. AIC, events and commercial scope

Two entirely separate integer ledgers and permissions: free game chips with independent replenishment; AIC cosmetic-only balance, entitlements, receipts and versioned catalog. No wager, conversion, transferable value, cash-out or outcome-based valuable rewards. Prototype earn/equip using test fixtures or explicit nonmonetary grants, not actual purchases. Store unlock requires counsel/provider/platform acceptance, verified backend events, idempotent grant/refund/reversal and accounting evidence; no reuse of ServicesOS Stripe credentials, connected accounts or product billing. Creator branding and revenue sharing later, rights and contracts reviewed first. Charity initially free entry and independent voluntary donations; no required donation to play, donation-linked prediction reward or actual wagering without written jurisdiction-specific approval. Do not conflate streamer confirmation with verified charity receipt. Real-money betting explicitly parked.

## 8. Operations and release safety

Default deny for membership/ownership and backend actions, rate limits, bounded payloads, tamper-evident audit IDs, no secret/private-card/PII telemetry. OWASP/dependency/secret scan, isolated dev/staging/prod, protected branches, explicit approval for deployment and production mutations. Measure reads/writes, active sessions, latency, timeout recovery, cost per community and provider budget. Avoid shared hot documents, unlimited listeners, model requests and historical event retention. Set measurable launch targets after proof-of-concept (no invented performance promises). Backup/restore and rollback include data contracts and compatible client version. Release evidence from CI, emulator tests, signed installer, real streamer/OBS and private Discord poker nights; founder signs off. Scope, release status and known failures live in current-state/finish-board docs, not optimistic marketing. See slice board for order and stop conditions.
