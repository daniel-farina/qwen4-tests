# X-WING flight demo — build log

This file documents the experiment: every prompt that was sent, every loop that was started,
and what each iteration changed. It is appended to as work proceeds; nothing here is rewritten
after the fact.

## Mission (verbatim, as sent)

> next, create a new demo inside /xwing  it will be a 3d xwing fighter yet, you must document
> the prompts I sent, loops i sent, etc as you build it, start a loop and improve it as much as
> possible for the next 1 hour, the iteration shouod run very often as often as possible and
> make the game better, realsitic, etc, you cna do research on chrome for resources, tectures
> and ways to improve the game, you must write teh code yourself.

Interpretation notes: demo lives at `~/qwen4_demo/xwing/` (next to `island/` and `tetris/`);
"write the code yourself" = all geometry, textures and game code are hand-built in this file —
no borrowed game assets or engines. Only dependency: three.js r160 from CDN.

## Conventions

- One entry per iteration: timestamp, what changed, how it was verified.
- User prompts are quoted verbatim (typos preserved) and listed here the moment they arrive.
- Loop prompts (the scheduled re-fires) are listed as they fire.

---

## Prompts & loops index

| # | kind | timestamp | text (short) |
|---|------|-----------|--------------|
| P1 | user | 2026-12-06 ~07:0x | "next, create a new demo inside /xwing … write teh code yourself" (full text above) |
| P2 | user | 2026-12-06 ~07:5x | "too slow, loops shpuld run faster based on yorur progress? and you should aim todo more on eahc loop?" |
| P3 | user | 2026-12-06 ~08:0x | "xwing should fold as you go faster? multiple camera angles? more plants, relistci tecture? shooting? enemies, etc?" |

P2 response: loop cadence tightened to ~4-minute wakeups and iterations widened to whole
feature layers (see v4/v5). P3 interpreted: S-foils fold with throttle ✓, camera modes ✓,
"plants" read as *planets* (second system added) ✓, realistic textures ✓ (bump-mapped hull,
banded rust world), shooting ✓ and enemies ✓ (v4 combat layer).

(Loop prompts are appended below as they fire.)

---

## Iterations

### v1 — 2026-12-06: first flyable build
- Hand-built X-wing from primitives: lathe-free fuselage (nose cone + body + tail cylinders),
  canopy sphere with frame torus, four S-foil wings in attack position (tapered+swept box
  planforms, mirrored with winding fix), four engine pods with additive glow discs, four
  wingtip cannons, dorsal spine, red squadron stripe.
- Procedural 512² hull texture: panel seams, sub-panels, rivets, weathering, stripe.
- Scene: 3200-star shell with per-star hue jitter, banded planet with additive atmosphere rim,
  warm sun + cool rim light, ACES tone mapping.
- Flight model: throttle (W/S), pitch (↑/↓), yaw (←/→), roll (Q/E), Shift boost; quaternion
  integration along local +Z; visual bank eased from yaw input; soft 900 m world bound.
- Chase camera: exponential smoothing, drag-to-look offset.
- HUD: speed, throttle bar, heading, mode (CRUISE/COMBAT/BOOST/AUTO); boot overlay.
- `?auto=1` attract mode: scripted gentle circuit for screenshots / hands-off viewing.
- Verified: headless/embedded screenshots (see commit history), console clean.

### v2 — 2026-12-06: visual sanity pass
- Chase camera closer (9.5 → 7.2 m behind, 2.3 m up); ambient light 0.55 → 0.85 so the hull
  reads against black sky; engine glow discs shrunk (0.17 → 0.13 r) and dimmed so they stop
  reading as white balls; HUD key list hidden under 860 px, title shortened.
- Verified by screenshot: ship silhouette and S-foil X legible, HUD panels clean, console clean.

### v3 — 2026-12-06: emitters, exhaust, audio, headlight
- EffectComposer + UnrealBloomPass (threshold 1.0 so only true emitters bloom) + OutputPass;
  engine glow color pushed above 1.0 in linear space (HDR basic material).
- Exhaust plumes: open additive cones behind each nozzle, length + opacity follow
  throttle/boost with per-engine flicker.
- Synthesized engine audio (WebAudio, no assets): saw + triangle oscillators through a
  lowpass; pitch, filter and gain track throttle and boost; M toggles; starts on first
  user gesture (autoplay policy).
- Tuning pass after first screenshot: bloom 0.55 → 0.32, glow HDR toned down, plus a faint
  camera-parented headlight (with its target parented too — first attempt pointed at the
  world origin) so the hull never reads fully black when flying away from the sun.
- Verified by screenshot: engines glow with halos, plumes visible, hull legible, console clean.

### v4 — 2026-12-06: combat layer (guns, drones, explosions, score)
- Bolts: 48-mesh pool, additive HDR red, alternating wingtip pairs, 320 m/s, 1.5 s life,
  converging fire direction (wingtip cannons cross at range); Space or click (no-drag) fires.
- Drones: six TIE-style opposition craft (sphere cockpit + hex panels + struts) built from
  primitives; steer-to-engage AI (close >260 m, engage >60 m, else loom), billboard-free
  lookAt orientation; kill → particle burst (18 additive billboards) + flash sphere + synth
  boom (filtered noise); respawn timer per drone.
- Synth SFX: laser (square sweep 920→160 Hz) and boom (lowpass noise burst) on the shared
  AudioContext created by the first user gesture.
- HUD: KILLS counter; `__xwing` test hooks (state / droneInFront / fireNow).
- Verified: scripted kill — drone placed 70 m ahead, volley fired, KILLS incremented to 1,
  drone count returned to 6 via respawn; console clean. (First attempt missed: hit sphere
  2.1 m was tighter than the ±2.3 m cannon offset — widened to 3.2 m + convergence.)

### v5 — 2026-12-06: foils, cameras, second system, relief textures
- S-foils fold with throttle: attack position at cruise closing toward the burn, smoothed
  per-frame (mechanism reads on camera); `fold` exposed in test state.
- Camera modes cycled with C (and `?cam=` param): CHASE / TIGHT / COCKPIT (canopy-mounted,
  ships with the hull) / CINEMATIC (slow side swing); HUD shows active mode.
- Second star system: rust world with storm spot + moon + 220-rock instanced asteroid belt.
- Hull bump map (same canvas as albedo) so panel seams catch light as relief.
- Verified: screenshots show mid-fold foils, CAM/KILLS HUD rows, console clean; kill path
  re-verified after hit-radius fix.

### v6 — 2026-12-06: two-way combat + damage feedback
- Enemy fire: green HDR bolts (32-pool), drones engage inside 140 m with target leading and
  dispersion so volleys miss sometimes; per-drone cooldown.
- Player damage: hull integrity 100 → hits of 5–12 (tuned down from 8–16 after a scripted
  test showed one close drone stripping 57% in 4 s), red vignette flash, decaying camera
  shake, HULL row + color-shifting bar in the HUD.
- Death & respawn: integrity 0 → 30-particle burst + flash + boom, ship hidden 3 s, then
  reappears at (0, 0, −260) with full hull.
- Muzzle flashes on the player's cannons (8-sphere pool, 70 ms).
- Cockpit glass: body.cockpit class shows canopy frame/struts/defroster overlay in COCKPIT
  camera mode.
