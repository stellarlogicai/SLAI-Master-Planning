# Stellar Poker — launch, beta validation and operational support

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding or release authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Validation: Planning/source-reference review only; no application tests, builds, releases or live resources.  
Remaining Follow-Ups: founder activation, actual staffing/cost decisions, platform/rights review, security and beta evidence.

## 1. Release authority

ServicesOS customer-ready V1 remains priority one. Stellar Poker cannot advance from planning until Jamie explicitly promotes a bounded task. First task SP-00 read-only recovery audit only, per [slice board](10_V1_Slice_Board_and_Acceptance.md). Follow [roadmap](07_Roadmap_and_Validation.md), [modernization](08_Modernization_Implementation_Contract.md), [economics](16_Operating_Economics.md) and [scope baseline](17_V1_Scope_Freeze.md). The protected archive `57b42508f4f431f002212a12fe96440be1b0a36c` is a reference, not an executable release. No production credentials, code execution, purchase, outreach, delegation, deployment, payment activation or new roadmap ranking authorized. Founder acceptance, implementation, validation and release are distinct statuses.

## 2. Stage gates

| Stage | Minimum evidence / exit |
|---|---|
| Parked planning | Documents reviewed; unresolved decisions explicit; no implementation |
| SP-00 audit | Source pins, full-tree gap inventory, rights/secrets review, independent backup and proposed scope accepted |
| Internal vertical slice | One Hold'em profile, deterministic rules/settlement, isolated emulator, two clients, private hands, reconnect and no live commerce |
| Private friend beta candidate | SP-22 acceptance for chosen subset; private rooms, browser/mobile, Discord workflow, public OBS, deterministic host, documented recovery; controlled invite only |
| SP-23 beta stabilization | Consented real sessions, structured feedback, bug regression, no P0/P1 blockers, founder accepts supported subset |
| SP-24 public free-play candidate | Accepted SP-23 beta, all approved public-scope slices and refreshed SP-22 public-candidate evidence; tested included modes/integrations/desktop, security, accessibility, support readiness, measured cost and exact target/artifact review |
| Separately gated commercial | SP-C1/C2 review and explicit approval for approved cosmetic commerce, creator agreements or free-entry fundraising; no wagering or cash-out |

The private beta and public candidate have separate scope/evidence records under [V1 scope](17_V1_Scope_Freeze.md) and [slice board](10_V1_Slice_Board_and_Acceptance.md). Apply the full relevant release checklist to each candidate; installer signing, optional model/backup and microphone/private-audio route tests are required only if their capability is included, and excluded paths must be disabled/unreachable where applicable. A browser-only beta is not desktop release evidence. No skipped security, identity, private-hand or game-integrity checks. Public release requires updated evidence for expanded scope, not reuse of beta approval alone.

Founder chooses number and cadence of beta sessions after activation; proposal: at least two independent real sessions including a reconnect/timeout scenario, without manufacturing evidence or using unconsenting viewers. The founder's friend is a possible tester, not confirmed. No launch date or service-level promise. Do not treat source hashes or passing unit tests as customer acceptance.

## 3. Beta runbook and feedback

Before session: record build/commit, mode/rules version, isolated environment, device/OS, integrations, public overlay and private audio route status, supported features, known limitations, consent and test accounts. Brief host on reporting, emergency stop and browser/text fallback; do not require test participants to install model or reveal private cards. Use synthetic credentials/identities until approved controlled beta. Verify all free chips and no live checkout. Keep player experience simple: invite, sign in/link if needed, seat, private hand, legal move, reconnect, finish. Observe time to join, host workload, correctness, accessibility, OBS performance, privacy, understandable errors and repeat interest without pressuring play. Collect feedback only with consent; no secret cards or raw transcripts in report.

Bug report template: ID, version/environment, mode/rules, affected capability, authorized scope reference, reproducible steps, expected/observed, severity, redacted evidence, correlation ID, impact, workaround, owner, fix/ref, regression result and disposition. Never publish real IDs/credentials or private game data. Track known issues and support coverage separately from planned features. For failed or uncertain operations show user-safe status, reconcile canonical outcome before retry. Founder prioritizes fixes, not auto-implementation by Stellar.

## 4. Severity and operational response

