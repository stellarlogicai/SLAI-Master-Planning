# Stellar Poker — player progression and nonmonetary rewards

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Validation: Existing planning contracts reviewed; mechanics and thresholds untested.  
Remaining Follow-Ups: approve first reward catalog, public-stat consent and anti-abuse rules.

## 1. Design intent

Reward friendly participation, learning the interface, community contribution and verified accomplishments, not money spent, repeated losses or long sessions. Progression is optional and should never create better cards, favorable odds, larger betting allowances or exclusive competitive abilities. Keep the [V1 scope baseline](17_V1_Scope_Freeze.md), [economics](16_Operating_Economics.md) and [game modes](13_Game_Mode_Contracts.md) authoritative. No requirement to implement a broad progression system for the first playable mode.

## 2. Separate domains

| Domain | Source of truth | Boundary |
|---|---|---|
| Free gameplay chips | Authoritative mode ledger | Gameplay only, freely replenishable, never purchasable or cash-convertible |
| AIC | Separate cosmetic wallet and catalog | Cosmetic only, never wagered or exchanged for chips/XP |
| Progress/XP | Verified qualifying events | Nontransferable, no monetary value, no conversion to AIC/chips |
| Achievements/titles | Versioned eligibility rules | Recognition; optional display |
| Cosmetic entitlements | Catalog and authoritative grants | Visual effects only; distinguish earned, free test grant and any separately approved purchase |
| Stats/leaderboards | Verified eligible game results | Privacy-aware, mode/rules-specific; not authoritative for outcomes |

No paid XP boosts, random paid packs, loss-recovery incentives, purchasable competitive privileges, daily streak penalties or rewards tied to monetary donations. Don't use reminders to pressure a player to return or continue gambling-like play. Achievement notifications respect mute and quiet settings. No redeemable prizes in initial scope.

## 3. Candidate progression catalog

| Feature | Proposed first examples | Delivery |
|---|---|---|
| Milestones | First completed eligible session, first successful reconnect/tutorial completion | Optional V1 after reliable stats |
| Community titles | First community event, host-approved volunteer recognition | Later; no voting on private traits |
| Levels | Modest deterministic experience from eligible diverse milestones; no loss or spend multiplier | Post-V1 default |
| Cosmetics | Fixed known badge/title or cosmetic grant for an approved achievement | Conditional after SP-20; no random draw |
| Personal statistics | Completed hands, wins/ties under defined denominators, mode/rules history | Public V1 candidate under SP-19 |
| Community leaderboard | Opt-in standings for specific approved mode/event and period | Candidate only after fair-play/privacy tests |

Example level thresholds and point values are intentionally not fixed before playtest. Favor finite milestones over an unlimited hands-played grind. No public rankings by losses, wagers or spend. Give casual and accessibility-mode players equal eligibility; never penalize disconnected players where a verified recovery/abort occurred. Do not require marketing, streaming or public profiles to play.

## 4. Data and processing contract

Conceptual records: `ProgressEvent` (eventId, productId, communityId, actorUid, modeId, rulesVersion, sourceRef, occurredAt, qualification); `AchievementDefinition` (id, version, eligibility rule ID, display metadata, visibility, grant reference); `ProgressAward` (awardId, actorUid, definitionVersion, evidenceRefs, status, awardedAt); `PlayerStats` (actorUid, mode/rules profile, period, counts, version, correction status). Visibility/consent is separate from eligibility. Avoid raw hand histories in profiles or model packets. Stable canonical UID, not nickname, ties rewards to account. Cross-community aggregation requires explicit product policy and user preference; never expose other communities by default.

Trusted committed result event → verify eligibility and finality → deduplicate by canonical event/definition → update bounded stats and grant once → publish privacy-filtered projection → optional Stellar recognition. Do not rely on client counters, chat claims, model output or renderer events. Use unique IDs, transactions or an idempotent outbox consumer, replay-safe rebuild and versioned rule definitions. Corrections append an audited adjustment/revocation rather than silently overwriting history. Grant ownership must be verified by catalog/loadout service. No new financial wallet required.

Separate standard Hold'em, blackjack, optional draw/video mode, Sabotage and custom rule namespaces. Private practice, synthetic/demo and aborted games excluded from competitive stats by default. Tournament statistics use approved final advancement results. For each statistic document numerator, denominator, tie/abort handling, eligible population, cutoff and displayed rounding; show insufficient sample or missing data rather than fabricated percentages. No global comparison across incomparable rule versions. A season reset never deletes personal history or forces renewed play.

## 5. Privacy, fair play and UX

Player can inspect personal progress privately, select visible titles, opt out of public standings and hide recognition. Public projection uses chosen display identity and only authorized fields. Account deletion/correction and community membership changes remove stale projections according to approved retention rules. Scope changes during a pending request must discard stale results. Moderators do not see unnecessary player history; Stellar only receives authorized milestones. Do not infer age, spending capacity, emotional state or private life from play patterns.

Award rules must be replayable and resistant to self-created accounts, repeated duplicate actions, demo sessions and manipulated client timestamps. Flag anomalies privately for human review under [moderation](19_Community_Safety_and_Moderation.md); no automated serious sanctions or arbitrary balance deductions. Eligibility rejection should be explainable. No rewards for reports filed, bans issued or inviting large numbers of people. Avoid performance comparisons that encourage repetitive wagering-like behavior.

## 6. Delivery and acceptance

PR-01 verified mode stats and profile privacy (SP-19); PR-02 deterministic milestone ledger and optional titles (conditional after SP-19/20); PR-03 opt-in leaderboards and broader progression (post-V1 unless explicitly approved). First friend beta can operate with session recap only. Public free-play scope retains profiles/stats per scope draft; XP and full reward engine are not release blockers. Founder confirms catalog before any reward-facing release.

Tests: duplicate result replay yields exactly one award; concurrent grants consistent; incorrect/aborted hand ignored; standard/custom standings isolated; ties and zero denominators correct; privacy toggle and account deletion update projections; other player/community denied; AIC and chips remain unchanged; earned cosmetic cannot alter game authority; no model-generated award; late correction replay stable; hidden-hand fields absent from public profile and OBS; all gameplay continues without progression service. Measure reads/writes and avoid progress notifications on every turn. Review actual beta feedback for enjoyment, accessibility and absence of pressure.

Potential shared capability: generic verified achievement definitions, evidence-based awards and privacy-aware summaries may later serve EducationOS or employee training. Educational competency, work performance and game statistics must remain separate domain policies; no universal score, hidden employee ranking or cross-product identity pooling. Promote only after a second proven use and explicit Core governance review.
