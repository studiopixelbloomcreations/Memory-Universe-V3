# MEMORY UNIVERSE — MASTER BUILD PROMPT v2.0

---

## PROJECT IDENTITY & EMOTIONAL CONTEXT

You are building **Memory Universe** — a premium cinematic web application that transforms personal photographs into an emotionally resonant 3D film experience. This is not a photo viewer. It is an interactive memory film.

The experience celebrates a father's professional achievement: a promotion from **Inspector of Police (IP)** to **Assistant Superintendent of Police (ASP)** — a career milestone earned through years of discipline, sacrifice, and service. Every visual, animation, and transition must honor the weight of that achievement.

The tone is: **reverent, cinematic, luxurious, and deeply personal.**

Design inspiration: Apple product reveals × National Geographic documentary title sequences × luxury watchhouse presentation films.

---

## DELIVERY FORMAT

- **Single self-contained HTML file** with all CSS and JS inline
- All external dependencies loaded from CDN (listed below)
- Must work fully offline after first load — no server required
- Zero build tools required — open HTML file and it works
- **Browser targets:** Chrome 100+, Firefox 100+, Safari 16+ (WebGL2 required)

---

## MANDATORY TECHNOLOGY STACK

Load these CDN libraries in `<head>` in this exact order:

```html
<!-- Three.js core -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r160/three.min.js"></script>

<!-- Three.js addons (post-processing) -->
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/postprocessing/EffectComposer.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/postprocessing/RenderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/postprocessing/UnrealBloomPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/postprocessing/ShaderPass.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/shaders/VignetteShader.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/examples/js/shaders/FilmShader.js"></script>

<!-- GSAP animation engine -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.4/gsap.min.js"></script>

<!-- idb — IndexedDB wrapper -->
<script src="https://cdn.jsdelivr.net/npm/idb@8/build/umd.js"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
```

---

## ARCHITECTURE

Organize the entire application as self-contained JavaScript modules (IIFEs or ES class instances) in this structure:

```
MemoryUniverse
├── StorageEngine     — IndexedDB: read/write photos, config, audio
├── SceneEngine       — Three.js world, camera, renderer, lights, fog, post-processing
├── ParticleSystem    — Ambient space particles + photo dissolve burst system
├── PhotoEngine       — Photo mesh factory: frame, glass, glow, caption, shadow, reflection
├── NarrativeEngine   — Sequence control, 8-phase GSAP timelines, loop management
├── AudioEngine       — Web Audio context, music playback, synthesized sounds
├── CelebrationEngine — Finale animation: confetti, text reveal, loop return
├── ControlStudio     — Admin DOM interface: upload, cards, timeline, settings
└── AppController     — Mode switching, initialization, global event bus
```

**Each module exposes a clear init() and destroy() method.** AppController orchestrates everything. Use a lightweight event bus (a simple object with `on`, `off`, `emit`) for cross-module communication — no tight coupling between modules.

---

## MODE SYSTEM

The app has exactly **two modes** that swap via a full-screen fade:

| Mode | Keyboard | Description |
|------|----------|-------------|
| **VIEWER** | `V` | Full-screen Three.js cinematic experience |
| **STUDIO** | `S` or `Esc` | Control Studio admin interface |

On launch:
- If IndexedDB has **0 photos** → open in STUDIO mode automatically
- If IndexedDB has **≥1 photo** → open in VIEWER mode automatically
- Show a subtle `[Studio]` button (bottom-left, glassmorphism) in Viewer mode for escape

Mode transition:
- Fade current mode to black (0.6s)
- Destroy Three.js renderer OR hide Studio DOM
- Initialize target mode
- Fade from black (0.6s)

---

## VIEWER MODE — CINEMATIC 3D EXPERIENCE

### 1. Renderer Setup

```javascript
const renderer = new THREE.WebGLRenderer({
  antialias: true,
  alpha: false,
  powerPreference: 'high-performance'
});
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.2;
renderer.outputEncoding = THREE.sRGBEncoding;
```

### 2. Scene Environment

**Background:**
- `renderer.setClearColor(0x020408)`
- A large sphere (radius 200) with a custom ShaderMaterial as a "skybox":
  - Base color: deep space black `#020408`
  - Two animated nebula color clouds:
    - Cloud A: `#1a0533` (deep purple), drifting top-left, opacity 0.18
    - Cloud B: `#0a1a2e` (deep navy), drifting bottom-right, opacity 0.15
  - Nebula clouds are driven by a slow-scrolling UV offset in the vertex shader (full cycle: 90 seconds)
  - A faint starfield: 1500 tiny white points at random positions on the sphere interior
- `THREE.FogExp2` — color `#050810`, density 0.012