- Verified: scripted test — drone placed 45 m ahead fired volleys; HULL fell 100 → 43 and
  enemy bolts were live in state; console clean.
- Balance pass: a second test showed the whole swarm converging (auto-flight circles into
  them) and stripping the hull in ~8 s. Engage range 140 → 100 m, cooldown 3–6 s, hits
  4–10. Swarm pressure stays real but survivable while dodging.

### v7 — 2026-12-06: researched atmosphere pass
- Research (per loop prompt): procedural star bands / sky domes from
  https://github.com/CK42BB/procedural-stars-threejs and
  https://skills.rest/skill/procedural-starfield; streaming point field + hold-to-warp fov
  kick from https://woodenraft.games/blog/make-gpu-starfield-effect-in-threejs and
  https://webdevpuneet.com/ui-snippets/three-starfield-warp/
- Milky Way dome: 1024×512 baked canvas — diagonal galactic band gradient, bezier dust
  lanes, 2600 baked stars denser inside the band — on a 1600 m back-side sphere, slow spin.
- Speed dust: 400 additive points streaming past the hull opposite ship velocity, respawning
  in a forward shell; opacity rises with throttle and boost.
- Sun glare: HDR additive sprite parked 1200 m along the sun direction from the camera,
  faded by view alignment (pow 6) so it only blooms when you look toward it.
- Boost fov kick: 62° → 70° eased while boosting (+2° cruise) for a sense of speed.
- Verified: screenshots (band visible, dust at cruise throttle), console clean.
- Two dome fixes after first screenshots: full-width band fill (a partial rect left a hard
  seam where the sphere texture wraps) and layered soft gradients instead of lane strokes
  (26 thick latitude strokes read as concentric rings from inside the dome). Point sprites
  also got a soft round dot map — stars and dust no longer render as hard squares.

### v8 — 2026-12-06: damage smoke + cockpit instruments
- Damage smoke: 30-billboard pool trailing the ship below 50% hull, grey, rising and fading.
- Cockpit instrument strip: canvas gauges (attitude horizon tilting with bank and sliding
  with climb, throttle bar, hull bar) on a plane parented to the CAMERA so bank/pitch can
  never hide it behind the hull; visible only in COCKPIT mode.
- Cockpit camera fixes found by screenshot + a `camPos` probe: the smoothed mount lagged
  ~1.5 m behind the hull at low framerates (ship jumps ~1.75 m/frame headless), putting the
  eye outside the canopy — now a rigid copy; an earlier attempt also had the dash plane
  filling the view at 0.3 m and then buried inside the nose mesh.
- Verified: cockpit screenshot shows nose ahead + gauges at the bottom; `hurt()` hook drops
  hull for smoke testing; console clean.

### v9 — 2026-12-06: quality pass (user: "aim for high quality settings")
- Cause of the pixelated look, three parts: (1) EffectComposer bypasses the canvas
  `antialias` flag — added a multisampled half-float render target (samples: 4);
  (2) procedural textures were too small for their screen coverage — hull 512² → 2048²,
  milky-way dome 1024×512 → 4096×2048, both with anisotropic filtering;
  (3) low-poly primitives — hull/canopy/engine cylinders and spheres raised to 24–32
  segments.
- Dome stars re-sized in canvas texels (0.4–0.9 px ≈ 0.02–0.05° of sky) after screenshots
  showed the earlier radii magnifying into 13 px blobs; 6000 stars.
- Speed dust is now boost-only and fades by camera distance (per-particle vertex colour):
  at cruise the points read as snow across the whole sky, which screenshots confirmed.
- Verified at 1280×720: crisp edges, clean starfield, smooth hull, gauges and smoke intact.

### v10 — 2026-12-06: crash recovery + attract-mode integrity
- The session was cut by a model-runtime OOM; after the GodTerm restart the v9 build was
  re-verified intact (scene renders, HUD live) and the static server relaunched on :8385.
- Inline SVG favicon (data-URI X-glyph) — kills the last console error, the favicon 404.
- Attract mode (`?auto=1`) is now pristine: drones hold fire (engage gate `!AUTO`) and
  `damage()` early-returns under AUTO, so hands-off viewing no longer bleeds hull
  (screenshot before this fix showed HULL 93% seconds after boot). Normal play unchanged —
  the P-key autopilot still leaves the ship vulnerable, as it should.
- Verified: 6 s attract run holds HULL 100%; console clean post-nav; non-attract
  `__xwing.hurt(20)` drops the hull (100 → 71 with a drone volley on top), so combat
  damage still works outside attract mode.
- Loop status: the 1-hour improvement window closed ~08:00; no loop jobs survive the
  restart. Demo stands at v10, verified healthy.
