# Stellar Intelligence — ServicesOS reuse and product boundary

Document Status: Complete planning draft — founder acceptance pending  
Implementation Status: Parked / not authorized for coding  
Last Updated: 2026-12-13  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Related Commits: recovery archive `57b42508f4f431f002212a12fe96440be1b0a36c`; original source `3da6541ea6fa9c0e142f32bef072acda7c96cae8`; ServicesOS reference `e01db4e3537f3f574afbc074b40d3bc6206f527c`  
Validation: Source-based planning only; no application tests, builds or deployments  
Remaining Follow-Ups: activation approval, final V1 delta audit, rights/secret review, executable recovery, stack and rules decisions.

## Purpose

Stellar should benefit from the same architectural intelligence Jamie developed for the ServicesOS Assistant, not become a second unbounded chatbot or a dependency on ServicesOS. Apply [Decision Intelligence Layer](../15_SLAI_Platform_Core/SLAI_Decision_Intelligence_Layer.md) (specification, not a released library), [Platform Core](../15_SLAI_Platform_Core/README.md), and [Core scope contract](../15_SLAI_Platform_Core/SLAI_Core_V1_Scope_and_Contracts.md). Core V1 is deliberately narrow, ServicesOS first, SLAI Web first independent consumer. No premature extraction or broadening; game may implement a small core-ready adapter if a released module is unavailable. Re-evaluate final source at activation; pinned source is read-only inspection, not a certified release. No ServicesOS code copied or modified.

## Actual ServicesOS source inspected