**Lighting:**
```
AmbientLight:     color #1a0a2e, intensity 0.4
PointLight A:     color #c084fc (purple),  intensity 2.2, pos (0, 8, 6),   castShadow true
PointLight B:     color #60a5fa (blue),    intensity 1.4, pos (-10, -4, 4), castShadow false
PointLight C:     color #fbbf24 (gold),    intensity 0.9, pos (8, 10, -12), castShadow false
SpotLight (Key):  color #ffffff,           intensity 4.0, follows active photo, castShadow true
```

All PointLights have a subtle "breathing" animation: intensity oscillates ±15% via a sine wave with unique phase offsets (3.8s, 5.2s, 4.6s cycles respectively). This prevents the scene from feeling frozen.

**Camera:**
```javascript
const camera = new THREE.PerspectiveCamera(65, aspect, 0.1, 1000);
camera.position.set(0, 0, 20);
```

- Camera never stops moving. Idle drift: X and Y axis sway ±0.25 units on independent sine waves (7.2s and 9.8s periods)
- All camera moves use lerp (factor 0.035) — never instant
- Camera has a subtle forward "lean" toward the active photo as it approaches

### 3. Post-Processing Pipeline

Order matters:
```
1. RenderPass         — base Three.js scene
2. UnrealBloomPass    — threshold: 0.25, strength: 0.85, radius: 0.45
3. ShaderPass(Film)   — nIntensity: 0.12, sIntensity: 0.0, sCount: 0 (grain only, no scanlines)
4. ShaderPass(Vignette) — offset: 0.85, darkness: 0.65
```

Bloom strength is a runtime-adjustable value (exposed in settings) so the user can tune it.

---

### 4. Ambient Particle System

A permanent cloud of floating particles throughout the entire scene:

- **Count:** 2000 (reduce to 800 on mobile)
- **Geometry:** THREE.BufferGeometry with random positions in a sphere of radius 45
- **Material:** Custom ShaderMaterial (not PointsMaterial) for per-particle alpha animation
- **Colors:** Each particle randomly assigned one of: `#c084fc`, `#60a5fa`, `#fbbf24`, `#a78bfa`, `#ffffff`
- **Size:** 0.04–0.10 per particle (set in buffer attribute)
- **Alpha:** Each particle's opacity oscillates between 0.2 and 0.75 using:
  ```glsl
  float alpha = 0.2 + 0.55 * (sin(uTime * speed + phase) * 0.5 + 0.5);
  ```
  where `speed` and `phase` are unique per particle (stored in buffer attributes)
- **Movement:** Each particle has a unique velocity vector (very slow: 0.001–0.004 units/frame). Wrap when outside bounding sphere.
- **Music reactivity (if audio enabled):** Bass frequency amplitude from AnalyserNode slightly scales particle movement speed (×1.0–×1.5)

---

### 5. Photo Mesh Architecture

Each photo is a THREE.Group containing these children:

**A — Photo Plane (main image)**
```javascript
geometry: THREE.PlaneGeometry(3.2, 2.2)
material: THREE.MeshStandardMaterial({
  map: photoTexture,
  roughness: 0.05,
  metalness: 0.12,
  envMapIntensity: 0.9
})
receiveShadow: true
castShadow: true
```

**B — Glass Frame (outer border)**
```javascript
geometry: THREE.PlaneGeometry(3.7, 2.7)
// position: z -0.01 (just behind photo)
material: THREE.MeshPhysicalMaterial({
  color: 0xffffff,
  opacity: 0.07,
  transparent: true,
  roughness: 0.0,
  metalness: 0.15,
  transmission: 0.95,
  thickness: 0.15,
  ior: 1.52,
  reflectivity: 0.6,
  envMapIntensity: 2.5
})
```

**C — Frame Edge Glow (4 thin strips)**
- Four PlaneGeometry strips along each edge of the frame (top, bottom, left, right)
- Width: 0.05 units, length matches frame dimension
- Material: MeshBasicMaterial, color `#c084fc` (configurable), transparent, blending: THREE.AdditiveBlending
- Opacity oscillates 0.35–0.85 via sine wave at 2.4s period
- This creates the signature "neon glass border" effect

**D — Drop Shadow**
- PlaneGeometry(4.2, 3.0), positioned behind photo (z = -0.05), slightly below (y = -0.2)
- Material: canvas-generated radial gradient texture (white center → transparent edge)
- MeshBasicMaterial, transparent, depthWrite: false, opacity: 0.55

**E — Reflection Plane**
- PlaneGeometry(3.2, 2.2), positioned below photo (y = -1.3), rotated X: Math.PI (flipped)
- Same photo texture, but: opacity 0.18, gradient mask fading from top to bottom
- Creates the luxury "floating on glass floor" product reveal look

**F — Caption Overlay (HTML, not Three.js)**
- Use CSS3DRenderer or a fixed-position HTML overlay that tracks the photo's screen position
- Glassmorphism card:
  ```css
  background: rgba(10, 5, 20, 0.65);
  backdrop-filter: blur(24px);
  -webkit-backdrop-filter: blur(24px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 20px;
  padding: 22px 36px;
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.5), inset 0 1px 0 rgba(255,255,255,0.08);
  ```