- Post-window: repo clarified — the demos live in their own repo at ~/qwen4_demo
  (git init'd, branch main); first commit b9b7bf9. A 6-hour improvement loop with
  commit-as-you-go now runs per the user's request.

### v11 — 2026-12-06: tac scope, target overlay, pincer AI
- HUD: new TAC SCAN panel top-right — 150 px radar scope (range rings, rotating sweep,
  ship wedge, red blips clamped at the rim past 400 m) plus a TGT row with the nearest
  enemy's range.
- Full-screen overlay canvas: corner brackets + range labels on the three nearest
  enemies inside 350 m (amber, hot below 140 m); red rim arc toward the shooter when
  hit, decaying with the damage flash.
- Enemy AI rebuilt as a pincer: each drone holds a flank bearing and an oscillating
  60–110 m stand-off ring (no more nose-to-nose ramming), tangential orbit drift,
  wingman separation, dodges player bolts inside 55 m, fires three-round bursts on a
  3.5–6.5 s cooldown when pointed at the ship inside 110 m, and leads with
  time-of-flight at bolt speed instead of a fixed 0.25 s.
- Attract mode unchanged: drones manoeuvre but never fire; hull stays 100.
- Verified: scripted trace — drone placed 45 m ahead; range 30 → 9 → pulled out to
  ~110 m and held 5 s; a burst caught in flight (ebolts=3); lead volley landed
  (hull 85 → 80); console clean; radar, brackets and hit arc visible in screenshot.

### v12 — 2026-12-06: procedural planet textures (planet-lab port)
- New `planet-lab.html`: standalone tuning app for five procedural planet types
  (gas giant, rocky moon albedo+bump, rust desert, ice world, ocean world + clouds),
  click-to-focus sliders, debounced re-bakes, "copy generator code" export, seam-free
  x-wrapped lattice noise. Built and screenshot-verified by a background agent.
- Ported into the game: the 502-line generator block (PlanetNoisePrelude + all
  generators + fresnel `makeAtmosphere`) spliced above the planet section; the four
  hand-drawn 512×256 gradient worlds replaced —
  ice world (crack veins), rust desert (bands/streaks/storm), ringed gas giant
  (turbulent bands + oval storm), ocean world (continents/shallows/polar caps) with a
  new translucent cloud sphere on top; the flat-grey moon got cratered albedo + bump.
  Every world now has a fresnel atmosphere rim; all get anisotropic filtering and a
  slow spin (clouds faster than their planet).
- Verified in-game: screenshot shows the ringed gas giant, ice world and ocean world
  with lit surfaces, rims and clouds; radar/brackets intact; console clean.

### v13 — 2026-12-06: gunship class + smoke plume fix
- Second enemy type: gunships (2 of the 6). 1.55× scale, brown hull with an emissive
  accent band, 3 HP armour — an armored hit sparks and staggers them for 0.7 s instead
  of killing. They hold a wider 135±20 m stand-off ring at slower speed and fire two-round
  heavy bursts (1.7× bolt, 200 m/s, 8–14 dmg) from within 170 m on a longer cooldown.
- Scope differentiation: gunship radar blips are larger and deeper red; target brackets
  turn red and tag "GUN" inside 170 m.
- Dodge re-balance: a scripted test showed the bolt-dodge was perfect against a
  stationary shooter; trigger radius 55 → 45 m, strength 22 → 14.
- Verified with an in-page 400 ms sampler: volley 1 took a gun 3 → 1 HP, volley 2 killed
  it (kills 1, drones 5), respawn reset it to 3 HP. Console clean.
- Fix found while verifying: damage smoke rendered as hard grey squares (untextured
  planes, worst when the chase cam sits inside the trail). Added a shared 128² radial
  alpha map; puffs now read as soft plumes.

### v14 — 2026-12-06: wave / mission layer
- Sector objective: clear all six hostiles and the next wave arrives. "SECTOR CLEAR"
  banner on the wipe, "WAVE N INBOUND" on arrival; boot shows "SECTOR 1 · CLEAR THE
  HOSTILES". WAVE row added to the HUD panel.
- Escalation: gunship count grows 2 → 3 → 4 (capped), enemy cooldowns tighten 8 % per
  wave (capped at 55 %). Kind swap rebuilds the drone mesh (scout/gunship geometries
  differ), respawn resets HP from kind.
- Verified with `__xwing.wipe()` sampler: wave 1 → 2 (4s+2g), 2 → 3 (3s+3g), kills and
  HUD row track; console clean.
- Bug found and fixed during verification: `waveClearT` kept its negative value after
  `nextWave()`, so the `=== 0` clear-test never fired again and waves 2+ never ended.
  Reset it to 0 on trigger; re-verified two consecutive clears.

### v15 — 2026-12-06: critical-hull warning system
- Below 30 % hull: pulsing red edge vignette (separate layer so it never masks the
  per-hit damage flash) and a blinking "HULL CRITICAL" chip top-centre.
- Two-tone WebAudio alarm beep every 1.15 s while critical, routed through the existing
  gesture-gated AudioContext and respecting the M mute toggle.
- TGT range readout turns hot red inside 60 m.
- Verified: hurt(75) → critical class + chip + vignette in screenshot, hull bar red;
  heal → class and chip clear at 95 %; console clean.

### v16 — 2026-12-06: score + kill feed
- SCORE row in the HUD panel; scouts pay 100, gunships 250, wave clear 500.
- Kill feed under the tac-scan panel: fading one-line toasts ("GUNSHIP DOWN +250",
  "WAVE CLEAR +500"), max four stacked, 2.6 s CSS fade then removed from the DOM.
- Verified: real bolt kills move the score (500 → 750 after a gunship kill via the
  bullet path; the `wipe()` test hook bypasses it by design); wave math checks out
  (1250 at wave 3); feed element lifecycle proven in-page (append → mid-animation
  opacity 0.795 at t=1.2 s → timeout removal); console clean. Screenshot visibility
  of toasts is limited by tool round-trip latency vs the 2.6 s fade, not by the code.

### v17 — 2026-12-06: enemy behaviour depth (dashes + wounded retreat)
- Scouts now commit to boom-and-zoom strafing passes: on a cooldown cycle (45 %
  chance) they dash at 55 m/s on a straight intercept for 2.2 s, then peel back to
  the ring. Gunships never dash — they stay artillery.
- Wounded gunships (hp 1 of 3) limp out to a 2.1× stand-off ring (~283 m) to regroup
  before drifting back in, instead of trading hits at point-blank.
- New test hook `gunWoundedDist()` for tracing the limp.
- Verified by sampler traces: scout ring oscillates 60–110 m with dash dips and
  recovers from dash-momentum overshoot; wounded gun climbs 230 → 342 m then turns
  back. Console clean.

### v18 — 2026-12-06: asteroid hazard
- The belts stopped being decoration: rock centres are captured at build time (belt
  rocks in beltGroup space, free drifters in world space) into `hazardRocks`, and
  `stepHazards` tests the ship against all 690 each frame in the matching space.
- A hit costs 6–12 hull with impact flash at the rock, a hit-direction arc pointing
  at it, boom sfx and camera shake; a 1.2 s cooldown prevents chaining, and attract
  mode is exempt.
- New hook `nearRock()` teleports the ship onto a random rock for testing.
- Verified with a causality pattern: teleport → damage, teleport inside the cooldown →
  no damage, teleport after it → damage again. Console clean.

### v19 — 2026-12-06: filmic grade pass
- New ShaderPass between bloom and OutputPass: cool-shadow / warm-highlight split
  tone, gentle radial vignette (0.30), and fine animated grain (0.022 after a first
  screenshot read the 0.030 version too noisy over near-black space).
- Keeps the MSAA half-float composer target untouched; grain time uniform driven
  from the main clock.
- Verified by screenshot before/after the grain tweak: vignette and split tone read,
  dark areas stay clean; console clean.

### v20 — 2026-12-06: cockpit tac radar
- The dash instrument strip grew a third panel: a 42 px tac mini-scope with range
  ring, rotating sweep, own-ship wedge and live blips (gunships larger and deeper
  red), fed from the same ship-local data as the DOM scope.
- Strip canvas 256→356 px wide, plane 0.5→0.7; first screenshot had the nose tip
  burying the bars, so the dash moved up/back (−0.26/−0.85 → −0.21/−0.95) and now
  reads fully above the hull line.
- Verified: COCKPIT screenshot shows ATT + THR/HULL + TAC all legible with blips;
  console clean.

### v21 — 2026-12-06: gunship missiles
- Gunships (30 % of burst cycles) launch slow lock-on missiles: 8-missile pool,
  glowing body + additive exhaust dot, proportional-navigation homing (aim at the
  intercept point), turn-limited so hard jinking still breaks them, speed bleeds
  inside ~80 m so they connect instead of orbiting.
- Counterplay: player fire intercepts them (swept 3-sample segment test against a
  3.5 m sphere — bolt steps are 5–10 m/frame and a point test tunnels), +150 score
  and a MISSILE feed toast; a hit costs 10–16 hull with flash, shake and a
  hit-direction arc. Pulsing MISSILE LAUNCH warning on the overlay, 3.5 s.
- Two real bugs found by trace during verification: (1) steering lerped the
  full-length velocity toward a unit vector, making the effective turn rate ~1.4°/s
  so missiles flew straight and missed everything — now rotates a normalised
  direction; (2) point-distance intercept test tunnelled at low framerates.
- Verified: homing trace 209 → 6 m → null with hull 93 → 82 exactly at the impact
  sample; intercept hook awards 150; missileFire now reports pool-full as false.
  On-screen warning confirmed by in-page pixel probe (fillText called every frame,
  631 opaque px in the text box); screenshot capture latency on this box (3–4 s)
  keeps landing outside the 3.5 s window, so no camera shot of the text exists.

### v22 — 2026-12-06: hull scorch decals
- Every hull hit leaves a persistent battle scar: 14-decal pool of ragged radial
  scorch sprites parented to the ship at eight hull anchors with outward normals
  (sides, top, belly, engine cowlings), random roll and scale, opacity 0.72.
- Scars accumulate through a fight and clear when the ship respawns, so the hull
  tells the story of the damage it took.
- Verified: scorchActive tracks hits (4, then 10 with enemy fire mixed in); death →
  respawn clears them (observed live: hull reset to 100 with a clean hull).
  Contrast caveat: MeshBasicMaterial decals read strongly on sunlit hull but are
  subtle in shadow — acceptable, and true to how scorch marks behave.
### v23 — 2026-12-06: night-side city lights on the ocean world
- The ocean world now glows on its dark hemisphere: cityTex scans the baked ocean
  map's land pixels (g > b+12, r > b-10) and stamps warm radial dot clusters
  (260 clusters, 2–4 dots, tight ~7×4.5 px settlements on the 1024×512 bake),
  used as an emissiveMap with an onBeforeCompile night mask
  (`1 - smoothstep(-0.12, 0.08, dot(normal, sunDir))`) so cities only show where
  the sun is below the horizon.
- Debug trail worth remembering: (1) the first park put the ship on the sun axis
  and glare washed the view out; (2) the mask bounds were flipped during an A/B
  test, putting cities on the *day* side; (3) the real invisibility cause was
  the ship flying through the planet during the 3–5 s screenshot latency, so the
  camera ended up inside the sphere — parkOcean now parks 300 m out with
  throttle zeroed; (4) first visible result was fat glowing blobs: dot halos were
  ~6 screen px plus bloom fat — sized to ~4 texture px (~3 screen px) specks at
  intensity 1.3 and they read as discrete city lights.
- parkOcean test hook also restores hull to 100 so the shot isn't under a
  HULL CRITICAL overlay.
- Verified: embedded-browser shot on cb=2306 shows discrete warm specks across
  the night hemisphere with the lit crescent on the sun-side limb; console clean
  (favicon 404 only).

### v24 — 2026-12-06: flight-path reticle (velocity vector)
- Old-school FPM on the overlay: a teal circle with four wing ticks projected at
  a point 150 m along the ship's world velocity, so at a glance you see where
  the nose actually travels. Straight and level it sits on the flight line; in a
  turn it separates from the nose and shows the drift, which is exactly the read
  that makes the chase cam's lag legible.
- Hidden while dead/respawning or under 5 m/s (no meaningful path at a hover).
- Verified: cb=2307 straight cruise shows the circle above the nose; holding A
  (synthetic KeyboardEvent) banks the ship and the circle offsets left of the
  flight line while the radar and HUD heading track the turn; console clean.

### v25 — 2026-12-06: gunship repair drops
- Hull no longer only resets on respawn: a killed gunship vents its coolant cell
  half the time as a drifting repair drop (5-pool of emissive icosahedron cores
  in additive halos, slow tumble, damped drift). Fly through one for +25 hull
  with a HULL PATCH feed toast; drops blink out over their last 3 s so they never
  vanish silently, and expire after 25 s.
- The loop this adds: hunt gunships (the missile threats) to earn the hull that
  keeps you alive through later waves, instead of tanking damage to the death
  screen.
- Verified: hurt(40) put hull at 30, repairTest dropped a cell 45 m ahead, the
  ship flew through it — hull 55 and the drop consumed (repairActive 0); parked
  shot on cb=2309 shows the cell as a compact teal glow dead ahead; first pass
  had too-solid a halo (4.2 m / 0.2), tuned to 3.0 m / 0.16; console clean.

### v26 — 2026-12-06: missile threat marker
- The MISSILE LAUNCH warning says a missile is coming but not which way to
  break. Now every live missile gets a screen-space marker: a pulsing red
  diamond with range when it's in view, an edge chevron clamped to the screen
  border pointing at it when it's off-screen or behind (projection is mirrored
  for behind-camera cases so the chevron points the right way).
