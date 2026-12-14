# Game and cloud architecture

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Proposed stack and trust model

Founder requested Netlify and Firebase. Recommended React/TypeScript web UI, desktop shell sharing UI and contracts, pure TypeScript game package; Firebase Auth, Firestore authority, trusted Cloud Functions or equivalent service, optional RTDB presence/public projection, Storage for versioned assets and encrypted backups. Netlify hosts website and deployment previews; use durable scheduling and verified backend transport rather than assuming process lifetime or WebSocket support. Validate current platform contracts, quotas, costs and permitted use at activation. Independent game dev/staging/prod projects and credentials; no ServicesOS production data, payment account or security-rule reuse without review.

Browser, desktop, Twitch and Discord all call the same authenticated command processor. Server resolves canonical UID and table membership from verified identity, not supplied display name/channel. Streamer is authorized for own room, not game outcomes. Server generates deck with cryptographically secure unbiased shuffle and records versioned hand state. All allowed actions computed from authoritative rules. Local Stellar, clients and OBS are untrusted. No secret cards, future deck or privileged credentials in model context or shared projections.

## Data contracts (conceptual)

- users/{uid}, externalIdentities/{provider+id}: verified unique account linking, preferences and consent.
- communities/{id}, memberships, room ownership, moderation roles/settings.
- tables/{id}, seats, publicState, events: public-safe facts, version, pot, turns, board, revealed cards only when permitted.
- gameAuthority/{tableId}: server-only deck, private full state and turn deadline.
- privateHands/{tableId+handId+uid}: only corresponding authorized player and server; revoke stale membership and handle reveal rules.
- actions/{id}: unique request, actor/table/hand/version, result, idempotency key.
- gameplayWallets/{uid} and transactions: freely replenishable virtual gameplay balances; no conversion to AIC, purchases, transfer for money or cash-out.
- cosmeticWallets/{uid}, AIC ledger, catalog, entitlements/loadouts: separately authorized cosmetic purchases; no links to game stakes or outcomes.
- tournaments, creator profiles, optional moderation incidents, audit and backup metadata. Final nesting and access patterns to be designed; no schema migration approved.

Firestore transactions atomically validate action/version, update game state and chip deltas and append idempotency/settlement evidence. Use deterministic event IDs and outbox for asynchronous projections and Stellar events; no duplicate external effect. Don't write external API calls inside retried transactions. Public and private projections must be derived from one authority and avoid exposing hidden state. If RTDB used, it is a nonauthoritative projection/presence layer, with monotonic version and recovery. Use server-side clock, durable deadlines, idempotent scheduled action and restart recovery. Timeout policy explicit, not based on client or OBS delay. Reconcile every completed or aborted hand; define chip issuance/sink, escrow, refunds and conservation rules per mode. No negative balances, double settlement or cross-room commands. Avoid Firestore hotspots and listener fanout; measure before optimizing.

## Integrations and presentation

Twitch OAuth and verified account linking, EventSub/webhook plus chat API candidate instead of permanently connected tmi.js; validate scopes, signature, retries, event IDs, revocation, rate limits and subscription lifecycle. Discord bot/interaction path also scoped, signed and rate-limited. Only current platform-approved permissions; no arbitrary admin access or ability to deploy from chat. Support both commands and buttons through same validation. Private companion page uses authenticated owner-specific hand listener; future Twitch Extension requires platform approval, not a prerequisite. No hand data in public responses, OBS URL, logs or shared chat. Optional private streamer's own view separate from capture view, tested against accidental broadcast.

Netlify deploy previews, Firebase emulators, test accounts, no production payment. Shared web/desktop UI using React + lightweight animation; desktop packaging and code signing/update safety evaluated separately. Web/mobile no local model requirement. Offline only for local presentation/practice if later approved, never fake cloud multiplayer or balances. Graceful reconnect shows last known version and disallows stale actions until resync.

## Required tests

Full deterministic fixtures for rank/ties/all-ins, side pots/short stacks, turn order, timeouts, blackjack rule variants, refunds, deck uniqueness and integer accounting; fuzz invalid transitions; concurrency and retry; two independent tables; duplicate/malformed chat events; role, private cards and revoked identity denial; server restart/deadline; OBS redaction; no AI provider and renderer failure; measured read/write/fanout cost. Server admin SDK bypasses rules: enforce authorization at each handler and least-privilege IAM. Fail closed on unknown roles or missing state. No gambling/charity payments in first release.