- Title: Playfair Display, 30px, `#ffffff`, letter-spacing 3px
- Caption: Inter 300, 16px, `rgba(255,255,255,0.72)`, line-height 1.65
- Both invisible by default — animated in Phase 5

---

### 6. Eight-Phase Photo Animation

Each memory follows this GSAP-driven choreography. All durations below are defaults; the sequence engine calculates actual timings from the configured photo duration.

| Phase | Time Range | What Happens |
|-------|-----------|--------------|
| **1 — Emergence** | 0s → 2s | Photo spawns at Z=-65, tiny, dark, tumbling |
| **2 — Approach** | 2s → 5s | Photo travels toward camera, stabilizes orientation |
| **3 — Rotation Reveal** | 5s → 7s | Photo executes a cinematic 3D side-reveal turn |
| **4 — Center Moment** | 7s → 10s | Photo holds at optimal viewing position |
| **5 — Caption Entrance** | 9s → 10.5s | Caption card slides in and text reveals |
| **6 — Contemplation** | 10.5s → [duration-4s] | Photo floats gently upward, viewer contemplates |
| **7 — Exit Dissolve** | [duration-4s] → [duration] | Photo fragments into colored particles and vanishes |
| **8 — Overlap** | auto | Next photo already in Phase 1 before current finishes Phase 7 |

**Phase 1 — Emergence:**
```javascript
photo.position.set(randX(-5,5), randY(-2,2), -65)
photo.scale.set(0.08, 0.08, 0.08)
photo.rotation.set(randRad(-0.6,0.6), randRad(-0.8,0.8), randRad(-0.3,0.3))
gsap.to(photo.scale, { x:0.55, y:0.55, z:0.55, duration:2, ease:'power2.out' })
gsap.to(photo.material, { opacity:0.25, duration:2 })
// Bloom on this photo starts at 0, rises to 0.3
```

**Phase 2 — Approach:**
```javascript
gsap.to(photo.position, { z:-20, duration:3, ease:'power3.out' })
gsap.to(photo.rotation, { x:0, y:0, z:0, duration:3, ease:'power2.inOut' })
gsap.to(photo.scale, { x:0.9, y:0.9, z:0.9, duration:3, ease:'power2.out' })
gsap.to(photo.material, { opacity:0.85, duration:2 })
// Spotlight begins to find the photo
// Depth of field focus plane moves from far to photo.position.z
```

**Phase 3 — Rotation Reveal:**
```javascript
// The cinematic signature moment: photo turns to face you
gsap.to(photo.rotation, {
  y: THREE.MathUtils.degToRad(-28), // start angled
  duration: 0.4, ease:'power2.in',
  onComplete: () => {
    gsap.to(photo.rotation, {
      y: 0, // settle to face-on
      duration:1.5, ease:'power2.out'
    })
  }
})
gsap.to(photo.position, { z:-8, duration:2, ease:'power2.inOut' })
gsap.to(photo.scale, { x:1.0, y:1.0, z:1.0, duration:2, ease:'power2.out' })
gsap.to(photo.material, { opacity:1.0, duration:1 })
// Spotlight: full intensity, sharply aimed at photo
// BloomPass.strength: animate to config.bloomIntensity
```

**Phase 4 — Center Moment:**
```javascript
// Micro-float: the photo breathes
gsap.to(photo.position, {
  y: '+=0.12', duration:3,
  yoyo:true, repeat:-1, ease:'sine.inOut'
})
// Very subtle rotation sway (alive feeling)
gsap.to(photo.rotation, {
  y: THREE.MathUtils.degToRad(3), duration:4,
  yoyo:true, repeat:-1, ease:'sine.inOut'
})
// Frame glow pulses softly
// DOF: blurs everything except photo Z depth
// Camera: pulls back very slightly (Z 20 → 22, slow)
```

**Phase 5 — Caption Entrance:**
```javascript
// Caption card: translateY(24px)→0, opacity 0→1, duration 0.9s, ease:'power2.out'
// Title text: character-by-character reveal, 0.04s per character stagger
// Caption body text: fade in 0.6s after title completes
// If photo has no title/caption: skip this phase entirely
```

**Phase 6 — Contemplation Float:**
```javascript
// Photo drifts upward (Y += 0.18/sec) — use ticker, not tween
// Duration: (config.duration - 14) seconds minimum — always at least 2 seconds
// Caption card: holds position, tracks photo Y
// Everything else: gentle and still. This is the emotional breath of the piece.
```

