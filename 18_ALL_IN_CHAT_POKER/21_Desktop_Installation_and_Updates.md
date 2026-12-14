# Stellar Poker — desktop installation, local runtime and updates

Document Status: Complete planning draft; founder acceptance pending  
Implementation Status: Parked / no coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Validation: Planning only; no installer, hardware or signing tests.  
Remaining Follow-Ups: select supported OS, packaging/signing approach, licenses, distribution provider and benchmark targets.

## 1. Purpose and boundary

A downloadable streamer client provides local Stellar, animation, optional speech/models and OBS controls without making ordinary browser players install anything. Browser-only hosting remains functional. This refines [architecture](03_Game_and_Cloud_Architecture.md), [local intelligence](04_Stellar_Local_Intelligence.md), [streamer controls](14_Streamer_Control_Center.md), [voice](18_Stellar_Voice_and_Private_Audio.md), [economics](16_Operating_Economics.md) and [V1 scope](17_V1_Scope_Freeze.md). Windows-first and a shared React/TypeScript renderer in an Electron or equivalent shell remain candidates, not confirmed stack decisions. No installer vendor, certificate, hosting subscription or hardware purchase authorized.

## 2. First-run and installation contract

Download only from an approved product release page; display supported OS, version, package size, signing publisher, release notes and privacy/permissions. Installer should use ordinary user privileges when feasible, clear disk-space checks, explicit directory choice where supported, progress and cancel. Never silently install drivers, change firewall/OBS settings, run arbitrary shell commands or bundle all model weights. Avoid background start and telemetry unless clearly explained and approved. Verify signature and expected manifest/hash; stop on mismatch. Document uninstall, repair and support route.

First run: verify app/runtime compatibility → sign in or open allowed sample mode → choose browser-equivalent hosting → optional device/performance setup → optional model download → optional audio routing test → public OBS preview. No microphone or model requirement for basic play. Show actual health: signed in, connected, update required, downloading, verifying, unavailable, fallback. Do not show connected before server confirmation. Auth tokens in OS-backed secure storage where available; no credentials in renderer logs or overlay URL. The desktop never hosts authoritative cloud game state.

## 3. Hardware compatibility and resource budgets

| Profile | Intended capability | Evidence required |
|---|---|---|
| Lightweight | Shared game UI, deterministic Stellar, default graphics, no LLM | Browser/desktop parity, CPU/RAM and OBS load |
| Balanced | Optional 1.5–2B quantized local model | Actual latency, peak RAM/VRAM, model/runtime license |
| Enhanced | Optional 3–4B model, optional local speech | Same measurements plus concurrent STT/TTS and OBS |
| Ultra/custom | Optional 7–8B or approved compatible model | Explicit compatibility, no default requirement |

Weight-size examples and caveats remain in document 04. No fabricated minimum CPU/GPU/RAM spec. Establish minimum/recommended hardware only from measured desktop and browser runs, integrated/discrete GPUs, representative low-resource CPU-only fallback and concurrent streaming. Record OS, driver, runtime, model quantization/context, disk, peak memory/VRAM, CPU/GPU, latency, frame time, dropped frames, thermals and recovery. Define acceptable budgets with founder before V1. Detect pressure and reduce optional effects, pause inference or use templates; never delay a server turn waiting for a model. Provide reduced motion and caption options. Model download failure does not block play.

## 4. Release channels and package lifecycle

Separate signed app, runtime, graphical asset and model channels; downloading an app update must not re-download gigabytes of unchanged weights. Candidate manifest fields: componentId, version, compatible app/runtime ranges, platform/architecture, byte length, cryptographic digest, signature/key ID, authorized source, license reference, release channel and minimum safe version. Pin trust roots independently of manifest delivery; hash alone does not establish publisher authenticity. Verify each selected artifact before activation; reject unsigned, incompatible, expired/revoked or unsupported sources. No arbitrary model-provided executable/URL or unsafe deserialization. Review runtime/model/data redistribution terms and signing costs before approval.

Update states: available → authorized download → partial/resumable → verified staging → compatibility/preflight → safe restart → health check → committed or rollback. Allow cancel, network recovery and disk cleanup of partial files; reverify after resume. Keep known-good app/model until new version passes checks. Never restart during a hand or stream without explicit user approval; urgent incompatible/security version may prevent new sessions while preserving server-side safe recovery and browser fallback. Rollback only to supported non-revoked version; if unsafe, disable affected component and offer repair/browser use. Stable/beta channels explicit, no automatic beta enrollment. Staged rollout and update signing-key rotation/revocation procedure require founder release approval. Record exact artifact hashes and compatibility matrix per release.

## 5. Local process, data and crash recovery

Renderer sandbox, no arbitrary Node/shell access, finite typed IPC, schema and caller validation, least privilege, narrow local service bindings and authenticated local IPC. Deny unexpected origins, paths and protocol messages. Treat model output and remote content as untrusted; never send hidden cards or server credentials to inference. Separate public OBS from local private UI/audio. Respect [voice routing](18_Stellar_Voice_and_Private_Audio.md); unknown route suppresses private playback. Revalidate on device changes/restart.

Keep user preferences, scoped memory, downloads, caches and credentials separately. Versioned local migrations use backup/staging and rollback compatibility checks; never silently drop memories. Export/delete with consent, uninstall explicitly offers retain/delete personal data and revokes local credentials where feasible. No automatic upload of model weights, raw transcripts or crash dumps. Optional redacted diagnostic bundle preview; strip tokens, private hands, names where unnecessary and raw audio. Local crash recovery reloads authoritative state after authentication, restores permitted settings/seat, rejects stale commands and does not start a game automatically. If runtime crashes, isolate and restart boundedly; deterministic fallback after repeated failure. Browser path available.

## 6. Delivery and acceptance

DI-01 shell and restricted IPC/package prototype (SP-13); DI-02 selected-model install/verify/cancel/rollback (SP-15); DI-03 signed release/update/repair and hardware QA (SP-22); DI-04 founder/friend install experience (SP-23). Private friend beta can use browser or controlled test desktop artifact; public desktop distribution only after signing and update tests. No live auto-update in early shell slice. Separate approval for distribution hosting and keys.

Test clean install/repair/uninstall on supported real OS, standard user permissions, low disk, offline/partial download, corrupt bytes, wrong signature/key, unsupported architecture, incompatible runtime, revoked release, interrupted migration, safe rollback, stale session after crash, logout/token cleanup, unauthorized IPC, malformed input, no model/failed inference and OBS route change. Verify no private data in public capture or logs. Run full gameplay without desktop and model, measure transfer per update and actual hardware load. Evidence: signed artifact hashes, clean-machine matrix, recovery recording, support instructions and observed limitations. No claiming support for untested OS/device. Future shared distribution module may serve SLAIOS/Forge/Home only after proven use; update policy and product data remain isolated. No universal Core V1 expansion.
