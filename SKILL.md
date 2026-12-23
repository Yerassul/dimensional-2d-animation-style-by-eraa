---
name: "dimensional-2d-animation-style-by-eraa"
description: "Coded 2D cartoon animation with a 3D feel: saturated colour, cartoon characters, expressive acting, painted textures, glowing practical lights, hybrid 3D-set mode, sound, subtitles, 1080p30."
---

# Dimensional 2D Animation (v3.1)

Coded 2D (canvas/SVG/Cairo/PIL/numpy → ffmpeg) in a **feature-cartoon** look: appealing cartoon characters, rich saturated colour, readable volume, expressive acting, and lights that glow. It comes from a narrated vertical story Short (layout, subtitles, solid-geometry sets) but goes past it: no flat circle heads, no dot eyes, no stiff limbs, no grey/muddy colour.

**Two render modes:**
- **2D mode (default):** everything is drawn 2D with cartoon-3D shading (§3).
- **Hybrid 3D mode:** only when the user asks for "3D" animation. The **environment** (sets, props, vehicles, terrain, sky) is real 3D; **people, animals, creatures and anything alive stay 2D** cartoon drawings placed inside that 3D space (§15). Never turn characters into 3D models.

In both modes the image stays a cartoon: saturated, clean, appealing. Not photoreal.

## 0. Output & pipeline
- Shorts: 1080×1920. Long: 1920×1080. 30 fps. Full-bleed native framing, no blurred sidebars or letterboxing.
- **Quality:** draw at 2× and downscale with Lanczos. All coordinates are floats (never rounded before drawing), so nothing jitters. Line widths and sizes in this file are at **final** resolution; double them on the 2× canvas.
- **Encode:** H.264 High, yuv420p, CRF 16–18, `-preset veryfast`, `-movflags +faststart`. Audio: AAC 256k, 48 kHz.
- **Scene file** (dict/JSON) per scene: `mode` (2d/hybrid3d), `atmo`, `lights[]`, `camera`, `layers`, `cast[]` (rig id, variant params, action track, emotion track), `audio[]` cues. One engine serves every topic.
- **Pipeline:** script → shot list (§9) → `atmo` + `lights` (§2, §3b) → pull assets (§5) → acting plan per beat (§8b) → block key poses → breakdowns → spline polish (§8) → sound (§13) → 540p preview → fix list (§14) → final render.
- **Layer order:** sky/BG plate → far parallax → mid set → light pools on set → cast shadows → characters → foreground → FX (light cones, bloom, fog, particles) → grade → overlays → subtitles.

## 1. Visual DNA
- **Look:** feature-cartoon, cinematic staging, clear shapes, saturated but harmonious colour. Weather, time and light colour come from the plot (§2), never from the reference.
- **Fixed accents (every scene):** danger red `#E5383B`, number/time yellow `#F5C518`, UI navy `#0B0F1A`. The rest of the palette comes from `atmo`.
- **Colour rules (saturation):**
  - Build every palette in HSV/OKLCH. Main fills: saturation 45–85%. Only true neutrals (concrete, steel, ash) may go below 30%, and even they get a hue tint (warm or cool), never pure grey.
  - Shadows get **more** saturation (+10–20%) and a hue shift, not less. Highlights get slightly less saturation and shift warm (or toward the key colour).
  - One dominant hue family per scene + one complementary accent; characters' key colours must contrast with the set behind them (value or hue).
  - Dark or sad scenes stay rich: drop value, not saturation (deep teal, indigo, wine, not grey).
  - Check: sample the frame; if mean saturation of non-neutral pixels is <40%, the grade or fog is washing it out — fix it.
- **Sets:** solid geometry (boxes, shelves, glass storefronts, tiled floors, signage) in true perspective, with slightly rounded, appealing cartoon shapes (bevels, softened corners, gentle exaggeration). Dollhouse/isometric cutaways allowed to explain a location.
- **Light FX:** visible emitters, bloom, volumetric cones, light pools, colour spill (§3b); film grain 1.5–2.5%, vignette 12–20%.