**Phase 7 — Exit Dissolve:**
```javascript
// Caption card: opacity→0, translateY(-16px), duration:0.7s
// Frame glow: brightness surge to max then off
// Photo shader dissolve: custom uniform `uDissolve` 0→1 over 2s
//   GLSL: discard pixel if noise(uv + uDissolve*5) < uDissolve
//   This creates an organic pixel-scatter dissolve (not a simple fade)
// On dissolve start: emit 400 colored particles from photo bounds
//   Particle colors sampled from the photo texture at random UV coordinates
//   Initial velocity: outward burst with slight upward bias
//   Fade: 2.5s opacity 1→0 with deceleration
// Spotlight: fade off over 1.5s
// Bloom: reduce to idle level
```

---

### 7. Celebration Finale Sequence

Triggered automatically after the last photo completes its exit:

**Step 1 — Sacred Pause (0s → 1.2s)**
- Everything fades to near-black (not total — keep 5% ambient particles)
- Camera drifts back to Z=20 slowly
- All particle motion slows to near-stop

**Step 2 — Gold Storm (1.2s → 4s)**
- 3000 gold/champagne particles (`#fbbf24`, `#f8d070`, `#fffacd`) explode from center
- Physics: strong upward initial velocity, gravity constant pulls down (use ticker)
- Particles rotate individually as they fall
- Purple/blue ambient particles return at high density
- Bloom surges to max

**Step 3 — Primary Text (3.5s → 6.5s)**
```
"Congratulations Dad"
```
- Font: Playfair Display Italic, 72px (desktop) / 44px (mobile)
- Color: `#ffffff`
- Letter-spacing: 6px
- Entrance: opacity 0→1, translateY 35px→0, 1.3s, `power3.out`
- Glow: `text-shadow: 0 0 40px rgba(192,132,252,0.8), 0 0 80px rgba(192,132,252,0.3)`
- Hold: 2s after entrance completes

**Step 4 — Secondary Text (5.5s → 7.5s)**
```
"From IP to ASP"
```
- Font: Inter 300 (thin weight), 38px, letter-spacing 16px
- Color: `#fbbf24` (gold)
- Entrance: opacity 0→1, translateY 20px→0, 1s, `power2.out`
- Hold: 2s after entrance

**Step 5 — Tertiary Text (7s → 8.5s)**
```
"With love and pride — your family"
```
- Font: Inter 300 Italic, 22px
- Color: `rgba(255,255,255,0.65)`
- Entrance: opacity 0→1, 0.9s ease-out
- Hold: 3s after entrance

**Step 6 — Full Hold (8.5s → 14s)**
- All text glowing, particles raining
- Camera: VERY slowly pulls back (Z 20 → 26)
- Subtle: once text is fully shown, a faint purple-gold gradient light slowly sweeps the particles

**Step 7 — Dissolution (14s → 17s)**
- Each text element: opacity→0, translateY -20px, staggered 0.3s between elements
- Gold particles slow and fade
- Scene returns to idle atmosphere

**Step 8 — Seamless Loop Return (16s → 18s)**
- Photo 1 begins Phase 1 at Z=-65 during particle fade
- By the time particles are gone, Photo 1 is already approaching
- Zero black frames

All celebration text lines are **configurable in Control Studio settings.**

---

## CONTROL STUDIO MODE

### Layout

Full-screen, dark professional editing interface:

```
┌──────────────────────────────────────────────────────────────────┐
│  🌌 Memory Universe Studio                    [▶ LAUNCH]  [?]   │
├─────────────────┬────────────────────────────────────────────────┤
│  SIDEBAR 280px  │  MAIN WORKSPACE                                │
│                 │                                                │
│  [+ Add Photos] │  ┌──── PHOTO TIMELINE ────────────────────┐  │
│                 │  │  [▓▓▓] [▒▒▒▒] [▓▓▓] [▒▒] [▓▓▓▓▓]   │  │
│  [◉ Settings]   │  │  ◄◄   ▶  ⏸   ▶▶  | ⏱ 4m 32s total │  │
│                 │  └────────────────────────────────────────┘  │
│  [♪ Audio]      │                                                │
│                 │  ┌── MEMORY GRID ──────────────────────────┐  │
│  [↻ Loop]       │  │  [Card][Card][Card]                     │  │
│                 │  │  [Card][Card][Card]                     │  │
│  [↓ Export]     │  └────────────────────────────────────────┘  │
│                 │                                                │
└─────────────────┴────────────────────────────────────────────────┘
```

### Color Theme

```css
--bg-base:      #07070f;
--bg-surface:   #0f0f1a;
--bg-card:      rgba(255,255,255,0.04);
--border:       rgba(255,255,255,0.08);
--accent-purple:#c084fc;
--accent-gold:  #fbbf24;
--text-primary: #e2e8f0;
--text-muted:   rgba(255,255,255,0.45);
--glow-purple:  0 0 20px rgba(192,132,252,0.25);
--radius-card:  16px;
--radius-input: 10px;
```

All interactive elements transition `all 0.18s cubic-bezier(0.4,0,0.2,1)`.

