# SLAI Master Planning Repo Index

Document Status: Living Index  
Implementation Status: Active Planning Reference  
Last Updated: 2026-12-13  
Repository: `stellarlogicai/SLAI-Master-Planning`  
Primary Active Build: ServicesOS

## Purpose

This repository is the planning memory for Stellar Logic AI.

Use this index to:

- find the correct product, platform, or company-planning area,
- understand what is active, parked, or future work,
- preserve decisions across chats and coding agents,
- prevent duplicate planning folders,
- and keep ServicesOS as the current execution anchor.

## Current Priority Rule

ServicesOS remains priority one.

All other products, internal systems, and shared-platform ideas remain parked or planning-only unless Jamie explicitly promotes them.

Current priority order:

1. ServicesOS
2. ServicesOS wife beta testing
3. ServicesOS UI fine-tuning
4. ServicesOS payments / Stripe / Stripe Connect
5. ServicesOS Tap to Pay later
6. SLAI website
7. GrowthAI
8. EducationOS
9. RetailOS / PharmacyOS
10. ComplianceAI
11. FutureAI

GrowOS is an advanced future-product discovery lane and a likely candidate for the next major SLAI software division after ServicesOS, but it is not an active build.

## Start Here

Before planning or coding, read:

1. `README.md`
2. `AI_CODING_ASSISTANT_RULES.md`
3. `REPO_INDEX.md`
4. the relevant product, platform, or company folder
5. the active implementation handoff when working on ServicesOS

---

# Canonical Numbered Folder Structure

## `00_READ_FIRST/`

Entry documents, priority rules, and repository-orientation material.

## `01_ServicesOS/`

ServicesOS planning. This is the active product and current company proof engine.

Key areas include:

- `Active-Beta/` — active wife-beta and employee-field-MVP planning
- `Active-Beta/servicesos-wife-beta-photo-growthai-plan.md` — current canonical wife-beta route, multi-photo specification, focused GrowthAI Post Builder scope, AI-credit controls, and external-pilot gates
- `Future-Mobile/` — parked owner/admin and future mobile direction
- `Future-Technical/` — parked technical architecture and provider watchlists
- `Future-Verticals/` — parked service-vertical expansion
- `Future-Verticals/ServicesOS_Barbershop_Pricing_and_Value_Strategy.md` — current Barbershop pricing/value hypotheses, staff-inclusive packaging direction, temporary founder-beta concept, communication-cost philosophy, onboarding/web-maintenance leverage, and future hosted-page option
- `FutureModules/` — parked cross-product and future module planning

Core rule:

> ServicesOS remains the only active build until beta-critical workflows are stable.

Current execution anchor:

```text
Complete real wife-beta jobs
→ fix only beta-critical friction
→ stabilize the multi-photo workflow
→ add the focused GrowthAI Post Builder and server-enforced AI credits
→ begin one controlled founder-supported external pilot
```

## `02_Website/`

SLAI company website planning plus the future **SLAI Web** productized website/managed-web lane.

Key new planning:

- `02_Website/SLAI_Web_Engine.md` — reusable web core, up-to-10 layout systems, ServicesOS-powered public business data, native booking architecture, low-AI-usage build flow, human QA, and scaling model.
- `02_Website/SLAI_Web_Architecture_Spec.md` — operational production contract for shared core, layouts, customer layer, versioning, protected boundaries, public-data consumption, booking authority, AI boundaries, and release requirements.
- `02_Website/SLAI_Web_Layout_Contract.md` — declarative layout contract and compatibility rules.
- `02_Website/SLAI_Web_Layout_Library_Plan.md` — target 10-layout service-business library, SLAI/Aunt B's source-layout extraction, shared section/theme composition, controlled expansion order, and future AI-assisted layout direction.
- `02_Website/SLAI_Web_QA_and_Release_Gates.md` — automated + human QA/release evidence model.
- `02_Website/Templates/` — site manifest, intake/readiness, Web Job Packet, Human QA, and client approval/deployment templates.
- `02_Website/Templates/SLAIWeb_Better_Life_Home_Cleaning_Reference_Template.md` — research-backed residential cleaning website presentation reference: outcome-first messaging, founder/team story, social proof, verified trust/FAQ/service-area design, MaidCentral quote embed observation, and original SLAIWeb template guidance (**future planning only**).
- `01_ServicesOS/Website_Public_Data_and_Booking_Contract.md` — future ServicesOS public projection, publish semantics, and native booking source-of-truth contract.
- `02_Website/American_Barbershop_Concept_and_Validation.md` — first concrete web/ServicesOS-Barber validation case.
- `03_SLAI_Company/SLAI_Web_Services_Business_Model.md` — $100 Managed Web, $100 ServicesOS, working website-build economics, founder-compensation intent, and website-to-ServicesOS acquisition funnel.

