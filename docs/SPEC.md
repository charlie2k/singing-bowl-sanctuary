# Singing Bowl Sanctuary — System & Acoustic Specification

**English** | [繁體中文](./SPEC.zh-TW.md)

> [!IMPORTANT]
> **Delivery Format & Zero-Asset Guarantee**: Delivered as a single portable HTML file (`index.html` / `singing-bowl-studio.html`) written in 100% original HTML5, CSS3, SVG, and vanilla JavaScript (`Web Audio API` + `Canvas 2D`). **Zero external fonts, CDNs, images, audio samples, or third-party libraries are used — ensuring zero copyright encumbrance, no server setup requirement, and full offline execution.**

---

## 1. Information Architecture & Responsive Navigation

### 1.1 Unified 4-Workspace Architecture (Defaults to `Listen`)
The application is organized into **four dedicated workspaces** without redundant top-level mode toggles. Launching the app opens directly into **Mindful Listening (`Listen`)**, allowing first-time or meditation-focused users to press Play immediately while keeping performance, composition, and deep sound design one tap away:

```mermaid
flowchart TD
  App["Singing Bowl Sanctuary Navigation"] --> WS1["1. Listen (Default on Launch)<br/>Piece Selector · Transport · Master Volume · Sleep Timer · Live Resonance Orbs"]
  App --> WS2["2. Play (Interactive Stage)<br/>2.5D Bowl Stage · 3 View Modes · Mallet/Force · Timbre A/B Lab · 2D Spatial Stage · Live WAV Rec"]
  App --> WS3["3. Compose (Timeline Studio)<br/>Sustain-Tail Timeline · 30-Step Undo/Redo · Snapshots & Autosave · AI Compose · WAV/JSON Export"]
  App --> WS4["4. Sound Settings<br/>4 Zen Themes · Reverb & 5-Ch Foley Mixer · A4 Tuning · 2D Spatial Layouts · Bowl Collection Vault"]
```

* **Workspace Responsibilities**:
  1. **Listen (`listen`, Default)**: Select a meditation piece, control Play / Pause / Stop, drag the seek bar, adjust Master Volume (`0%–120%`, default `100%`, `BASE_MASTER_GAIN = 0.85`), run the standalone Meditation / Sleep Timer (`Off, 5, 10, 15, 20, 30, 45, 60, 90 min`), and observe live multi-bowl resonance orbs and breathing cues. Secondary options (Loop, Pace `0.75x / 1.0x / 1.25x`, Timer Finish mode, and quick 5-channel ambience faders) are tucked inside a collapsible `<details>` panel.
  2. **Play (`play`)**: Interactive 2.5D singing bowl stage featuring strike and continuous rim-rubbing gestures, mallet material (*Wool Felt*, *Suede Leather*, *Hardwood*) and strike force controls, **Timbre Preview & A/B Comparison Lab**, **Single / Multi-Bowl / Fullscreen Immersive** stage views, **2D Spatial Soundstage** arrangement, and real-time lossless stereo WAV performance recording.
  3. **Compose (`compose`)**: Dual-view score editor combining a viewport-virtualized **Visual Sustain-Tail Timeline** (`6–56 px/s` zoom, `10–600 s` cycle length) and a sticky-header **Readable Session Script** table, equipped with **30-step Undo/Redo**, **periodic/manual version snapshots**, **crash-safe Autosave**, live quick-record pads, zero-key `✦ AI Prompt Score Composer`, and mastered `.wav` / `.bowlscore.json` / `.txt` export.
  4. **Sound & Visual Theme Settings (`settings`)**: Gallery of 4 Zen visual themes, convolution temple reverb spaces with one-tap space audition, **5-Channel Organic Foley Ambience Mixer** with scene presets and warmth LPF, `A4` tuning reference (`432 / 440 / 444 Hz` + custom `415–466 Hz`), **2D Spatial Soundstage Map**, per-bowl instrument tuning, and the **Bowl Collection Vault**.

### 1.2 Cross-Device Navigation & Progressive Disclosure
* **Desktop (`>= 900px`)**: Sticky **Left Navigation Rail** displaying workspace icons, subtitles, and a persistent mini Now-Playing pod for cross-workspace transport control.
* **Mobile & Compact Tablet (`< 900px`)**: Ergonomic fixed **Bottom Navigation Bar** (`Listen | Play | Compose | Settings`) respecting `env(safe-area-inset-bottom)`, verified for zero horizontal overflow down to `360px` viewports.
* **Clear Action Hierarchy**: Primary actions (Play, Mallet Switch, Undo/Redo, Save Score, Export WAV) remain prominent, while advanced acoustic and file-management controls are progressively disclosed.