Inputs on focus: `border-color: var(--accent-purple); box-shadow: 0 0 0 3px rgba(192,132,252,0.18)`.

---

### Upload System

**Drop Zone:**
```
┌─────────────────────────────────────────────────────┐
│                                                     │
│       ☁  Drop your memories here                   │
│       or click to browse                            │
│                                                     │
│       JPG · PNG · WEBP — up to 10MB each           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

- `border: 2px dashed rgba(192,132,252,0.35)` default
- `border-color: #c084fc` + pulsing glow on drag-over
- Accept: `image/jpeg, image/png, image/webp`
- Max per file: 10MB — validate and show per-file error badge
- Accepts `multiple` files at once
- Process each file:
  1. Read as ArrayBuffer
  2. In a Web Worker: resize to max 1920px longest side, convert to JPEG quality 0.92
  3. Store blob in IndexedDB
  4. Show progress ring per file (0 → 100%)
  5. On all done: smooth stagger-animate cards into grid

---

### Photo Card

Each uploaded photo renders as an editing card:

```
┌─────────────────────────┐
│ ⠿ (drag handle)   [🗑] │
│ ┌─────────────────────┐ │
│ │   [thumbnail 16:10] │ │
│ │   object-fit: cover │ │
│ └─────────────────────┘ │
│ ───────────────────────  │
│ Title                   │
│ [________________________│
│                          │
│ Caption                  │
│ [________________________│
│ [________________________│
│ [____________________]   │
│                          │
│ Duration  ●────────  15s │
│ ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄  │
│ [Preview this memory]    │
└─────────────────────────┘
```

**Field specs:**
- Title: `maxlength="60"`, placeholder: `"e.g. The Proudest Morning"`
- Caption: `textarea`, `maxlength="200"`, placeholder: `"What this moment means..."`
- Duration: range slider `min="8" max="30" step="1"`, live value label
- Delete: single click shows inline confirm message for 3s (`"Click again to remove"`) — no modal
- Preview: opens a 600×420 mini viewer modal showing only this photo's full 8-phase sequence

**Drag to Reorder:**
- Drag handle (`⠿`) activates HTML5 drag-and-drop OR use a lightweight sortable library
- Dragging a card shows a ghost preview and an insertion line
- On drop: update `order` field in IndexedDB for all affected cards
- Timeline bar also reorders in real-time

---

### Photo Timeline Bar

Horizontal bar below the workspace header:

- Dark track background: `#0a0a14`
- Each photo = a segment, width proportional to its `duration` value
- Segment color: auto-extracted dominant color from thumbnail (via canvas `getImageData`, cluster to nearest palette color)
- Segments are draggable (same sort as cards, synced)
- Hover on segment: expand upward 12px, show tooltip with thumbnail + title + duration
- A gold cursor line animates across the bar when preview is playing, showing playhead position
- Right side: total duration label (`⏱ 4m 32s`) in JetBrains Mono

---

### Global Settings Panel

Accessible via `[⚙ Settings]` sidebar button. Slides in from the left over the sidebar content:

**Visual:**
- Bloom Intensity: slider 0.0–2.0 (default 0.85)
- Particle Density: `[Low] [Medium] [High]` segmented control
- Film Grain: toggle (default ON)
- Depth of Field: toggle (default ON)
- Frame Glow Color: color picker (default `#c084fc`)
- Nebula Color A: color picker (default `#1a0533`)
- Nebula Color B: color picker (default `#0a1a2e`)

**Celebration:**
- Primary message: `"Congratulations Dad"` (text field, max 60 chars)
- Secondary message: `"From IP to ASP"` (text field, max 40 chars)
- Tertiary message: `"With love and pride — your family"` (text field, max 80 chars)
- Celebration hold duration: slider 10–25s (default 15s)
- Confetti color theme: `[Gold] [Silver] [Purple] [Rose]` tabs

**Timing:**
- Default duration: slider 10–30s — applies to all photos (individual overrides preserved)
- Transition overlap: slider 0–3s — how early the next photo spawns before current exits

**Audio:** *(see Audio section below)*

All settings: debounce-save to IndexedDB 400ms after last change. Show a subtle `"Saved ✓"` badge that fades after 2s.

---

### Audio Settings Panel

Accessible via `[♪ Audio]` sidebar button:

- Upload background music: drag/drop or browse — accept `audio/mp3, audio/ogg, audio/wav`
- Waveform preview: mini canvas waveform drawn after upload
- Volume: slider 0–100% with speaker icon (muted at 0)
- Start offset: `[0:00]` — where in the track to begin
- Audio loop: toggle (default ON)
- Transition sounds: toggle (default ON) — synthesized shimmer/whoosh

---

## DATA PERSISTENCE

### IndexedDB Schema

**Database:** `memory-universe-v1`

