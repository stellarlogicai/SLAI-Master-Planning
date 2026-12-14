# Stellar Poker V1 — visual art bible and interface design

Document Status: Complete planning draft — founder visual approval pending  
Implementation Status: Parked / no asset production or coding authorized  
Last Updated: 2026-12-14  
Implementation Repo: `stellarlogicai/Stellar-Poker`  
Related Commits: historical source `3da6541ea6fa9c0e142f32bef072acda7c96cae8`; protected recovery checkpoint `57b42508f4f431f002212a12fe96440be1b0a36c`  
Validation: Source metadata inventory and design specification only; no image inspection, art creation, render or hardware testing  
Remaining Follow-Ups: rights review, reference-scene approval, production pipeline prototype and visual acceptance.

## 1. Design goal and decisions

A premium community card game for friends, Discord communities and streamers, rather than a business dashboard, generic AI collage or commercial gambling advertisement. Stellar is the distinctive face and personality of the game. Aim for a cohesive, recognizable visual identity that works in a private game room, browser/mobile and on a live stream. Gameplay information remains readable before decorative effects. Modernize visuals while recovering proven behavior, not merely recolor the old game.

Confirmed direction from Jamie: anime-style 2D Stellar first, high quality graphical overhaul, customizable outfits, card/chip skins, nameplates, avatar rings and effects, sponsored streamer collections. No approved final character design, logo, palette, renderer, or art purchase. Proposed direction below is an art-direction starting point, not an approval. See [original art concept](05_Art_Direction_and_Cosmetics.md), [modernization contract](08_Modernization_Implementation_Contract.md), [production specification](12_Graphics_Asset_Production_and_QA.md). SP-09 is the first founder-approved visual benchmark; SP-17 adds animated Stellar; SP-20 adds cosmetic systems. Keep all parked.

## 2. Proposed signature style — Stellar Lounge

A refined futuristic lounge with midnight-blue backgrounds, warm silver metal, dark blue/teal felt, soft cyan illumination and restrained violet accents. Anime dealer with crisp linework and intentional shading; game objects polished and tactile, not competing with the character. A little sci-fi flavor without a room full of neon. Use hierarchy through depth, texture, lighting and negative space rather than excessive glow. Center contrast around cards, chips, actions and faces. One dominant light direction and restrained rim light; shadows and scale consistent. Avoid garish casino motifs, stacks of real cash, slot-machine-style reward pressure, fake licensed brands or misleading monetary cues.

Working palette (sRGB proposals, validate actual contrast/render):
| Token | Hex | Role |
|---|---|---|
| canvas | #0B1020 | Room/background |
| panel | #151E32 | Controls and side panels |
| panelRaised | #1E2940 | Dialogs and seat plates |
| felt | #183A43 | Default table surface |
| metal | #9DAEC7 | Brushed trim, logo detail |
| textPrimary | #F4F7FC | High readability |
| textSecondary | #ABB8CE | Secondary labels |
| accent | #64D8EF | Primary action / turn emphasis |
| characterAccent | #A998F5 | Stellar signature and optional cosmetics |
| valid | #78D9AC | Confirmed/success state |
| caution | #F1C879 | Time pressure, needs attention |
| error | #FF8491 | Denied/error |

Don't encode rules using color alone: add explicit text, icon or shape. The chip colors and suit colors are separate domain tokens. Cards keep recognizable suit glyphs and high-contrast indices. Use 4px spacing rhythm (4/8/12/16/24/32/48), consistent corner radii, moderate elevation, one primary action. Proposed typography: legible licensed modern sans for UI, distinct restrained display face for wordmark only, tabular numerals for chips/timers, clear 0/O and 1/I. Font selection and licenses deferred. Aim for WCAG 2.2 AA-style readability and operability; verify relevant standards at activation. Do not claim certification from design tokens. Contrast target 4.5:1 for normal text, 3:1 for large text and meaningful controls; test final pairings and themes. Touch targets aim 44px or larger; desktop actions also keyboard usable.

Alternate free starter look: Classic Club (forest/dark charcoal, warm cream, brass accents). Future theme candidates: Cyber Lounge, Cosmic Observatory, Luxury Noir, seasonal collections. Theme variants must share layout, component contract, visibility rules and animation anchors. Only one polished default theme is mandatory for first art benchmark. New logo: simple star/suit motif and Stellar Poker wordmark, horizontal/stacked/icon/monochrome marks, small-size legibility; no final logo before approval or clearance.