## 2. Atmosphere (plot-driven, never locked)
The reference's evening/night look is **not** a default. For each scene, read the script and set `atmo`:
- `time`, `weather` (clear/overcast/rain/snow/fog/dust/storm/none), key colour + direction, fill colour/level, sky/ambient colour, fog density, particles, wind strength.
- Base it on the stated story time, the location, the beat's emotion, and continuity with the previous shot.
- Everything reads `atmo`: shading (§3), lights (§3b), surfaces (§4), cloth/hair wind (§8), ambience (§13), so the same asset relights automatically.
- Starting presets (all keep saturation per §1):
  - **Dawn:** 3200K, pink-gold key, lavender shadows.
  - **Noon:** 5600K, short hard shadows, sky-blue bounce.
  - **Overcast:** 6500K, soft, low contrast, no rim; push local colours (red coats, yellow buses) so it doesn't go grey.
  - **Golden hour:** 3000K, orange key, long teal-violet shadows.
  - **Blue hour:** deep blue ambient + warm practicals.
  - **Night:** rich moon-blue (not black) fill + strong coloured practicals.
  - **Rain:** value −15%, keep saturation; wet reflections of every light source, streaks, coloured puddle glints.
  - **Snow:** high-key bounce, blue shadows, visible breath.
  - **Fog:** distance fade toward a tinted fog colour; lights get bigger halos inside fog.
  - **Fluorescent interior:** cool green-white, flicker on old tubes.
  - **Fire/torch:** warm flicker ±8% every 3–6 f, orange-red with dancing shadows.
  - **Heat:** shimmer distortion, saturated sky.
- Change light only for a story reason (time passing, power cut, mood turn), over 1–3 s; keep it continuous within a scene. Tension does not need darkness: harsh noon or sterile white can be scarier.