Reference: [feature/owner-onboarding-v1 checkpoint `e01db4e3537f3f574afbc074b40d3bc6206f527c`](https://github.com/stellarlogicai/ServicesOS/tree/e01db4e3537f3f574afbc074b40d3bc6206f527c). Files inspected include:

| Source path (relative to ServicesOS) | Verified pattern | Stellar adaptation / non-reuse boundary |
|---|---|---|
| servicesos-web/src/modules/growthAI/growthAIConversation.js | explicit skill registry, deterministic vocabulary route, bounded conversation (24), router confidence 0.72; route is not authorization | game skill registry and bounded turns; thresholds recalibrated, no business skill IDs |
| growthAIConversationRouter.js in cloud-functions | exact request keys, 600-char limit, finite skill allowlist, privacy checks, typed confidence, actor verification | classify allowed game intents only; no generated commands, URLs or arbitrary tools; limits subject to testing |
| growthAIBusinessPlan.js in web growthAI | normalized versioned plan, allowed compositions, bounds (3 capabilities/6 stages/7 hops/5 operands) | bounded public game query plans; new game ontology and budgets; no bookings/customer paths |
| growthAIBusinessIntelligence.js | interpret/query/format facts, deterministic traversal/calculations, unsupported state | read public match/tournament facts and rules; game engine computes truth; no poker odds/advice from secret cards |
| growthAIBusinessEvidence.js | explicit selectors, canonical relationship, typed context, evidence gate; exact integer computations | canonical community/table/hand/event selectors; validated version/freshness; never substitute first room or stale round |
| growthAIOwnerContext.js | authorized context builder, scoped typed references and ready state | public-safe game packet from verified current membership and role, not business records |
| responseTemplates.js | static local templates, no external calls | event lines, rule explanations and personality phrases; no customer/brand examples copied |
| cloud-functions/growthAIProvider.js | provider interface, timeout, max output, unavailable and local mock, OpenAI-compatible adapter | typed local inference / mock / optional remote provider behind same bounded contract; no provider keys or ServicesOS endpoint reuse |
| cloud-functions/growthAIGateway.js | actor/source verification, request hash/idempotency, reserve/finalize/restore credits, validate output, source context | optional remote AI budget/operation accounting, independent product entitlement; no ServicesOS credit bucket, pricing, action allowlist, Firestore or business prompts |
| growthAIBookingFinancialContext.js and V1 current-state evidence | canonical version-bound approval evidence, fail closed; deterministic answers tested without provider | design precedent for current game state / authoritative facts; no financial/domain code extraction |

The prefix for short web file names above is servicesos-web/src/modules/growthAI/. Exact file paths and pinned source can be reopened in the referenced tree. This source review identifies proven architectural patterns, not evidence every source module is directly reusable or deployed. Do not treat branch `planning/slai-intelligence-core` as merged authority. Product-neutral interfaces may be extracted only after the canonical Core gate, with versioning, tests and revalidation of the original ServicesOS consumer. No direct imports across product repos or cross-product data access. Preserve original Assistant behavior and no additional dependency on Stellar Poker.

## Target intelligence flow

```text
Trusted game event OR authenticated viewer/host request
  → normalize input + actor/role/community/table context
  → deterministic policy/permission/rate-limit gate
  → exact intent or bounded classification
  → allowlisted capability plan + typed selectors + budget
  → authorized facts / current event projection
  → deterministic executor / evidence and freshness gate
  → template response if sufficient
  → optional local small model for phrasing/classification
  → output/schema/policy validation
  → optional opt-in remote escalation only if needed and budgeted
  → text / caption / approved expression / voice cue
  → human approval for consequential moderation
  → audit + bounded memory update where permitted
```

Rules, turns, shuffle, money-like balances, identity, entitlements and outcome never originate in an AI output. Deterministic policy can deny regardless of classifier confidence. Model is not an executor or security principal. A route opens known workflow, never grants permission. Trusted game commands enter independent backend and are validated against state. Chat text, memory and provider responses are untrusted; no arbitrary function calls, code, URLs, system prompt changes or requests for credentials. No live advice based on private hands, no individualized strategic advantage during competitive hands. Public-state narration only; rule explanations neutral and not tailored to hidden cards.

## Product-specific contracts (proposed; formal schemas at implementation)

```ts
type Scope = { product: 'stellar-poker'; communityId: string;
  tableId?: string; handId?: string; sessionId: string; actorUid: string };
type Evidence = { kind: 'publicEvent' | 'publicState' | 'rules' | 'approvedMemory';
  id: string; version: number; observedAt: string };
type SkillPlan = { schemaVersion: 1; skillId: string; scope: Scope;
  selectors: ReadonlyArray<unknown>; confidence: number;
  requiresReview: boolean };
type SkillResult = { status: 'ok' | 'clarify' | 'unsupported' |
  'denied' | 'stale' | 'unavailable' | 'budget_exhausted';
  facts: ReadonlyArray<unknown>; evidence: Evidence[]; reasonCodes: string[] };
type HostResponse = { text: string; tone: string; expressionId: string;
  sourceEventId?: string; evidence: Evidence[];
  expiresAt?: string; moderationSuggestion?: string };
```

These examples describe boundaries, not final API types. Replace unknown fields with finite discriminated schemas; server or trusted projection derives scope, not model-supplied IDs. Bound input, plans, hops, context tokens, output length, rate, time and queue; define measured defaults per skill. Version every contract. No private cards/deck, secrets, raw provider tokens, other community records or payment data in context. Evidence references are internal and sanitized before public presentation. Re-check context on every reply and discard stale event/room responses.

## Initial skill inventory

| Skill | Authority and source | Execution |
|---|---|---|
| rules / commands help | published versioned rules and allowlisted commands | deterministic |
| table status / turn / public pot | current public version, canonical clock and game result | deterministic |
| welcome / round / win / fold / streak | validated public event, bounded verified session stats | template, optional local phrasing |
| community recap | bounded public event history with evidence | deterministic facts + optional local summary |
| FAQ / persona conversation | approved lore, current permitted memory | local model or safe templates |
| viewer preferences / nicknames | scoped consented memory and stable identity | deterministic lookup; user edits |
| moderation | explicit rules, verified chat, rate thresholds | deterministic spam/limits; bounded model suggestion; human approval for serious cases |
| host settings / model health | local explicit state and allowed settings | deterministic read; host confirms writes |
| cosmetic help | validated catalog/owned items visible to actor | deterministic; no purchases from model |
| charity event recap | approved free-entry event facts, verified fundraising source if allowed | deterministic facts; no financial actions |

Defer complex autonomous plans, generated game actions, live strategy advice, cross-community analytics, training on raw chat, remote memory sync by default, and AI-player strategy. If future bots are added, clearly label them, never give them unauthorized private information and verify fair rules; separate from Stellar host. No broad goal/action executor in V1. Classification ambiguity results in clarification or fixed choices. Keep the core truth path available with zero model usage.

## Local runtime, memory and backup

See [local intelligence](04_Stellar_Local_Intelligence.md) for model tier proposals. Download only selected approved model. Runtime abstraction with cancellable request, timeout, memory/VRAM limits and concurrency cap; mock provider for deterministic tests; local model failure switches to templates. TTS and animation independent; typed cue mapping to approved rig, bounded speech queue, cancellation, cooldown and no game blocking. Prefer local TTS/approved recordings or browser fallback; verify rights and voice consistency. AI model not a prerequisite for joining game.

Store versioned personality (base identity, streamer tone, approved phrases, event preferences, appearance/voice, moderation rules) independently from model. SQLite or equivalent scoped to community and verified user. Memory records distinguish observation, approved preference, summary and inferred suggestion with source/time/expiry. Do not automatically adopt arbitrary chat into personality; explicit approval for durable rules/phrases and user correction/deletion. Retention and storage bounds, encrypted storage as appropriate, consent and privacy controls. Never store hidden hands or credentials. Do not share memory across communities or services by display name. Export and import only validated schemas, no executable code. Optional client-encrypted backup: selected approved data to scoped Firebase Storage, version/checksum metadata, key management and recovery UX (lost key risk), quotas, expiry/deletion, restore verification; no raw chat by default, model files, tokens or unrelated PC data. Backup does not require remote inference.

## Voice transport and communication policy

[Shared Voice Engine](../15_SLAI_Platform_Core/SLAI_Voice_Engine_and_Communication_Intelligence.md) and [Stellar adapter](18_Stellar_Voice_and_Private_Audio.md) add local STT, trusted command routing and public/private/silent output. Speech input is not identity or authorization; output audience is deterministic policy, not model choice. No hidden-card access. No voice dependency for normal gameplay.

## Budget and observability

Local templates/facts always available, local model cost tracked as resource/time not AIC. Optional remote generation disabled initially, later explicit opt-in + product-scoped quota/usage reservation, idempotency, finalize/release after verified provider result, timeout/cancellation and safe uncertain-outcome recovery. No duplicate charges or optimistic credit decrement. Separate AI usage from cosmetic AIC and gameplay. No ServicesOS credits or keys. Metrics per community and capability: deterministic/template/local/remote counts, valid/invalid/blocked/stale outputs, fallback, p50/p95 latency, queue/drop, CPU/GPU/RAM, OBS impact, cost; sanitized, consent-aware and bounded. Do not log raw private chat by default.

## Acceptance and extraction gate

Tests: schema rejects extra/unknown actions; exact scope and role; A/B/A stale request; unauthorized private context; hallucinated fact never accepted; stale event and duplicate utterance; no provider for deterministic facts; mock invalid/timeout/out-of-budget; prompt-injection and abusive chat; disconnected model; moderation approval/idempotency; memory isolation, retention, deletion and model switch; backup integrity/restore/key loss; rendering/voice cancellation; OBS performance. Ensure no game transition or balance depends on an LLM. Establish baseline corpus and evaluation with founder/community, report factual accuracy and subjective personality quality separately. No "SLAI Intelligence reused" claim until actual audited package consumed and both relevant consumers validated. Reuse method first, extract code only where proven, keep product-specific intelligence behind adapters. Future GrowthAI Creator Studio may adopt model/personality runtime after Stellar proves it.