Core framing:

> The website is the front door. ServicesOS is the operating engine behind the business.

Status: Support/future go-to-market work. Behind ServicesOS beta-critical/customer-ready V1 work unless Jamie explicitly promotes a narrow task.

## `03_SLAI_Company/`

Company strategy, software-division structure, pricing philosophy, organization, business model, compensation, and long-term company planning.

This folder defines how Stellar Logic AI is structured as a company.

Key current company operating files:

- `03_SLAI_Company/SLAI_AI_Assisted_Engineering_Operating_Model.md` — canonical founder engineering method using Jamie + ChatGPT + Codex, persistent repository context, bounded task-delta prompts, validation/commit checkpoints, limited-Codex-capacity optimization, continuous manual UX QA, and future Forge evolution.
- `03_SLAI_Company/SLAI_Web_Services_Business_Model.md` — services-funded SaaS strategy where website builds can provide near-term founder/company cash flow, managed web creates recurring SLAI revenue, and website customers can become ServicesOS leads.

## `04_SLAIOS_Internal/`

SLAIOS internal company operating-system planning.

Core future direction:

- executive / co-CEO-style decision support while humans retain authority,
- role-aware employee workspaces,
- company memory and decision history,
- remote-first internal communication,
- People / HR and payroll-provider coordination,
- contribution provenance with timeframes and shared credit,
- optional rewards, leaderboards, swag, meal/lunch credits, and remote-culture tooling,
- live Product Fleet intelligence,
- Product Studio for disciplined idea-to-product workflows,
- Luna / Terra / Sol model orchestration,
- and **SLAIOS Forge** as the future engineering-execution add-on.

Forge is intentionally nested under SLAIOS rather than treated as a separate operating system. SLAIOS owns company context, identity, permissions, priorities, contribution tracking, approvals, and business knowledge; Forge owns isolated engineering execution, tests/builds, QA evidence, and PR preparation.

The preferred founder topology keeps SLAIOS Desktop and high-trust founder authority on Jamie's workstation while a separate lower-trust Forge host provides isolated execution workers. Future employees connect through SLAIOS to authorized worker sessions rather than requiring high-end local development hardware or access to founder systems.

Key planning files include:

- `SLAIOS_Vision.md`
- `SLAIOS_Architecture_and_Vision.md`
- `SLAIOS_Desktop_and_Workstation_Architecture.md` — desktop-first company control center, high-trust founder workstation / lower-trust Forge-host split, remote employee worker sessions, infrastructure-first hiring strategy, and internal-first/future-SaaS-safe architecture
- `Employee_Workspace_People_HR_and_Payroll.md`
- `Contribution_Ledger_Rewards_and_Remote_Culture.md`
- `Product_Fleet_and_Product_Studio.md`
- `Product_Telemetry_and_Intelligence_Architecture.md` — future software-product telemetry SDK/connectors, build/release/runtime monitoring, customer/product usage, revenue/cost/margin intelligence, and source-grounded outcome correlation
- `Private_AI_and_Tenant_Intelligence_Architecture.md` — future dedicated company AI isolation, SLAI-owned model direction, tenant-specific memory/context, private deployment, and data-lifecycle rules
- `SLAIOS_Commercial_Pricing_and_Expansion_Model.md` — September 2026 pricing hypothesis: organization/active-user bands, Forge access + pooled execution capacity, GrowthAI/specialist add-ons, Product Intelligence, Private AI, enterprise packaging, and internal unit-economics proof
- `SLAIOS_Context_Maturity_and_Guided_Knowledge_Capture.md` — future context-maturity model for organizations with incomplete documentation, guided knowledge capture from authorized humans, provenance/confidence tracking, and context-based Forge safety/readiness
- `SLAIOS_Forge_Brainstorming_Decisions_2026-09-25.md` — canonical session decision history for the September 24–25 SLAIOS/Forge brainstorming pass
- `White_Label_and_Productization.md`
- `Forge/README.md`
- `Forge/Architecture_and_Execution_Model.md`
- `Forge/Engineering_QA_and_Organization_Model.md`
- `SLAIOS_Web_Production_Orchestration.md` — future website-order orchestration, ServicesOS context pull, AI task packaging, automated checks, human QA, approvals, and deployment tracking
- `SLAIOS_Audit_and_Authority_Model.md` — future risk-based authority levels, approval boundaries, audit-event requirements, and immutable context-snapshot principles
- `Founder_Alpha/SLAIOS_Founder_Alpha_Spec.md` — approved narrow Founder Alpha contract, activation sequence, business-health analytics, context/decision surfaces, and explicit exclusions
- `Founder_Alpha/Founder_Analytics_and_Unit_Economics.md` — canonical Founder Alpha metric definitions, cost-per-business views, and engineering-cost separation
- `Forge/Forge_Alpha_Spec.md` — one-repo/one-worker Forge Alpha contract, engineering-agent provider abstraction, capacity preflight, evidence, and acceptance tests
- `Forge/Forge_Capacity_and_Budget_Governance.md` — founder-funded mode, usage forecasting, capacity reservations, safe exhaustion, hard spend ceilings, and future company/product/project/milestone/task budget hierarchy