---

## 2. Physical Modal Acoustic Synthesis Engine

### 2.1 Six Vessel Geometries & Four Metallurgical / Crystal Profiles
Each bowl synthesizes **5 non-integer elastic flexural shell modes `(2,0)`–`(6,0)`**, a **meridional `(2,1)` warmth mode**, **Von Kármán curved-shell quadratic $2 f_0$ octave bloom**, **asymmetric hand-forged wall-thickness doublet splitting (`52:48`–`82:18`)**, and **frequency-dependent $(ka)^4$ acoustic radiation + Zener thermoelastic damping** ($T_{60} = \ln(1000)\,\tau \approx 6.91\,\tau$):

| Default Material | Vessel Model | 2.5D Surface Texture & Acoustic Character | Fundamental $\tau_0$ ($T_{60}$ Sustain) | Modal Ratios `(2,0)`–`(6,0)` |
| :--- | :--- | :--- | :--- | :--- |
| Panchaloha Bronze (`~78% Cu, 22% Sn`) | **Jambati** | Golden-angle hammer dimples, deep curved belly; rich sub-fundamental & $2f_0$ bloom | $\tau_0 \approx 13\text{–}19\text{ s}$ ($T_{60} \approx 90\text{–}130\text{ s}$) | `1.000, 2.780, 5.210, 8.180, 11.650` |
| Panchaloha Bronze | **Thadobati** | Straight-walled antique forged bronze; balanced `(3,0)` singing overtone & clear beating | $\tau_0 \approx 10\text{–}14.2\text{ s}$ ($T_{60} \approx 70\text{–}98\text{ s}$) | `1.000, 2.775, 5.290, 8.410, 12.050` |
| Panchaloha Bronze | **Manipuri** | Shallow flared bright bronze; agile attack & luminous upper overtones | $\tau_0 \approx 4.5\text{–}10.4\text{ s}$ ($T_{60} \approx 30\text{–}72\text{ s}$) | `1.000, 2.812, 5.380, 8.560, 12.240` |
| Panchaloha Bronze | **Ultabati** | Dark heavy inward-curving rim; deep chest-resonating low-frequency hum | $\tau_0 \approx 12\text{–}16.0\text{ s}$ ($T_{60} \approx 83\text{–}110\text{ s}$) | `1.000, 2.880, 5.420, 8.360, 11.700` |
| Fused Quartz ($\text{SiO}_2$) | **Crystal** | Translucent frosted silica halo; ultra-high-$Q$ pure fundamental with subtle slow beating | $\tau_0 \approx 16\text{–}20.5\text{ s}$ ($T_{60} \approx 110\text{–}142\text{ s}$) | `1.000, 2.792, 5.340, 8.520, 12.100` |
| Cast Sahari Bell-Bronze | **Rin / Dobachi** | Spun concentric bronze atop a crimson-gold silk cushion; crystalline bell overtones | $\tau_0 \approx 5\text{–}11.8\text{ s}$ ($T_{60} \approx 35\text{–}82\text{ s}$) | `1.000, 2.635, 4.910, 7.760, 11.150` |

* **Per-Bowl Metallurgy Override (`MATERIAL_ALLOYS`)**: Any vessel shape can follow `auto` (its default material) or override $Q$-factor, doublet beat rate, overtone brightness, nonlinear octave bloom, and 2.5D visual rendering with `bronze` (*High-Tin Panchaloha Bronze*), `copper` (*Warm Forged Bell Copper*: `qScale 0.88, harmBright 0.78, nlScale 1.18`), `sahari` (*Cast Sahari Bell Metal*: `qScale 1.10, harmBright 1.30`), or `quartz` (*High-Purity Fused Quartz*: `qScale 1.34, beatScale 0.45, harmBright 0.56`).
* **Hertzian Mallet Contact Models (`MALLET_MODELS`)**:
  * **Wool Felt (`felt`)**: `8.2 ms` soft compression contact, warm fundamental tilt `[1.12, 0.75, 0.26, 0.08, 0.02]`, `340 Hz` rim friction band.
  * **Suede Leather (`leather`)**: `3.4 ms` medium compliance, singing `(3,0)` emphasis `[0.98, 1.04, 0.68, 0.34, 0.13]`, `860 Hz` rim friction band.
  * **Hardwood (`wood`)**: `1.35 ms` fast elastic rebound, luminous upper partials `[0.74, 1.18, 1.20, 0.94, 0.70]`, `1920 Hz` rim friction band.

