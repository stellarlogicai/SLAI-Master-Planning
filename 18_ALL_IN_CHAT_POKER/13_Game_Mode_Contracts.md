# Game mode contracts — standard rules, Sabotage and custom games

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: stellarlogicai/Stellar-Poker  
Related Commit: protected archive 57b42508f4f431f002212a12fe96440be1b0a36c  
Validation: Planning and source-reference review only; no application tests or deployments.  
Remaining Follow-Ups: explicit activation, recovery audit, founder decisions and implementation validation.

## Rules authority

Founder decision: follow published official rules for traditional games, and permit separate experimental games. No universal governing ruleset covers every card game or variant. Reference register checked December 14, 2026:
- [2026 Poker Tournament Directors Association rules](https://www.pokertda.com/view-poker-tda-rules/) for tournament Hold'em procedures; [edition index](https://www.pokertda.com/poker-tda-rules/). TDA is an industry association, not a license or product endorsement.
- [Published Hold'em rules](https://www.pokerstars.com/poker/games/texas-holdem/) and [general poker rules](https://www.pokerstars.com/poker/games/rules/) for ordinary game mechanics.
- [Massachusetts Gaming Commission table game rules](https://massgaming.com/regulations/table-games-rules/) lists Blackjack 4.9.26; select a supported published standard variant from the complete rulebook before implementation.
- [Published five-card draw rules](https://www.pokerstars.com/poker/games/draw/) for competitive draw. Historical video poker paytable is a different game; choose an independently published exact reference only if retained.

These are source entry points, not a completed rules-conformance audit. At activation pin edition, clause references, source terms/attribution, local digital adaptations and independent fixtures. Do not reproduce full third-party rulebooks. No claim of official certification. Conflicting rules require founder selection of a specific published variant, not silent blending. Games are free virtual play; no purchasable stakes or cash-out.

## Shared mode interface

Each mode has stable modeId and rulesVersion, validated config, seat limits, setup, legalActions, applyAction, deadline transition, settlement, public/private projections and replay. Pure typed engine, independent of Firebase, renderer, model and transport. Inject server clock and secure RNG, deterministic fixtures. Command contains requestId, room/table/hand/version and allowed typed action. Server derives actor, verifies seat/turn/membership, validates version and commits authoritative state, events and ledger atomically. Exact replay returns same result; conflicting duplicate denied. No client/model/host determines shuffle, outcomes or chip changes. Deck and hidden hands never reach public views, OBS, chat or Stellar. Pin rules/config before session; no live edits. Standard mode rejects experimental fields. Separate stats by mode and rulesVersion.

## Traditional modes

**Hold'em:** no-limit high-hand profile proposed, 2–9 seats candidate. Standard 52-card deck, two private cards, five shared, best five ranks and kickers, ace-low straight, no suit tiebreak. Map heads-up button/blind order, betting streets, min raises/reopening, short all-ins, uncalled amounts, side pots, folded contributions, ties, odd chips, showdown/muck and uncontested pot to selected references. Free starting stack/blinds and level schedule configured before session. No rake or rank multipliers. Digital timers and disconnect/misdeal recovery explicitly disclosed product adaptations; no arbitrary redraw. Fixtures: board plays, kicker tie, wheel, heads-up, short all-in/reopening, multi-side pots, folded high hand, odd chip, early win, canceled round, exact chip conservation, retries and restart.

**Blackjack:** choose approved published profile (candidate natural 3:2, stand soft 17, no side bets). Confirm deck count, shuffle/shoe, peek/hole-card, dealer draw, natural vs split 21, hit/stand/double/split limits, split aces, surrender/insurance availability, push/bust and precise virtual payout. Do not combine incompatible variants. Use integer units and exact fractional payout policy, no rounding drift. Deterministic dealer, explicit simulation issuance/sinks, not Hold'em pot. Fixtures: naturals, multiple aces, soft/hard 17, pair split, double, split ace rules, surrender/insurance if supported, push, bust, shoe depletion, duplicate settlement and reconnect.

**Draw/video:** SP-05 audits actual old mode routes/config, holding controls, deck helpers and payouts. Competitive draw uses private five cards, approved betting/draw sequence, eligible showdown and competitive pot. Video poker uses independent hand evaluation and versioned published paytable; no competitive pot. Distinct IDs if both retained. Check held indexes, draw once, deck exhaustion, private replacements, ties and retries. Not established as playable in recovered source. Candidate after main modes; no V1 blocker.

**Rooms/tournaments:** private rooms free; invitations scoped, exact membership, ready/leave/rejoin and safe boundary seat changes. No paid chip replenishment. Free tournament candidate uses published Hold'em tournament procedure and declared digital structure, seating/balancing, blinds/levels, breaks, elimination, finish order, cancellation and refund of virtual escrow. No valuable prize. No host manipulation of outcome. Tournament implementation SP-21 remains conditional on stable regular games and scope approval.

## Stellar Sabotage — experimental original mode

Working title; separate opt-in casual rooms, clear modifier briefing and stats. Preserve traditional gameplay by using a dedicated mode adapter on a tested engine, not flags injected into official settlement. First prototype uses free equal ability allocations, finite charges, no purchases/AIC, no tradable rewards. Proposed initial effects:
- Shield: prevent one eligible hostile effect.
- Blackout: disable eligible ability use for a declared round, never normal turn controls.
- Time Warp: bounded extra decision time, same cap and rules for all.
- Wild Swap: server replaces an eligible own card from remaining deck in declared phase; no reveal of unseen cards.
- Double Trouble: optional later random replacement of one eligible target card, with shield/counter rules.
- Reverse and Power Thief: later complexity; explicit one-hop counter and bounded ownership; no loops.
- Chaos Round: choose a published modifier for the next hand, disclosed before ready/consent.

Start with Shield/Blackout/Time Warp if approved, then evaluate card-changing effects separately. Define exact action windows, eligibility, charge consumption, target consent by mode entry, priority (validate -> defenses -> effect -> consume -> publish result), conflict handling, cooldown, no-effect refund and reconnect behavior. No hidden-card data in attack events; RNG independent of LLM. Effects must preserve deck uniqueness and ledger invariants. No forced targeting of specific players from chat; anti-grief limits, opt-out/leave between rounds, no harassment. Stellar narrates verified outcomes and uses approved effects, never chooses advantaged player. Free viewer vote may choose next-round preset from eligible choices, one verified identity/vote, cutoff and deterministic tie handling, no paid vote weighting. No mid-hand rule changes. Playtest fairness, readability, fun and no runaway effects.

## Custom Game Workshop — founder concept

A host-facing game builder that creates original sessions without requiring coding. Use approved base mode and finite configuration/modifier catalog, not arbitrary user scripts, AI-generated executable rules, custom monetary paytables or arbitrary game-authority access. Three separate categories in lobby: Standard (published rules, allowed configuration only), Stellar Originals (SLAI-authored variants), Custom (host-authored templates clearly labeled nonstandard). Same underlying engine and identity, different versioned rule contracts.

Example presets: Friday Night Turbo (approved shorter clock, free stack, faster level schedule); Chaos Night (equal charges + Shield/Blackout, free vote for next round); Classic Friends (private room, standard rules, optional table theme). Official label only when config stays within approved standard profile. Custom sessions can change seat cap, approved free chip starting stacks, timed rounds, approved variant selection, allowed effects/frequency/charges, audience votes, themes and event announcer preferences. Never permit arbitrary odds/deck order, forced hidden-card disclosure, paid advantage or override of authorization, settlement or balance. Advanced custom card/score rules require new reviewed engine modules, not host scripting.

Workflow: choose base -> configure approved options -> validate compatible combination and caps -> preview plain-language rules/estimated duration -> synthetic test session -> save immutable template revision -> share invite/preset -> participants accept rules summary -> start. Template includes owner communityId, baseModeId/rulesVersion, schemaVersion, validated parameters, modifier IDs, version/hash, visibility, moderation state, timestamps. Server validates exact keys, bounds, mutually exclusive effects, capability compatibility and worst-case transition limits. Reject unknown/malformed values; no custom SQL/JS, HTML, URLs or dynamic tools. Pin revision/hash for entire session; updates create new revision for future sessions, migration/revalidation on engine upgrade. Revoked template cannot start new games; safe in-progress handling documented. Private preset save first; public discovery/sharing later with moderation, report/clone attribution and consent. Stellar may help translate natural-language ideas into a draft of allowed fields; no publish or change without host review, no hallucinated unsupported ability. Explain rules to all participants using exact pinned contract. Separate custom results from official leaderboards.

Acceptance: standard-game invariants unchanged, rejected unknown rules/script injection, invalid combos, repeated effects, charge/counter loops, private leaks, same config hash on all clients, no mid-hand edits, deterministic replay, caps and fallback. Start with one existing base and 3–5 allowed parameters; add catalog only after tests. Sabotage and Custom Workshop are **post-V1 experiments by default**; separate founder promotion after core free-play acceptance. No implementation approved now.
