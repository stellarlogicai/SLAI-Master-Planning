# Product vision and community experience

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Original problem and renewed positioning

Jamie's friend manually deals poker on camera and Discord participants tell him what to do with their cards. The original browser game combined digital tables, streamer tools, Twitch chat participation and Acey. The relaunch should automate dealing, turns, settlement and presentation, so hosts can enjoy the social event rather than being the sole operator. A community entertainment game, not a casino or a general-purpose AI governance product.

Target users: private Discord communities, friends, Twitch creators and event organizers. Marbles on Stream is a useful conceptual reference for low-friction chat participation, creator-led events and customization; not evidence that particular paid-entry or charity arrangements are legal or supported. Validate with the friend before broader outreach. No promise of partnerships or demand.

## Participation paths

| Surface | Purpose |
|---|---|
| Netlify browser game | Full interactive play, lobby, profiles, cosmetics; no install needed |
| Downloadable desktop game | Shared gameplay with richer local rendering, model runtime, voice, local memory and streamer controls |
| Mobile browser | Responsive play or private hand companion |
| Twitch chat | Join and submit permitted actions to the same game; private-hand viewer for hidden-card games |
| Discord | Private poker nights, linked identity and command integration; voice conversation can remain in Discord |
| OBS | Public-only broadcast view with Stellar, table and event graphics |

Desktop packaging is an architectural candidate, not a requirement for all players. Shared web code via Electron or equivalent should be evaluated before separate native game implementations. A web app or installable PWA is an optional lightweight path. Windows-first streamer support is a proposal; test hardware and distribution before selecting. No requirement for each player to run an LLM. Discord should be a first-class use case because of the product's origin; exact first integration order is a validation decision.

## Example experience

Host signs in, creates private room, chooses rules and cosmetics, optionally links Twitch/Discord and starts a session. Friends join with invitation and verified identity. Each sees their own hand and allowed actions; everyone sees the same public table. A streamer can use an OBS overlay without exposing their private client. Stellar welcomes viewers, narrates verified public events, handles routine questions and assists moderation. The game works if the model or avatar fails. Hosts can mute, pause personality or override moderation within authorized scope.

Open-hand games such as appropriate blackjack variants may permit chat-only play. Texas Hold'em/five-card draw require an authenticated private hand view. No public whisper replacement that exposes hidden cards. Twitch Extension is a possible later in-page private interface after platform review; companion page first. Whispers are unreliable and should not be required. Synchronize by hand ID, table version and deadlines, not video timing; consider broadcast delay. One player identity across website, chat and desktop, with one canonical command path.

## Scope

The feature inventory below preserves product direction; the [V1 scope baseline](17_V1_Scope_Freeze.md) and [slice board](10_V1_Slice_Board_and_Acceptance.md) govern proposed release inclusion and sequencing. Private friend beta is a smaller supported subset than public free-play V1. Neither is authorized by this document.

First prove a single complete free-play mode with friends, then restore validated blackjack/poker variants, streamer/Discord commands, profiles, stats, leaderboards, private lobbies and cosmetics. Original tournament/AI-player ideas are recoverable candidates, not mandatory first release. Do not add cash-out, purchasable betting balances, spectator wagering, paid-entry tournaments, broad AI governance or unrelated mobile admin applications. Charity-event planning is preserved separately. No launch date established.

## Success measures

Track completed hands, invalid action rejection, reconnect recovery, private-card isolation, repeat community sessions, ease of joining, host workload reduction, visible animation performance, OBS frame drops, response latency and per-active-community operating cost. Test with actual users, including those using keyboard/mobile and slow connections. Do not incentivize extended betting or spending; avoid manipulative monetization. Founder approves the visual benchmark and release.