**Store: `photos`** (keyPath: `id`)
```typescript
{
  id:           string,    // UUID v4
  order:        number,    // sort index (0, 1, 2...)
  blob:         Blob,      // JPEG image data
  title:        string,    // display title (max 60 chars)
  caption:      string,    // caption text (max 200 chars)
  altText:      string,    // accessibility description
  duration:     number,    // seconds (8–30)
  dominantHex:  string,    // '#rrggbb' extracted from thumbnail
  addedAt:      number,    // Date.now()
  updatedAt:    number     // Date.now()
}
```

**Store: `config`** (keyPath: `key`)
```typescript
{
  key: 'global',
  bloomIntensity:     0.85,
  particleDensity:    'medium',
  filmGrain:          true,
  depthOfField:       true,
  frameGlowColor:     '#c084fc',
  nebulaColorA:       '#1a0533',
  nebulaColorB:       '#0a1a2e',
  audioEnabled:       false,
  audioVolume:        0.70,
  transitionSounds:   true,
  celebrationPrimary: 'Congratulations Dad',
  celebrationSecondary:'From IP to ASP',
  celebrationTertiary:'With love and pride — your family',
  celebrationDuration:15,
  confettiTheme:      'gold',
  defaultDuration:    15,
  transitionOverlap:  1.5
}
```

**Store: `audio`** (keyPath: `id`)
```typescript
{
  id:       'background-music',
  blob:     Blob,
  name:     string,
  duration: number    // seconds, from AudioBuffer
}
```

### Loading Strategy

```
App starts
  ↓
Open IndexedDB
  ↓
Load config → apply to SceneEngine immediately
  ↓
Load all photos sorted by `order` → create Object URLs → preload textures 1 and 2
  ↓
If 0 photos → open Studio mode
If ≥1 photos → open Viewer mode
  ↓
In Viewer: preload next photo texture during Phase 4 of current photo
  ↓
On Studio save: debounce 300ms, write to IndexedDB, no UI block
```

---

## AUDIO SYSTEM

```javascript
// Initialize on first user gesture (autoplay policy)
const ctx = new AudioContext();
const masterGain = ctx.createGain();
masterGain.connect(ctx.destination);

// Music playback
const musicBuffer = await ctx.decodeAudioData(audioBlob);
const source = ctx.createBufferSource();
source.buffer = musicBuffer;
source.loop = true;
source.connect(masterGain);
source.start(0, config.startOffset);

// Fade in
masterGain.gain.setValueAtTime(0, ctx.currentTime);
masterGain.gain.linearRampToValueAtTime(config.audioVolume, ctx.currentTime + 3);
```

**Synthesized transition sounds (if no music file, or in addition to):**
- Photo arrive shimmer: `OscillatorNode (sine, 880Hz), GainNode, attack 0.01s, decay 1.2s, frequency sweep 880→1200Hz`
- Caption appear: `OscillatorNode (sine, 1200Hz), very brief (0.08s) at 0.15 gain`
- Photo dissolve whoosh: `BufferSourceNode filled with white noise → BiquadFilterNode (bandpass, freq 400Hz, Q 0.5) → attack 0, decay 1.8s`

**Music reactivity (optional, if audio uploaded):**
```javascript
const analyser = ctx.createAnalyser();
analyser.fftSize = 128;
source.connect(analyser);
analyser.connect(masterGain);

// In animation loop:
analyser.getByteFrequencyData(dataArray);
const bass = dataArray.slice(0,4).reduce((a,b)=>a+b)/4/255; // 0–1
particleSystem.setSpeedMultiplier(1.0 + bass * 0.6);
ambientLight.intensity = 0.4 + bass * 0.2;
```

---

## PERFORMANCE REQUIREMENTS & OPTIMIZATIONS

**Target:** 60fps desktop, 30fps+ mobile

| Optimization | Implementation |
|---|---|
| Texture streaming | Load textures 1 and 2 on init, load N+1 during Phase 4 of N |
| Texture LRU cache | Keep max 15 decoded textures; dispose oldest when adding new |
| Photo mesh pooling | Keep 3 photo Group objects in pool; reset and reuse them |
| Particle instancing | InstancedMesh for dissolve burst particles |
| Worker-based resize | Resize/compress images in Web Worker — never block main thread |
| Dispose discipline | After every photo exits: geometry.dispose(), material.dispose(), texture.dispose() |
| Delta time | All manual animations use delta time — frame-rate independent |
| Mobile reductions | Particles 800, no DOF, no film grain, bloom strength 0.4 |
| requestAnimationFrame | Use `renderer.setAnimationLoop()` — not manual RAF |

**Memory leak prevention:**
```javascript
// Example photo cleanup:
function destroyPhotoGroup(group) {
  group.traverse(child => {
    if (child.geometry) child.geometry.dispose();
    if (child.material) {
      if (child.material.map) child.material.map.dispose();
      child.material.dispose();
    }
  });
  scene.remove(group);
  if (group.blobUrl) URL.revokeObjectURL(group.blobUrl);
}
```

