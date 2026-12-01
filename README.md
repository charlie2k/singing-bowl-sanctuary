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
- **Multi-Bowl Sympathetic Resonance (`多缽交感共鳴`)**: Striking any bowl acoustically and structurally excites coupled neighbor bowls on stage (via Lorentzian modal proximity, `3:2`/`2:1`/`3:1`/`4:1` harmonic alignment, and shared floor-mat coupling) with a clickless `0.95–2.1s` stereo swell.
- **Acoustic Space & Physical Foley Nature Ambience**: Stereo-decorrelated convolution reverb (*Quiet Tea Room*, *Wooden Zen Hall*, *Stone Cave Temple*) with dual-band warm diffusion, plus procedural physical Foley stereo soundscapes — *Mountain Rain*, *Valley Stream*, and *Pine Wind*.

### 2. Dual-Mode UX: Pure Listening Mode (Default) & Full Studio · 主畫面雙模式設計
- **Pure Listening Mode (`純聆聽模式`, Default on Open)**: Designed for effortless mobile & bedside meditation — hides the interactive stage and authoring controls, presenting only **Score Library selection**, **playback & duration controls**, **standalone Meditation / Sleep Timer**, and a **view-only, non-striking Bowl Resonance Timeline** (touching/swiping scrolls smoothly without triggering accidental strikes; tapping the top time ruler seeks silently).
- **Full Studio Mode (`完整模式`)**: One tap unlocks the **1–12 bowl interactive Cymatics stage**, mallet/force controls, **Natural Fade (`自然收韻`) vs. Palm Damp (`手掌止音`)** silence modes, objective **A4 Tuning Reference** (`432 / 440 / 444 Hz` presets + custom `415–466 Hz` input), per-bowl **frequency, volume (20%–140%), and stereo pan**, live WAV recording, AI composer, and timeline/script editing.
- **Strike & Two-State Rim Singing (敲缽與雙態繞缽物理共鳴)**: Click/tap near the rim or center to strike, or circle along a bowl's rim for tactile stick-slip wand friction and bowl-specific resonance buildup — lifting the wand silences friction immediately (`~40 ms`) while the excited bowl rings out naturally along its true metallurgical $\tau_0$ decay alongside `(2,0)` & `(3,0)` Cymatics visualization.

### 3. 6 Therapeutic Presets, AI Acoustic Composer & Mastered 16/24-bit WAV · 六大音療情境、AI 聲學編譜與母帶無損匯出
- **6 Built-in Therapeutic Scenarios**: Includes *Perfect Fifths Grounding*, *7-Chakra Crystal Ascension*, *Himalayan Deep Sleep Sub-Bass*, *Mountain Temple Dawn*, *Mountain Rain · Stress Relief*, and *Valley Stream · Flowing Serenity* (with automatic Foley nature ambience & temple reverb pairing).
- **Viewport-Virtualized Sustain-Tail Timeline & Standalone Sleep Timer (`5–90 min`)**: Viewport-virtualized Canvas timeline supporting arbitrarily long meditation scores on high-DPI mobile screens without browser canvas size limits, with pinned bowl-track column, cycle duration (`s`), pace scaling (`0.75x / 1.0x / 1.25x`), and 3 timer finish modes (*Fade All to Silence*, *Closing Bell + Ring*, *Stop Bowls & Keep Ambience*).
- **Acoustic-Aware AI Score Composer (`✦ AI Compose`)**: Configure pacing density (*Sparse 8–15s / Balanced 4–9s / Flowing 2.5–5s*), frequency & mallet register (*Sub-Bass Grounding / Warm Mid Singing / Luminous Crystal & Rin*), and ambience rules — copy a tailored prompt into ChatGPT / Gemini / Claude and paste back the JSON reply.
- **Field-Level JSON Validation & Portable Formats**: Detailed localized (`EN / 中文`) schema diagnostics (pinpointing truncated braces, syntax line numbers, invalid shell/action/mallet types, or out-of-range `bowlIndex`), `.txt` healer script export, and `.bowlscore.json` backup/restore (preserving reverb & ambience).
- **JIT-Windowed Mastered Lossless Stereo `.wav` Export (`44.1kHz/16-bit` & `48kHz/24-bit`)**:
  - Select between **`44.1 kHz / 16-bit` (with TPDF triangular dither)** and **`48 kHz / 24-bit` studio hi-res PCM**, accelerated via 15-second JIT windowed offline scheduling & live progress readout.
  - Built-in **`-1.0 dBFS` transparent anti-clip peak ceiling protection**, dynamic bowl-decay tail sizing, full offline sympathetic multi-bowl resonance, and smooth raised-cosine fade-in/out.

### 4. Mobile Wake Lock, Smart Bilingual UI & Zen Aesthetics · 行動防休眠、雙語與禪意主題
- **Mobile Screen Wake Lock (`螢幕常亮 / Keep Awake`)**: Prevents phone and tablet screens from auto-sleeping and interrupting audio during meditation playback or countdown sessions.
- **Smart Bilingual UI (`EN | 中文`) & Themes**: Auto-detects Traditional Chinese or English from browser locale with instant one-tap switching, paired with **Obsidian Bronze (Dark) / Warm Sandstone (Light)** themes and **Zen Dim Mode**.

---

## Keyboard Shortcuts · 鍵盤快捷鍵

| Key / Shortcut | Action (EN) | 功能說明（中文） |
| :--- | :--- | :--- |
| `1` – `9`, `0`, `-`, `=` | Strike bowls `#1` – `#12` | 敲擊舞台第 `1` ～ `12` 號頌缽 |
| `Shift` + (`1` – `=`) | Toggle continuous rim singing (Drone) | 切換該顆頌缽「持續自動磨缽共鳴」 |
| `Space` | Play / Pause timeline score | 播放／暫停時間軸頌缽譜 |
| `Esc` | Gentle palm damp all bowls | 全場頌缽溫柔手掌止音 |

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