### 2.2 Sympathetic Multi-Bowl Resonance, Single-Shell Re-Strike & 2D Depth Acoustics
* **Multi-Bowl Sympathetic Resonance**: Striking a bowl excites neighboring bowls on stage through Lorentzian modal proximity, harmonic intervals (`3:2`, `2:1`, `3:1`, `4:1`), and shared floor-mat coupling with a clickless `0.95–2.1 s` attack swell.
* **Single-Shell Re-Strike Articulation**: Re-striking a vibrating bowl smoothly absorbs prior voices over the `36–52 ms` compliant mallet contact window while transferring surviving shell energy coherently in phase ($A_{\text{eff}} = \sqrt{E_{\text{new}} + \eta E_{\text{rem}}}$), eliminating multi-voice phase cancellation.
* **2D Stage Depth Acoustics (`computeDepthAcoustics`)**: For normalized depth $d \in [0, 1]$ (`0` = Front intimate stage, `1` = Back hall stage):
  $$\text{dryScale} = 1.06 - 0.34\,d, \qquad \text{wetScale} = 0.82 + 0.72\,d, \qquad f_{\text{airLPF}} = 14000 \times 0.24^{\,d}\text{ Hz}$$
  mapping air-absorption low-pass filtering smoothly from `14,000 Hz` (front) down to `3,360 Hz` (back).

---

## 3. Interactive 2.5D Stage & Explicit Action Feedback

### 3.1 2.5D Material Rendering, Tactile Animations & Cymatics Ripples
* **Material-Accurate 2.5D Canvas**: Draws forged hammer dimples, warm copper patina, frosted silica glow, or lathe-turned Sahari *Rin* bells tinted dynamically with each bowl's custom mineral/hex color.
* **Rebounding Mallet Strike & `0 ms` Wand Stop**: Strikes animate a 2.5D rebounding felt/leather/wood mallet head with an expanding impact halo at the exact radial hit point. Rim-singing orbits a tangential 2.5D wand around the rim that **vanishes in `0 ms`** the instant the user releases the pointer, stops singing, or triggers Natural Fade / Palm Damp.
* **Volume-Coupled Cymatics Water Waves**: Nodal `(2,0)` 4-lobe and `(3,0)` 6-lobe standing water ripples scale physically with `bowlVolume × masterVolume × modalEnergy`.

### 3.2 Three Stage Display Modes
* **Single Bowl Mode (`single`)**: Enlarges one selected bowl (`306px`) with a quick-switcher pill bar, inline shape/volume/pan sliders, and one-click `★ Save to Collection`.
* **Multi-Bowl Mode (`multi`)**: Displays all stage bowls (`1–12`) with `#index`, custom name, frequency, note, pan badge, keyboard shortcut badge, and toggleable 2D Spatial Arrange mode.
* **Immersive Mode (`immersive`)**: Fullscreen distraction-free stage hiding navigation rails and chrome; mobile viewports pin a compact safe-area top bar (`safe-area-inset-top`) with natural vertical scrolling.

### 3.3 Explicit Visual & Stateful Feedback (Anti-Double-Trigger Design)
* **Strike / Rim Sing / Stop**: Immediate mallet rebound + card glow on strike; instant wand stop + `✓ Fading Out` / `✓ Muted` button state confirmation on release/damp.
* **Master Volume & Mallet Switch**: Synchronizes all 3 master volume sliders (`Header`, `Listen`, `Play`) with live `%` readout and 60 fps output meter; switching mallets pops the acoustic trait badge and shows a confirmation toast.
* **Save Score & Export WAV**: Displays `✓ Score Saved` badge on save, and embeds an inline fill progress bar (`⏳ Rendering 45%...` → `✓ WAV Exported`) during offline WAV rendering.

---

## 4. Timeline Studio, Built-in Scores, AI Composer & Mastered WAV Export