Core rule:

> AI supports the user. Humans remain responsible for consequential decisions.

Additional operating rule: Founder Alpha should prove the same identity/authorization/credential-brokering/Forge pathways intended for future employees, so later hiring inherits an already-tested operating system rather than a founder-only shortcut.

Status: Future planning only. Approved activation sequence is ServicesOS customer-ready V1 → SLAI Platform Core extraction/revalidation → SLAI Web V1 → ServicesOS V2 → SLAIOS Founder Alpha → Forge Alpha, subject to real operating need and available capacity.

## `05_GrowthAI/`

GrowthAI planning, including the preserved gap review and future internal growth-engine direction.

Core rule:

> AI notices. AI suggests. Human approves. System records.

Status: Parked as a broad standalone product. The narrow completed-job Post Builder documented inside ServicesOS Active Beta is allowed only because it directly supports the current ServicesOS workflow and remains human-approved.

## `06_EducationOS/`

EducationOS planning.

EducationOS began around online tutoring and teaching and has expanded into a substantial education platform with:

- lesson and course delivery,
- authoring,
- assessments,
- progress tracking,
- tutoring and teaching workflows,
- and a future marketplace where teachers can publish and monetize lessons.

EducationOS remains its own future software division. Proven learning, certification, competency, and course-delivery capabilities may also be reused by other SLAI divisions where appropriate.

Status: Parked.

## `07_RetailOS_PharmacyOS/`

Future RetailOS and PharmacyOS planning.

Core direction:

- preserve database integrity and corporate reporting,
- add a task-first workflow layer,
- reduce screen switching, training friction, compliance misses, and employee interruption.

Status: Parked.

## `08_ComplianceAI/`

Future reusable compliance and lifecycle engine.

Potential responsibilities:

- rule tracking,
- expiration,
- required actions,
- approval history,
- audit evidence,
- and cross-division compliance support.

Status: Parked.

## `09_FutureAI_Research/`

Long-range AI research and future concepts.

Key preserved concept:

- `09_FutureAI_Research/Conversation_Training_Engine/SLAI_AI_Conversation_Training_Engine_Idea.md` — reusable adaptive AI voice conversation simulator/training engine, including deterministic observation, coaching, product adapters, human-control boundaries, privacy principles, evaluation/failure modes, and pre-build validation gates.

Status: Research only. Do not allow this lane to distract from ServicesOS.

## `10_AntiCheat_Security/`

SLAI anti-cheat, AI security, behavioral telemetry, competitive-integrity, and related security planning.

Status: Future product/research lane unless explicitly promoted.

## `11_Questionnaires/`

Reusable discovery, interview, validation, partner, customer, and research questionnaires.

Use this folder to keep structured discovery material separate from product specifications.

## `12_Milestones/`

Company and product milestone definitions, promotion gates, launch criteria, and progress checkpoints.

## `13_Governance_Ethics/`

Company-wide AI governance, human responsibility, ethics, data ownership, privacy, and decision-boundary planning.

## `14_GrowOS/`

GrowOS / GreenhouseOS research and future-product planning.

Current main-branch content includes:

- `Research/GrowOS_Enterprise_Readiness_and_Procurement_Gates.md`

Additional GrowOS research and commercial-planning material may exist in open planning pull requests until reviewed and merged.

Core direction:

> Keep the hardware that already works. Keep METRC as the regulated system of record. Replace fragmented workflow and reporting first. Add read-only intelligence before any production control.

Status: Advanced discovery and partner validation only. Do not begin active development before ServicesOS reaches its defined stability and staffing gates.