- Verified with an in-page pixel probe on the overlay canvas (screenshot
  latency of 3–5 s always lands after the dummy missile detonates, so shots
  can't catch it): behind-missile probe centroid (639, 683) = bottom edge
  chevron; front-missile probe centroid (640, 315), 45 px from centre =
  diamond on the flight line. Added an mslTest hook that parks a dummy
  missile 250 m ahead/behind (80 m closes and detonates inside the latency).
- Console clean.

### v27 — 2026-12-06: ace interceptor, a third enemy kind
- From wave 3 the enemy mix gains elite aces: sleek gunmetal hulls with slim
  maroon bands and swept fins (1.12× frame), 2 hp, a 100 m stand-off ring,
  52/34 m/s cruise, 70 m/s dash passes at 70 % trigger chance, 4-bolt bursts at
  0.08 s cadence, stronger bolt-dodge (20 vs 14), 175-point kills. Wave caps
  shift so aces appear from wave 3 with the gunship cap dropping 4 → 3.
- HUD learns the third blip: crimson dots on the tac scope and cockpit scope,
  crimson brackets with an "ACE" tag in screen space.
- Test hooks grew with the iteration: waveTest(n) advances waves and reports the
  composition; droneClose now places along the direction of travel (local +z is
  the tail — the old hook put targets behind the ship); droneHold(kind) parks a
  drone nose-on and frozen for mesh inspection, because a live ace crosses the
  3–5 s screenshot latency and leaves the frame.
- Verified: waveTest(3) → [scout, scout, ace, gun, gun, gun] with hp 1/1/2/3/3/3;
  parked shot shows the held ace 50 m out under a crimson "50 m ACE" bracket;
  bonus live catch from the same session: the v26 missile diamond rendered on a
  real in-flight missile. Console clean.

### v28 — 2026-12-06: boost energy meter
- Shift boost used to be free: hold the key, get 2.1× forever. Now boost burns
  a meter (0.34/s drain, 0.16/s regen) and disengages below 2 % charge, so it
  is a decision — punch through the pincer now or save the charge for the next
  one. MODE flips to BOOST only while the boost is actually engaged.
- HUD gains a BOOST row with a bar under CAM; the bar washes muted red below
  25 % charge and returns to the default teal gradient when it recovers.
- Verified: held Shift drained the meter to the 2 % gate with MODE reverting to
  CRUISE and the bar at scaleX(0.021); after release it regenerated to 100 %
  with the default bar colour; parked shot shows the new row and bar in the
  panel layout (and caught the v26 missile edge chevron live on a real missile
  again). Console clean.

### v29 — 2026-12-06: ocean water/land roughness split + day-side park
- The ocean world's material now splits water from land with a roughness map
  derived from the same bake (blue-dominant pixels → 0.12 roughness, everything
  else 0.85): oceans carry a glossy sheen that catches the sun, continents,
  shallows-tint coasts and ice stay matte. Before this, one flat roughness made
  the whole sphere read like painted rock.
- parkOcean(true) adds a day-side park (sun side of the planet) so the lit face
  — continents, shallow shelves, cloud swirl — can be inspected and shot; the
  night park for city lights is unchanged.
- Honest caveat after four verification cycles: the pinpoint sub-solar glint
  stays subtle at demo viewing distances (the specular lobe is small against a
  24°-wide planet and the cloud layer covers much of it); what lands is the
  material separation and the newly inspectable lit face. The day park position
  was chosen empirically — the chase cam carries a lateral offset, so heading
  and screen-centre don't coincide, and (489, 340, -758) frames the lit planet
  best.
- Verified: cb=2323 day-side shot shows glossy oceans against matte continents
  with the ice world beside it; console clean.

### v30 — 2026-12-06: lead indicator pip on target brackets
- Brackets showed where the enemy IS; fast movers walk out of the volley anyway.
  Each tracked target now also gets a lead pip: a ring-and-dot projected at the
  intercept point, found by two fixed-point iterations at the 320 m/s bolt speed
  (aim there and bolt + target arrive together). It collapses onto the hull when
  the target is frozen and slides ahead of it as speed climbs, which is the
  whole read in one glyph.
- New hook leadPipOffset(kind) returns metres between hull and intercept point.
- Verified: moving scout → 19 m offset, droneHold-frozen scout → 0; live shot
  shows the pip inside the 42 m bracket, offset from the scout's hull toward its
  travel; console clean.

### v31 — 2026-12-06: kill chain multiplier
- Consecutive kills inside a 5 s window stack: chain ×n pays +50×(n−1) bonus on
  top of the kill score, so a good pass is worth more than the same kills spaced
  out. The panel gains a CHAIN row; it shows ×n in amber while the window is
  live and falls back to an em dash when it lapses.
- Verified: chainNow hook stacks 1→2→3 with +150 bonus at chain 3; an rAF-
  scheduled in-page read (eval round-trips on this box exceed the 5 s window,
  which is what made the first attempts look broken) catches the HUD mid-window
  at '×2' amber with chainState {2, 5}; the window decays to 0 and the row
  resets after expiry; live volley kills confirmed at +0.25 s (the stray-volley
  aim flakiness is test geometry, not game code — the chainHit() call sits on
  the single scoring kill site next to addScore).
- Console clean.

### v32 — 2026-12-06: photo mode
- H strips every piece of chrome — panels, tac scope, overlay brackets and
  markers, feed, banner, warnings, damage vignette — leaving just the ship, the
  planets and the filmic grade (grain and vignette stay, so frames still look
  finished rather than raw). H again brings it all back. The keys hint line
  now mentions it.
- Verified: keydown H flips photoState true with #hud display none, and a shot
  comes back completely clean (ship against starfield, no HUD at all); second
  H restores (photo false, hud display block); console clean.

### v33 — 2026-12-06: heavy gunship flagship every fifth wave
- Wave 5, 10, 15… swap one gunship slot for a flagship: gunship frame at 2.4×
  with a glowing vent core, 10 hp, an 8 m hit sphere, a 170 m stand-off ring,
  gun-class bolts and a two-missile salvo per fire cycle. It always vents a
  repair drop where it dies and pays 1000 + 'HEAVY GUNSHIP' in the feed. The
  wave banner calls it in.
- HUD: the flagship reads as the biggest, deepest-red blip on the tac scope and
  gets its own bracket colour and a ' BOSS' tag.
- Verified: waveTest(5) → [scout, ace, ace, gun, gun, boss] with hp 1/2/2/3/3/10
  (first pass shipped a 5-drone composition — the boss slot has to come out of
  the gunship count, not the scout count; caught and fixed before commit); the
  big crimson radar blip tracks it at TGT 31–91 m; console clean. Honest gap:
  no in-frame shot of the flagship mesh yet — the hold/park/capture chain kept
  placing it outside the view frustum (cockpit shot caught it behind the ship).
  The branch reuses the ace branch's proven primitives (torus band, sphere core,
  group scale), and buildDrone('boss') runs clean through setKind.

