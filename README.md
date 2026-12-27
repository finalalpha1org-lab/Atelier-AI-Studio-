# ⚜ Atelier AI Studio v8.0 — Modern Vintage Local AI

A zero-backend, privacy-first web application (**Modern Vintage UI**) for running compressed **Large Language Models (LLMs)**, **Code Assistants**, **1,224+ Dynamic AI Skills**, **Voice Dictation**, **Universal File Readers**, and **Stable Diffusion Image Generation (up to 8K upscaled)** 100% locally in your browser—with **no API keys** and **persistent offline caching**.

🌐 **Live Site:** https://finalalpha1org-lab.github.io/Local-Ai-/

---

## ✨ Key Capabilities (v8.0)

- **Modern Vintage UI:** Warm archival espresso, parchment ivory, and burnished brass aesthetic with compact, high-density typography.
- **Single-File `.gguf` & WebGPU Dual Engine:** Download compressed `.gguf` models once (`⬇ Save .gguf`) and load them anytime offline (`📂 Open Local .gguf Model`), or stream directly via `☁️ Load Online`.
- **1,224+ Skill Registry + Auto-Skill Router + Custom Builder:** Automatically matches and injects specialized skills (UI/UX, Web/Software Dev, Bug Hunter, Music Composer, Q&A, Document/Media Analysis) + custom `localStorage` skill creation & JSON import/export.
- **Persistent `📦 Offline Models` Manager (`.atelierpack`):** Pre-cache **Whisper Tiny**, **SmolVLM-256M Vision AI**, and **Tesseract OCR** permanently inside IndexedDB, or export/restore single `.atelierpack` backup files directly to/from Phone Storage.
- **Dual Voice Input:**
  - `🎙️ Voice`: Pure Web Speech API (`EN` / `SI`) with explicit microphone capture permission request (no silent fallback).
  - `🎙️ Whisper`: Dedicated 100% offline Direct-PCM microphone recorder with a live volume meter, fixed-width timer, and local `whisper-tiny` transcription.
