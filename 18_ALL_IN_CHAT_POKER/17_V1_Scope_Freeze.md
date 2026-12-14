# Stellar Poker V1 scope baseline and release freeze gate

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: stellarlogicai/Stellar-Poker  
Related Commit: protected archive 57b42508f4f431f002212a12fe96440be1b0a36c  
Validation: Planning and source-reference review only; no application tests or deployments.  
Remaining Follow-Ups: explicit activation, recovery audit, founder decisions and implementation validation.

## Scope authority

This completes the previously identified planning gaps but is a proposed freeze, not founder-approved implementation or release. ServicesOS priority one. All slices remain parked. Official/published traditional rules direction and custom/sabotage concept are founder decisions; exact variants, final V1 inclusion, visual choices and prices need acceptance. This document supersedes earlier conflicting proposed V1 lists only as a recommended boundary pending founder approval. Do not quietly expand scope. See [mode contracts](13_Game_Mode_Contracts.md), [streamer control center](14_Streamer_Control_Center.md), [character bible](15_Stellar_Character_Bible.md), [economics](16_Operating_Economics.md), [slice board](10_V1_Slice_Board_and_Acceptance.md).

| Gate | Recommended required scope |
|---|---|
| Internal vertical slice | one supported Hold'em profile, pure rules + verified settlement, isolated emulators, two clients and private hands |
| Private friend beta | browser/mobile companion, private rooms, host onboarding/controls, Discord workflow, public OBS view, default graphics, deterministic Stellar, reconnect and full game without live commerce |
| Public free-play V1 candidate | tested Hold'em and blackjack, secure browser and desktop host, Twitch/Discord/OBS, polished 2D character/voice/captions, local optional model selector and memory, profiles/stats, default/optional cosmetic loadouts, accessible UI, measured security/performance and founder acceptance |
| Conditional V1 | free tournaments, verified draw/video mode, optional encrypted backup, extra outfits/graphics, broader public room discovery. Include only if approved and gates met; otherwise post-V1. |
| Later | Sabotage, Custom Game Workshop, AI opponents, public preset discovery, 3D character, Twitch Extension, advanced creator program, extra modes |
| Separately gated commercial | paid AIC purchases/creator contracts/branding revenue, approved free-entry fundraising tools; no assumed legality or provider permission |
| Explicitly excluded | real-money wagering, purchased stakes, cash-out, donation-required play or prediction wagers, Helm/AI code execution, cross-product production dependencies |

AIC ledger/catalog and nonmonetary entitlement test grants may be V1; paid checkout not required. Desktop local inference optional, deterministic host must always work. No hidden-card strategy advice. Browser players do not install model. Preserve original features in backlog even if not initial release. Friend beta consent and availability unconfirmed. No scheduled launch.

## Conditional voice extension

Founder requested local listener and streamer-only essential audio. Optional basic push-to-talk local STT and verified public/private output separation are recommended V1 candidates, conditional on [voice adapter](18_Stellar_Voice_and_Private_Audio.md) prototype, privacy/OBS tests, resource measurements and final scope approval. Wake word and continuous conversation later by default. Text fallback required; no microphone requirement for play. No expansion of shared Core V1.

## Definition of done and decision register

Before activation: confirm historical source/rights/secret/backup audit, resources and exact protected repo. Before SP-02/03/04: select published rules versions and digital adaptations; before SP-09: approve reference scene and character; before SP-13/15: confirm desktop runtime/model benchmark and licenses; before SP-20: approve cosmetic scope and budget; before SP-22: freeze supported modes, integrations, platforms, backup and tournament scope. Founder approval required for scope reductions/additions. No speculative infrastructure or broad extraction. Use versioned Core interface only if proven and released; ServicesOS untouched.

Release requirements: independent rules/settlement fixtures and fuzz; secure shuffle, exact identities, private/public isolation, concurrent and retry/restart tests; emulator/security/negative tests, actual browser/mobile/desktop/OBS validation, stable graphics and local model fallback; build/lint/typecheck/CI, secret/asset provenance review, documented cost budget and provider/platform terms, signed packaging as applicable, rollback/incident plan, manual founder and community beta evidence, no P0/P1 blockers, explicit release approval. Exact commands/results and known limitations in current-state/finish-board. No claim that documentation, archive hashes or a passing build equals playable/released V1.

## Post-V1 experiments

Sabotage and Custom Workshop use independent opt-in mode namespaces and immutable rules versions, tested effects and free equal access. No modifying standard rules or adding arbitrary scripts. Begin with bounded preset builder before public sharing or advanced new rules; natural-language assistance only drafts validated config for host review. Separate leaderboards and consent. New task IDs after activation (proposed SP-X1 Sabotage mechanics, SP-X2 custom preset builder, SP-X3 optional sharing/AI-assisted drafts). No dependency on V1 or paid store. Record experimental playtest outcomes before expanding. Preserve founder idea now, not a new active build.

Planning closure: baseline specs now exist for product, recovery, architecture, intelligence, visuals, game rules, onboarding, character, economics and scope. Remaining uncertainties need evidence and founder decisions, not endless paper planning. First future task SP-00 only, no code or delegation until explicit approval. Follow SLAI operating method and current-state rules. Re-estimate based on actual recovery and workload. No new roadmap ranking.

## Additional planning closure references

- [Community safety, moderation and fair play](19_Community_Safety_and_Moderation.md)
- [Player progression and nonmonetary rewards](20_Player_Progression_and_Rewards.md)
- [Desktop installation, local runtime and updates](21_Desktop_Installation_and_Updates.md)
- [Community engagement and reusable event intelligence](22_Community_Engagement_Engine.md)
- [Launch, beta validation and operational support](23_Launch_and_Operational_Support.md)

These drafts clarify acceptance, not scope expansion. Required safety, desktop integrity (if supported) and launch readiness are gates; expanded rewards and engagement remain optional/post-V1 by default. Founder freeze acceptance and activation remain pending.
