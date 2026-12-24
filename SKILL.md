# Motion Graphics Mastery for the creator

## Quality standard (non-negotiable)

- Best quality, **60fps**, smooth with no lag or stutter. Render at 60fps by
  default; never deliver a premium animation at 30fps unless the creator asks.
- Premium finish only: real depth, motivated lighting, soft shadows,
  reflections/clearcoat where material-appropriate, texture/grain, vignette,
  light sweep, depth of field or atmospheric depth when it serves the scene.
- Flat shapes on a plain background are a draft, not a deliverable. If it
  looks like a school project, rebuild it before showing the creator.
- Show standalone preview first. Insert into CapCut only after approval.
- Vertical 1080x1920, Instagram safe zone, brand palette exact. Brand A and
  Brand B never mixed. Use the creator's actual logo; white logo parts get a black
  outline when the background needs it for clarity.

## After Effects principles, translated to our stack

- **Graph editor thinking:** no linear/default easing on hero moves. Entrances
  expo/power4 out, exits power2/3 in, camera sine/expo, badge pops restrained
  back.out, mechanical moves linear only. Vary easing by beat.
- **Anticipation, overshoot, follow-through:** small counter-move before a
  reveal, 2-6% overshoot on pops, secondary elements settle after the hero.
- **Precomp/null structure:** scene = nested groups (background, hero, type,
  grade). One master timeline drives camera, hero, type and effects together.
- **Masks/track mattes:** type reveals through overflow masks; video/light
  through text via alpha/luma mattes; feathered masks for tracked effects.
- **Motion blur:** fast moves get directional blur or translucent ghost frames
  at 60fps; never blur the settled hero frame.
- **Adjustment-layer grade:** final pass over everything: contrast, vignette,
  grain, subtle chromatic edge, light sweep. Effects order matters.
- **Parenting:** labels/chips parented to the object they name; camera moves
  carry foreground/background at different parallax rates.
- **Sound sync:** whoosh on entrance, impact on land, riser under build,
  silence before the payoff. No baked music unless the creator asks.

## Tool routing (one engine per scene)

- **CapCut (the creator's Mac):** finishing, voice, captions, his manual layout,
  transitions, Player 3 text, safe-area QA. Preserve his edits exactly.
  kinetic type, diagrams, logo motion, alpha overlays. Render 60fps.
- **GSAP 3.15.1 + Three.js 0.188.0 pinned**
  plus real 3D scenes, PBR materials, shadows, reflections, particles,
  camera work. Seekable timeline rendered frame-by-frame via Playwright.
- **HyperFrames 0.10.52 pinned:** HTML/CSS explainers and diagrams.
- **Blender (the creator's Mac):** true 3D modelling, geometry nodes, simulations,
  camera tracking/matchmove, Cycles/EEVEE renders for hero assets. Local VM
  install was blocked (official download 403); use Mac Blender or retry later.
- **FFmpeg:** assembly, frame extraction, contact sheets, verification.
- Skip for now: Lottie/Rive (UI loops, not premium Reel scenes), PixiJS
  (duplicates Three.js), Cavalry/Natron/Olive (new GUI learning curve, no
  capability gap they fill), CapCut MCP servers (already audited/skipped).

## Gates

Pinned exact versions, local render only, `--ignore-scripts` installs,
telemetry off (`DO_NOT_TRACK=1`), no sign-in, paid credits, cloud render,
keys or cookies without the creator approving that specific step. Inspect every
third-party component's source/deps before use. No network fetches at
render time; assets are local files first.

## QA before delivery

1. Stills at start, each beat midpoint, payoff, final frame. Actually look.
2. Safe zone, logo clarity/outline, text pairing, no clipped glow.
3. ffprobe: 1080x1920, 60fps, duration, codec. Contact sheet inspected.
4. State what was not verified. the creator's eye approves quality.