- **Universal Client-Side File Reader (`📎 Attach File`):** Reads Code/Text, PDF (with OCR fallback for scanned PDFs), Word (`.docx`), Excel (`.xlsx`/`.xls`/`.ods`), Images (OCR + Color Palette + **auto-SmolVLM Vision** when cached), Audio/Songs (Duration, BPM, Loudness, Pitch + **auto-Whisper** when cached), Videos (Keyframes + Audio track), and Binary headers.
- **Universal Anti-Repetition Loop Guard:** Protects all models (135M to 7B) using native repetition/frequency/presence penalties plus a real-time streaming loop detector that stops and trims repetitive loops cleanly.
- **Interactive Sandbox Previews:** Built-in `▶ Run Web Preview` (`<iframe sandbox="allow-scripts">`) for HTML/SVG outputs and `♪ Play Synth Preview` (Web Audio API polyphonic chord & note synthesizer) for ` ```music ` blocks.

---

## 📦 Complete Model Catalog (All Supported Models)

### 1. Mobile / iPhone Safe LLMs (`.gguf` via `wllama`)
| Model | Quantization | Size | Best Use Case | Source |
| :--- | :--- | :--- | :--- | :--- |
| **SmolLM2 135M Instruct** | `Q4_K_M` | `110 MB` | Ultra-tiny quick test | `bartowski/SmolLM2-135M-Instruct-GGUF` |
| **SmolLM2 360M Instruct** | `IQ4_XS` | `~210 MB` | Compact iPhone chat | `bartowski/SmolLM2-360M-Instruct-GGUF` |
| **SmolLM2 360M Instruct** | `Q4_0` | `230 MB` | **Default** safest iPhone model | `bartowski/SmolLM2-360M-Instruct-GGUF` |
| **Qwen 3 0.6B** | `Q4_K_M` | `397 MB` | Tiny reasoning & chat | `unsloth/Qwen3-0.6B-GGUF` |
| **Qwen 3.5 0.8B** | `Q3_K_S` | `~410 MB` | Extra-compressed compact LLM | `unsloth/Qwen3.5-0.8B-GGUF` |
| **Qwen 2.5 Coder 0.5B** | `Q3_K_M` | `~420 MB` | Mobile code & web snippets | `Qwen/Qwen2.5-Coder-0.5B-Instruct-GGUF` |
| **Qwen 2.5 0.5B Instruct** | `Q4_K_M` | `491 MB` | General mobile chat | `Qwen/Qwen2.5-0.5B-Instruct-GGUF` |

### 2. High-RAM Phone / Android / Tablet LLMs (`.gguf` via `wllama`)
| Model | Quantization | Size | Best Use Case | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Llama 3.2 1B Instruct** | `IQ3_M` | `660 MB` | 3-bit compressed assistant | `bartowski/Llama-3.2-1B-Instruct-GGUF` |
| **Llama 3.2 1B Instruct** | `Q4_K_M` | `808 MB` | Balanced 1B chat | `bartowski/Llama-3.2-1B-Instruct-GGUF` |
| **Gemma 3 1B IT** | `Q4_K_M` | `806 MB` | Google compact instruct | `unsloth/gemma-3-1b-it-GGUF` |
| **Qwen 2.5 Coder 1.5B** | `Q4_K_M` | `1.12 GB` | Strong mobile/tablet coding | `Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF` |

### 3. PC / Mac Desktop LLMs — 3B to 4B (`.gguf` via `wllama`)
| Model | Quantization | Size | Best Use Case | Source |
| :--- | :--- | :--- | :--- | :--- |
| **Qwen 2.5 Coder 3B** | `Q3_K_M` | `1.59 GB` | Desktop coding (lighter RAM) | `Qwen/Qwen2.5-Coder-3B-Instruct-GGUF` |
| **Qwen 2.5 Coder 3B** | `Q4_K_M` | `1.93 GB` | Desktop coding & translation | `Qwen/Qwen2.5-Coder-3B-Instruct-GGUF` |
| **Llama 3.2 3B Instruct** | `IQ3_M` | `1.60 GB` | Compressed desktop chat | `bartowski/Llama-3.2-3B-Instruct-GGUF` |
| **Llama 3.2 3B Instruct** | `Q4_K_M` | `2.02 GB` | Balanced desktop assistant | `bartowski/Llama-3.2-3B-Instruct-GGUF` |
| **Gemma 3 4B IT** | `Q4_K_M` | `~2.5 GB` | High-quality 4B desktop | `unsloth/gemma-3-4b-it-GGUF` |

### 4. PC / Mac High-VRAM 3B–7B Models (WebGPU In-Browser + `.gguf` Downloads)
| Model | Browser Engine (`WebLLM`) | Standalone `.gguf` Download | VRAM / File Size |
| :--- | :--- | :--- | :--- |
| **Qwen 2.5 3B Instruct** | `Qwen2.5-3B-Instruct-q4f16_1-MLC` | `qwen2.5-3b-instruct-q4_k_m.gguf` | `~2.4 GB` |
| **Qwen 2.5 7B Instruct** | `Qwen2.5-7B-Instruct-q4f16_1-MLC` | `Qwen2.5-7B-Instruct-Q4_K_M.gguf` | `~5.0 GB` (GGUF `4.68 GB`) |
| **Qwen 2.5 Coder 7B** | `Qwen2.5-Coder-7B-Instruct-q4f16_1-MLC` | `qwen2.5-coder-7b-instruct-q4_k_m.gguf` | `~5.0 GB` (GGUF `4.68 GB`) |
| **Qwen 2.5 7B (Compressed)** | — *(Save for Desktop Apps)* | `Qwen2.5-7B-Instruct-IQ3_M.gguf` | `3.57 GB` |
| **Qwen 2.5 Coder 7B (Compressed)** | — *(Save for Desktop Apps)* | `qwen2.5-coder-7b-instruct-q3_k_m.gguf` | `3.81 GB` |

### 5. Local Image Generation Models (`🎨 Image AI` Tab)
| Model | Engine | Size | Native Output &amp; Export Pipeline |
| :--- | :--- | :--- | :--- |
| **SDXS-512 DreamShaper** | `onnxruntime-web@1.24.3` (WebGPU) + `Xenova/clip-vit-large-patch14` | `~880 MB` (`246 MB` Text Encoder + `632 MB` UNet + `2.5 MB` TAESD VAE) | 1-step `512×512` generation (sequential load/release to save RAM) → **3×3 Sharpen + Progressive Upscale** up to `4K` &amp; `8K` (`7680×4320` / `7680×7680`) PNG + Fullscreen Zoom Preview |
| **DeepSeek Janus-Pro 1B** | `@huggingface/transformers@3` (WebGPU) | `~2.2 GB` (`onnx-community/Janus-Pro-1B-ONNX`) | `384×384` multimodal image generation → Upscaled up to `4K` / `8K` PNG |

### 6. Persistent Offline Helper Models (`📦 Offline Models` Tab)
| Model | Purpose | Size | Storage &amp; Export |
| :--- | :--- | :--- | :--- |
| **Whisper Tiny** (`onnx-community/whisper-tiny`) | Offline mic speech-to-text &amp; audio/video track transcription | `~45–65 MB` | IndexedDB (`env.customCache`) + `whisper-tiny-offline.atelierpack` |
| **SmolVLM-256M-Instruct** (`HuggingFaceTB/SmolVLM-256M-Instruct`, `q4`) | Offline image, UI screenshot &amp; video keyframe vision analysis | `~350 MB` | IndexedDB (`env.customCache`) + `smolvlm-256m-offline.atelierpack` (auto-runs on image upload once cached) |
| **Tesseract.js OCR (`eng`)** (`tesseract.js@5.1.1`) | Offline text extraction from images &amp; scanned PDFs | `~15 MB` | Tesseract IndexedDB + Service Worker runtime cache |

---

## 📋 Skill System Verification Report (1,224+ Skills)

This report documents the architectural verification of how the **1,224+ Skill System** (`24` Deep Flagship Skills + `20` Domains × `60` Specialized Roles = `1,200` Matrix Skills + Custom User Skills) operates inside `index.html` (v8.0).

### 1. Skill Pipeline & Mechanism Verification
| Component | Implementation Verified in `index.html` | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Catalog Generation (`buildSkillCatalog`)** | Combines `customSkills` + `24` `FLAGSHIP_SKILLS` + `20 × 60 = 1,200` domain/role matrix entries (`1,224+` total). | ✅ Verified in Code | Dynamically updates `Skills (1224+)` badge and category filter dropdown. |
| **Search &amp; Virtual Window (`renderSkillGrid`)** | Filters across `name`, `cat`, and `kw[]`; renders top `48` matches per query to keep mobile DOM fast. | ✅ Verified in Code | Prevents mobile UI lag when browsing 1,200+ entries. |
| **Auto-Skill Router (`resolveActiveSkills`)** | Tokenizes prompt + attached file metadata (`name`, `kind`) and scores keyword matches against all `1,224+` skills, giving priority weighting to deep flagship skills. | ✅ Verified in Code | Combines up to 2 active skills (pinned + auto-routed) and injects their `prompt` into `messages[0]` (`role: "system"`). |
| **Active Skill Provenance Badge (`createAIMsg`)** | Displays the exact active skill name(s) (`📜 <Skill Name>`) at the top of each assistant response bubble. | ✅ Verified in Code | Confirms which skill(s) governed every reply. |
| **Custom Skill Persistence &amp; Backup** | Saves user-created skills to `localStorage` (`atelier_custom_skills_v7`) and supports `.json` Export &amp; Import. | ✅ Verified in Code | Survives reloads; portable across devices. |
| **Interactive Tool Hooks (`renderMarkdown` + `attachCodeButtons`)** | Automatically binds `▶ Run Web Preview` to ` ```html ` / ` ```svg ` blocks and `♪ Play Synth Preview` (Web Audio polyphonic synth) to ` ```music ` / ` ```notes ` blocks. | ✅ Verified in Code | Web UI, Game, and Music Composer skills produce runnable/playable outputs offline. |
| **Multimodal Skill Context Injection (`sendMessage`)** | Budgets extracted text from PDF, DOCX, XLSX, OCR, SmolVLM Vision, Audio BPM/Pitch, Whisper transcripts, and Video keyframes to fit `Ctx: 1024/2048/4096`. | ✅ Verified in Code | Prevents context-window overflow on small mobile LLMs. |
| **Anti-Repetition Protection (`detectLoopReason` + Penalties)** | Applies `penalty_repeat`, `frequency_penalty`, `presence_penalty` + real-time tail loop truncation across all skills and models. | ✅ Verified in Code | Eliminates infinite repetition loops common in `135M–1B` models. |

### 2. Flagship Skill Categories Verified
- **UI/UX &amp; Web Development:** `UI/UX Product Architect`, `Modern Vintage UI Designer`, `Web Developer + Live Preview`, `HTML5 Game & Canvas Builder` *(outputs runnable ` ```html ` sandbox previews)*.
- **Software Engineering &amp; Bug Hunting:** `Mobile App Engineer (iOS/Android)`, `Software Systems Architect`, `Bug Hunter & Root-Cause Detective`, `Cybersecurity & Code Auditor`, `API & Network Debugger`, `Polyglot Code Translator`, `Database & SQL Architect`, `Python Automation & Data Pro`, `Regex & Terminal Command Crafter`.
- **Music &amp; Composers:** `Music Composer (Playable Synth)`, `Classical & Film Score Composer`, `Lo-Fi & Synthwave Producer`, `Audio & Song Signal Analyst` *(outputs playable ` ```music ` chord/note progressions + critiques uploaded audio BPM/Pitch/Transcript)*.
- **Media, Documents &amp; Assistants:** `Video & Film Analyst`, `Image & Screenshot Inspector`, `Document, PDF & Spreadsheet Analyst`, `Technical README & Spec Writer`, `Prompt & Local AI Optimizer`, `Socratic Q&A & Precision Tutor`, `Executive AI Assistant`.

### 3. Practical Scope &amp; Honest Caveats
- **Model Capacity Governs Skill Depth:** While all `1,224+` skills correctly route and inject structured system instructions at runtime, **output reasoning quality depends directly on the loaded model**:
  - `135M – 0.8B` (Mobile Safe): Best for concise Q&A, short summaries, simple HTML/CSS widgets, and short chord progressions.
  - `1.5B – 3B` (Tablet / Desktop): Reliable multi-step bug hunting, document analysis, Python scripts, and code translation.
  - `7B WebGPU` (PC/Mac): Best adherence to complex architectural, security audit, and polyglot translation skills.
- **Verification Scope:** Skill routing, system-prompt injection, `localStorage` persistence, preview hooks, and anti-loop guards are verified structurally across the codebase; individual prompt accuracy across all 1,224 combinations has not been exhaustively benchmarked as an automated suite and remains subject to quantized local LLM limitations.

---

## 🚀 Setup &amp; Deployment (GitHub Pages)

```text
├── index.html   # Complete Atelier AI v8.0 frontend & inference engine
├── sw.js        # Service Worker for offline UI shell & JS/WASM runtime caching
└── README.md    # Documentation & verification report
```

1. Upload `index.html`, `sw.js`, and `README.md` to the root of your public GitHub repository.
2. Enable **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / (root)`).
3. Open your `https://` site in **Safari (iOS)** or **Chrome/Edge (Desktop)**.
4. *(For Offline Use)* Visit **📦 Offline Models** once to download Whisper, SmolVLM Vision, and OCR (and optionally export `.atelierpack` backups), and save a `.gguf` file via **⬇ Save .gguf**.