### v34 — 2026-12-06: wingtip vapor under load
- Hard turns at speed now trail additive vapor cones from the wingtips: angular
  velocity (smoothed quaternion delta) drives opacity and cone stretch, so the
  ship's G-load reads on its silhouette. Straight flight is clean; a cruise turn
  wisps; boost turns draw proper cones.
- Verified with a new vaporOpacity/yaw hook pair: straight {yaw 0, vap 0} →
  cruise turn {yaw 0.85, vap 0.08} → release {yaw 0, vap 0}. First tuning pass
  read vap 0.05 and looked like thin lines in-frame, so cones were widened
  (0.16→0.3 radius), shortened (2.6→1.8) and the yaw threshold eased; the
  before/after hook readings (0.04 → 0.08) bracket the change.
- Diagnostics added along the way: bossPos (boss NDC/visibility/scale) and yaw.
  bossPos finally localized the v33 mesh-capture mystery: the flagship WAS on
  screen (NDC 0.31,-0.59, visible, scale 2.4) — in cockpit view that pixel sits
  behind the instrument overlay, and in chase view the hold/park chain kept
  placing it where the lateral chase-cam offset put it out of frame. The mesh
  capture remains open; the boss is functionally verified (composition, hp,
  radar blip, salvo code).
- Console clean.

### v35 — 2026-12-06: diffraction-spike anchor stars + flagship captured
- Sixty bright anchor stars at 1500–1900 m carry four-way diffraction spikes
  (baked canvas: hot core + tapered spikes, additive so the black corners add
  nothing over the dome). The sky now reads photographic instead of dotted.
  First pass at size 22 rendered ~8 px sprites where the cross couldn't read;
  60 puts them at ~20 px and the glints show.
- v33's open thread closed this iteration: with the bossPos probe run immediately
  after droneHold, the flagship sat at NDC (0, 0.06) dead centre in chase view
  and the shot caught it — dark hull looming at 4 m under its crimson band and
  the '4 m BOSS' bracket. The earlier misses were capture-timing and hold
  expiry, not rendering: at close range the 2.4× hull is a dark mass against
  dark space and the hold window expires inside the screenshot latency.
- Verified: cb=2339 sky shot shows spike glints standing out of the star field;
  cb=2337 shot shows the flagship centred with bracket and band; console clean.

### v36 — 2026-12-06: battle damage costs engine power
- Hull integrity now feeds the flight model: speed scales by 0.65 + 0.35 ×
  (integrity/100), so a battered hull tops out at 65% power and the hull bar
  matters in flight, not only on the death screen. Pushing boost with a ruined
  hull is a real trade — power first, survive after.
- The panel MODE flips to DAMAGED below 45% hull (boost still overrides it),
  so the state change is visible without reading the bar.
- Verified numerically: hull 84 → SPD 25 (0.944 × 27), hurt(60) → hull 24 →
  SPD 20 (0.734 × 27) with MODE DAMAGED; console clean.

### v37 — 2026-12-06: cockpit canopy bows
- The cockpit view used to float its instrument strip in empty air. A new
  full-screen canopy layer (drawn only in cockpit mode, cleared once on exit)
  frames the view: two bow struts sweeping from the lower corners to the canopy
  top, a header band, a centre strap and a faint highlight seam along each bow's
  inner edge. Dark and calm so they read as frame, not decoration.
- Verified: cb=2341 cockpit shot shows the bows framing the view with the
  instruments seated inside the frame; layer sits at z-index 2, under the HUD
  and overlay so photo mode and brackets are unaffected; console clean.

### v38 — 2026-12-06: session records
- Best score and deepest wave now survive the tab: localStorage key
  'xwing-best', refreshed on every wave clear and on death, with a NEW BEST
  feed line when the score record falls. The panel gains a BEST row
  ("2000 · W5" style) filled at boot from storage.
- Private-mode safe: both the read and the write sit in try/catch, so a
  throwaway localStorage degrades to an empty record instead of a dead boot.