## `15_SLAI_Platform_Core/`

- `15_SLAI_Platform_Core/SLAI_Voice_Engine_and_Communication_Intelligence.md` — parked shared local voice, audience/priority policy, verified private/public routing, consent, authority and adoption gates. First proposed proof in Stellar Poker; outside Core V1.

Shared company-wide platform principles, architecture, and inherited standards.

Current topics include:

- `15_SLAI_Platform_Core/SLAI_Decision_Intelligence_Layer.md` — canonical reusable decision-intelligence layer for deterministic enforcement, bounded structured scoring/classification, escalation, and human authority,
- cross-product linking,
- product-promotion rules,
- ecosystem architecture,
- modular operating-system architecture,
- shared security foundations,
- product ecosystem mapping,
- and transparent variable-cost governance.

This folder defines what SLAI divisions may share. It is not an active standalone product.

## `16_SLAI_Company_Engine/`

Integrated blueprint for how SLAIOS, GrowthAI, research, lead discovery, ServicesOS operating data, founder approvals, company knowledge, and internal workflows eventually connect.

Distinction:

- `03_SLAI_Company/` defines the company and its strategy.
- `04_SLAIOS_Internal/` defines the future internal operating-system product.
- `05_GrowthAI/` defines the future growth-intelligence product.
- `16_SLAI_Company_Engine/` explains how those systems and data sources work together as one internal company engine.

Status: Future planning only.

## `17_SLAI_Home/`

Future local-first residential and property intelligence platform, with a possible later enterprise facility-security extension. Includes HomeBase, local SLAI Intelligence, property digital twin, security/access, emergency monitoring, energy and climate, environment, Universal IM/maintenance, hardware integration, remote-first IP protection and commercial strategy.

Start with `17_SLAI_Home/README.md`. Detailed concept documents cover product vision, architecture/intelligence, security/safety/monitoring, energy/climate/property, hardware/integration, enterprise/commercial strategy and gated validation roadmap.

Status: Parked / future roadmap only. No approved implementation, purchase, partnership, pricing or activation order. ServicesOS remains priority one. The existing SLAI Security Foundation remains the canonical digital security foundation; SLAIOS governs company operations and Forge executes within its authorized boundaries.

## `18_ALL_IN_CHAT_POKER/`