1. **Dual-View Composition & Live Transcription**: Supports live score recording (via Compose quick pads, stage bowls, or keys `1`–`=`), viewport-virtualized sustain-tail timeline editing (`strike`, `sing`, `damp` events with horizontal drag & inspector fine-tuning), and a single-line sticky-header session script table (`.txt` copy/download).
2. **7 Stage Ensemble Lineups (`buildEnsemblePreset`)**: *7 Chakras Standard (Bronze C3–B3)*, *7 Chakras Crystal (Quartz C4–B4)*, *Solo Master Bowl (Earth Om 136.10 Hz)*, *Harmony Triad (C3–G3–E4)*, *Pentatonic Zen (C4–D4–E4–G4–A4 Rin)*, *Planetary Cosmos (9 Bowls · Cosmic Octave)*, and *12-Note Chromatic Master (C4–B4)*.
3. **6 Original Royalty-Free Therapeutic Scores**: *Perfect Fifths · Grounding Breath* (`60s`), *7-Chakra Crystal Ascension Journey* (`96s`), *Himalayan Deep Sleep Sub-Bass Bath* (`80s`), *Mountain Temple Dawn · Mindful Clarity* (`50s`), *Mountain Rain · Stress Relief Sanctuary* (`72s`), and *Valley Stream · Flowing Serenity* (`68s`).
4. **Zero-Key `✦ AI Prompt Score Composer`**: Builds tailored acoustic prompts (configuring length, bowl mode, pacing density, register, and ambience policy) and validates pasted LLM JSON replies with localized line-and-field diagnostics.
5. **JIT-Windowed Mastered `.wav` Export (`44.1kHz/16-bit` TPDF Dither & `48kHz/24-bit`)**: Renders in 15-second JIT windows with `-1.0 dBFS` anti-clip ceiling protection, dynamic decay tail sizing, sympathetic resonance, per-bowl timbre/depth acoustics, and 5-channel Foley ambience.

---

## 5. Zen Visual Design System & Four Curated Themes

* **Design Principles**: Low-saturation mineral and botanical palette (deep ink black, bronze gold, warm sand, misty white, celadon sage green, desaturated slate blue, kiln terracotta), multi-layer gradients with soft radial halos, inline SVG `feTurbulence` washi/mineral micro-grain, translucent `backdrop-filter: blur(14px)` glass cards, and high-legibility system CJK/Latin typography.

| Theme Key | Theme Name | Palette & Atmosphere | Recommended Context |
| :--- | :--- | :--- | :--- |
| `obsidian` | **Obsidian Bronze** (Default) | Deep obsidian ink, bronze gold accents, misty warm-sand text | Night meditation, studio composing, low-glare sessions |
| `sandstone` | **Warm Sandstone** | Warm sand & cream rice-paper surface, antique bronze & deep umber ink | Bright daytime practice, teaching, reading session scripts |
| `forest` | **Forest Zen** | Deep forest moss gradient, celadon sage accents & hinoki copper warmth | Grounding relaxation, rain & valley stream nature baths |
| `moonlight` | **Moonlight** | Quiet midnight blue gradient, moonlight silver-white & slate accents | Pre-sleep meditation, sub-bass sleep baths, dim bedrooms |

---

## 6. Advanced Studio Expansion Modules

### 6.1 Bowl Collection Vault & Per-Bowl Instrument Management
Every bowl on stage functions as an independent, customizable musical instrument:
* **Per-Bowl Instrument & Timbre Modal (`#bowlEditModal`)**:
  * **Identity & Finish**: Custom name (up to 32 chars), **11 mineral/chakra color presets** + arbitrary **Custom Hex Color Picker** (`<input type="color">`).
  * **Pitch & 2D Placement**: Musical note selector or exact fundamental (`55–1200 Hz`, `0.01 Hz` step), Bowl Volume (`20%–140%`), Stereo Pan (`L85%–R85%`), and Front/Back Stage Depth (`0%–100%`).
  * **Independent Metallurgy & 4 Timbre Sliders**: Vessel shape (`6`), Material override (`Default`, `Panchaloha Bronze`, `Warm Copper`, `Sahari Bell Metal`, `Fused Quartz`), **Sustain Scale (`50%–160%`)**, **Doublet Beating (`25%–220%`)**, **Overtone Brightness (`50%–165%`)**, and **Overtone Detune (`-40%–+40%`)**.