## 3. Reference scenes and surfaces

Create mockups with synthetic data and explicit public/private content. First review three coordinated surfaces: full desktop table, narrow private-hand companion, and OBS public scene. Founder chooses character silhouette and art style before producing final decks/effects. Suggested desktop hierarchy (not a literal pixel layout):

```text
Header: Stellar Poker | Room / mode | connection | settings
                    Stellar — dealer / caption
             seat        seat        seat
        seat       community / dealer cards       seat
                   pot / public turn / status
             seat        seat        seat
Private area: own hand  |  current legal actions / amount
Optional side panel: public event log / room chat
```

Landscape desktop layout starts at 1920x1080 design reference, validate 1280x720, 1440x900 and 2560x1440 plus ultrawide without forcing aspect ratio. Responsive table uses normalized seat anchors, safe margins and mode-specific card areas. On small screen, reduce background/character footprint, use scroll-safe event history, stack table and private controls, no nested-scroll trap. At 360px and 390px widths: public board stays readable, own cards and primary actions reachable without obscuring other controls. For narrow phone companion prioritize private hand, turn, legal actions, amount confirmation and connection status; not full desktop art. No public overlay accidentally captures private hand, secret deck, token or player-only controls.

| Surface | Visual contract |
|---|---|
| Landing/sign in | Hero illustration of Stellar and table, clear play/host entry, concise explanation, privacy/account links, no promised prizes |
| Lobby / room creation | Mode cards with rule summary, private/public invitation, active players, readiness and connection, selected theme preview |
| Game view | Central board/dealer, stable seat order, name/avatar/virtual stack, current-turn marker, pot and phase, legal actions only, private hand visually separated |
| Spectator / OBS | Public-only frame, transparent overlay or full scene, readable usernames/stacks/board, independent caption, optional streamer camera reservation |
| Host control | Select room/theme, readiness, allowed moderation, volume/effects, local-model health, explicit destructive/leave confirmation; no manual deck control |
| Profile / friends / stats | Approved avatar, nameplate and earned history with verified stats; empty/unavailable states |
| Cosmetics | Category grid, accurate previews, equip/test on sample table and Stellar, clear ownership, compatibility and locked/default fallback |
| Settings | Rendering quality, motion, audio and captions, model selection/download size, privacy/backup and room settings |
| Events / tournaments | Bracket, public progress, charity beneficiary/source if approved, separate fundraising information; no paid-entry or prediction-wager UI |

OBS reference 1920x1080 with transparent composited elements; test at 1280x720 and custom crop. Provisional 5% safe margins for critical info, configurable webcam/caption zones without covering cards or status. Public spectator view uses a separate allowlisted payload and authentication/revocation where needed. No client-side hiding of private data. Visible captions never overlap critical controls. Provide public-only offline/reconnecting state, not stale private content.

## 4. Game art conventions

Cards: consistent 5:7 aspect ratio (proposed master 500x700 or scalable vector), suit/rank indices in two corners, high-contrast face, uniform rounded border, shared art grid. Classic starter deck generated from 13 ranks × 4 suits (52 unique faces), plus one default back; jokers only if an approved mode needs them. Court illustrations (12 cards) may share licensed illustration templates while rank/suit are deterministic. Card backs symmetrical and identical for the selected deck in play; no player-specific markings that reveal ownership/identity of concealed card, no accidental distinguishable backs. Personal cosmetics may affect presentation only where safe. Accessible face labels independent from art. Card flip midpoint must not display a secret rank in public. Don't hardcode card identity in UI image filenames instead of canonical game mapping.

Chips: 1/5/25/100/500 denomination starter concept, top and side views or reusable stack renderer, denomination engraved/printed, pattern and silhouette supplement color, exact numeral remains legible. Canonical values from game engine; art never changes balance. AIC (cosmetic credits) icon visually distinct from free gameplay chips (e.g. star token plus explicit AIC label), not currency symbols. Separate shop and game balance. Stack visuals use count labels and capped piles rather than spawning hundreds of sprites. Default card, chip and seat art works without network or premium item.

