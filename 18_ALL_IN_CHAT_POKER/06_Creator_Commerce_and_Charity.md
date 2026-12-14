# Creator commerce, AIC and charity events

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Operating model

See [operating economics](16_Operating_Economics.md) for illustrative costs and revenue scenarios, measured budget gates and assumptions. No pricing or spending approved.

## Commercial boundary

AIC (All-In Chips) is the original cosmetic currency, as Jamie clarified. Distinguish purchased cosmetic credits from free, nonredeemable gameplay chips. No conversion, sale, cash-out, wager of AIC or valuable prizes tied to hands/predictions in initial game. Free replenishment without paywall or disadvantage. Cosmetics may be sold directly or through AIC once approved; no randomized paid rewards, artificial scarcity pressure or misleading pricing. Historical storefront mentioned AIC packs; old price examples and checkout code are not approved pricing/payment design. Separate ledger, entitlement grants, refunds/reversals, idempotent verified provider events and user receipts. Legal and processor approval required before enabling purchases; do not assume Stripe or ServicesOS merchant setup permits gaming-related commerce. No financial flows approved here.

Potential revenue: chip/card skins, player frames, nameplates, avatar rings, effects, Stellar outfits, bundles, streamer branding and optional premium creator tools. Prior illustrative pack prices $4.99 player / $7.99 Stellar / $14.99 streamer / $49.99+ custom branding were suggestions only; validate costs, demand and provider fees. No forecasts or commitments. Measure net sales after refunds, fees, creator share, tax and asset support, infrastructure and founder QA; local AI reduces centralized inference, not all costs.

## Creator partnerships

Founder proposed sponsored streamers receive custom graphic sets. Potential Standard, Affiliate, Partnered, Sponsored program (not approved tiers). Creator-approved brand kit, custom Stellar outfit, table/chips/card backs/frames/nameplates/avatar rings, effects, music/audio and OBS. Creator collections purchasable with AIC; optional referral/revenue attribution and revenue share based on agreed eligible net purchase revenue, not wager outcomes. Verify creator trademarks/content licenses, contracts, ad/sponsorship disclosures, payout/tax requirements, refund reconciliation, attribution and termination rights. No sponsor outreach or cash commitment. Validate first with existing community use rather than buying audience. Potential future GrowthAI Creator Studio connection; no dependency.

## Charity concept — founder intent and gated alternatives

Jamie proposed charity poker tournaments with mandatory minimum donation to enter; participants use chips with no value, winner chooses charity, streamer receives all donations and handles transfer to the charity; game only receives donation confirmation/eligibility. SLAI does not take custody, disburse the pot or receive a share. Jamie also proposed viewers donating to back/predict winners, referencing streamer community events such as Marbles on Stream. Preserve these concepts; do not assume they are legal merely because streamers accept donations or winner receives no personal cash.

Initial safer proposal: free entry, independent voluntary donations with no rewards/advantage linked to donations, no paid prediction bets, optional free predictions without valuable prizes, verified fundraising totals, Stellar milestone announcements and commemorative cosmetics not tied to wagering outcomes. Prefer approved provider sending money directly to verified nonprofit where possible. Sponsor-funded designated-beneficiary format is a later candidate subject to review. Streamer-managed funds carry nonremittance, misrepresentation and receipt/tax risks. Never describe a payment to streamer as tax-deductible donation without proof. Label fundraiser organizer, beneficiary and payment destination, totals source and distribution status accurately; no SLAI claim of verified transfer absent evidence.

Required-donation entry, winner-directed donation pool and spectator donation-linked competition remain disabled pending written review of exact rules, jurisdictions, fundraising/consumer protection, platform permissions and processor acceptance. No design to bypass law via noncash tokens or routing money through streamers. If ever approved, minimize donation confirmation data (provider event ID, authorized event, verified participant, eligibility/status, timestamps; not card details), signed/idempotent events, refund/reversal policy, organizer obligations and transparent proof/reporting. Do not build required-payment gates before approval. Free participation and independent donations remain separate. No automated recipient transfer by SLAI.

## Deferred real-money gaming

Founder explicitly agreed to wait. Future regulated real-money gaming only as separately authorized lane; consider licensed operator partnership rather than SLAI directly operating. No implementation, wagering rails, deposits/cash-out, payout integration, licensing application or partnership authorized. Jurisdiction-specific counsel, licensing, age/identity/geolocation, responsible gaming, AML, fairness/security certification, financial audit, platform/provider permissions and legal entity risk separation before activation. Keep ServicesOS unaffected.

Legal questions to reverify at activation, not conclusions: Missouri Revised Statutes §572.010 definition of gambling/value, Missouri Gaming Commission charity-poker guidance, other participant jurisdictions, Twitch gambling/extension/fundraising policies, Discord rules, payment processor restrictions. Reference starting points: https://revisor.mo.gov/main/OneSection.aspx?section=572.010 ; https://www.mgc.dps.mo.gov/ ; https://safety.twitch.tv/ ; https://stripe.com/legal/restricted-businesses . No legal opinion obtained. Marbles reference is inspiration, not proof of permission.