* **Bowl Duplication & Persistent Collection Vault (`#bowlCollectionBlock`, `STORAGE_KEY_VAULT`)**:
  * One-click **Duplicate Bowl (`⧉`)** clones full acoustic/visual settings onto the stage while shifting subsequent timeline `bowlIndex` references safely.
  * Includes **4 Built-in Artisan Vault Presets** (*Full-Moon Forged Master · Om 136.10 Hz*, *Rose Quartz Heart Bowl · F4 341.33 Hz*, *Kyoto Sahari Temple Rin · 528 Hz*, *Himalayan Warm Copper Sub-Bowl · 96 Hz*) plus unlimited user-saved custom presets with Audition, `+ Add to Stage`, and `Apply to Selected`.

### 6.2 Bowl Timbre Preview & A/B Comparison Lab (`#timbrePreviewModal`)
* **7-Dimension Isolated Audition**: Compare **Vessel Shape**, **Material / Metallurgy**, **Scale Note & Exact Hz (`55–1200 Hz`)**, **Mallet (`Felt / Leather / Wood`)**, **Strike Velocity (`15%–100%`)**, **Radial Strike Position (`10%–95%` Center→Rim, plus interactive clicking anywhere on the `184×184` 2.5D target bowl canvas)**, and **Preview Reverb Space (`Tea / Zen / Cave`) + Mix (`0%–85%`)**.
* **Slot A / Slot B Workflow**: Independent `Slot A` and `Slot B` memory banks, `Copy A → B` for controlled single-variable tests, `⇄ Compare A → B` automated sequential audition, `★ Save as Preset`, `+ Add Bowl to Stage`, and `Apply to Selected Bowl`.

### 6.3 2D Spatial Soundstage Editor & Saved Stage Layouts
* **Interactive Pan × Depth Canvas (`#playSpatialStageCanvas` & `#settingsSpatialStageCanvas`)**: Drag `#index + name` tokens horizontally (`L85% ↔ Center ↔ R85%`) and vertically (`Front 0% ↔ Back 100%`) with perspective orb scaling and automatic release audition.
* **Quick Formations & Saved Layouts (`STORAGE_KEY_LAYOUTS`)**: 4 quick-arrange buttons (*Zen Semicircle Arc*, *Spread Stereo Evenly*, *Sort Low → High Pitch*, *Center Bass · Spread Highs*), 3 built-in spatial formations (*Classic Semicircle Arc*, *Two-Row Depth Array*, *Horseshoe Sanctuary Ring*), and persistent custom multi-bowl stage layouts.

### 6.4 5-Channel Organic Foley Ambience Mixer & Convolution Spaces
* **3 Convolution Reverb Spaces**: *Quiet Tea Room (`1.8s` label / `2.1s` IR)*, *Wooden Zen Hall (`3.2s` label / `3.9s` IR)*, and *Stone Cave Temple (`5.0s` label / `5.8s` IR)*.
* **5 Procedural Stereo Foley Channels**:
  1. **Mountain Rain (`rain`)**: Dual-layer foliage mist, stereo eaves drips, and Japanese *tsukubai* stone-basin upward-chirping Helmholtz water-cavity plinks.
  2. **Valley Stream (`stream`)**: Warm pebble-bank flow, dual high-$Q$ rock-eddy sweeps, and 3D Minnaert bubble chirps.
  3. **Pine Wind (`wind`)**: Coprime long-period cross-valley wind drift and dual-formant Aeolian pine-needle sighing.
  4. **Temple Night Crickets (`night`)**: Multi-depth stridulation tooth-comb envelopes paired with `~4.3 kHz` dual-harmonic *Suzumushi* bell-insects.
  5. **Zen Hearth Fire (`hearth`)**: Warm *irori* charcoal convection low-end bed with stereo pinewood resin micro-crackles.
* **4 Curated Soundscape Scenes & Warmth LPF**: *Temple Night Rain*, *Pine & Brook Breeze*, *Autumn Night Crickets*, and *Warm Hearth & Rain*, routed through a `-2.4 dB` `250 Hz` clarity EQ dip and master **Ambience Warmth LPF** ($f_c = 9800 \times 0.21^{\,w}\text{ Hz}$, spanning `9,800 Hz` at `0%` down to `~2,058 Hz` at `100%`).