---

## RESPONSIVE DESIGN

| Breakpoint | Behavior |
|---|---|
| ≥1280px | Full experience, all effects, 3-col Studio grid |
| 768–1279px | Viewer: all effects. Studio: 2-col grid, sidebar collapses to icon bar |
| <768px | Viewer: reduced particles, no DOF. Studio: simplified list view, upload still works |

**On mobile Viewer:**
- Touch anywhere → pause/resume
- Swipe left → advance to next photo
- Pinch → unsupported (ignore gracefully)
- Portrait mode: adjust photo aspect ratio clipping to fill screen height better

---

## ERROR HANDLING

| Scenario | Response |
|---|---|
| WebGL2 not supported | Full-page message: "For the cinematic experience, please open in Chrome or Firefox." Show a simple CSS-animated version of the text messages instead. |
| Photo texture fails to load | Show placeholder (blurred dark rectangle with a soft white glow) and continue sequence |
| IndexedDB blocked/unavailable | Toast warning: "Storage unavailable — your work won't be saved." App runs in memory-only mode. |
| No photos uploaded in Viewer | Show floating particle universe with text: "Open the Studio to add your memories" and a subtle `[Open Studio]` button |
| Audio decode fails | Silently disable audio. Show info toast: "Audio could not be loaded." |
| Image too large (>10MB) | Per-file error badge in upload zone: "File too large — max 10MB" |
| Image wrong type | Per-file error badge: "Only JPEG, PNG, and WebP are supported" |

Toast notification system:
- Position: bottom-right, 20px margin
- Glassmorphism style
- Types: `success` (green glow), `error` (red glow), `info` (purple glow)
- Auto-dismiss: 4s with animated progress bar underline
- Stacks if multiple fire simultaneously (max 3 visible)
- Each has `[×]` manual dismiss

---

## ACCESSIBILITY

- All Studio form elements: proper `<label for="">`, `aria-label`, `aria-describedby`
- Keyboard navigation in Studio: full Tab order, Enter to activate, Space for toggles, Arrow keys for sliders
- Photo card reordering keyboard: focus drag handle, Space to grab, Arrow keys to move, Space to drop
- `prefers-reduced-motion`: if active — disable particle animation, replace 3D fly-in with simple 2D crossfade, disable camera motion, keep caption reveals
- Screen readers: Viewer canvas gets `aria-hidden="true"` and `role="presentation"` — it is purely visual
- Alt text: each photo card has an "Alt text" field (used for screen-reader-audible description if ever the app adds audio narration)
- High contrast mode: detect `prefers-contrast: more` — increase text opacity to 100%, increase border opacity to 0.3

---

## UI MICRO-INTERACTION DETAILS

**All buttons:**
```css
transition: transform 0.15s ease, opacity 0.15s ease, box-shadow 0.15s ease;
hover: transform: scale(1.025); box-shadow: var(--glow-purple);
active: transform: scale(0.97);
```

**[LAUNCH EXPERIENCE] button:**
```css
background: linear-gradient(135deg, #7c3aed 0%, #a855f7 50%, #db2777 100%);
padding: 16px 32px;
border-radius: 14px;
font: 600 16px Inter;
letter-spacing: 1px;
box-shadow: 0 4px 24px rgba(168,85,247,0.4);
width: 100%;
/* Shimmer sweep on hover: pseudo-element linear-gradient slide animation */
```

**Loading skeletons:**
```css
background: linear-gradient(90deg, #111118 25%, #1a1a28 50%, #111118 75%);
background-size: 200% 100%;
animation: shimmer 1.5s ease infinite;
```

---

## ANIMATION EASING REFERENCE

| Motion | GSAP Ease | Rationale |
|---|---|---|
| Photo arrival Z-travel | `power3.out` | Fast initial, graceful settle |
| Rotation reveal | `power2.inOut` | Smooth bidirectional, feels physical |
| Caption entrance | `power2.out` | Soft landing |
| Caption exit | `power2.in` | Quick, purposeful |
| Photo exit dissolve | `power3.in` | Accelerate into departure |
| Celebration text | `power3.out` | Weight of importance |
| Camera movements | `power1.inOut` | Imperceptibly smooth |
| Particle burst | `expo.out` | Instantaneous explosion, decelerates |
| UI elements | `back.out(1.7)` | Slight overshoot feels alive |
| Mode transitions | `power2.inOut` | Equal weight in/out |

---

## DEMO MODE (No Photos Uploaded)

When IndexedDB has 0 photos, pre-generate 3 placeholder memories using canvas:

