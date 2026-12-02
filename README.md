# Singing Bowl Sanctuary · 靜心頌缽工作坊

A self-contained, single-file interactive **Singing Bowl Sanctuary & Visual Timeline Score Studio** built entirely with native HTML5, CSS3, Canvas 2D, and procedural **Web Audio API** modal physical synthesis — **zero external audio samples, zero CDNs, and zero third-party libraries**.

單一 HTML 檔案即可離線執行的**頌缽互動演奏台與視覺化時間軸編譜系統**。採用 100% 原生手寫 `Web Audio API` 彈性殼體模態物理建模與 `Canvas 2D` 駐波水紋渲染，**不引用任何外部音源檔、字型或第三方套件，零版權爭議、雙擊即開**。

---

## Quick Start · 快速使用

- **Live Demo (線上試彈網頁版)**: [**https://charlie2k.github.io/singing-bowl-sanctuary/**](https://charlie2k.github.io/singing-bowl-sanctuary/)
- **Run Offline (本機離線執行)**: Download [`index.html`](./index.html) and open it directly in any modern desktop or mobile browser (Chrome, Edge, Safari, Firefox).

---

## Features · 核心特色

### 1. Metallurgical Shell Physics & Sympathetic Multi-Bowl Resonance · 冶金殼體物理與多缽交感共鳴（免音源檔）
- **6 Singing Bowl & Temple Bell Metallurgy Models (六種器型與冶金材質模型)**:
  - **Jambati** (Hand-forged high-tin Panchaloha bronze deep bowl · 手工鍛造高錫青銅深腹缽)
  - **Thadobati** (Straight-wall forged bronze bowl · 直壁手工鍛銅缽)
  - **Manipuri** (Shallow flared forged bronze bowl · 淺口靈敏鍛銅缽)
  - **Ultabati** (Inward-rim heavy sub-bass bronze bowl · 反口厚腹低頻母缽)
  - **Fused Quartz Crystal** (High-purity $\text{SiO}_2$ ultra-high-$Q$ singing bowl · 純石英高 $Q$ 值水晶缽)
  - **Sahari Rin / Dobachi** (Cast & lathe-turned temple bell-bronze · 佐波理鑄造寺院鈴磬)
- **Authentic Shell Vibration & Mallet Mechanics**: Models **non-integer elastic shell modes `(2,0)`–`(6,0)` + meridional `(2,1)` warmth**, **Von Kármán curved-shell $2 f_0$ nonlinear harmonics**, **asymmetric hand-forged doublet beating (`58:42`–`72:28`)**, **radiation-scaled true $1/e$ $\tau$ / $T_{60}$ long sustain (`30–135s`)** with post-strike flexural energy-transfer bloom, **Hertzian nonlinear mallet contact** (*Wool Felt*, *Suede Leather*, *Hardwood*), and **Single-Shell Re-Strike Articulation** (36–52 ms compliant mallet absorption + coherent momentum conservation, eliminating multi-voice phase cancellation when re-striking a ringing bowl).
- **Multi-Bowl Sympathetic Resonance (`多缽交感共鳴`) & 2D Depth Acoustics**: Striking any bowl acoustically and structurally excites coupled neighbor bowls on stage (via Lorentzian modal proximity, `3:2`/`2:1`/`3:1`/`4:1` harmonic alignment, and shared floor-mat coupling) with a clickless `0.95–2.1s` stereo swell, while **2D Spatial Soundstage (`Pan × Depth`)** applies physical air-absorption LPF and direct-to-reverb depth balance per bowl.
- **5-Channel Organic Foley Nature Ambience Mixer (`五軌高擬真自然環境音混音器`)**: Stereo-decorrelated convolution reverb (*Quiet Tea Room*, *Wooden Zen Hall*, *Stone Cave Temple*) plus 5 procedural physical Foley soundscapes — *Mountain Rain* (with Japanese *tsukubai* stone-basin Helmholtz water drops), *Valley Stream* (pebble flow + Minnaert bubble chirps), *Pine Wind* (cross-valley drift + Aeolian pine sigh), *Mountain Night Insects* (multi-depth cricket stridulation + *Suzumushi* bell-insect), and *Zen Hearth Fire* (*irori* charcoal warmth + pinewood resin micro-crackles), with 4 one-tap soundscape scenes and master warmth LPF.

### 2. Unified 4-Workspace Sanctuary UX, Instrument Vault & A/B Lab · 四大專屬工作區、名缽收藏櫃與音色實驗室
- **4 Dedicated Workspaces (`聆聽 Listen` · `演奏 Play` · `編曲 Compose` · `音效設定 Sound Settings`)**:
  - **Listen (`聆聽`, Default on Open)**: Distraction-free meditation player with score selection, Play/Pause/Stop, draggable playback progress bar, master volume + live output meter, standalone Meditation / Sleep Timer (`5–90 min`), and live multi-bowl resonance orbs & breathing cues.
  - **Play (`演奏`)**: Visual-centerpiece 2.5D singing bowl stage with **3 Stage Display Modes** (*Single Bowl* `單缽模式` / *Multi-Bowl* `多缽模式` / *Fullscreen Immersive* `沉浸模式`), **Timbre Preview & A/B Comparison Lab (`🎧 音色預覽 A/B`)**, **2D Spatial Soundstage (`Pan × Depth`)** drag-and-drop & saved stage layouts, mallet material & force controls, and live lossless WAV recording.
  - **Compose (`編曲`)**: Visual sustain-tail timeline & single-line sticky-header healer script table, **30-Step Undo/Redo (`↶ 復原 / ↷ 重做`)**, **periodic version snapshots + crash-safe Autosave working draft recovery**, live score recording pads, `✦ AI Compose`, score library save (`✓` confirmation), and lossless `.wav` / `.json` export with live progress bar.
  - **Sound & Theme Settings (`音效與視覺主題設定`)**: 4 curated Zen visual themes, convolution reverb & 5-channel Foley ambience mixer, `A4` tuning reference (`432 / 440 / 444 Hz` + custom `415–466 Hz`), interactive **2D Spatial Soundstage Editor**, **Bowl Collection Vault (`頌缽收藏清單與自訂預設`)**, and per-bowl individual instrument tuning (custom name, color picker, alloy override, fundamental Hz, volume, pan, depth, sustain $\tau$ scale, doublet beat depth, harmonic brightness & inharmonicity).
- **Timbre Preview & A/B Comparison Lab (`頌缽音色預覽與 A/B 比較`)**: Audition shapes, alloys (*Panchaloha Bronze*, *Warm Copper*, *Sahari Bell-Bronze*, *Fused Quartz*), pitch/Hz, mallets, velocity, radial center-to-rim strike position (interactive 2.5D bowl target), and reverb with instant **Slot A / Slot B switching** and **`⇄ A → B` sequential comparison** before adding or applying to stage bowls.
- **Responsive Navigation & Progressive Disclosure**: Sticky **Left Navigation Rail** with mini now-playing pod on desktop (`>= 900px`) and ergonomic fixed **Bottom Navigation Bar (`聆聽｜演奏｜編曲｜設定`)** on mobile (`< 900px`), with secondary options tucked into collapsible panels.
- **2.5D Material Textures & Tactile Animations**: Distinct visual rendering for hand-hammered bronze dimples, warm copper, frosted silica quartz glow, and spun Sahari *Rin* on a crimson-gold silk cushion — featuring rebounding 2.5D mallet strike + impact halo animations, volume-coupled Cymatics water ripples, and an orbiting rim-rubbing wand that **stops in `0 ms`** the instant rubbing ends.

### 3. 6 Therapeutic Presets, AI Acoustic Composer & Mastered 16/24-bit WAV · 六大音療情境、AI 聲學編譜與母帶無損匯出
- **6 Built-in Therapeutic Scenarios**: Includes *Perfect Fifths Grounding*, *7-Chakra Crystal Ascension*, *Himalayan Deep Sleep Sub-Bass*, *Mountain Temple Dawn*, *Mountain Rain · Stress Relief*, and *Valley Stream · Flowing Serenity* (with automatic Foley nature ambience & temple reverb pairing).
- **Viewport-Virtualized Sustain-Tail Timeline & Standalone Sleep Timer (`5–90 min`)**: Viewport-virtualized Canvas timeline supporting arbitrarily long meditation scores on high-DPI mobile screens without browser canvas size limits, with pinned bowl-track column, cycle duration (`s`), pace scaling (`0.75x / 1.0x / 1.25x`), and 3 timer finish modes (*Fade All to Silence*, *Closing Bell + Ring*, *Stop Bowls & Keep Ambience*).
- **Acoustic-Aware AI Score Composer (`✦ AI Compose`)**: Configure pacing density (*Sparse 8–15s / Balanced 4–9s / Flowing 2.5–5s*), frequency & mallet register (*Sub-Bass Grounding / Warm Mid Singing / Luminous Crystal & Rin*), and ambience rules — copy a tailored prompt into ChatGPT / Gemini / Claude and paste back the JSON reply.
- **Field-Level JSON Validation & Portable Formats**: Detailed localized (`EN / 中文`) schema diagnostics (pinpointing truncated braces, syntax line numbers, invalid shell/action/mallet types, or out-of-range `bowlIndex`), `.txt` healer script export, and `.bowlscore.json` backup/restore (preserving per-bowl timbre, 2D spatial layout, reverb & 5-channel ambience).
- **JIT-Windowed Mastered Lossless Stereo `.wav` Export (`44.1kHz/16-bit` & `48kHz/24-bit`)**:
  - Select between **`44.1 kHz / 16-bit` (with TPDF triangular dither)** and **`48 kHz / 24-bit` studio hi-res PCM**, accelerated via 15-second JIT windowed offline scheduling & live progress bar feedback.
  - Built-in **`-1.0 dBFS` transparent anti-clip peak ceiling protection**, dynamic bowl-decay tail sizing, full offline sympathetic multi-bowl resonance, per-bowl timbre & 2D depth acoustics, and smooth raised-cosine fade-in/out.

### 4. Zen Visual Aesthetic, 4 Curated Themes, Mobile Wake Lock & Bilingual UI · 禪意視覺風格、四款主題與行動防休眠
- **Complete Zen Visual System (`禪意視覺設計系統`)**: Low-saturation mineral & botanical palette (deep ink black, bronze gold, warm sand, misty white, celadon sage green, desaturated slate blue), radial ambient halos, procedural SVG washi/mineral grain texture, translucent `backdrop-filter` glass cards, tactile cubic-bezier button micro-interactions, and high-legibility Traditional Chinese typography.
- **4 Curated Visual Themes (`四款內建視覺主題`, persisted in `localStorage`)**:
  - **Obsidian Bronze (`黑曜青銅`, Default)** — Obsidian ink & bronze gold, ideal for night meditation.
  - **Warm Sandstone (`暖沙宣紙`)** — Warm sand & cream rice-paper, ideal for daytime sessions & reading scripts.
  - **Forest Zen (`森之禪境`)** — Deep forest moss & natural sage tones for grounding relaxation.
  - **Moonlight (`月光靜夜`)** — Quiet night blue & moonlight silver-white, ideal for pre-sleep meditation.
- **Mobile Screen Wake Lock (`螢幕常亮 / Keep Awake`) & Zen Dim Mode (`微光專注`)**: Prevents phone/tablet screens from auto-sleeping during meditation playback and dims surrounding UI chrome on demand.
- **Smart Bilingual UI (`EN | 中文`)**: Auto-detects Traditional Chinese or English from browser locale with instant one-tap switching.

---

## Keyboard Shortcuts · 鍵盤快捷鍵

| Key / Shortcut | Action (EN) | 功能說明（中文） |
| :--- | :--- | :--- |
| `1` – `9`, `0`, `-`, `=` | Strike bowls `#1` – `#12` | 敲擊舞台第 `1` ～ `12` 號頌缽 |
| `Shift` + (`1` – `=`) | Toggle continuous rim singing (Drone) | 切換該顆頌缽「持續自動磨缽共鳴」 |
| `Space` | Play / Pause timeline score | 播放／暫停時間軸頌缽譜 |
| `Ctrl / Cmd` + `Z` | Undo last composition / stage edit (30 steps) | 復原上一個編曲或舞台編輯步驟（最多 30 步） |
| `Ctrl / Cmd` + `Y` (or `Shift+Z`) | Redo undone edit | 重做已復原的操作 |
| `Esc` | Exit Immersive Mode / Gentle palm damp all bowls | 退出沉浸模式／全場頌缽溫柔手掌止音 |

---

## Repository Contents · 專案目錄結構

```text
singing-bowl-sanctuary/
├── index.html      # Complete standalone web application (zero external dependencies)
├── README.md       # Bilingual project overview & usage guide
├── LICENSE         # MIT License
└── docs/
    └── SPEC.md     # Detailed acoustic modal model & product specification (繁體中文)
```

---

## Copyright & Zero-Asset Guarantee · 版權聲明

All source code, UI graphics (Canvas/SVG), procedural audio synthesis algorithms, impulse responses, nature soundscapes, and built-in meditation scores in this repository are **100% original procedural works** with **zero external audio recordings, fonts, images, or third-party libraries**. Released under the [MIT License](./LICENSE).
