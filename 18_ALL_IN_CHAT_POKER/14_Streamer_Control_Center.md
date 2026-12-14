# Streamer control center and onboarding

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: stellarlogicai/Stellar-Poker  
Related Commit: protected archive 57b42508f4f431f002212a12fe96440be1b0a36c  
Validation: Planning and source-reference review only; no application tests or deployments.  
Remaining Follow-Ups: explicit activation, recovery audit, founder decisions and implementation validation.

## Product goal

A host can run a private Discord poker night or Twitch event without manually dealing, tracking chip balances or watching multiple admin tools. The desktop companion adds local Stellar, OBS, audio and model controls; a browser-only host can still run a complete game. No mandatory Twitch account, desktop download or AI model for ordinary private players. See [visual art bible](11_Visual_Art_Bible_and_Interface_Design.md).

## First-run journeys

Host: create account -> choose private friends or broadcast room -> select standard mode and approved config -> invite players -> verify readiness/private hands -> optional connect Discord/Twitch -> optional public OBS preview -> choose default Stellar tone/volume -> start game. Guided setup shows progress, skip optional integration/model, explains safe public capture and free chips. Do not demand unrelated business/branding data. Preserve incomplete setup with exact state, no fake connected/ready. Offer sample room with synthetic users, clearly not live. Returning host sees resume existing session or create new, never automatically starts a room.

Player: join link/code -> sign in/link identity if using chat -> read rules and privacy summary -> choose seat/readiness -> receive only own hand -> submit valid actions via web or chat -> confirmed result. Private companion remains usable on phone, no required stream video. Show reconnect/spectate/room-full/expired invite/identity conflict honestly. No display-name linking. Guest account candidate only with canonical auth and abuse controls. Viewer can spectate without access to private data; chat participation requires exact linked identity and permission. No automatic posting or join on OAuth connection.

## Control center surfaces

| Area | Controls and authority |
|---|---|
| Session dashboard | active mode/version, room state, seats, turn and event log, readiness, connection, start/pause between hands/end confirmation |
| Game setup | approved standard profile, free stack/timer/seat config; original/custom presets only when promoted; lock on start |
| Players | invites, seats, verified account status, spectator/readiness, approved moderation; no arbitrary chip/deck edits |
| Stellar | persona preset, approved tone, voice, captions, outfit, event verbosity, model status, pause/mute, sample line |
| Broadcast | copy revocable public overlay URL, OBS scene/transparent crop, public preview, camera/caption zones, test events |
| Integrations | Discord/Twitch connect/revoke, exact permissions, linked IDs, event health, command list, retry status |
| Visual studio | theme and cosmetic preview, valid ownership, apply at safe boundary, quality/motion settings |
| Events | free tournament setup/status after approved slice, attendance, recap, later custom modes and separately gated charity |
| Insights | verified rounds/players/returning community stats, moderation log, resource/performance and cost indicators |
| Settings | account/privacy, memory review/export/delete, optional encrypted backup, model downloads, accessibility and support |

One coherent navigation shell; primary action reflects current game state. Avoid generic SaaS dashboard clutter. Separate local host configuration from authoritative cloud session state. Confirm consequential actions, display persistence/provider acknowledgment, disable conflicting in-flight operations. Model manager shows selected model's verified license, size, RAM estimate and download progress, cancel/rollback, deterministic fallback. No all-model download. Host controls cannot bypass engine or membership. Moderators have least-privilege roles, no ownership/payment/model administration. Platform ban actions separately scoped, serious or ambiguous moderation human-approved.

## Voice control and audience routing

See [voice listener/private audio](18_Stellar_Voice_and_Private_Audio.md) for optional local PTT, safe moderation confirmation, public/private/silent channels, headset/OBS route test and private text fallback. Wake word and advanced interruption later subject to performance/approval.

## Reliability and acceptance

Before stream: test overlay public-only, integration status, synthetic sample deal, voice/caption, model resource load, no private cards in captured region. OBS works independently of private browser and local model; disconnect does not abort authoritative game. During game show backend-confirmed action and current version; stale commands reject and refresh, reconnect restores seat and own hand. Host outage: durable deadlines continue under disclosed policy; no secret local authority. After game: final verified results, optional summary, explicit end and memory consent. No fabricated stats. Data retention and role/permission scope explicit.

Acceptance: host creates private room and friends play full hand without instructions or Twitch; Discord and Twitch integration commands produce same server-validated actions as UI; browser-only fallback; correct permissions on revoke, two rooms and A/B/A switch; public OBS capture never includes private cards; desktop model failure leaves game working; screen reader/keyboard/mobile behavior; actual friend beta with consent. Custom Workshop later uses builder/preview/save/publish workflow in [mode contracts](13_Game_Mode_Contracts.md), not a V1 dependency. Map to SP-10–14/16–19/23; no extra activation.