- Verified: fresh boot best {0,1}; waveTest(5) lifts it to {2000,5} with the
  row reading "2000 · W5" and localStorage written; a reload restores the row
  and record at boot before any play; console clean.

### v39 — 2026-12-06: audible missile lock
- The missile threat was visual-only (launch warning text + threat diamond).
  Now a sine blip (1150→1500 Hz sweep, 120 ms) fires on a schedule whose
  interval rises as the nearest live missile closes — 0.16 s at contact range,
  0.86 s at the 260 m acquire edge — so the threat is audible with eyes still on
  the fight, and it stops the moment the missile dies or lands.
- Joined the existing synth set (engine drone, hull alarm) behind the same M
  mute and the same first-gesture AudioContext unlock.
- Verified with a lockT hook: after launchMissile the scheduler cycles
  (0.86 → 0.46 → 0.07 → reset 0.38 → 0.51 → 0.12) while missilesActive stays 1;
  eight seconds later with no missile live, lockT reads 0; console clean.

### v40 — 2026-12-06: spawn grace at wave open
- Enemies hold fire for six seconds at the start of every wave (and the first
  one), so each wave opens with a readable closing moment — position, bracket,
  decide — instead of arriving into an already-running fight. The gate sits on
  the existing fire check and lifts cleanly when the timer expires; waveGraceT
  resets in nextWave.
- Verified with a graceT hook: a point-blank held scout produced zero enemy
  bolts across two samples during the window, then bolts resumed (ebolts 1)
  once it lifted. Caveat logged honestly: on this box the boot jank (dt is
  clamped per frame) consumes part of the grace wall-clock, so the six seconds
  compress here; the gate itself behaves.
- Console clean.

### v41 — 2026-12-06: respawn grace with blink feedback
- Dying used to drop you back into the fight with a full hull and no breathing
  room — instant re-death was common when enemies were already on you. Respawn
  now grants 2.5 s of invulnerability, and the hull blinks (10 Hz visibility
  flip) so the grace reads on the ship instead of being invisible rules text.
  damage() eats hits silently during the window; a HULL RESTORED feed line
  marks the moment.
- Verified end to end with an in-page promise: hurt(200) → respawn at hull 100
  with invuln 1.92; hurt(30) during the window leaves hull at 100; three
  seconds later (invuln expired) hurt(30) lands and hull reads 70; console clean.

### v42 — 2026-12-06: missile smoke trails
- Missiles read as glowing dots; now they drag a 48-puff exhaust trail (smoke
  tex, camera-facing, drifting slightly backwards off the missile velocity,
  fading and growing over 0.9 s). The path becomes legible, the approach
  memorable, and the puffs die before the missile itself does so the sky clears
  after an intercept.
- Verified: live launch caught on camera at the impact moment — trail puffs
  visible behind the flash, threat marker and MSL range label on the missile;
  the panel's BEST row (2000 · W5 from the v38 records) confirmed live in the
  same frame. First pass read too faint at opacity 0.3, bumped to 0.42.
- Console clean.

### v43 — 2026-12-06: between-wave fittings
- Runs now grow instead of only escalating: clearing a wave opens a three-card
  pick (keys 1–3 or click) — PATCH HULL (+40 now), OVERCHARGE (boost capacity
  +50%, stacking to 2×), QUICKSLASHES (gun cooldown −25%, stacking). The pick
  calls nextWave, so the wave loop stays single-threaded and the overlay can't
  double-open. The boost meter reads as a percentage of its (grown) capacity.
- Verified with a wipeWave hook: six drones wiped → SECTOR CLEAR banner → the
  card overlay opens with the wave still at 1; pickUpg(1) applies
  {rate 1, boostMax 1.5}, hides the overlay and advances to wave 2; the shot
  shows the three cards seated under the banner in the calm palette; console
  clean.

### v44 — 2026-12-06: pause
- Escape freezes the whole simulation — the loop renders the frozen frame and
  returns before any step call — with a centered PAUSED · ESC TO RESUME plate
  over a dim wash. The clock delta keeps being consumed while paused so resume
  doesn't jump a frame, and the overlay is pointer-events none so the mouse
  never gets stuck behind it.
- Verified: paused ship position identical one second apart ([0,0,414.6] twice),
  resume moves it again (433.5), pausedState flips both ways; the shot shows the
  plate over the frozen frame; console clean.

### v45 — 2026-12-06: bolts spark off the belt
- The asteroid belt was visual-only for the guns: laser bolts flew straight
  through rocks as if empty. stepBolts now sphere-tests each live bolt against
  every belt rock (in belt-local space when the rock rides the rotating belt,
  so the test tracks the spin); a hit kills the bolt with a small spark flash
  at the impact point. Rocks shield nothing else — ships still take belt
  damage the same way — but streams now visibly die on the rocks instead of
  passing through them.
- Verified with a new shootRock hook: park 40 m off the largest rock facing
  it, fire — rockSparks went 0 → 2 (both wing bolts sparked). First attempt
  read 0 because the hook set only flight.quat while fire() aims from
  ship.quaternion; copying the quaternion onto the ship fixed the test.
  Console clean (favicon 404 only).

### v46 — 2026-12-06: the demolisher bomber
- A fifth enemy kind joins the wave table from wave 4, taking a scout slot
  (compositions stay six ships): the demolisher is a slow, armoured bomber —
  olive plate hull, dull amber charge band, two slung bomb pods with amber
  noses. It barely circles (tangential drift 4 vs 11), plods straight in on a
  115 m ring, and instead of burst fire lobs a three-bomb fan: slow 130 m/s
  amber tracers, 11–16 dmg each, led at time-of-flight with a ±9 m spread so
  the fan can be dodged sideways. 4 hp, 5.5 m hit sphere, 300 pts, and it
  always vents a hull patch where it dies. Wounded bombers (1 hp) limp to a
  longer ring like gunships. Tac radar and brackets get their own amber
  blip/bracket and a 'BOMB' tag.
- Verified: waveTest(4) → [ace, ace, gun, gun, gun, bomb] with bomb hp 4;
  bombNow() put 3 speed-130 bombs in flight; in a live run the held bomber's
  fan landed (hull 86 %, red hit arc, amber tracers on camera); the mesh shot
  caught it bracketed '6 m BOMB' — olive wings, amber band, pod noses legible.
  Mesh capture needed two new hooks: camDrone seats a drone in front of the
  camera and holdCam pins it there each frame (the parked ship still drifts
  ~6 m/s, which had been sliding held drones out of frame). Console clean.

### v47 — 2026-12-06: flares, countermeasures that work
- The missile threat had one answer (fly well) and no countermeasure. F now
  drops a flare: a hot additive puff that falls seven metres behind the ship
  along the wake. A committed missile within 120 m loses lock — a LOCK BROKEN
  feed line fires, the missile veers hard sideways, bleeds speed and cooks
  off on a 1.2 s fuse with a flash and boom, hull unharmed. Four in the rack
  to start, two restocked per cleared wave, cap six; the panel grows a FLR row.
- First design attempt re-aimed the seeker at the puff and failed instantly:
  the flare sits behind the ship, so a head-on missile crosses the ship's hit
  sphere before the puff's — geometry, not tuning. Lock-break + self-destruct
  is the honest version of the same fantasy and reads better on camera.