Table: separate room backdrop, felt mask, rail, trim, logo decal, shadow, light and seat anchors. Reuse same geometric base for different skins; surface changes never move seat hit targets or card coordinates. Hold'em needs 5 community positions, button/blind/turn marker and pot(s); blackjack needs dealer area and 7-player candidate layout with split-hand expansion; draw mode needs 5 own card slots/hold labels if approved. Separate layouts or adapters per mode, not a single brittle image with text baked in. Verify realistic worst case (large names, stacks, side pots, split hands). Profile frames/avatar rings maintain standardized aperture and padding, no obscured face/name, nameplates support dynamic text. Rarity uses clear labels, not excessive color motion.

## 5. Stellar character design contract

Founder-approved 2D anime dealer design, adult presentation, confident/playful/witty, professional enough for public communities; personality is configurable, not forced flirtation or insults. Suggested initial silhouette: distinctive silver/blue or dark-violet hair accent, expressive eyes, tailored futuristic dealer jacket, subtle star/suit insignia, gloves/accessories optional. Palette/silhouette/age presentation/voice are proposals, not final identity. Character should feel like a recurring VTuber host, not a different generated person for each outfit.

Approval sheet: front/three-quarter view, full or half-body proportions, neutral pose, facial closeups, eye/hair palette, consistent facial landmarks, outfit front/back where needed, silhouette and line weight, transparent layer boundaries, lighting reference, expression sheet and rough motion tests. One canonical base design; all outfits use same scale, proportions, neck/shoulder/eye/mouth anchors. Preserve editable layered master; never require regenerating the entire face to change a jacket. If an outfit needs a new silhouette, define compatibility/masks and human-review. No unauthorized person/voice likeness or imitating a living artist's signature look.

Visible states: neutral/idle, talking, attentive/thinking, pleased/smile, surprised, playful/smirk, concerned, celebratory. Default expression and motion when no model. Animation cues map typed events to approved visual IDs, priority and cooldown; no model-generated asset path or script. Separate mouth shape from facial emotion and eye blink. Optional hand/deal gesture only if convincing and compatible across outfits; actual cards handled by game renderer. Avatar anchor and scale stable in game, OBS and host panel; optional hide/resize per viewer; leave clear space for cards. Captions, mute and motion-off work independently of animation/audio. Details in production doc.

## 6. Motion and sound language

Fast subtle feedback, not spectacle on every turn. Suggested timing targets subject to actual rendering tests: button/hover 100–160 ms; turn highlight 150–250; deal 200–350 per card (stagger cap); flip 180–260; chip slide 200–350; fold 180–250; win flourish 600–1000; rare all-in highlight <= 1.5 s. Time budgets affect presentation only; server deadlines do not wait for animations. For replay/reconnect jump to authoritative final state, no phantom deals or duplicate win animation. Do not imply action succeeded before acknowledgment. Reduced motion: instant state/text, optional simple fade; no flashing or repetitive brightness pulses. Avoid sound or animation that pressures repeat betting; never reward spending as gameplay achievement.

Sound design: quiet room ambiance optional, shuffle, deal/flip, chip slide/stack, turn cue, round-end, subtle celebration, UI click; mix with Stellar voice and Discord/streamer microphone. Separate sliders/mutes (master/voice/effects/music), limiter, ducking optional, captions for speech, no forced sound or copyrighted music. Cue event IDs deduplicate, cancel when stale, no repeated overlap. Use approved original/licensed assets; no reliance on always-online TTS. Performance quality profiles may simplify VFX and avatar motion without changing rules or visible essential information.

## 7. Visual acceptance and founder approval

SP-09 delivers a reviewable art bible + one cohesive scene and representative mobile/OBS prototypes, not final production approval. Compare two coherent aesthetic directions only if Jamie wants options. Approve visual identity, character silhouette and readable table layout first; confirm deck/chips/seat component and default states next; approve one working layered animation before entire outfit library. Human inspection at full scale and compressed stream output, no distorted faces/extra limbs, mismatched card symbols, inconsistent linework or low-resolution halos. Review accessibility, layout and authorized projection together. No claim that a static concept is a finished game asset or production implementation. See [graphics pipeline](12_Graphics_Asset_Production_and_QA.md) for checklist, acceptance and asset budget. ServicesOS remains priority one.