### 6.5 30-Step Undo/Redo, Periodic Snapshots & Crash-Safe Autosave
* **30-Step Undo / Redo (`MAX_HISTORY_STEPS = 30`)**: Captures full `{ score, bowls, tuningRef, selectedEventId }` bundles across timeline and stage edits via toolbar buttons (`↶ Undo (n)` / `↷ Redo (n)`) and global shortcuts (`Ctrl/Cmd + Z`, `Ctrl/Cmd + Y`, `Ctrl/Cmd + Shift + Z`).
* **Crash-Safe Working Draft Autosave (`STORAGE_KEY_DRAFT`)**: Debounces edits at **`480 ms`** and flushes synchronously on `visibilitychange` (`hidden`), `pagehide`, and `beforeunload`. Custom saved scores update `STORAGE_KEY_SCORES` automatically, while uncommitted drafts are seamlessly recovered on next launch (`tryRestoreAutosaveDraftOnBoot()`) with a live `✓ Last saved HH:MM:SS` badge.
* **Periodic & Manual Snapshots (`STORAGE_KEY_SNAPSHOTS`)**: Automatically records timestamped snapshots every **`40 s`** while actively editing (retaining up to **`14` snapshots**) alongside one-click manual `+ Snapshot` creation and instant historical restore.

### 6.6 Progressive Web App (PWA), Offline Service Worker & App Shortcuts
* **Web App Manifest (`manifest.webmanifest`)**: Configured with relative subpath identity (`id: "./"`, `start_url: "./"`, `scope: "./"`), `standalone` display mode (`display_override: ["standalone", "minimal-ui"]`), four bespoke zero-external-asset icons (`icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-maskable-512.png`, `icons/icon.svg`) plus `icons/apple-touch-icon-180.png`, iOS `black-translucent` safe-area integration (`env(safe-area-inset-top)` / `env(safe-area-inset-bottom)`), and three Home Screen / Dock shortcuts (`?ws=listen`, `?ws=play`, `?ws=compose`).
* **Offline-First Service Worker (`sw.js`)**: Precaches the complete app shell (`sbs-shell-v1.0.0`) over HTTPS/localhost; routes HTML navigation via Network-First with a `4 s` timeout fallback to cached `./index.html` (`ignoreSearch: true` for app shortcuts) and static shell assets via Cache-First with background revalidation. Opening via `file://` automatically bypasses SW registration with zero console errors.
* **In-App Install Prompts & Dynamic Theme-Color**: Dynamically updates `<meta name="theme-color" id="metaThemeColor">` across all 4 Zen themes (`#13100e`, `#efeae1`, `#0f1512`, `#0e1218`), captures Chromium `beforeinstallprompt` events (plus iOS Safari instructions), and exposes live offline/standalone status via `#pwaRuntimeBadge`.

---

## 7. Local Persistence Keys (`localStorage`)

| Key Constant | Storage Key String | Stored Payload |
| :--- | :--- | :--- |
| `STORAGE_KEY_SCORES` | `singing_bowl_studio_custom_scores_v1` | User-saved custom meditation scores (including bowls & events) |
| `STORAGE_KEY_LANG` | `singing_bowl_studio_lang_v2` | Active UI language (`en` or `zh`) |
| `STORAGE_KEY_VOL` | `singing_bowl_studio_master_vol_v1` | Master output volume percentage (`0–120`) |
| `STORAGE_KEY_THEME` | `singing_bowl_studio_theme_v1` | Selected Zen visual theme (`obsidian`, `sandstone`, `forest`, `moonlight`) |
| `STORAGE_KEY_VAULT` | `singing_bowl_studio_bowl_vault_v1` | Custom saved singing bowl instrument presets |
| `STORAGE_KEY_LAYOUTS` | `singing_bowl_studio_stage_layouts_v1` | Custom saved 2D (`pan × depth`) stage layouts |
| `STORAGE_KEY_DRAFT` | `singing_bowl_studio_autosave_draft_v1` | Crash-safe working draft (score, bowls, tuning, reverb & 5-ch ambience) |
| `STORAGE_KEY_SNAPSHOTS` | `singing_bowl_studio_snapshots_v1` | Rolling history of up to 14 auto/manual timestamped editor snapshots |
