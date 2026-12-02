# Singing Bowl Sanctuary

**English** | [繁體中文](./README.zh-TW.md)

A self-contained, single-file interactive **Singing Bowl Sanctuary & Visual Timeline Score Studio** built entirely with native HTML5, CSS3, SVG, Canvas 2D, and procedural **Web Audio API** modal physical synthesis — **zero external audio samples, zero CDNs, zero external fonts, and zero third-party libraries**.

---

## Quick Start

- **Live Demo (GitHub Pages)**: [**https://charlie2k.github.io/singing-bowl-sanctuary/**](https://charlie2k.github.io/singing-bowl-sanctuary/)
- **Run Offline**: Download [`index.html`](./index.html) and open it directly in any modern desktop or mobile browser (Chrome, Edge, Safari, Firefox) — no local web server or installation required.
- **System & Acoustic Specification**: Read the full technical specification in [English (`docs/SPEC.md`)](./docs/SPEC.md) or [Traditional Chinese (`docs/SPEC.zh-TW.md`)](./docs/SPEC.zh-TW.md).

---

## Key Features

### 1. Metallurgical Shell Physics & Multi-Bowl Sympathetic Resonance
- **6 Vessel Geometries & 4 Metallurgical / Crystal Material Profiles**:
  - **Jambati** — Deep-belly hand-forged high-tin Panchaloha bronze bowl ($\tau_0 \approx 13\text{–}19\text{ s}$, $T_{60} \approx 90\text{–}130\text{ s}$).
  - **Thadobati** — Straight-walled hand-forged bronze bowl with balanced singing overtones ($\tau_0 \approx 10\text{–}14\text{ s}$, $T_{60} \approx 70\text{–}98\text{ s}$).
  - **Manipuri** — Shallow flared bronze bowl with bright, agile response ($\tau_0 \approx 4.5\text{–}9\text{ s}$, $T_{60} \approx 30\text{–}62\text{ s}$).
  - **Ultabati** — Inward-curving heavy bronze bowl focused on sub-bass grounding ($\tau_0 \approx 12\text{–}16\text{ s}$, $T_{60} \approx 83\text{–}110\text{ s}$).
  - **Fused Quartz Crystal** — High-purity amorphous $\text{SiO}_2$ bowl with ultra-high-$Q$ pure sustain ($\tau_0 \approx 16\text{–}20.5\text{ s}$, $T_{60} \approx 110\text{–}142\text{ s}$).
  - **Sahari Temple Rin / Dobachi** — Cast and lathe-turned bell-bronze resting on a silk cushion ($\tau_0 \approx 5\text{–}11.8\text{ s}$, $T_{60} \approx 35\text{–}82\text{ s}$).
  - **Independent Material Override**: Any vessel shape can follow its default material or be overridden with *High-Tin Panchaloha Bronze*, *Warm Forged Bell Copper*, *Cast Sahari Bell Metal*, or *High-Purity Fused Quartz*.
- **Physical Shell & Mallet Mechanics**:
  - Synthesizes 5 non-integer elastic flexural shell modes `(2,0)`–`(6,0)` plus meridional `(2,1)` shell warmth and Von Kármán curved-shell $2 f_0$ nonlinear octave bloom.
  - Models asymmetric hand-forged wall-thickness doublet beating (`52:48`–`82:18`), acoustic radiation scaling $(ka)^4$ + Zener thermoelastic damping, and Hertzian nonlinear mallet contact (*Wool Felt* `8.2 ms`, *Suede Leather* `3.4 ms`, *Hardwood* `1.35 ms`).
  - **Single-Shell Re-Strike Articulation**: Re-striking an already-ringing bowl applies `36–52 ms` compliant mallet absorption with coherent shell momentum conservation ($\sqrt{E_{\text{new}} + \eta E_{\text{rem}}}$), preventing random anti-phase cancellation.
- **Multi-Bowl Sympathetic Resonance**: Striking any bowl acoustically and structurally excites neighboring bowls via Lorentzian frequency proximity, harmonic ratios (`3:2`, `2:1`, `3:1`, `4:1`), and shared floor-mat coupling with a clickless `0.95–2.1 s` stereo bloom.

### 2. Unified 4-Workspace Architecture & Responsive Sanctuary UI
- **Four Dedicated Workspaces** (launches directly into **Listen** for effortless meditation):
  1. **Listen (`Mindful Listening`, Default)**: Select meditation pieces, Play/Pause/Stop, drag-to-seek progress bar, master volume (`0%–120%`) with live 60 fps resonance level meter, standalone Meditation / Sleep Timer (`5–90 min`) with 3 finish modes, and real-time multi-bowl resonance orbs with breathing guidance.
  2. **Play (`Interactive Singing Bowl Stage`)**: 2.5D metallic/quartz bowl stage with **3 Stage Views** (*Single Bowl*, *Multi-Bowl*, *Fullscreen Immersive*), mallet & velocity controls, **Timbre Preview & A/B Lab**, **2D Spatial Soundstage** arrangement, and live lossless stereo WAV recording.
  3. **Compose (`Timeline Score Studio`)**: Viewport-virtualized visual sustain-tail timeline and sticky-header session script table, **30-step Undo/Redo**, **periodic snapshots & crash-safe Autosave**, live score recording pads, zero-key `✦ AI Compose`, and mastered `.wav` / `.bowlscore.json` / `.txt` export.
  4. **Sound Settings (`Sound & Visual Theme Settings`)**: 4 Zen visual themes, convolution reverb spaces, **5-Channel Organic Foley Ambience Mixer**, `A4` tuning reference (`432 / 440 / 444 Hz` + custom `415–466 Hz`), **2D Spatial Soundstage Map**, per-bowl instrument tuning, and the **Bowl Collection Vault**.
- **Cross-Device Responsive Navigation**: Sticky **Left Navigation Rail** with mini now-playing pod on desktop (`>= 900px`) and fixed **Bottom Navigation Bar** (`Listen | Play | Compose | Settings`) with safe-area padding on mobile (`< 900px`).
- **Tactile 2.5D Visuals & Immediate Action Feedback**: Renders golden-angle hammer dimples on forged bronze, warm copper sheen, translucent frosted quartz glow, and spun Sahari *Rin* on a crimson-gold cushion — complete with rebounding 2.5D mallet strikes, volume-coupled `(2,0)`/`(3,0)` Cymatics water ripples, an orbiting rim-rubbing wand that **stops in `0 ms`** upon release, and explicit confirmation badges (`✓ Score Saved`, live `%` WAV render progress bar, `✓ Muted`, `✓ Fading Out`).

### 3. Bowl Collection Vault, Timbre A/B Lab & 2D Spatial Soundstage
- **Individual Bowl Instrument Management & Collection Vault**:
  - Customize every bowl (`1–12` on stage) as a standalone instrument: custom name, vessel shape, alloy override, musical note or exact fundamental (`55–1200 Hz`, `0.01 Hz` step), individual volume (`20%–140%`), stereo pan (`L85%–R85%`), front/back depth (`0%–100%`), 11 mineral/chakra color swatches + custom hex picker, and 4 timbre fine-tuning sliders (*Sustain Scale* `50%–160%`, *Doublet Beating* `25%–220%`, *Overtone Brightness* `50%–165%`, *Overtone Detune* `-40%–+40%`).
  - Duplicate any bowl in one click or save custom instruments to the persistent **Bowl Collection Vault** alongside **4 Built-in Artisan Vault Bowls** (*Full-Moon Forged Master · Om 136.10 Hz*, *Rose Quartz Heart Bowl · F4 341.33 Hz*, *Kyoto Sahari Temple Rin · 528 Hz*, *Himalayan Warm Copper Sub-Bowl · 96 Hz*) and **7 Stage Ensemble Lineups**.
- **Timbre Preview & A/B Comparison Lab (`🎧 Timbre Preview A/B`)**:
  - Audition and compare **Slot A vs. Slot B** across 7 acoustic dimensions: vessel shape, metallurgy, pitch/Hz, mallet, strike velocity (`15%–100%`), radial center-to-rim strike position (`10%–95%`, including an interactive 2.5D bowl target canvas), and preview reverb space/mix (`0%–85%`).
  - Supports instant A/B toggling, `Copy A → B`, sequential `⇄ Compare A → B` playback, saving to Vault, adding to stage, or applying to the selected bowl without disturbing active stage settings.
- **2D Spatial Soundstage Editor & Saved Layouts**:
  - Drag numbered bowl tokens across **Left/Right Stereo Pan (X-axis)** and **Front/Back Stage Depth (Y-axis)** with perspective scaling and real-time depth acoustics (air-absorption LPF `14,000 Hz → 3,360 Hz` + direct/reverb depth balance).
  - Includes 4 quick-arrange actions (*Zen Semicircle Arc*, *Spread Stereo Evenly*, *Sort Low → High Pitch*, *Center Bass · Spread Highs*), 3 built-in spatial formations (*Classic Semicircle Arc*, *Two-Row Depth Array*, *Horseshoe Sanctuary Ring*), and persistent custom stage layouts.

### 4. 5-Channel Organic Foley Ambience Mixer & Convolution Reverb
- **3 Stereo-Decorrelated Convolution Spaces**: *Quiet Tea Room (1.8s)*, *Wooden Zen Hall (3.2s)*, and *Stone Cave Temple (5.0s)* with one-tap space audition.
- **5 Procedural Physical Foley Nature Channels** (100% synthesized in real time and offline WAV export):
  1. **Mountain Rain** — Dual-layer misty foliage patter, stereo eaves droplets, and Japanese *tsukubai* stone-basin Helmholtz water-cavity plinks.
  2. **Valley Stream** — Warm pebble-bed flow, dual high-$Q$ rock-eddy sweeps, and 3D Minnaert bubble chirps.
  3. **Pine Wind** — Coprime long-period valley wind drift and dual-formant Aeolian pine-needle sighing.
  4. **Temple Night Crickets** — Multi-depth stridulation envelopes paired with shimmering *Suzumushi* (`~4.3 kHz`) bell-insect harmonics.
  5. **Zen Hearth Fire** — Warm *irori* glowing charcoal convection bed with stereo aged-pinewood resin micro-crackles.
- **4 One-Tap Soundscape Scenes & Warmth Blend**: *Temple Night Rain*, *Pine & Brook Breeze*, *Autumn Night Crickets*, and *Warm Hearth & Rain*, paired with a master **Ambience Warmth LPF** (`9,800 Hz` open air to `~2,058 Hz` warm veil) and a `-2.4 dB` `250 Hz` clarity EQ dip.

### 5. 30-Step Undo/Redo, Crash-Safe Autosave, AI Composer & Lossless WAV
- **Edit History & Crash Recovery**:
  - **30-Step Undo & Redo** (`↶ Undo` / `↷ Redo` buttons + `Ctrl/Cmd + Z` and `Ctrl/Cmd + Y` / `Ctrl/Cmd + Shift + Z`) across timeline events, bowl tuning, ensemble changes, and 2D spatial moves.
  - **Debounced Autosave (`480 ms`) + Instant Page-Exit Flush** (`visibilitychange`, `pagehide`, `beforeunload`), automatically restoring uncommitted score/stage drafts on next launch with a live `✓ Last saved HH:MM:SS` indicator.
  - **Periodic & Manual Snapshots**: Auto-captures timestamped snapshots every `40 s` during active editing (up to 14 retained) plus one-click manual `+ Snapshot` creation and restoration.
- **6 Built-in Therapeutic Scores & Zero-Key `✦ AI Compose`**:
  - Built-in scores: *Perfect Fifths · Grounding Breath*, *7-Chakra Crystal Ascension Journey*, *Himalayan Deep Sleep Sub-Bass Bath*, *Mountain Temple Dawn · Mindful Clarity*, *Mountain Rain · Stress Relief Sanctuary*, and *Valley Stream · Flowing Serenity*.
  - Generate acoustic-aware prompts for ChatGPT / Gemini / Claude and paste back JSON replies with field-level schema and syntax diagnostics.
- **Mastered Lossless Stereo `.wav` Export (`44.1kHz/16-bit` TPDF Dither & `48kHz/24-bit`)**:
  - 15-second JIT windowed offline rendering with `-1.0 dBFS` anti-clip peak protection, full sympathetic resonance, per-bowl timbre/depth acoustics, and 5-channel Foley ambience.

### 6. Zen Visual Design System, 4 Curated Themes, Wake Lock & Bilingual UI
- **4 Low-Contrast Zen Themes** (persisted in `localStorage`):
  - **Obsidian Bronze** (Default) — Deep obsidian ink & bronze gold for night meditation.
  - **Warm Sandstone** — Warm sand & rice-paper cream for bright daytime sessions and reading scripts.
  - **Forest Zen** — Deep forest moss & celadon sage tones for natural grounding.
  - **Moonlight** — Quiet midnight slate blue & moonlight silver for pre-sleep relaxation.
- **Screen Wake Lock (`Keep Awake`) & `Zen Dim` Focus Mode**: Prevents mobile screens from sleeping during playback or timers, and dims surrounding chrome on demand.
- **Instant Bilingual UI (`EN | 中文`)**: Auto-detects browser locale with zero-reload switching between English and Traditional Chinese.

### 7. Progressive Web App (PWA) — Installable & Offline-Ready
- **Install on Desktop, Android & iOS (`https://charlie2k.github.io/singing-bowl-sanctuary/`)**: Full Web App Manifest ([`manifest.webmanifest`](./manifest.webmanifest)) with `192×192`, `512×512`, `512×512` maskable, and `180×180` Apple Touch icons, standalone display window, iOS `black-translucent` safe-area support, dynamic `<meta name="theme-color">` synced to all 4 Zen themes, and contextual in-app **Install App** triggers (`beforeinstallprompt` + iOS guide).
- **Zero-Network Offline Service Worker ([`sw.js`](./sw.js))**: Precaches all core app shell assets (`sbs-shell-v1.0.0`), uses network-first with 4 s timeout fallback for HTML navigation, cache-first revalidation for icons/manifest, and supports offline app shortcuts (`?ws=listen`, `?ws=play`, `?ws=compose`). Opening [`index.html`](./index.html) directly via `file://` skips Service Worker registration cleanly for zero-dependency single-file portability.

---

## Keyboard Shortcuts

| Key / Shortcut | Context | Action |
| :--- | :--- | :--- |
| `1` – `9`, `0`, `-`, `=` | Play / Compose | Strike stage bowls `#1` – `#12` (also selects bowl in Single Bowl mode) |
| `Shift` + (`1` – `=`) | Play / Compose | Toggle continuous rim singing (auto-drone) on bowls `#1` – `#12` |
| `Space` | Global | Play / Pause current timeline score |
| `Ctrl / Cmd` + `Z` | Global | Undo last score or stage edit (up to 30 steps) |
| `Ctrl / Cmd` + `Y` or `Ctrl / Cmd` + `Shift` + `Z` | Global | Redo previously undone edit |
| `Esc` | Global | Close open popover/modal → exit Immersive Mode → gently palm-damp all bowls |

---

## Repository Structure

```text
singing-bowl-sanctuary/
├── index.html              # Complete standalone web application (zero external libraries)
├── manifest.webmanifest    # PWA manifest, shortcuts & icon metadata for GitHub Pages
├── sw.js                   # Offline Service Worker (precaching & network-first HTML fallback)
├── icons/                  # Bespoke Zen bronze bowl & felt mallet PWA icons (SVG & PNG)
│   ├── icon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon-180.png
├── README.md               # Project overview & user guide (English, primary)
├── README.zh-TW.md         # Project overview & user guide (Traditional Chinese / 繁體中文)
├── LICENSE                 # MIT License
└── docs/
    ├── SPEC.md             # System & acoustic specification (English, primary)
    └── SPEC.zh-TW.md       # System & acoustic specification (Traditional Chinese / 繁體中文)
```

---

## Copyright & Zero-Asset Guarantee

All source code, UI graphics (Canvas 2D / SVG / PWA icons), procedural modal synthesis algorithms, convolution impulse responses, Foley nature soundscapes, and built-in meditation scores in this repository are **100% original procedural works** with **zero external audio recordings, fonts, images, CDNs, or third-party libraries**. Released under the [MIT License](./LICENSE).