| Severity | Example | Response |
|---|---|---|
| P0 | Hidden cards publicly exposed, compromised authorization/key, systemic corrupt settlement | Stop affected capability/new sessions, protect users and evidence, notify founder immediately upon discovery, investigate and review before resuming |
| P1 | Repeatable blocked gameplay, cross-room identity risk, severe abuse without controls, unsafe installer/update | Block release, contain affected path, assign review/fix and verify regression |
| P2 | Recoverable integration or UI fault with safe workaround | Track and prioritize; release only with documented impact and founder acceptance |
| P3 | Cosmetic defect or low-risk enhancement | Backlog and review; no silent scope creep |

These are proposed internal priorities, not guaranteed response times or 24/7 staffing. Before public availability assign support ownership and realistic coverage; if no reviewer available, restrict launch scope or features. Provide report/help route and status messaging with no unnecessary user data. Cases and appeals follow [moderation](19_Community_Safety_and_Moderation.md). Security reports use a restricted route; don't encourage public disclosure of exploit details. No promise of continuous monitoring absent actual staffing.

Incident lifecycle: detect → confirm scope and version → contain (disable optional feature, revoke affected route, stop new sessions) → preserve minimal access-controlled evidence → assess users/game/financial impact → founder-approved repair → test and recover → communicate affected facts → retrospective with corrective tasks. Never silently alter deck, result or chip balances. In-progress games finish safely or abort/refund under pinned rules with audited ledger reconciliation; avoid arbitrary admin edits. If unauthorized access or data exposure occurs, review required notifications with qualified counsel and relevant provider; do not assert jurisdiction-specific deadlines in this draft. Separate moderation events, game integrity incidents and infrastructure outages while correlating safe IDs.

## 5. Deployment, recovery and release evidence

Separate game development/staging/production Firebase projects and Netlify targets, secrets, IAM, usage and release artifacts. Do not touch ServicesOS production or share its billing/credentials/data. Validate current provider terms, auth permissions, signed installer/model licenses, game rules publication, trademark/asset rights, privacy and eligibility, commerce disabled and support terms before public release. Exact deployment commands, target IDs, source SHA, change diff, migrations/security rules, rollback plan, cost cap and owner require approval. No deployment from this document.

Release checklist: focused and full tests, lint/typecheck/build/CI, independent settlement fixtures, concurrency/replay/fuzz, emulator rules and private-hand denial, external adapter permissions, hardware and OBS tests, installer integrity and update recovery per [desktop](21_Desktop_Installation_and_Updates.md), voice opt-in and route evidence, no-model fallback, memory consent/export/delete, archive parity, artifact signatures, secrets/licenses review, cost and support readiness, manual founder acceptance. Use actual script output and counts at execution; do not invent passes. No P0/P1 unresolved. Document exclusions and accepted P2/P3 limitations.

Prepare a known-good release and compatible rollback/migration plan before publish. Backups verified and restore rehearsed in isolated environment; measure restore duration/data-loss window rather than promising targets without tests. Cloud game authority remains canonical after client rollback; force resync on stale incompatible client, never downgrade to revoked vulnerable package. Disable model, voice, engagement or integrations independently when safe; do not break authoritative settlement. Founder approves return to service. Release notes explain behavior changes, compatibility, known issues and help route. Monitor scoped post-release signals only after approved operational setup.

## 6. Cost and operating metrics

Track completed and aborted hands, settlement/reconnect integrity, unauthorized read/write attempts, projection freshness, integration failures, moderation backlog, restore success, host support time, per-table-hour and per-community cost, installer/model egress, local runtime and OBS performance. Redacted logs use correlation references and retention, not raw audio/chat or hidden cards. Founder-approved product budget, thresholds and admission controls per [economics](16_Operating_Economics.md); alerts are not hard caps. Reduce optional costs before compromising safety or ServicesOS capacity. No paid provider escalation, upgrades or purchases without approval. Review actual metrics at beta gates, not a fixed speculative launch schedule.

## 7. Handoff and acceptance

OP-01 beta/support runbook and severity policy (SP-22); OP-02 consented friend beta and issue triage (SP-23); OP-03 release decision record, rollback and operational handoff (SP-24). No independent activation. Test synthetic incident and rollback rehearsal, P0/P1 release blocking, redacted bug reports, wrong environment prevention, alert failure, backup restore, game abort/refund consistency, browser fallback and explicit founder stop/resume. Record final approved scope, test totals, artifact and release versions, open issues, owners, exact commit and next action in implementation current state and finish board. Preserve ServicesOS priority and protected historical files. Founder decides whether to freeze planning after these drafts; implementation still parked.