- Verified with a new safeFire test flag that silences every enemy weapon so
  reads are clean: phase A, missile with no flare — hull 39→26 (−13, in the
  10–16 missile band), decoys 0. Phase B, same launch with a flare at <140 m —
  decoys 0→1, hull 26→26, missile gone. The flare puff itself caught on
  camera (warm glow astern of the ship) with the FLR row counting down
  2→1→0 across the run. Console clean.

### v48 — 2026-12-06: relief bump for the rust and ice worlds
- The wishlist's planet-realism item, finally addressed at the shader level:
  the two rocky worlds were flat albedo blobs. New makeRustBump and
  makeIceBump re-read each world's own noise fields as height — rust gets
  band swell, canyon grooves carved from the same ridged fields the albedo
  darkens, and a storm bowl with spiral ridges; ice gets mottle swell with
  the crack veins cut as fissures. Because the bump is derived from the same
  domain-warped fields as the colour, light and albedo always agree on where
  the terrain is. Developed and previewed in planet-lab.html first (both
  cards rebaked with bumpMap), then ported: ice bumpScale 0.05, rust 0.06,
  plus a planetView hook that parks the ship facing a named planet so the
  relief can actually be checked in-game.
- Verified: lab cards rebaked and screenshotted with relief legible; in-game
  planetView('ice') shows the vein network as shaded fissures with bright
  rims where the sun rakes them, planetView('rust') shows band swell and
  carved canyon streaks across the terminator. Console clean (favicon 404s).

### v49 — 2026-12-06: ocean world land relief
- The centerpiece planet's continents were flat paint. makeOceanBump turns
  the continent field into height: coasts rise off the shelf, highlands mass
  up along the same smoothstep the albedo uses for green→brown, ridged noise
  raises ranges on the high ground, and open ocean stays dead flat so only
  land catches the light. Same lab-first pipeline as v48: the generator and
  the rebaked card landed in planet-lab.html, then ported onto oceanMat
  alongside the existing roughness/city-light maps.
- The scale needed evidence, not guessing: an oceanBump hook sets
  bumpScale live so it could be A/B'd on camera — 0.05 read flat next to the
  pre-bump shots, 0.25 gave the continents shelf edges and ridge shading
  without noise. Committed at 0.25 and re-shot from a cold load to confirm
  the baked state matches.
- Verified: lab card rebaked with relief; in-game parkOcean shot shows
  continent shading and coastal shelves at the terminator; console clean.

### v50 — 2026-12-06: a Milky Way to fly under
- The sky was a flat colour plus points. scene.background is now an
  equirectangular bake: a tilted great-circle band of soft galactic glow,
  clumped by fbm and cut by dust-lane filaments from a second field. Off-band
  pixels match the old flat 0x04060b exactly, so views away from the band are
  pixel-identical to before. The band peaks around rgb(62,58,73) after the
  bake — dim enough that the point stars and the anchor spikes still own the
  sky and bloom never catches it; calm grey-warm, no neon.
- Verified: default spawn view catches the band arcing through the lower-left
  with lane structure legible and stars crisp on top; console clean.

### v51 — 2026-12-06: wingman doctrine — scouts fly in pairs
- Six lone vectors attacking from six bearings read as chaos, not doctrine.
  Scouts now spawn in twosomes: nextWave assigns each pair a shared flank
  bearing (pairFlank, which respawnDrone honours across respawns instead of
  rolling a fresh random one) and offsets the second ship by 0.55 rad of orbit
  phase, so the pincer arrives as coordinated pairs holding station together
  rather than drifting apart. An odd scout keeps phase 0. Gunships, aces,
  bombers and the flagship fly their own doctrine untouched.
- Verified numerically then visually: pairInfo reports matched flanks with
  0/0.55 phases at wave open; with fire silenced the pairs converged from
  176 m / 102 m apart down to 28 m / 15 m — tight twosomes — while the
  unpaired gunships report no mate. The capture shows two hulls side by side
  inside the centre bracket at 79 m and a second pair at the frame edge, with
  the tac radar showing paired clusters. Console clean.

### v52 — 2026-12-06: flagship enrage phase
- The wave-5 flagship fought the same way at 10 hp as at 1. Now, at half
  hull, the core overburns: a FLAGSHIP ENRAGED feed line fires, the core
  emissive jumps 1.6 → 3.0, its stand-off ring tightens 170 → 120, the salvo
  walks a third missile, bursts grow 2 → 4 on a faster interval, and the
  reload cycle shortens 30%. A respawned flagship comes back calm — enrage
  resets with the hull.
- Verified: bossState shows phase2 false/core 1.6 at full hull and
  phase2 true/core 3.0 after setDroneHp drops it to 5; the capture pins the
  enraged flagship at 6 m with the overburned core glowing behind its band,
  bracketed BOSS, HUD reading DAMAGED from the live fight. Honest caveat:
  the live missile-cadence A/B (a new bossMsl counter plus a heal hook) read
  2 launches calm vs 3 enraged in equal windows — directionally right but
  confounded, because the flagship's chase cuts inside its ring (the ring
  point orbits at ~30 m/s while the boss flies 18 m/s), so its time inside
  firing range swings wildly. The salvo/burst/cooldown deltas are therefore
  code-verified, not cadence-verified; the ring shrink is likewise intent,
  not measured, for the same reason.

### v53 — 2026-12-06: the stand-off rings become real
- v52's caveat turned out to be a behavior bug worth fixing: the ring point
  orbits at standoff × 0.18 rad/s — ~31 m/s for the flagship's 170 m ring —
  while heavy hulls fly 18 m/s, so gunships and the boss could not track
  their own rings and collapsed inside them (v52 measured the "ring" at 42 m
  average). Now gun-class hulls circle at half rate (0.09), which puts the
  ring point at 12–15 m/s, comfortably under their speed, and the flagship
  gains stride (18 → 22 m/s) so it keeps margin even with the ±20 m radius
  oscillation. Scouts, aces and bombers already out-flew their ring points
  and are untouched.
- The payoff is that v52's enrage ring is finally measurable: page-side
  sampler over 2 s intervals reads boss distance to ship averaging 185 m
  calm (51 samples, holding the 170 ring) and 110 m enraged (25 samples,
  holding the 120 ring) — the flagship visibly tightens its circle when the
  core overburns, instead of buzzing wherever momentum carries it.
- Verified: sampler averages above; console clean; the capture shows a
  healthy wave-5 scene with the pack clustered on the tac radar.

### v54 — 2026-12-06: read-the-fight HUD pass
- Two pieces of information the fight never offered: how many contacts remain
  in the wave, and what the nearest contact actually is. The WAVE row now
  reads "3 · 4 LEFT" (live count of alive drones, so it ticks down as the
  pair dies and the nextWave write is gone — the per-frame HUD update owns
  the row), and the TAC row's TGT readout carries a short type tag — "59 m
  SCT", "120 m GUN", "40 m BOSS" — because knowing whether the closing
  contact is a scout or the flagship changes what you do about it. The tag
  reuses the radar's kind taxonomy; the red under-60 m tint still applies.
- Verified live: panel reads "1 · 6 LEFT" and "59 m SCT" at boot with the
  scout closing; capture shows both rows seated in the calm palette with no
  overflow. Console clean.