```javascript
function generatePlaceholderTexture(bgColor, emoji, label) {
  const canvas = document.createElement('canvas');
  canvas.width = 960; canvas.height = 640;
  const ctx = canvas.getContext('2d');
  // Gradient background
  const grd = ctx.createRadialGradient(480,320,50,480,320,400);
  grd.addColorStop(0, lighten(bgColor, 30));
  grd.addColorStop(1, bgColor);
  ctx.fillStyle = grd;
  ctx.fillRect(0,0,960,640);
  // Emoji centered
  ctx.font = '120px serif'; ctx.textAlign='center'; ctx.textBaseline='middle';
  ctx.fillText(emoji, 480, 280);
  // Label
  ctx.font = '300 32px Inter'; ctx.fillStyle='rgba(255,255,255,0.7)';
  ctx.fillText(label, 480, 420);
  return canvas;
}

const demoPhotos = [
  { emoji:'👮', bgColor:'#1a0533', title:'The Journey Begins',      caption:'Every great achievement starts with a single step forward.' },
  { emoji:'⭐', bgColor:'#0a1a40', title:'Years of Dedication',     caption:'Strength, integrity, and service — every single day.' },
  { emoji:'🎖️', bgColor:'#2a1200', title:'A Moment of Pride',      caption:'This moment belongs to every sacrifice and every early morning.' }
];
```

Demo mode shows a persistent top banner:
```
"📸 This is a demo — open Studio to add your real memories"
```

---

## IMPLEMENTATION ORDER

Build in this exact sequence — each step must be testable before proceeding:

```
Step 1: StorageEngine
        IndexedDB open, photo CRUD, config read/write, audio store
        Test: store and retrieve a photo blob

Step 2: SceneEngine
        Three.js init, camera, renderer, fog, background sphere,
        lighting, post-processing pipeline, window resize handler
        Test: empty dark scene renders at 60fps

Step 3: ParticleSystem
        Ambient BufferGeometry particles with ShaderMaterial,
        alpha animation, slow movement, wrap logic
        Test: particles float and glow in empty scene

Step 4: PhotoEngine
        Photo Group factory (all 6 components),
        texture loading from blob URL,
        caption HTML overlay system
        Test: render one photo with all frame effects

Step 5: NarrativeEngine
        8-phase GSAP timeline per photo,
        sequence controller,
        loop logic (last photo → celebration → photo 1)
        Test: 2-3 demo photos loop correctly

Step 6: AudioEngine
        AudioContext init on gesture,
        music blob playback with fade,
        synthesized transition sounds
        Test: music plays and loops; shimmer sound fires on phase 3

Step 7: CelebrationEngine
        Gold particle physics,
        three-text sequential reveal,
        hold timer,
        seamless return to photo 1
        Test: celebration fires after final photo

Step 8: ControlStudio
        Upload zone with drag/drop,
        photo cards with all fields,
        timeline bar,
        settings panels,
        launch button
        Test: upload 3 photos, reorder, edit captions, launch works

Step 9: AppController
        Mode switching with fade,
        keyboard shortcuts,
        Studio button in Viewer,
        initialization logic (0 photos → Studio)
        Test: full flow works end-to-end

Step 10: Polish
        Performance audit (DevTools Performance panel),
        mobile testing (Chrome mobile emulation),
        error state testing (disable IndexedDB, slow 3G images),
        accessibility audit,
        memory leak check (20+ loops)
```

---

## QUALITY CHECKLIST

Before delivery, verify every item:

**Performance**
- [ ] Stable 60fps in Chrome with 5 photos loaded
- [ ] No dropped frames during photo transition
- [ ] Memory stable over 20+ loop iterations (no texture leak)
- [ ] Mobile at 30fps+ with reduced effects

**Experience**
- [ ] Loop is truly seamless — no black frames anywhere
- [ ] All 8 animation phases execute per specification
- [ ] Celebration sequence fires after final photo
- [ ] Loop returns to Photo 1 without hesitation
- [ ] Captions appear and disappear correctly
- [ ] Glass frame glow pulses

**Studio**
- [ ] Photos persist after page refresh
- [ ] Reordering in grid updates timeline and vice versa
- [ ] All settings sliders affect live viewer
- [ ] Upload progress per-file works
- [ ] Delete confirmation behavior correct

**Audio**
- [ ] Music loops seamlessly
- [ ] Fade in on Viewer launch, fade out on Studio open
- [ ] Transition sounds play at correct phases

**Compatibility**
- [ ] Chrome 100+: all effects
- [ ] Firefox 100+: all effects
- [ ] Safari 16+: verify backdrop-filter works
- [ ] Mobile Chrome: reduced effects work

**Accessibility**
- [ ] Tab order logical throughout Studio
- [ ] `prefers-reduced-motion` disables particle animation
- [ ] All form fields have visible labels

---

## FINAL MANDATE

Every decision — the timing of a bloom pulse, the exact easing curve on a text reveal, the opacity of a glass frame — must serve one purpose: making a father feel seen, celebrated, and honored by his family.

This is not a web app. It is a love letter rendered in light and code.

Build it like it matters. Because it does.
