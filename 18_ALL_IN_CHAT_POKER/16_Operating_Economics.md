# Stellar Poker operating economics and commercial hypotheses

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: stellarlogicai/Stellar-Poker  
Related Commit: protected archive 57b42508f4f431f002212a12fe96440be1b0a36c  
Validation: Planning and source-reference review only; no application tests or deployments.  
Remaining Follow-Ups: explicit activation, recovery audit, founder decisions and implementation validation.

## Financial boundary

No approved spending or pricing. Local AI reduces centralized inference but does not eliminate cloud state, transfer, support, asset production, testing or founder time. No dependence on ServicesOS revenue or production quota; measure independent costs. AIC is cosmetic-only, gameplay free, no cash-out/paid advantage, no donation-required play. Paid marketplace/creator revenue share subject to counsel, platform and processor approval. See [commerce](06_Creator_Commerce_and_Charity.md).

## Cost drivers and sources

Public reference pages checked December 14, 2026: [Firebase pricing](https://firebase.google.com/pricing/), [Firestore billing](https://firebase.google.com/docs/firestore/pricing), [Firestore usage limits](https://firebase.google.com/docs/firestore/quotas), [Netlify pricing](https://www.netlify.com/pricing/), [credit-based metering](https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/how-credits-work/) and [Netlify billing FAQ](https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/billing-faq-for-credit-based-plans/). Exact region, edition, plan, account status, quota and pricing must be rechecked at activation; do not assume legacy hosting plan or current free tier. Netlify shared credit pools can affect other projects; isolate or reserve capacity so Stellar Poker never jeopardizes ServicesOS. No live billing configuration changed.

Monthly drivers: active communities × sessions × duration × hands/hour × state transitions/hand; actual transaction document reads/writes, listener fanout incl OBS/spectators, retries/index entries/reconnects; auth, Functions invocations and compute, scheduled jobs, logging/monitoring, storage/indexes/backups, CDN/asset downloads, installer and updates, selected model distributions, optional provider tokens/TTS, domain/cert/signing, support/moderation, art/rigging/rights, refunds/fraud, payment fees and creator share. Treat founder labor and AI subscriptions as costs even if cash expense low. Track total and per-product contribution.

## Worked usage model (hypotheses, not forecast)

Assume each community holds four two-hour sessions/month, 30 hands/hour, 20 accepted transitions/hand, five document writes and ten billable document reads per transition (including modeled listeners; actual fanout may be much higher). Exclude free quotas and extra operations; illustrative assumed $0.06/100k reads and $0.18/100k writes, not a confirmed region quote.

| Monthly active communities | Transitions | Reads | Writes | Example read/write subtotal |
|---:|---:|---:|---:|---:|
| 10 | 48,000 | 480,000 | 240,000 | $0.72 |
| 100 | 480,000 | 4,800,000 | 2,400,000 | $7.20 |
| 1,000 | 4,800,000 | 48,000,000 | 24,000,000 | $72.00 |

Formula: reads/100k × assumed rate + writes/100k × assumed rate. This is NOT total hosting cost. A high spectator count, rejoin reads, indexes, functions, rate abuse, actual write amplification and retained data can substantially change it. Benchmark with 2/6/9 seats, 0/10/100 observers, concurrent tables, retries and realistic session cadence. Do not assume each chat line causes DB writes; bounded public projections, coalescing where safe, ephemeral presence, scoped listeners and rate limits. Never weaken audit/atomicity for savings.

Transfer examples: 1,000 users downloading 8 MB default graphics once = ~8 GB decimal; 1,000 downloads of a 2 GB selected model = ~2 TB, before repeated downloads/updates. Host installer/models separately with authorized distribution rights and measured egress; do not bundle weights on every update or route massive downloads through shared Netlify quota. Content hashes, lazy load, cache, resumable verified selected downloads; approved model-source links where suitable. Backups opt-in, bounded versions/size/retention; no model files or raw transcripts. No remote inference for rule questions/event templates; optional remote budget separately metered from AIC and ServicesOS credits, disabled by default. Estimate provider cost as input/output tokens × rates, plus retries and TTS units, reserve/cap before call; no automatic paid escalation.

## Revenue model and break-even

Free basic gameplay and hosting. Candidate approved cosmetic sale (AIC or direct), curated visual packs, creator collections/revenue share, optional premium noncompetitive creator tools, commissioned branding. Do not sell better odds, abilities, seats or gameplay chips. Historical prices and prior illustrative packs remain unapproved. Test willingness to pay after friend/community beta, not assume conversion. No forced subscription or random paid packs. Creator-share contract based on eligible net cosmetic sale after agreed deductions, attribution/refunds/tax rights and payout review; not wagering.

Illustration only: 1,000 active players × 5% monthly buyers × $10 average cosmetic spend = $500 gross; assumed 8% fees/refunds ($40), 20% share of remaining eligible revenue ($92), $100 direct monthly operations gives $268 before fixed costs, labor/tax/asset work. At 2% buyers: $200 gross, $16 deductions, $36.80 share, $100 ops = $47.20 before fixed costs. Rates and conversion are hypothetical, no sponsor or provider deal. If all sales creator-attributed, model contribution per $10 = $10×.92×.8 = $7.36 before variable ops; $100 fixed operating cost / $7.36 = 14 purchases rounded up (ignores variable ops and other costs). Model one-time artwork recovery over expected pack sales; include refunds and support, avoid treating gross receipts as profit. No forecast or sales target promised.

## Budget gates

At activation set founder-approved monthly cash cap and per-feature limits; project-specific usage dashboards and alerts at proposed 50/75/90%, rate limits and quotas, paid remote off by default, restrict optional downloads/features if approaching budget. Alerts alone not hard spend caps; choose explicit admission controls, provider budget controls and safe service behavior, preserve in-progress game correctness. No automatic purchase/upgrade, avoid shared production credit depletion. First beta record actual cost per active table-hour, per completed hand, per active community, bytes/model download, storage/retention, inference route counts, support hours and OBS resource load. Re-estimate development hours after audit/art benchmark; prior 175–325 productive-hour estimate is historical and not a current forecast; it excluded uncertain scope/external approvals. Re-estimate after SP-00/02/09 for the approved candidate scope. Commercial gate SP-C1/C2 only after review, rights, cost evidence and unit economics. No price lock before measured costs.
