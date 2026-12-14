# Stellar Poker — ALL-IN-CHAT-POKER revival planning

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (private, parked recovery archive); historical source `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Purpose and authority

Preserve the December 13, 2026 founder brainstorming and source-based recovery audit as one canonical future-project lane. ServicesOS remains priority one. This is not authorization to code, buy assets, contact creators, deploy, collect money, or alter the historical repository. No change to the existing priority ranking. Jamie selected Stellar Poker as the revival name on December 13, 2026. Commercial name/trademark clearance is pending. Keep this existing planning folder path for stable links.

Jamie originally built a website-based poker game because a friend hosts poker nights by pointing a camera at a physical table, dealing manually and taking players' instructions over Discord. The aim is to remove the administrative burden while keeping the social experience. The friend is a possible first beta tester, not a committed customer. Streamers, Discord groups and friends should be able to play together without requiring a public broadcast.

The original game and Acey are the recovery scope. Helm is separate research; Jamie recalls it may have been an early form of Anti-CheatOS, but that lineage is not verified. Jamie recalls a deletion incident; source history confirms substantial implementation differences, not the exact cause or last working version. Preserve all surviving history. Do not import the unrelated Helm platform.

## Updated recovery checkpoint (December 13, 2026)

[Stellar Poker repository](https://github.com/stellarlogicai/Stellar-Poker) now contains a verified **45-file historical reference archive**, committed as `57b42508f4f431f002212a12fe96440be1b0a36c`. The preferred recovery source is January 9, 2026 `3da6541ea6fa9c0e142f32bef072acda7c96cae8`, immediately before the large server reduction. It supersedes December 28 as the first forensic candidate; older docs' historical commit references are retained as evidence, not the current preferred baseline. See [recovery manifest](https://github.com/stellarlogicai/Stellar-Poker/blob/main/RECOVERY_MANIFEST.md) and [historical audit](02_Historical_Audit_and_Recovery.md). Archive only; not runnable, no application validation. Texas Hold'em and blackjack have separate surviving modes; video poker/five-card draw helpers and controls also survive, standalone play not verified. Preserve mode-specific payouts rather than assuming every payout is a Hold'em pot.

## Decisions and distinctions

Founder direction: modernize rather than reproduce the old visual quality; migrate to Netlify and Firebase; support browser play and downloadable streamer experience; keep chat participation and private hands; evolve Acey toward Stellar; prefer anime-style 2D character first; optional selected-model downloads, local streamer memory and cloud personality backup; customizable outfits/chip skins/frames/nameplates; AIC is cosmetic currency; defer real-money wagering; explore streamer-managed charity events and sponsored creator graphic sets.

Planning recommendations, not final contracts: shared TypeScript engine, React web/desktop shell, Firestore-first authority, optional RTDB presence, local inference runtime, opt-in encrypted backup, separate virtual gameplay chips, free-entry fundraising initially, creator revenue share and model tiers. Exact framework, rules, licensing, prices, partnerships and launch conditions require validation and founder approval.

## Scope and execution authority

[17 — V1 scope baseline](17_V1_Scope_Freeze.md) controls the proposed release boundary; [10 — V1 slice board](10_V1_Slice_Board_and_Acceptance.md) controls sequencing, dependency and acceptance gates; [23 — launch and support](23_Launch_and_Operational_Support.md) controls stage-specific operational evidence. Earlier conceptual phases and feature lists are historical direction, not competing commitments. Final founder acceptance and implementation activation remain separate and pending. ServicesOS remains priority one.

## Document map

- [Product vision and community experience](01_Product_Vision.md)
- [Historical audit and recovery sources](02_Historical_Audit_and_Recovery.md)
- [Game and cloud architecture](03_Game_and_Cloud_Architecture.md)
- [Stellar local intelligence and memory](04_Stellar_Local_Intelligence.md)
- [Art direction and cosmetics](05_Art_Direction_and_Cosmetics.md)
- [Creator business model, charity and compliance](06_Creator_Commerce_and_Charity.md)
- [Roadmap, acceptance gates and risk register](07_Roadmap_and_Validation.md)

- [Modernization implementation contract](08_Modernization_Implementation_Contract.md)
- [SLAI Intelligence reuse contract](09_SLAI_Intelligence_Reuse_Contract.md)
- [V1 slice board and acceptance](10_V1_Slice_Board_and_Acceptance.md)

These new implementation-planning documents expand the existing conceptual roadmap. They pin the inspected ServicesOS Assistant source and define product-neutral reuse boundaries, modern engineering rules, release gates and controlled slices; no activation or extraction authorized.

- [Visual art bible and interface design](11_Visual_Art_Bible_and_Interface_Design.md)
- [Graphics asset production and visual QA](12_Graphics_Asset_Production_and_QA.md)

The visual contracts elaborate SP-09, SP-17, SP-20 and SP-22: approved reference scene first, 2D character design, mode-specific tables, reusable cosmetic templates, historical asset metadata inventory and performance/visual QA. Proposed palette and budgets are not final approval.

- [Game mode contracts, Sabotage and Custom Workshop](13_Game_Mode_Contracts.md)
- [Streamer control center and onboarding](14_Streamer_Control_Center.md)
- [Stellar character bible](15_Stellar_Character_Bible.md)
- [Operating economics](16_Operating_Economics.md)
- [V1 scope baseline and freeze gate](17_V1_Scope_Freeze.md)

Founder direction December 14: published standard rules for traditional games; separate Sabotage and custom-game concept. Post-V1 experimental defaults, no paid abilities or arbitrary code. Planning closure: specifications 01–23 document the identified topics; final scope acceptance, actual rules verification and activation remain pending.

- [Stellar voice listener and private audio](18_Stellar_Voice_and_Private_Audio.md) — game adapter for the [shared SLAI Voice Engine](../15_SLAI_Platform_Core/SLAI_Voice_Engine_and_Communication_Intelligence.md); optional V1 candidate subject to routing and hardware tests. No activation.

## Final five planning specifications

- [Community safety, moderation and fair play](19_Community_Safety_and_Moderation.md)
- [Player progression and nonmonetary rewards](20_Player_Progression_and_Rewards.md)
- [Desktop installation, local runtime and updates](21_Desktop_Installation_and_Updates.md)
- [Community engagement and reusable event intelligence](22_Community_Engagement_Engine.md)
- [Launch, beta validation and operational support](23_Launch_and_Operational_Support.md)

These planning drafts refine existing slice gates without activating them. Basic safety and operational readiness apply to supported V1 features; advanced progression, engagement and shared-module extraction remain optional or post-V1. Final V1 scope and founder acceptance remain pending. ServicesOS remains priority one.

## Shared-platform relationship

Potential future reusable components: local SLM lifecycle, event-driven personality, scoped memory and moderation, audio/animation, creator branding and QA tools for GrowthAI Creator Studio, SLAI Assistant, SLAI Intelligence and Forge. See [GrowthAI](../05_GrowthAI/), [Platform Core](../15_SLAI_Platform_Core/), [company engineering method](../03_SLAI_Company/SLAI_AI_Assisted_Engineering_Operating_Model.md), [SLAIOS](../04_SLAIOS_Internal/) and [AntiCheat research](../10_AntiCheat_Security/). Game must run independently; do not require those future products or share production data/credentials. Verify rights to source, artwork, models, voices and other assets before commercial reuse.
