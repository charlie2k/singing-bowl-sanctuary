# Singing Bowl Sanctuary · 靜心頌缽工作坊

A self-contained, single-file interactive **Singing Bowl Sanctuary & Visual Timeline Score Studio** built entirely with native HTML5, CSS3, Canvas 2D, and procedural **Web Audio API** modal physical synthesis — **zero external audio samples, zero CDNs, and zero third-party libraries**.

單一 HTML 檔案即可離線執行的**頌缽互動演奏台與視覺化時間軸編譜系統**。採用 100% 原生手寫 `Web Audio API` 彈性殼體模態物理建模與 `Canvas 2D` 駐波水紋渲染，**不引用任何外部音源檔、字型或第三方套件，零版權爭議、雙擊即開**。

---

## Quick Start · 快速使用

- **Live Demo (線上試彈網頁版)**: [**https://charlie2k.github.io/singing-bowl-sanctuary/**](https://charlie2k.github.io/singing-bowl-sanctuary/)
- **Run Offline (本機離線執行)**: Download [`index.html`](./index.html) and open it directly in any modern desktop or mobile browser (Chrome, Edge, Safari, Firefox).

---

## Features · 核心特色

### 1. Procedural Modal Physical Synthesis · 純物理建模聲學合成（免音源檔）
- **6 Singing Bowl & Temple Bell Models (六種傳統與現代器型)**:
  - **Jambati** (Deep-belly Himalayan bronze bowl · 大圓肚深腹手工銅缽)
  - **Thadobati** (Straight-wall bronze bowl · 直壁平底銅缽)
  - **Manipuri** (Shallow flared bowl · 淺口外張靈敏銅缽)
  - **Ultabati** (Inward-rim sub-bass bowl · 反口深邃低頻母缽)
  - **Frosted Quartz Crystal** (High-Q pure crystal singing bowl · 純白磨砂水晶缽)
  - **Rin / Dobachi** (Japanese temple bell · 日本寺院鈴磬)
- Each model simulates **non-integer elastic shell overtone ratios `(2,0)`–`(6,0)`**, **paired mode-splitting natural acoustic beating**, **velocity-nonlinear timbre & subtle hand-forged / per-strike organic micro-variation**, **pitch bloom**, and **3 mallet materials** (*Wool Felt*, *Leather*, *Hardwood*).
- **Acoustic Space & Physical Foley Nature Ambience**: Built-in algorithmic stereo convolution reverb (*Quiet Tea Room*, *Wooden Zen Hall*, *Stone Cave Temple*) plus procedural physical Foley stereo soundscapes — *Mountain Rain* (shower mist, wet-leaf patter & eaves drips), *Valley Stream* (5 stationary 3D stone-riffle zones with splash-excited sweeping water cavities), and *Pine Wind* (sample-rate-invariant Kolmogorov valley gusts & Aeolian pine-needle sigh).

### 2. Interactive Stage & Cymatics Visualization · 互動缽陣與駐波水紋
- **Flexible 1–12 Bowl Ensembles**: Switch between *Solo Earth Om (136.1 Hz)*, *Harmony Triad (3)*, *Pentatonic Zen (5)*, *7 Chakras Bronze / Crystal (7)*, *Planetary Cosmos (9)*, and *12-Note Chromatic Master (12)*, with `A = 432 Hz` or `A = 440 Hz` reference tuning and per-bowl **frequency, volume (20%–140%), and stereo pan** customization.
- **Strike & Two-State Rim Singing (敲缽與雙態繞缽物理共鳴)**: Click/tap near the rim or center to strike, or circle along a bowl's rim for tactile stick-slip wand friction and bowl-specific resonance buildup — lifting the wand silences friction immediately (`~40 ms`) while the excited bowl rings out naturally for 13–26 seconds alongside `(2,0)` & `(3,0)` Cymatics visualization.

### 3. Auto-Following Visual Timeline Score & Lossless WAV Export · 時間軸編譜與無損音檔匯出
- **Visual Sustain-Tail Timeline**: Compose by clicking/dragging on the timeline or recording live stage play (`Record Score`). Playback features **smooth timeline auto-follow** with a pinned bowl-track header column, loop mode, tempo scaling, and a gentle fade-out meditation countdown timer.
- **Zero-Key AI Prompt Score Composer (`✦ AI Compose`)**: Describe any meditation mood, copy a tailored schema-aware prompt for ChatGPT / Gemini / Claude (with AI-selected or current stage bowls), and paste the JSON reply back to load and play immediately — no API key required.
- **Dual Views & Portable Formats**: Toggle between the *Visual Sustain Timeline* and a *Sound Healer Script Table* (`.txt` export), save custom scores to `localStorage`, or back up/share `.bowlscore.json` files.
- **Lossless Stereo `.wav` Recording**:
  - **Fast Offline Score Render**: Render an entire arranged score (including reverb tail and ambience) into a `44.1 kHz / 16-bit` stereo `.wav` file in seconds via `OfflineAudioContext`.
  - **Live Stage Recording**: Record spontaneous hand-played sessions directly to a lossless `.wav` file.

### 4. Instant Bilingual UI & Zen Aesthetics · 英／中雙語與禪意主題
- Instant **`EN | 中文`** language switching (default English) and compact icon-based **Obsidian Bronze (Dark) / Warm Sandstone (Light)** theme switching in the top-right header, plus **Zen Dim Mode** for undisturbed meditation.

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