---

## ⚠️ Browser &amp; Hardware Limits

- **iOS Browser Memory Ceiling:** Apple WebKit limits each browser tab (`WebContent`) to ~1.5–2.0 GB RAM. On iPhone, use `135M–600M` `.gguf` models with **CPU Safe** and **Ctx: 1024**.
- **Web Speech on iOS 3rd-Party Browsers:** Apple restricts `SpeechRecognition` inside Chrome/Edge on iOS (`service-not-allowed`). Use **Apple Safari** (with Dictation enabled in iOS Settings) for `🎙️ Voice`, or use **`🎙️ Whisper`** for 100% offline recording in any browser.
- **Desktop 7B &amp; 8K Exports:** Running `7B` WebGPU models and exporting `8K` (`7680×4320` / `7680×7680`) PNG canvases requires a Desktop PC/Mac with 8–16 GB+ RAM.

---

## 🛠️ Powered By

- [`@wllama/wllama`](https://github.com/ngxson/wllama) (`llama.cpp` WASM/WebGPU) &amp; [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm)
- [`onnxruntime-web`](https://onnxruntime.ai/) &amp; [`@huggingface/transformers`](https://huggingface.co/docs/transformers.js)
- [`pdfjs-dist`](https://mozilla.github.io/pdf.js/), [`mammoth.js`](https://github.com/mwilliamson/mammoth.js), [`SheetJS (xlsx)`](https://sheetjs.com/), and [`tesseract.js`](https://github.com/naptha/tesseract.js)
- Open-weight models by **HuggingFaceTB**, **Qwen**, **Meta**, **Google**, **DeepSeek**, **OpenAI (Whisper)**, **bartowski**, **Unsloth**, and **skillsafeai**.
