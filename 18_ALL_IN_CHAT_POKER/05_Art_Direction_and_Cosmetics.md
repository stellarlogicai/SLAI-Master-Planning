# Art direction, visual production and cosmetics

Document Status: Complete (planning capture; design remains subject to review)  
Implementation Status: Planned / Parked  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker` (parked revival); historical reference `Mercetti/ALL-IN-CHAT-POKER`  
Related Commits: Preferred forensic recovery source `3da6541ea6fa9c0e142f32bef072acda7c96cae8` (January 9, 2026); protected archive `57b42508f4f431f002212a12fe96440be1b0a36c`; earlier December 28 candidate `03b9acb802aff361a61386ddd86a378494ff095a` and historical reviewed HEAD `387516a042469729419cf9d05b97cd835b7d2476` retained as evidence.  
Validation: Source review only; executable recovery and external approvals pending  
Remaining Follow-Ups: See [Roadmap and validation](07_Roadmap_and_Validation.md).

## Detailed production specifications (December 14, 2026)

Read [visual art bible and interface design](11_Visual_Art_Bible_and_Interface_Design.md) and [graphics asset production and QA](12_Graphics_Asset_Production_and_QA.md) for concrete visual direction, surface layouts, asset templates, animation, historical binary inventory and acceptance gates. All artwork/style decisions remain subject to founder approval. No actual assets migrated or created.

## Visual reset

Jamie's skill and quality expectations have increased since the original project. Treat old graphics as an archive/reference, not mandatory reuse. Recover behavior, reuse approved high-quality licensed assets, redesign presentation and replace obsolete/insecure infrastructure. No destructive asset cleanup. Premium cohesive indie-game quality rather than AI-generated collage. Initial direction: anime-style 2D Stellar, elegant expressive dealer, optional silver/blue/purple futuristic SLAI palette (proposal, not approved character sheet). 3D character is later optional, not a V1 blocker. Table can be polished 2D or hybrid with lightweight depth; choose after reference scene and performance proof.

Art bible: approved character turnaround/expressions, face/proportions/silhouette, typography, palette, material/lighting, layout, iconography, animation timing, accessibility, asset formats, scale and budget. Create one polished reference poker room and OBS scene first. Establish card/chip readability, responsive controls, safe areas, private hand view, lobby, profile, cosmetics previews, streamer panel and mobile. No clutter. AI-generated concepts are drafts, not final assets. ChatGPT assists direction/concepts/specs; Codex implements templates/procedural assets, rendering and animation; Blender optional for geometry, vector/2D tools for reproducible assets; human visual QA and founder acceptance. Licensed base artwork or specialist rigging only if needed and approved. Keep editable source and license provenance; no unauthorized brand/logo or voice likeness.

## Stellar animation ladder

Start with canonical 2D bust/half-body, idle, blink, mouth shapes, neutral/speaking/happy/shocked/thinking/smug/celebration expressions. Use layered sprites or rigged 2D (later Live2D-style only after license and tooling review), synchronized visemes/audio, head/eye motion, transitions and event-specific reactions. Dealer gestures need not physically simulate every deal. One consistent rig/base proportions across outfits; separate face, hair, clothing/accessories, expressions, masks, anchor points and animation compatibility. Test clipping, alpha edges, line consistency, scale and mouth timing. Avoid repeated generated character drift. Reduced-motion/text fallback and independent audio/animation failures. 3D GLB/glTF and complex hand rigging deferred until justified.

## Original cosmetics (source-backed)

Historical store type order: cardBack, cardFace, tableSkin, avatarRing, profileFrame, chipSkin, nameplate, dealFx, winFx, other. Original art docs include avatar rings, table skins, tintable card backs, shuffle audio, card flip/deal trails, chip splash, fold dust, all-in burst and chip side views (1/5/25/100/500 denominations). Planned full card decks, frames and streamer/subscriber/drop assets. Original rarity common/rare/epic/legendary; rarity is cosmetic description, not randomized paid reward.

New cosmetics: Stellar outfits (classic, sci-fi, formal, seasonal, cyber, custom creator branding), hairstyles/accessories, expressions/poses; player chip skins, avatar rings, frames, nameplates, card faces/backs, titles, entrance/win/all-in effects; room/table skins, lighting, ambient audio, branded overlays. Distinguish player's equipped visuals from host-controlled public room/Stellar. Optional viewer override for readability/reduced effects. No impact on luck, rules, balance, AI authority or moderation. Chip denominations must be instantly distinguishable, not color-only. Preserve original AIC naming.

## Asset system and production

Versioned catalog: stable item ID, slot/type, creator/rights, preview, manifest, compatibility, rarity, entitlement, availability, asset hash, fallback and accessibility constraints. Host/player loadouts separate; server validates owned items. Preview before equip; public projected loadout never includes sensitive profile info. Cosmetic-only purchases, no gameplay benefits. Initial one default outfit plus 2–3 alternatives is a proposal, not a mandatory asset count. Theme bundle examples: cyber lounge (Stellar outfit/table/chips/cards/effects), luxury, space or seasonal; no commitment to price or paid loot boxes.

Creator production: approved brand kit/logo/colors/fonts, reusable templates for outfit/chips (all denominations), card backs, player frames/nameplates/rings, table, OBS, effects/audio. Human approves brand rights and reference scene, visual variants and complete bundle. Signed/versioned asset manifest, preview staging, cross-client render checks, rollback. Track production hours and contribution margin; do not assume cheap generated art is acceptable. Visual acceptance: screenshot comparison and human inspection on desktop/mobile/OBS, consistent character, clean geometry/edges, accessible contrast, legible cards/chips, measured GPU/CPU/memory/frame pacing and no impact on rules.