### v55 — 2026-12-06: off-screen threat chevrons
- Brackets cull anything outside the frame, so a flanker that swings behind
  the ship vanishes to radar-only — exactly when awareness matters most. The
  three nearest off-screen threats within 350 m now get an edge chevron in
  their kind colour with a range label, pointing out of frame: the same
  design language the missile marker introduced in v26, so the overlay reads
  as one system instead of two.
- Two filter bugs found by testing rather than guessing: the first pass
  excluded tracked (nearest-three) drones from the chevron set, but a tracked
  drone behind the ship gets no bracket from the main loop, so it had
  neither indicator — caught when threatBehind() put a scout at 80 m and no
  chevron appeared for it. The second pass sliced the nearest three before
  checking screen membership, which would starve the chevrons whenever the
  closest contacts happen to be on-screen; the off-screen test now runs
  before the sort and slice.
- Verified: threatBehind() teleports a scout astern; edgeThreats() reads 3
  and the capture shows chevrons at the frame edge with range labels
  (107 / 101) as the scouts close; console clean.

### v56 — 2026-12-06: restart run + pause menu
- Death respawned forever and there was no way to start over: the session's
  only exit was reloading the page. R now drops a fresh run from anywhere —
  wave 1's opening lineup, clean hull, flares restocked to 4, boost refilled,
  fittings rolled back to base, every live entity cleared (bolts, enemy bolts,
  missiles, flares, repair drops, boom puffs, hull scorches), and the field
  repopulated with the boot composition. The session best is untouched:
  records persist across runs by design.
- The pause plate gained the missing affordances: RESUME and RESTART RUN
  buttons under the title, in the calm panel palette, with pointer-events
  re-enabled on .show so they are actually clickable (the plate was inert by
  design before, which was right for a bare label and wrong for a menu).
- Verified: waveTest(3) then resetNow takes wave 3/score 1000/hull 72 to
  wave 1/score 0/hull 100 with six drones alive, FLR 4 and fittings back at
  {rate 1, boostMax 1}; synthetic Escape pauses, the capture shows the plate
  with both buttons, and a real click on RESUME unpauses (pausedState false).
  Hint line advertises R restart. Console clean.

### v57 — 2026-12-06: the belt can be cleared
- v45 made bolts spark off rocks; the rocks themselves were still indestructible scenery — sparkle with no stakes. Belt and free-rocker instances now
  carry hp 2: the first hit sparks as before, the second collapses the
  instance to zero scale with a wider spark, and the gap stays open until the
  wave turns over (nextWave and resetRun both reassemble the belt — it
  "shifts closed" between waves). Collapsed rocks stop hurting the ship too:
  stepHazards skips hidden instances, and bolts pass through the gap instead
  of sparking on a rock that is no longer there.
- The instances kept their birth transform (position, quaternion, per-axis
  scale) on each pool entry so restore is exact rather than approximate.
- Verified: rockCount 690; one aimed volley (shootRock) reads 2 sparks and
  689 — the largest rock collapses; waveTest(3) restores 690; resetRun
  restores as well. The TGT row's new type tag initially wrapped the radar
  card to two lines, so the left label shortened from "TAC SCAN" to "TAC" —
  row measures 19 px, one line. Console clean.

### v58 — 2026-12-06: boost FOV kick
- The afterburner already read on the engines — glow discs brighten, plumes
  stretch under burn — but the frame itself never changed, so speed arrived
  only as a number in the panel. The camera now widens seven degrees under
  boost (62 → 69, eased at dt*4 so it neither snaps nor lags) and eases back
  the moment the burn is released, putting the acceleration in the
  periphery where the eye feels it.
- Verified with a new fov hook: synthetic Shift press reads 62.4 → 69.8 held
  → 62.4 released, a clean round trip; the ease-back was caught mid-glide at
  65.2 a beat after keyup. Honest caveat on the capture: boost drains in
  about three seconds and screenshot latency exceeds that, so the still
  caught the meter at 2% near the disengage gate — the engine glow and plume
  are in frame, but the widened framing itself is carried by the hook
  numbers, not the photo.

### v59 — 2026-12-06: the chain window becomes visible
- The kill chain has always been a mystery multiplier: ×N appears in the
  panel and vanishes five seconds later with no hint of why. The CHAIN row
  now carries a draining bar — scaleX of chainT/5 — so the combo reads as a
  visible resource: kill, watch the bar, chain the next kill before it empties.
  It turns amber exactly when the chain starts paying out (×2 and beyond),
  matching the amber of the ×N text, and sits at zero between chains.
- Verified: two chainNow hits put the bar at scaleX 0.511 with 2.6 s left —
  tracking the window tick for tick. Screenshot latency exceeds the five
  second window, so the still was caught by pausing mid-window (pause freezes
  the HUD DOM state): the capture shows CHAIN ×2 in amber with the bar drained
  to ~60 % under the paused plate. Console clean.

### v60 — 2026-12-06: score popups on kills
- Points used to arrive only as a number ticking in the panel. Kills now
  throw a floating +points label at the kill's screen position — amber mono,
  drifting up and fading over 0.9 s — carrying the whole gain including the
  chain bonus and its ×N tag, so a good pass reads spatially as a string of
  numbers climbing off the wreckage. Missile intercepts pop too (+150).
  Ten-element DOM pool, projected through the camera at spawn, skipped when
  the kill lands behind it; the step runs in animate so pause freezes a
  popup mid-float like the rest of the HUD, and photo mode hides the layer.
- Verified: a close scout kill reads popState ["+100"] at the moment of the
  kill; rendering checked with a popTest hook pinning a long-lived "+250 ×3"
  off-centre (the live-popup pause capture landed underneath the pause plate,
  centre-screen, so the still proves placement and colour, not the drift).
  Console clean.

### v61 — 2026-12-06: gunnery accuracy + pause-menu run stats
- A flight sim without a gunnery tally hides whether your bursts are landing.
  Bolts fired and bolts connected are now counted (every wing bolt is a shot;
  every bolt-drone intersection is a hit, armoured stagger included), and the
  pause plate grew a session readout under its buttons: SCORE, KILLS,
  ACCURACY, WAVE and the standing BEST in a two-column teal grid, filled each
  time the plate opens. resetRun zeroes the tally with the rest of the run.
- Verified: accState reads {0,0,0} at boot; a close volley reports 2 shots /
  1 hit / 50% (one wing bolt walked past the scout's 3.2 m sphere at 45 m,
  which is the truth of the shot, not a bug); the paused capture shows the
  grid seated under RESUME / RESTART RUN in the calm palette; resume clears
  the plate. Console clean.

### v62 — 2026-12-06: quality settings on the pause plate
- Weak GPUs and small screens get two levers beside RESUME / RESTART RUN:
  BLOOM ON/OFF flips the UnrealBloomPass out of the chain, and RES cycles the
  render scale 100 / 75 / 50 % of the device pixel ratio (composer and
  renderer both re-sized, so the grade and overlays keep their geometry).
  Both settings persist across runs and resumes — they are machine settings,
  not run state — and the button labels carry the current state.
- Verified: qualState reads bloom/res/ratio and follows the clicks
  (true/1/1 → false/0.75/0.75); the paused capture shows BLOOM OFF and RES
  75 % seated in the plate above the stats grid, with the stars behind the
  plate reduced to crisp points — the bloom halos of earlier shots are gone,
  and the 75 % scale is visibly softer at the edges. Console clean.
