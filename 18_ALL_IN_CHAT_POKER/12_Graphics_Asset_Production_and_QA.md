# Stellar Poker — graphics asset production, recovery and visual QA

Document Status: Complete planning draft — founder visual approval pending  
Implementation Status: Parked / no asset production or coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Related Commits: historical source `3da6541ea6fa9c0e142f32bef072acda7c96cae8`; protected recovery checkpoint `57b42508f4f431f002212a12fe96440be1b0a36c`  
Validation: Source metadata inventory and design specification only; no image inspection, art creation, render or hardware testing  
Remaining Follow-Ups: rights review, reference-scene approval, production pipeline prototype and visual acceptance.

## 1. Historical asset inventory (verified metadata, not inspected pixels)

Original tree [6f7fae9cec93d0e4d03b85cb2d5a1bbda232c198](https://github.com/Mercetti/ALL-IN-CHAT-POKER/tree/3da6541ea6fa9c0e142f32bef072acda7c96cae8) contains 139 blob path entries with common image/audio/font/3D file extensions (PNG/JPG/JPEG/WebP/SVG/GIF/MP3/WAV/OGG/GLB/GLTF/ICO/WOFF/TTF filters). 128 distinct blob SHAs, 144,317,543 bytes across paths (~144.3 MB decimal), 95,658,447 bytes unique (~95.7 MB). This is extension-filtered repository metadata, not decoded graphics, verified rights, total project size, runtime memory or shipped size. All matching paths happen to be under public/. No binary assets were copied into the new game archive. No art was rendered/reviewed. Preserve original references and check actual file headers, pixel dimensions, alpha, render validity, source/license and visual quality before any reuse.

| Historical category | Path entries | Decimal MB (approx.) | Evidence |
|---|---:|---:|---|
| cards | 77 | 8.63 | classic deck paths, alternate court art, basic/drop/streamer backs |
| avatar | 12 | 15.93 | rings, neon, cosmic, subscriber/streamer variants |
| badge | 3 | 1.00 | affiliate/partner/premier files |
| chips | 1 | 0.002 | SVG chip |
| effects | 18 | 67.63 | top/side chips, face-down deal, flip, fold, all-in, win sheet |
| frame | 1 | 0.002 | neon nameplate SVG |
| table | 11 | 14.82 | neon, cosmic, gold and glitch table skins |
| other public/assets | 14 | 34.81 | AIC icons, button states, logo, shuffle MP3, open-seat, texture |
| other public | 2 | 1.49 | logo and empty favicon |
| Total | 139 | 144.32 | includes duplicates |

Exact duplicate example: 32,418,606-byte win/logo glitch sprite exists under both public/assets/cosmetics/effects/win/ and public/assets/logo/glitch/. Identical hashes also for paired face-down, flip and fold files, two avatar pairs and five paired table skins. 11 duplicate path entries beyond first occurrence, ~48.66 MB duplicate bytes by path. This does not prove all duplicate logical items are disposable; some have different entitlements or intended roles. Retain original path/ID mappings and deduplicate build output by content hash only after compatibility review. Do not delete from historical repo. Related timing metadata: public/assets/cosmetics/effects/meta.json, effects/deals/face-up/card_flip_animation.json, logo/glitch/AllInChatPoker_Glitch_24Frames_timing.json. Inspect together with sprite and renderer before adapting. Filename "24Frames_1024x1024" suggests a long sprite strip, not verified dimensions; decode and check GPU texture limits before deciding. Many 1–3 MB still PNGs warrant optimization, not blind compression. No evidence of a finished reusable rig for Stellar.

## 2. Recovery and disposition workflow

On activation SP-00: independently preserve original history and inventory all binary media (including extensions outside current filter), sidecar metadata and source artwork. Record source commit/path/blob SHA/byte size, dimensions, alpha/color space, duration/frame layout, licenses, owner/creator, dependency references, duplicate groups and target item ID. GitHub connector text tools do not reliably retrieve binary assets; authorized local Git checkout/export and hash verification required, not fabricated paths or image generation as "recovery". Screen original assets for secrets, unintended metadata, malware/executable SVG, platform logos and personal information before transfer. Never execute embedded SVG scripts or externally fetched resources; sanitize approved SVG at production boundary. Quarantine missing rights or unclear origin.

Disposition per asset: REUSE (passes visual/rights/technical gates), REWORK (retain approved base and optimize), REBUILD (generate deterministic template/new licensed art), ARCHIVE (historical evidence, not runtime), BLOCKED (rights or format uncertainty). Preserve catalog IDs, map aliases to canonical blobs and document fallback for old entries. No asset copied simply because path exists. Founder approves deletion/replacement from active catalog only; immutable historical directory remains unchanged. Do not deploy old store or admin asset generation tools.

## 3. V1 target asset checklist (proposed quantities; not purchase commitments)

| Asset group | Initial production target | Method / acceptance |
|---|---|---|
| Brand | wordmark, stacked mark, icon, monochrome; favicon/app icon; default hero | editable vector + exported variants, name clearance and small-size QA |
| UI design system | one token set; buttons, badges, inputs, dialogs, tabs, tooltips, timer, focus and error states | CSS/components, licensed icon set or original SVG; no baked dynamic text |
| Table/room | one polished default backdrop/felt/rail/trim/lighting set; optional second palette after approval | reusable layered geometry/masks and seat anchors; same layout across skins |
| Cards | one 52-face classic deck, one default back; alternate backs as approved | procedural rank/suit layout + rights-cleared court illustrations, render/readability tests |
| Gameplay chips | five starter denominations × top/side (10 views) or shared renderer | one canonical geometry/template; printed value, contrast and stack test |
| Seat/player | empty/occupied/folded/active/disconnected states, avatar placeholder, dealer/blind/turn markers | components + common vector assets; dynamic names/stacks |
| Stellar | one canonical 2D base and default outfit; 7–8 expression targets, blink and mouth variants, optional first alternate outfit | layered master, compatible anchors/rig, approve motion sample before more |
| Motion | deal/flip, chip move, fold, round start/end, win/all-in, join/turn | CSS/Web Animations or small sprite atlas as justified, finite events |
| Audio | shuffle/deal/flip/chips/turn/win/UI, optional ambiance | short licensed/original loops/clips, normalized levels, voice duck/mute |
| Cosmetics | starter back, chip skin, ring, nameplate/frame, table and optional Stellar outfit variants | metadata/catalog previews, no effect on game rules or monetary rewards |
| Stream overlays | 1080p full scene and transparent public overlay; compact 720p mode; caption/host/camera safe zones | responsive anchors; simulated public events only |
| Marketing | approved hero, app/store thumbnails, screenshot set and social templates | derived from actual final game or clearly marked concept; not fake functional claims |

No broad 3D library, procedural universe, dozen themes, full mocap, paid asset store or mass creator pack in first production slice. Quantity targets adjustable when founder sees benchmark. Optimize for one coherent default game; missing optional cosmetic falls back to validated default.

## 4. Asset source and export contract

Suggested source layout (not created; adapt approved workspace):
```text
assets/source/brand/        editable vector / original masters
assets/source/table/        masks, layers, geometry source
assets/source/cards/        rank/suit templates, court art, backs
assets/source/chips/        parametric source and views
assets/source/stellar/      layered master, rig, poses, outfit layers
assets/source/effects/      sprite/animation sources
assets/source/audio/        original/rights-cleared masters
assets/source/creator/      isolated approved brand kits
assets/catalog/            manifests, preview IDs, rights/provenance
apps/web/public/assets/    generated optimized outputs (or approved CDN)
```
Large masters may use separately approved private asset storage/LFS with access, quota and backup policies; do not commit large binaries blindly or expose them publicly. Version sources, generator scripts and asset recipes. Runtime outputs content-addressed, immutable cache names, manifest version/checksum and fallback. Source art can be PSD, layered SVG, approved paint/rig format, Blender scene for optional chip/table modeling; interchange transparent PNG/WebP, safe SVG, compressed audio. Prefer SVG/CSS for cards/pips/UI/chips where visually suitable; raster for detailed character/table backgrounds. Do not force 3D engine for 2D game. Use modern formats only after browser/OBS/desktop compatibility check; export sRGB, preserve alpha, inspect edge halo on light and dark scenes. Standard aspect ratio, anchor origin, padding and units. Use lossless alpha where needed; avoid repeatedly resaving compressed artwork. Generate thumbnails separately rather than downloading full assets in shop grid.

Provisional export sizes and budgets (measure and revise at SP-09; not promises or hard release requirements without approval): room reference 1920×1080 with 720/1080/optional high-DPI outputs; card master 500×700 or vector, runtime 160×224 and 320×448 candidates; chip 128–256px top/side; avatar/ring 256–512px; Stellar half-body layered master about 1536–2048px tall, 720/1080 render variants; shop previews 256–512px. Initial default graphics transfer target <= 8 MB compressed (exclude model downloads, optional packs, app installer), critical first view target <= 3 MB, previews lazy-loaded; default loaded texture memory target <= 128 MiB subject to device measurement, atlas pages <= 2048 or 4096 only after capability check, avoid long strips exceeding limits. Separate model weights entirely. Do not confuse compressed file size with decoded RGBA memory; estimate width×height×4 bytes plus mipmaps/overhead and measure. Audio short effects as compressed formats with appropriate fallback. Optional asset packs download when selected/previewed, bounded cache, version update and purge controls; never load whole catalog before play. Account for mobile browser and OBS capture compatibility, not just desktop.

Manifest candidate:
```json
{
  "schemaVersion": 1,
  "assetId": "example.default.card.back",
  "category": "cardBack",
  "revision": 1,
  "contentHash": "verified-at-build",
  "variants": [{"format":"webp","width":320,"height":448,"uri":"validated-at-build"}],
  "anchors": {"origin":[0.5,0.5]},
  "compatibility": {"layout":"table-v1","rig":null},
  "fallbackId": "approved-default",
  "rightsRef": "internal-approved-record",
  "previewId": "catalog-preview"
}
```
Illustrative contract, not executable data. Validate exact keys, finite category, nonnegative dimensions, size/hash/format, canonical paths/allowed hosts, license approval, version compatibility, valid fallback/no cycles and missing assets at build time. No arbitrary external URLs, JS/CSS injection, path traversal, unsafe SVG or user-generated executable effects. Rights/provenance metadata private except approved attribution. Public asset manifest not proof of entitlement; server verifies equipped item, projects safe asset IDs; invalid/unavailable asset falls back, no game failure. Cosmetics may never encode hidden information or alter values. Creator pack isolated from community data; only approved art used.

## 5. Character rig and animation implementation

Stage A: founder-approved reference character, front/three-quarter, expression sheet and consistent line/lighting. Stage B: layered PSD/SVG or other appropriate source with documented canvas, pivot and naming; body, back hair, torso/outfit, face, eyes/brows/blink, mouth, front hair and accessories; masks and z-order; no per-outfit face regeneration. Stage C: simple composited 2D sprite renderer with blink, idle, mouth and expression crossfade; evaluate Live2D-style tooling after checking licenses and integration, not mandatory. Stage D: event gestures/poses and outfit compatibility. Stage E: optional polished secondary physics (hair, clothing) only when performance allows. 3D separate future gate. Build one animation sample with actual audio before multiplying outfits.

Minimum proposed mouth shapes: closed/rest, A/open, E/wide, O/round, U/pucker, FV and optional consonant shape; map real TTS visemes if available, otherwise amplitude-based approximation, caption always works. Blink sequence open/half/closed, randomized idle within safe cadence; reduced motion disables unnecessary movement. Expressions as bounded IDs, not generated arbitrary textures at runtime. Event cue fields: eventId, public event kind, approved expression/pose/voice clip ID, priority, duration, expiration, interrupt policy; no secret data. Deduplicate by eventId + effect type, queue limit, expiry; latest authoritative state wins on reconnect. Celebration/gesture cannot block action. Voice queue honors mute, privacy and interruption; never leak hidden card in dialogue. Renderer cannot call game commands. Typed cues and contract tests use synthetic events.

## 6. Creator-branded collection pipeline

Potential sponsored/partner streamer collection: approved logo/color palette/fonts/rights; theme preview with default character and table; branded jacket/accessory, felt decal, chip top/side templates, card back, avatar ring, nameplate/frame, approved OBS overlay, win/all-in cue and audio optional. Choose template-compatible slots rather than bespoke engine code per creator. Distinguish creator controls from player cosmetics; viewer readability overrides. No paid creator program authorized yet. Collect approvals and attribution; use creator brand only within agreed rights, expiry/revocation and fallback. Validate logos at real sizes, no unauthorized likeness/music, no false "official partner" badge. Production workflow: brief → sketch/reference → approved style → deterministic generation/compositing → review → export/preview → manifest validation → staging render checks → human approval → versioned publish/rollback. No automatic publishing, purchases or outreach. Record production hours and QA rework, estimate gross margin only after real costs. Possible later shared GrowthAI Creator Studio pipeline; not a dependency.

## 7. Human + AI graphic production workflow

Jamie controls visual direction, approves references and final quality. ChatGPT may help concept development, mood/shot lists and asset specifications, image generation for approved concept tasks only; generated images are candidates, not automatically licensed production assets or editable rigs. Codex implements reusable procedural components and template generators, animation/renderer, tests, asset manifests, optimization and screenshot harness; not a substitute for artistic judgment. For consistent sprites use canonical reference/master and controlled changes; evaluate alpha edges and line/shape consistency rather than generating every card/chip separately. Use specialist artist/rigging or licensed assets if quality cannot meet target, only with explicit spend/rights approval. Tools such as vector editors, layered drawing tools, Blender, texture packers or local audio editors are candidates; evaluate available licenses and actual output. No mandatory vendor or procurement. Store prompt/recipe and asset version when relevant; avoid embedding private data. Never make an AI cleanup agent delete original assets.

## 8. Visual QA matrix and staged delivery

| Gate | Test and evidence |
|---|---|
| GP-00 / SP-00 | full historical inventory, decode and rights review, duplicate map, no original deletion |
| GP-01 / SP-09 | founder approves art bible, logo draft, character reference, 1080p table mock and mobile/OBS layouts |
| GP-02 / SP-09/10 | build default table, deck/chip templates, tokenized components, states and sample fixtures |
| GP-03 / SP-17 | layered Stellar motion/audio/expressions, outfit compatibility, captions/mute, fallback and low-motion |
| GP-04 / SP-20 | catalog/loadout/fallback, one cosmetic pack, correct preview and ownership, no real purchases |
| GP-05 / SP-22 | screenshot regression, manual art review and actual OBS/browser/desktop tests; rights and performance evidence |

Proposed performance target: smooth 60fps desktop reference and 30fps low/OBS profile if hardware permits; measure p95 frame time (16.7ms/33.3ms target), memory, asset transfer/cache, first playable time, CPU/GPU and OBS dropped frames with and without local inference. Agree acceptable degradation budget on founder's machine plus representative lower-spec device. Never infer FPS from static screenshot. Low mode removes particles, heavy shadows/animated backdrop and caps avatar updates, but preserves gameplay state and readability. Separate GPU budget for model vs rendering; default game usable with no model.

Screenshot fixtures: fixed viewport/device-pixel-ratio, synthetic mode/room/player states, fixed time/seed and stable animations (snapshot settled states); visually inspect desktop 1080p/720p, mobile portrait, landscape and OBS transparency. Cases: default/alternate themes, all supported suits/values, long names, all seats, empty/disconnected, betting/turn/timer, side pots, fold/showdown, blackjack split if supported, held cards if approved, invalid/stale response, model missing, missing cosmetic, reduced motion, color blindness and zoom, connection recovery. Capture public-only payload audit as separate security test. Automated diffs compare approved golden screenshots; allow intentional changes only with review, never regenerate goldens just to pass. Validate manifest IDs and paths, no missing/oversized files, alpha, duplicate content, browser/desktop/OBS compatibility, corrupt downloads, offline/default fallback, animations/cues do not mutate game state. Manual review inspect full size and stream-compressed view, legibility, composition, consistent character proportions, outlines, layering, no artifacts, no flicker, correct card ranks/suits, chip values, safe zones and actual click areas. Log screenshots, device/OS/browser, renderer/model/asset version, FPS/OBS measurements and approval decision.

First future Codex graphics task (Terra after activation and SP-00): only GP-01/02 approved reference-scene prototype; read AGENTS/current state, modernization, art bible and this spec. Use synthetic public fixtures, no Firebase/backend changes, no external providers or purchase, no historical edits. Scope exact files and asset source licenses; no new whole theme library. Acceptance: approved reference, desktop/mobile/OBS renders, measurable file/texture budget, accessible states and default fallback. Run focused UI/manifest tests, lint/typecheck/build where established, screenshot checks and diff/archive parity. Report visual evidence, measurements, missing assets, licenses, blockers, next slice and recommended commit. Do not commit, publish, start next task or claim visual acceptance until founder approves. All work parked.