**Stellar Poker** (founder-selected revival name) — parked recovery and modernization of the historical browser-based community poker/blackjack game and Acey personality. [Private recovery repository](https://github.com/stellarlogicai/Stellar-Poker); verified January 9 historical reference archive only, not runnable or validated. Private Discord poker nights, optional Twitch/OBS/chat participation, browser and downloadable streamer client, Netlify/Firebase migration, secure private hands, 2D anime-style Stellar, selected-model local inference, local personality memory and optional encrypted backup, AIC cosmetic currency, creator-branded graphics, and future gated charity/real-money concepts.

Start with `18_ALL_IN_CHAT_POKER/README.md`. Specifications 19–23 cover community safety/moderation, player progression, desktop installation/updates, community engagement, and launch/operational support. Drafts complete; final scope approval and activation remain pending. `18_Stellar_Voice_and_Private_Audio.md` specifies optional local PTT and public/private/silent output, with verified routing and text fallback. Final planning drafts 13–17 cover published game rules, separate Sabotage/custom workshop, host onboarding, character bible, operating economics and V1 scope freeze gate. Visual art bible (`11_Visual_Art_Bible_and_Interface_Design.md`) and graphics production/QA (`12_Graphics_Asset_Production_and_QA.md`) refine the parked visual roadmap, asset recovery, 2D Stellar, creator packs and graphics acceptance. Detailed modernization implementation contract (`08_Modernization_Implementation_Contract.md`), source-pinned ServicesOS intelligence reuse (`09_SLAI_Intelligence_Reuse_Contract.md`), and controlled V1 slice board (`10_V1_Slice_Board_and_Acceptance.md`) define the parked execution path. Source audit pins historical and current commits; dedicated docs cover architecture, art/cosmetics, commerce, compliance and staged recovery gates. Helm remains separate. No code, wagering, payments, sponsorship or deployment authorized. ServicesOS remains priority one.

Status: Parked / future planning only.

## `99_Archive/`

Superseded, deprecated, historical, or preserved planning that should no longer guide current decisions.

---

# Root Files

## `README.md`

High-level repository purpose and priority rule.

## `AI_CODING_ASSISTANT_RULES.md`

Shared rulebook for AI coding assistants, including scope control, validation expectations, and ServicesOS priority protection.

## `REPO_INDEX.md`

This living repository map. Update it whenever folders or material planning files are added, renamed, moved, or archived.

## `SERVICESOS_WORKING_ROUTE.md`

Current ServicesOS execution sequence. It should point to the canonical active-beta planning document and must be updated whenever the live beta route materially changes.

## `.gitignore`

Repository exclusion rules.

---

# Folder and Naming Rules

## Canonical locations

The numbered folders above are the canonical planning locations.

Do not create duplicate unnumbered root folders for:

- ServicesOS,
- GrowthAI,
- GrowOS,
- SLAI Platform Core,
- or SLAI Company Engine.

## New major divisions

When a new major product or internal-system lane becomes concrete enough to require its own top-level folder:

1. confirm that it does not belong under an existing division,
2. assign the next appropriate number,
3. add a README describing its status and boundaries,
4. update this index,
5. and keep it parked unless Jamie explicitly promotes it.

## File moves

When moving planning files:

- preserve Git history through renames where possible,
- update stale path references,
- verify no duplicate copy remains,
- and confirm the destination folder is canonical.

---

# Status Definitions

```text
Active Build = currently being coded and validated
Active Beta Planning = relevant to current ServicesOS beta decisions
Advanced Discovery = research, partner discussion, and validation without coding
Future Roadmap = preserve the idea; do not build now
Parked = inactive unless Jamie explicitly promotes it
Complete Planning Doc = the planning file exists; implementation may not
Implemented = code exists, is validated, and is pushed in the implementation repo
```

## Scope Rule

Unless Jamie explicitly says otherwise:

- ServicesOS is active.
- The narrow ServicesOS Post Builder may proceed only after the operational and photo gates documented in Active Beta.
- GrowOS is advanced discovery only.
- Everything else is parked, internal future planning, or research.

## Coding-Agent Rule

Before coding, agents should read:

1. `README.md`
2. `AI_CODING_ASSISTANT_RULES.md`
3. `REPO_INDEX.md`
4. `SERVICESOS_WORKING_ROUTE.md` for current ServicesOS execution
5. the specific product-area document
6. the active implementation handoff when coding ServicesOS

## Current Execution Anchor

```text
Complete wife beta through real jobs
→ fix beta-critical bugs
→ stabilize the multi-photo workflow
→ implement the focused GrowthAI Post Builder with server-enforced credits
→ fine-tune UI from real evidence
→ stabilize payments
→ then consider Tap to Pay and later product promotion
```

## 2026-09-09 Planning Additions

### SLAI Web

New canonical detailed planning:

- `02_Website/SLAI_Web_Platform_V1_and_Customer_Control_Model.md`

This captures the expanded SLAI Web direction:

- $100/month managed website platform hypothesis,
- DIY, done-for-you, and custom implementation paths,
- standalone SLAI Web Dashboard,
- ServicesOS as an alternate control surface,
- canonical website profile,
- guided onboarding/recommended-site generation,
- page/section system,
- continuously versioned UI/UX styles,
- safe customer controls,
- preview/publish/rollback,
- SLAI Intelligence assistance,
- audited SLAI support mode,
- customer domain/content ownership and cancellation/handoff principles,
- shared SLAI auth/customer/entitlement foundations,
- cross-product public-data integration,
- post-ServicesOS-V1 sequencing.

### Shared Decision Intelligence, Inventory Intelligence, and Communication

New platform-core planning:

- `15_SLAI_Platform_Core/SLAI_Decision_Intelligence_Layer.md`
  - canonical name replacing the earlier inventory-local phrase `SLAI Deterministic Intelligence Layer`,
  - deterministic enforcement for known boundaries,
  - bounded structured intelligence for probabilistic classification/scoring,
  - local/shared communication assistance and frontier escalation,
  - human authority for consequential decisions.


- `15_SLAI_Platform_Core/SLAI_Inventory_Intelligence_and_Communication_Architecture.md`

This preserves the September 2026 inventory-intelligence architecture as a future reusable shared capability:

- inventory event ledger,
- movement-vs-demand separation,
- deterministic forecasting,
- stockout/outdate/overstock/count/shrink exceptions,
- human-reviewed recommendations,
- independent multi-tenant service design,
- RetailOS/ServicesOS/future-product integration,
- shared SLAI communication SLM,
- deterministic/local-SLM/frontier routing,
- local/edge deployment considerations,
- evaluation strategy,
- Walgreens shadow-pilot/IP/permission boundaries.

Status remains future planning only.