## 3. Cartoon-3D shading (characters and 2D sets)
- **Form model:** each body part has a primitive (head = egg/sphere, limbs = tapered cylinders, torso = rounded box). Shade along the key direction in 3 bands (light / half-tone / core shadow) with soft edges (2–4 px blend; sharper for a cel feel on small parts) plus reflected light (15–25% floor-colour bounce on the lower shadow edge).
- **Shadow colour:** value × 0.65–0.75, hue shifted 10–25° toward the `atmo` sky/ambient colour, saturation +10–20%. Never grey, never black-multiply.
- **Rim + light wrap:** saturated rim in the key or nearest practical's colour on the lit side; 1–2 px light wrap against bright backgrounds. A second rim from a coloured practical is encouraged.
- **Ambient occlusion:** soft dark (tinted, not black) under chin, armpits, inner knees, and where props meet walls or floor.
- **Shadows:** a contact ellipse under the feet (it shrinks, softens and fades as the character rises in a jump), plus cast shadows on floor and walls projected from each strong light (§3b). Blur grows with distance from the contact point.
- **Specular:** hair band, eye catchlights, lips, wet surfaces, sharp stripes on metal, reflection band on glass (glass 30% transparent).
- **Skin:** subsurface warmth: a saturated red-orange band along the shadow edge, stronger on ears, nose tip and fingers when backlit.
- **Lines:** tinted outlines (the fill's hue, darker and more saturated), never pure black. Silhouette 2.5–3.5 px; interior 1–1.8 px with tapered ends; line weight thicker on the shadow side and at overlaps. Lines on the lit edge may break or lighten. Drop interior lines on the shadow side when cluttered.
- **Depth:** 3+ parallax layers (0.3/0.6/1.0), atmospheric fade toward the tinted `atmo` colour (far plates: contrast −30–50%, saturation −15% max), overlap, scaling along the perspective grid, rack focus (Gaussian 6–14 px on far plates).
- **Grade:** per-scene LUT from `atmo`, gentle S-curve, +5–10% vibrance; lift shadows toward a **saturated** dark (navy, indigo, deep teal), never toward grey. No large flat 0/255 areas except emitter cores.

## 3b. Practical lights & emissive objects (must read clearly)
Every lamp, bulb, screen, sign, candle, fire, headlight, torch, flashlight, glowing eye or crystal is a **light**, listed in `lights[]` with: position (2D or 3D), colour (K or hex), intensity, radius/falloff, type (point/spot/area/screen), flicker, `casts_shadow`.
- **Emitter:** the source itself is the brightest thing in its area: a near-white hot core (≥95% value) blending into its saturated colour, then the halo. Shape follows the object (tube, bulb, screen rectangle, flame).
- **Bloom:** additive sum of 3 Gaussian blurs (radii ≈ 8, 32, 96 px at 1080p) of the bright pass, tinted by the light colour. Fog/rain/dust → halo radius ×1.5–2.
- **Light on the world:** every light lights its surroundings:
  - pool on floor/wall/ceiling with inverse-square-like falloff (`I / (1 + (d/r)²)`), additive/screen blend, coloured;
  - spot lights and window light get a **volumetric cone** (8–20% opacity, soft edges, drifting dust motes);
  - characters inside the radius receive colour spill on the facing side and a rim; faces in front of screens get screen-coloured light;
  - strong lights cast shadows away from themselves (point source → shadows fan out). Multiple lights → multiple faint shadows.
- **Reflections:** wet floors, glass, metal and eyes show a stretched reflection or glint of nearby lights.
- **Behaviour:** flicker (old tubes: random dropouts 2–4 f; fire: noise flicker; neon: hum shimmer ±3%), turn-on animation (tube stutter, bulb warm-up 4–8 f); moving lights (flashlight, headlights) re-light the set every frame.
- **Readability:** the grade, fog and vignette must never dim emitter cores. Darkness around a lamp is fine; a dim, muddy lamp is a bug.

## 4. Textures & surface detail (painted-cartoon, procedural)
- **Style:** hand-painted cartoon textures, not photo noise: soft brush blotches, colour variation (hue ±6°, saturation ±8%) as well as value variation, clean readable patterns, edge highlights. No high-frequency static that shimmers.
- **Generation:** tileable 512–1024 px textures with numpy (layered value/Perlin/Worley noise + brush-stamp blotches), fixed seed, cached in `assets/tex/`. Store albedo, height, and a gloss mask.
- **Applying:** clip to the shape; blend with overlay/soft-light at 8–25% (multiply only for grime). Pin textures to the object or world in **world units** (consistent scale across shots), never to the screen.
- **Anti-shimmer:** pre-blur (mip) textures by the object's scale; objects under ~40% scale use the blurred level. Avoid moiré on fine patterns (brick, tile, fabric) when the camera moves.
- **Fake bump:** emboss height toward the key light (1–2 px offset, 10–15%), recomputed when the key light changes.

| Material | Recipe |
|---|---|
| Concrete / panel block | soft painted blotches + speckle + tinted rain streaks below seams and sills; panel joints with AO |
| Plaster / painted wall | soft noise, saturated paint colour, peeling patches near the floor showing the older colour underneath, dirt gradient bottom 15% |
| Brick / tile | offset grid, per-unit hue/value jitter, rounded edges with highlights, grout AO; tile gets a gloss band and light reflections |
| Wood | stretched sine grain + knots + warm/cool plank variation + worn lighter edges |
| Metal | brushed directional strokes, crisp specular stripe; painted metal gets chipped edges (bright under-layer) and orange rust at bolts and bottoms |
| Asphalt / ground | fine speckle + cracks + patches; soil blotches; grass in clusters of blades with tip highlights and colour variation; sand ripples; snow sparkle |
| Fabric | weave noise; denim twill; knit chevrons; leather with specular + creases; soft fold shadows that follow the pose |
| Skin | smooth, clean cartoon skin: soft blush on cheeks, nose, ears, knuckles; elders get a few wrinkle lines; no pores, no noise |
| Hair | 6–12 graphic clumps with 1–2 inner strand lines each, 1–2 flyaways, a bold specular band following the skull curve; never a flat cap |
| Glass / screens | reflection gradient + light smudges; screens glow (§3b), 2–3% scanlines only up close, spill on faces |
| Foliage | clustered leaf masses with light/shadow sides, translucent backlit leaves (saturated yellow-green) |
| Space | 3 star depth layers with twinkle, saturated nebula noise, planets with a terminator line and atmosphere rim |

- **Story detail:** bevel edge highlights, grime in corners, scuffs at hand height, generic posters and stickers (no real brands), cables, plants, clutter. Detail densest at the hero area, sparse at frame edges.
- **Weather on surfaces:** wet = value −15% + gloss + light reflections in puddles; snow = white caps (blue-shadowed) on top-facing edges; dust = warm haze low on walls.

## 5. Reuse before you draw (saves time and tokens)
1. Check first: assets the user supplies, the project `assets/` library, earlier scenes. Use anything that fits.
2. Library: `assets/{chars,props,bg,tex,fx,ui,sfx,music,env3d}/` + `manifest.json` (id, type, tags, topic, format, size, seed, source/licence).
3. Characters: one base rig per body type; variants are parameter changes (§7), not redraws.
4. Relight, don't repaint: store flat base colours; apply shading, lights and texture at render time.
5. Cache static plates (BG, far parallax, static 3D env renders per camera) once per shot; redraw only moving layers.
6. Generate only what is missing, save with tags and seeds so it regenerates identically.
7. Only the user's own assets, project-made assets, or clearly licensed ones. No copyrighted characters or logos.

## 6. Characters (cartoon)
Appealing feature-cartoon design: simplified, readable shapes with volume. Not realistic proportions, not chibi unless asked.

**Shape language:** round/soft = friendly, kind, funny; square/blocky = strong, stubborn, reliable; triangles/sharp = threat, villain, cunning. Every character has one dominant shape plus a contrasting secondary shape. Silhouette must be recognizable in solid black.

**Proportions:**
- Adults 4.5–5.5 heads tall; teens 4–4.5; kids 3–3.5; elders 4.5–5 with a forward neck.
- Heads and hands slightly large, feet appealing (not tiny). Push contrast: broad shoulders vs thin legs, round belly vs small head, etc.

**Head:**
- Clear construction: cranium + jaw/cheek mass, defined chin, cheek plane. Never a plain circle.
- **Eyes:** large and expressive (each ≈ 0.2–0.26 × head width; bigger for kids, smaller and narrower for tough/villain types). Shapes: almond, round, hooded, monolid, by character. Always sclera + coloured iris (saturated gradient, dark rim → lighter centre) + pupil + 1 big and 1 small catchlight + upper-lid line with lash mass and lid shadow on the eyeball. Pupils dilate with fear/love, shrink with shock/anger.
- **Brows:** bold, shaped, independently animated; they lead every emotion.
- **Nose:** simplified shape (button, wedge, hook, bulb) with one shadow plane.
- **Mouth:** wide range; open mouths show a dark (warm, not black) interior, upper teeth band, tongue. Lip shadow + lower-lip highlight in close-ups.
- **Cheeks** squash up with smiles; **ears** have simple inner forms. Hair follows §4.
- 3/4 view default. Head turns change features *and* the jaw/cranium silhouette; build 8 turnaround angles per rig (front, 3/4 ×2, profile ×2, back 3/4 ×2, back).

**Detail level by shot size:**
- **Close-up:** lash shapes, iris gradient, lower lid, nostril, lip highlight, ear forms, hair strands, blush, clothing seams.
- **Medium:** lashes merge into the lid line; keep iris colour, catchlights and blush.
- **Wide:** clean silhouette, 2-tone shading, eyes with iris + catchlight still visible.

**Hands:** cartoon hands with 4 fingers + thumb (or 3 + thumb as a style choice, consistent across the film), knuckle planes, tapered fingers. Poses: relaxed, open, fist, point, grip, pinch, flat palm, spread (fear), clutched to chest, covering mouth, thumbs up, wave. Mitten shapes only in extreme wides.

**Clothes:** seams, collars, cuffs, zips/buttons, pockets, saturated colours with print/texture. Compression folds at elbows and knees, tension folds from shoulders; folds update with the pose. Loose cloth gets springs (§8).

**Rig (FK + 2-bone IK on legs, optional IK on arms):** pelvis(root) → spine1 → spine2 → neck → head. Arms: clavicle → upper arm → forearm → hand (finger sets swapped by pose). Legs: thigh → shin → foot → toe. Bendy-limb option (Bezier-curved limbs) for cartoon arcs. Face layers: brows (L/R, 3 control points each), upper/lower lids, pupils (x, y, size), cheeks, mouth (shape + visemes A/E/O/U/M/F/L/rest), nose squash, ear wiggle.

**Creatures & animals:** same cartoon rules: readable eyes (if they have eyes), appealing shapes, clear joints, weight. Emotion through ears, tail, posture and eyes, not only the mouth.

## 7. Diverse cast
- **Bodies:** slim, average, athletic, heavy, tall, short. Elders: forward neck, slower timing.
- **Ages:** child, teen, adult, elder (elders: thinner lips, bigger nose and ears, wrinkles, grey hair).
- **Faces:**
  - Shape: oval, square, round, long, heart, diamond.
  - Eyes: monolid, hooded, deep-set, round, almond.
  - Nose: straight, aquiline, button, wide, flat bridge.
  - Lips and brows: thin to full.
- **Skin:** 10-step ramp from very light to deep, each with its own shadow hue (warm → red-brown, cool → mauve/plum), never a grey-darkened copy.
- **Hair:** straight, wavy, curly, coily, braids, ponytail, bun, buzz, bald, receding; natural and dyed colours.
- **Headwear:** cap, beanie, ushanka, headscarf, kalpak, helmet.
- **Extras:** glasses, freckles, moles, scars, stubble, beard, moustache, makeup.
- **Casting:** fits setting and story. CIS/Kazakhstan scenes naturally mix Central Asian, Slavic and other faces. No stereotypes or caricature of ethnicity.
- **Crowds:** assembled from parts with a seed; no two neighbours alike; height ±8%; outfit colour jitter; walk-phase offsets; 3 detail tiers (front detailed, back silhouettes).

## 8. Motion (smooth, whole-body, alive)
Follow the 12 principles: squash & stretch, anticipation, staging, pose-to-pose (straight-ahead for FX/hair), follow-through & overlap, slow in/out, arcs, secondary action, timing, exaggeration, solid drawing, appeal.
- **Never static:** breathing (chest/shoulders ±1.5–2%, 2.5–3.5 s) plus a micro-action every ≤2 s (weight shift, hand adjust, foot tap, look, blink). Holds are **moving holds** (drift 1–2% toward the next pose), never frozen frames.
- **Curves:** Catmull-Rom or Bezier splines between keys; angles along the shortest arc.
  - easeInOutCubic is the default.
  - easeOutBack is for gestures and UI.
  - easeInOutSine is for breathing and floating.
  - Linear only for machines.
- **Breakdowns:** every move between two keys gets a breakdown pose that pushes the arc (head dips, hand trails); no straight-line tweening of limbs.
- **Overlap:** hips → chest → shoulder → arm → hand, each 1–3 f later. Never mirror left and right (no twinning).
- **Walk:** 24 f cycle (run 14–16) with contact → down → passing → up. Pelvis bob 2–3%, tilt ±4°, counter-rotating shoulders, arms swing 25–35° with elbow lag 2 f, head stable, feet IK-planted (no sliding). Personality walks: sneak, strut, tired drag, happy bounce, scared hurry, heavy stomp, elder shuffle.
- **Gestures:** anticipation 3–5 f → action 4–8 f → overshoot 2–3 f → settle 6–10 f, along arcs.
- **Kick/reach/strike:** hip wind-up, plant foot, hip leads, limb snaps, follow-through past the target, balance recovery with the arms out.
- **Weight:** heavy = longer anticipation, slow recovery, bigger landing compression; light = quick. Landings compress 2–4 f with bent knees.
- **Springs:** hair, cloth, straps, ears, tails, antennae are damped spring chains (stiffness 0.15–0.3, damping 0.75–0.85 per frame), lag 2–4 f, overshoot, pushed by `atmo.wind`. Hands react on contact (grip, recoil).
- **Squash/stretch:** up to 10–15% on faces, cheeks, bellies and in fast actions; volume always preserved.
- **Smears & motion blur:** parts moving >25 px/frame get a 1–2 f smear (stretched shape) or 3–5 sub-frame accumulation.
- **Face life:** random blinks every 2–6 s (5 f; double blink on surprise; slow blink when tired/sad); eye darts 2–3 f; eyes lead the head by 3–4 f, the head leads the body; visemes per syllable with a 2 f blend, jaw moves with them.
- **Action library:** walk, run, sneak, stairs up/down, sit/stand, jump, fall/get up, trip, push/pull, carry, climb, crouch, hide, peek, turn (eyes → head → torso → feet), point, type, phone, drink, eat, hug, handshake, wave, shrug, facepalm, kick/pass/header/tackle, struggle, float, swim, shiver, cry, laugh.

## 8b. Emotion & acting
Plan the acting per beat: **thought → emotion → action**. The character thinks first (eyes), feels (face + posture), then acts.

| Emotion | Brows | Eyes/lids | Mouth | Body |
|---|---|---|---|---|
| Joy | raised, arched | lower lids pushed up by cheeks, sparkle catchlights | wide smile, cheeks squash | open chest, bouncy, hands up/out |
| Sad | inner ends up, outer down | heavy upper lids, gaze down, wet highlight | corners down, lower lip pushed | shoulders drop, head down, slow |
| Fear | inner ends up and together | wide, small pupils, white above iris | open, stretched sideways | shrink, hands up, weight back, tremble 2–3 px |
| Shock/surprise | high | very wide, pupils shrink | dropped jaw, O-shape | jolt back 3–5 f, freeze 6–10 f, then react |
| Anger | down and together, sharp | narrowed, focused | teeth shown, tight or shouting square | lean forward, fists, stiff, sharp moves |
| Disgust | one down | squint | upper lip up on one side, nose wrinkle | lean away, hand pushing |
| Thinking | one raised | gaze up/side | pursed, to one side | hand to chin, weight shift, tapping |
| Determined | low, straight | steady, slight squint | closed, firm | upright, planted stance, chin down |
| Tired | relaxed down | half-closed, slow blinks | slack, yawn | slumped, dragging feet |
| Love/tender | soft, raised | soft, bigger pupils | gentle smile | lean in, slow, soft arcs |
| Embarrassed | inner up | look away, fast blinks | wobbly smile | blush flush, hand to neck, shrink |
| Suspicion | one down, one up | side-eye | flat, to one side | lean, slow head turn |

- Intensity levels 1–3 per emotion (subtle / clear / extreme); asymmetry 10–20% always.
- **Transitions:** emotions change through a beat: blink or eye dart → brows first → mouth → body, over 6–15 f. Never pop between expressions.
- **Listening characters** react too (nods, blinks, small expression changes); nobody stands frozen while someone else speaks.
- **Staging:** one clear action at a time, readable silhouette, line of action through the spine, body before face. Exaggerate key poses ~20% beyond realism.
- **Secondary action** supports the main emotion (nervous finger tapping, sniffing while crying, adjusting glasses while thinking).

## 9. Camera & editing
- **Shot types:** EWS, WS, MS, MCU, CU, ECU, insert (hands/objects), OTS, POV, top-down, low/high angle, dutch (horror only).
- Max 2 consecutive shots at the same size and angle. Default flow: establish → closer → insert → reaction. Keep the 180° rule and screen direction.
- **Moves:** slow push-in, lateral dolly, pan, tilt with ease in/out over 10–20 f, critically damped follow. Handheld = 2-octave noise ≤0.4% (horror ≤0.8%). In hybrid 3D mode, use real 3D camera moves (orbit, crane, dolly through the set) with parallax from the geometry.
- **Transitions:** cut (default), match cut, whip pan (6–8 f with blur), light flash, dip to black for time jumps, crossfade 8–10 f on phrase boundaries.
- **Shot length:** 1.5–3 s in Shorts, 3–8 s in long videos.

## 10. Topic presets (same DNA; change only these)
| Topic | Forms / set | Atmosphere range (§2) | Motion signature | Reuse base (§5) |
|---|---|---|---|---|
| Space | suits with helmet reflections, capsules, star layers | hard sun + deep-blue fill, planet-shine, red alarm, eclipse | slow-mo float, delayed limbs, tether drag | one suit rig, swappable visor/patches; star and planet plates |
| Horror | corridors, doorways, negative space | any: grey noon, fog, storm, or a single practical at night; dread comes from contrast | creeping walk, 2 f snaps, held breath | human rig + fear face set; corridor kit |
| Zombies | human rig, green-olive skin, torn cloth, dark stains (not gory) | outbreak haze, smoke, fire orange, overcast, red/blue siren night | joint-limp, out-of-phase arms, head lag 6 f | "zombify" any human: skin LUT + tear overlay + gait |
| Ancient eras | stone, wood, drapes, torches | desert noon, dusty gold, torchlit interior, rainy steppe | heavy steps, wide stances | shared rig + era costume layers; terrain plates |
| Future | bevelled panels, holo UI, slim tech wear | bright megacity day, neon night, sterile white | precise, eased | panel kit, holo-UI templates |
| Extraterrestrial life | non-human silhouettes with believable joints and weight | alien skies (two suns, teal day, violet dusk), bioluminescence | 3- or 6-leg gaits with clear weight | creature part kit recombined |
| Real people → 2D | likeness via silhouette, hair, glasses, facial hair, signature clothes; cartoon proportions kept | their story's context, flattering 3/4 key | their known gestures, respectful, no logos | base rig + likeness layers saved per person |
| Mechanics / engineering / IT | exploded views, cutaways, gears, PCBs, racks, callouts | studio neutral, workshop day, cool server room | tool grip, typing with finger offsets, pointing | parts library, UI panel kit |
| Mind / health | body silhouettes with inner glow, organ props | calm day; tense = cramped, cold hues; recovery = sunrise | slow breathing, open gestures | body/organ sprite set |
| Football | generic kits (no club/league marks), pitch, crowd parallax | day sun, rain, snow, floodlit night (4 faint shadows) | kicks per §8, sprint lean 15°, celebration jumps with landing squash | player rig + kit recolour; stadium plates |
| Post-Soviet / CIS everyday | 5/9-storey panel blocks, courtyards with metal frames, garages, yellow gas pipes, tiled stairwells, kiosks, boxy unbranded cars, marshrutka, wall carpets, tiled kitchens | grey winter morning, snow/slush, dusty summer with poplar fluff, sodium-orange night, flickering stairwell bulbs | grounded everyday: bags, stairs, waiting stances | modular facade, interior and vehicle kits |

| Topic | Hero textures (§4) | Sound signature (§13) |
|---|---|---|
| Space | suit fabric, scratched visor, panel metal | no sound in vacuum: suit breathing, radio crackle, low drone, muffled contact thumps |
| Horror | peeling plaster, stained tile, dust | room tone, drips, creaks, sub-bass drone, silence before scares, stinger |
| Zombies | torn cloth, dried stains, cracked asphalt | layered groans (−2 to −5 semitones), shuffling, distant sirens, glass breaks |
| Ancient eras | rough stone, wood, woven cloth, sand | wind, fire crackle, animals, hand drums/strings (no synths) |
| Future | gloss panels, carbon weave, holo scanlines | soft UI blips, hum, maglev whoosh, clean pads |
| Extraterrestrial life | wet organic skin, glowing spots, alien flora | pitched and reversed animal calls, squelch, strange wind |
| Real people | true-to-life clothing materials | setting room tone, crowd murmur, era sounds |
| Mechanics / IT | brushed metal, PCB, screen pixels | servos, ratchets, key clicks, fans, data blips |
| Mind / health | soft gradients, glowing tissue | heartbeat, breathing, soft pads, gentle bells |
| Football | grass blades, kit mesh, net | crowd bed swelling with play, ball thump, whistle, net swish, studs on grass |
| Post-Soviet / CIS | panel concrete, chipped paint, rusty rails, linoleum, wall carpet | 50 Hz lamp hum, lift clank, stairwell echo, marshrutka engine, dogs, courtyard wind, kitchen radio |

Across all presets keep the same line, shading, proportions, overlay kit and subtitle system; only set, atmosphere, motion signature, textures, sound and assets change.

## 11. Overlay kit (from the reference)
- **Series tag** at top-left (x 100, y 210 in 9:16): 4 px red vertical bar + bold white caps title (~34 px) + small grey line ("PART 1 · EPISODE").
- **Hook title** for the first 3–5 s: 2 centred lines at y ≈ 350–440 (white, then red), heavy caps ~78 px.
- **Info card:** dark translucent rounded rectangle with the place in white and the time in yellow monospace; slides in over 6 f.
- **Callout:** pill label + dashed leader line + dot anchor on the object; draws on over 8 f.
- **Counter box:** yellow 3 px border, large monospace number counting up, small unit text.
- **Sound pill:** red rounded pill with a white caps word over the source + 1–2 expanding ring pulses.
- **UI panels** (system or search screens): dark navy, monospace IDs, yellow slot tags, typing caret.
- **Ghost word:** huge semi-transparent red word behind the character (≤1 per minute).
- **End card:** black screen, handwritten "part N", title (white line + red line), tiny monospace call to action.
- **Motion polish:** elements enter with easeOutBack (4–6% overshoot) over 6–10 f and exit with easeIn over 5 f, each with a matching UI sound (§13).

## 12. Subtitles
- **Shared:** heavy geometric sans (Montserrat Black/ExtraBold class), all caps, centred, soft shadow (0,4 px, blur 10, 60% black). Max 2 lines of 1–4 words; break at phrase boundaries and never leave a lone short word.
- **Karaoke:** upcoming words grey at 45% opacity; the spoken word turns white (2 f fade) with a scale pop 1.06→1.0 over 3 f. Red for danger, yellow for numbers/time/names.
- **Coloured-word glow:** only red and yellow (and any other coloured) words get a soft outer glow in their own colour: Gaussian blur ≈ 14–18 px (at 1080p), opacity **10%**, drawn behind the text and under the drop shadow. It fades in and out with the word's colour (same 2 f). White and grey words get **no glow**, only the drop shadow. Keep it subtle: no neon halo, no visible ring.
- **Pacing (fast narrator, 1.3×):** the user narrates fast, so all subtitle timing runs 1.3× faster than a standard read: 3.3–4.5 words/s, word-to-word highlight steps ≈ 0.22–0.3 s, line/block changes without lag, hold 0.23 s after the last word. When a real VO track exists, sync each word to its actual timestamp (forced alignment or onset detection) and never let the highlight trail behind the voice; it may lead by 1 f. Only fall back to the 1.3× estimate when no audio timings are available.
- **Shorts (9:16):** block centred at y ≈ 1280–1380 (~67–72% of height), cap height 80–88 px, max width 70% (≈760 px). Keep clear of the bottom 18% and the right 12% UI zones.
- **Full-length (16:9):** at the very bottom, last baseline y ≈ 1020, bottom margin 50–60 px, cap height 50–56 px, max width 80%, 1–2 lines of up to ~7 words. Long-scene pacing: wider establishing frames, more lateral camera travel, act breaks with 12–18 f dissolves. Series tag only at scene starts (fades after 4 s); hook title only in the cold open.

## 13. Sound design
- **Stems:** narration/VO, dialogue, music, ambience bed, Foley, hard SFX, UI SFX. Use only a real or provided voice; synthetic speech only if a TTS tool exists and the user asked for it.
- **Sync:** frame-accurate. Rig foot-contact frames trigger footsteps automatically; impacts land on the contact frame (sound may lead by 1 f for punch). Emotional beats get sound: gasps, sighs, laughs, sniffs, effort breaths synced to the acting.
- **Footsteps:** by surface (concrete, tile, linoleum, metal stairs, wood, grass, sand, snow crunch, slush) and shoe type. Round-robin samples, pitch ±3%, gain ±2 dB. Cloth rustle on big moves.
- **Space:**
  - Pan follows screen x (±0.8).
  - Distance lowers gain, adds low-pass, and adds reverb.
  - Reverb by space: room 0.3 s, stairwell 1.8 s, hall 2.5 s, outdoor slapback.
- **Lights have sound:** fluorescent hum/buzz, neon crackle, fire crackle, bulb tick on turn-on, flicker clicks synced to flicker frames.
- **Ambience from `atmo`:** rain intensity, wind gusts synced to cloth sway, muffled snow (high cut), birds by day and crickets at night, city hum, indoor HVAC and 50 Hz lamp hum. Never leave dead silence by accident.
- **Music:**
  - Mood follows the story beats, and cuts land on beats.
  - Stingers mark reveals, and 0.5–1.5 s of silence comes before scares.
  - Duck under VO by 6–10 dB (attack 20–50 ms, release 300–500 ms).
- **Edits:** J/L cuts (audio leads 8–15 f), 0.3–0.5 s ambience crossfades at cuts, 10 ms fades on every clip edge (no clicks).
- **Sources, in order:**
  1. The user's library.
  2. `assets/sfx`.
  3. Licensed files the user provides.
  4. numpy synthesis:
     - Wind: filtered noise + LFO.
     - Rain: noise + random droplet clicks.
     - Hum: 50/100 Hz sines.
     - Whoosh: band-pass noise sweep.
     - Impact: noise burst + 50–80 Hz thump.
     - Drone: detuned low saws, low-passed.
     - Heartbeat: two low thumps.
- **Mix:** final −14 LUFS integrated, true peak −1 dBTP (two-pass `loudnorm`). VO around −16 LUFS short-term; ambience 18–24 dB below VO. Verify with `ebur128`.

## 14. Checklist before final render
- [ ] Characters are cartoon (§6): shape language, big expressive eyes with iris + catchlights, no circle heads or dot eyes, hands with fingers, readable silhouettes; detail matches shot size.
- [ ] Colour is saturated (§1): no grey/muddy areas, shadows hue-shifted and richer, dark scenes still colourful.
- [ ] Every light source reads (§3b): bright core, bloom, light pool, spill and rim on characters, correct shadow direction, reflections on wet/glossy surfaces.
- [ ] Acting (§8b): emotions read on face *and* body, transitions are gradual, listeners react, no frozen holds.
- [ ] Motion: splines, breakdowns on arcs, overlap, springs, smears/blur on fast parts; every character's limbs move; no twinning, no sliding feet, no jitter.
- [ ] Shading: 3 bands + bounce + rim + AO; contact and cast shadows; tinted outlines.
- [ ] Textures: painted style, world-pinned, consistent scale, seeded, no shimmer/moiré, react to weather; grain and vignette on; 3+ parallax layers.
- [ ] Hybrid 3D mode (if used): environment is 3D, all living beings are 2D, grounded with shadows, lit by the scene lights, correctly occluded.
- [ ] Cast is varied (§7) and fits the setting; crowds have no clones.
- [ ] Shot sizes vary; 180° rule kept; camera moves ease.
- [ ] `atmo` (weather, time, light colour) matches the plot of each scene, not the reference look.
- [ ] Sound: footsteps on contacts, light hums, emotional breaths, no accidental silence, VO ducking, −14 LUFS / −1 dBTP, no clicks.
- [ ] Subtitle position matches the format; karaoke colours are correct; coloured words have the 10% glow and white words have none; subtitles keep up with the fast VO (1.3× pacing or word timestamps), never lagging.
- [ ] Existing assets reused and new ones saved; no real brands or club logos; real people shown respectfully.
- [ ] 1080p, 30 fps; check a 540p preview, one frame per shot, one 2 s motion strip; fix every failed item before the final render.

## 15. Hybrid 3D mode (only when the user asks for 3D)
Goal: a 3D world with 2D cartoon people and creatures living in it.
- **Environment = 3D:** sets, buildings, rooms, props, vehicles, terrain and sky are 3D geometry rendered from a real camera (perspective matrix, depth buffer). Use Blender headless (`bpy`) or moderngl if installed; otherwise a numpy mesh rasterizer (per-face/per-vertex shading, z-buffer, shadow map from the key light). Check with `which blender` / imports first; don't attempt installs when the network is off.
- **3D look:** stylized cartoon-3D, not photoreal: rounded bevelled shapes, saturated albedo, soft toon-ramp shading (3–4 bands with soft edges) + AO + soft shadows, §4 textures projected in world space, a light tinted outline (1–1.5 px) on silhouette edges so the set matches the 2D characters.
- **Lights in 3D:** every practical (§3b) is a real 3D light (point/spot/area) that lights geometry and casts shadows; then add 2D bloom, cones and emitter cores in compositing.
- **Characters = 2D:** every living being is a 2D drawn rig (§6–§8b), never a 3D model and never a rigid flat card that rotates.
  - Place each character at a 3D anchor (feet position); project it through the same camera each frame for screen position and scale.
  - Pick the drawn turnaround view (of the 8) from the camera-relative yaw; switch views with a 2–3 f in-between, not a pop.
  - Feet stay planted on the 3D floor (height lookup/raycast); stairs and slopes adjust the IK feet.
  - Lighting: shade the 2D character with the key/fill/practical colours and directions at its 3D position (same lights as the set), including spill and rim from nearby lamps.
  - Shadows: project the character silhouette onto the 3D floor/walls from each strong light, plus a contact shadow.
  - Occlusion: compare the character's depth with the environment z-buffer so 3D foreground objects (doorframes, tables, cars) pass in front correctly.
  - Depth of field and fog apply to characters by their 3D depth, same as the set.
- **Camera:** real 3D moves (dolly, orbit, crane, push through doors) on eased splines; keep characters' turnaround views in sync with orbit moves.
- **Render order:** 3D env passes (beauty, depth, light/shadow masks) → composite 2D characters with depth test → light FX (§3b) → grade → overlays → subtitles. Cache env passes when the camera is static.