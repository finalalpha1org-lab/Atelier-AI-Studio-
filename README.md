# ⚜ Atelier AI Studio v8.0 — Modern Vintage Local AI

A zero-backend, privacy-first web application (**Modern Vintage UI**) for running compressed **Large Language Models (LLMs)**, **Sparse MoE Models**, **1,224+ Dynamic AI Skills**, **Voice Dictation**, **Universal File Readers**, **Stable Diffusion Image Generation (up to 8K upscaled)**, and a **Local PC Video Generation Bridge (`Wan 2.2` T2V/I2V)**—with **no API keys** and **persistent offline caching**.

🌐 **Live Site:** https://finalalpha1org-lab.github.io/Local-Ai-/

---

## ✨ Key Capabilities (v8.0)

- **Modern Vintage UI:** Warm archival espresso, parchment ivory, and burnished brass aesthetic with compact, high-density typography across 5 tabs (`💬 Chat`, `📜 Skills`, `📦 Offline`, `🎨 Image`, `🎬 Video`).
- **Dual Local LLM Engine (`wllama` `.gguf` + `WebLLM` WebGPU):** Download compressed `.gguf` models once (`⬇ Save .gguf`) and load them anytime offline (`📂 Open Local .gguf Model`), or stream directly via `☁️ Load Online`.
- **1,224+ Skills (All Visible + Auto-Skill Router + Custom Builder):** Browse **all 1,224+ skills** smoothly in `All Categories` (progressive rendering with category counts), pin up to 2 manual skills, let **Auto-Skill Router** pick dynamically, or create/export/import custom skills (`.json`).
- **Persistent Offline Cache & Single-File Backups (`📦 Offline`):**
  - IndexedDB v2 storage with a zero-RAM `meta` index store (avoids loading large model blobs into RAM when checking cache size).
  - Export/restore single offline packs: **`.atelierpack`** (`Whisper`, `SmolVLM-256M`, `Janus-Pro 1B`) and **`.sdpack`** (`SDXS-512 DreamShaper` Stable Diffusion).
- **18+ Self-Confirmed Age Gate (`🔒 18+ Uncensored`):** Dynamically unlocks optional open-source **Uncensored / Abliterated** GGUF models after Date-of-Birth confirmation. *(Client-side self-declaration only; users are responsible for outputs of unfiltered local models.)*
- **Dual Voice Input:**
  - `🎙️ Voice`: Continuous English (`en-US`) Web Speech API dictation with automatic restart across pauses until stopped (no silent fallback).
  - `🎙️ Whisper`: Low-RAM offline **`whisper-tiny.en` (`q8`, `wasm`, `~41 MB`)** with Direct PCM capture, parallel `MediaRecorder` backup, live timer, and volume meter.
- **Universal File Reader (`📎 Attach File`):** Code/Text, PDF (`PDF.js` + scanned OCR fallback), Word (`.docx` via `Mammoth.js`), Excel (`.xlsx/.xls/.ods` via `SheetJS`), Images (OCR + Color Palette + **auto-SmolVLM Vision** when cached), Audio/Songs (Duration, BPM, dB Loudness, Pitch + **auto-Whisper** when cached), Videos (4 Keyframes + Audio extraction `≤ 60 MB`), and Binary headers.
- **Universal Anti-Repetition Loop Guard:** Applies `penalty_repeat` / `repetition_penalty`, `frequency_penalty`, and `presence_penalty` plus real-time streaming tail loop detection across all models.
- **Live Sandbox Previews:** Built-in `▶ Preview` (`<iframe sandbox="allow-scripts">`) for HTML/SVG outputs and `♪ Play` (Web Audio API polyphonic synthesizer) for ` ```music ` blocks.

---

## 📦 Complete Model Catalog

### 1. Mobile / iPhone Safe LLMs (`.gguf` via `wllama`)
| Model | Quant | Size | Best Use Case | Repo |
| :--- | :--- | :--- | :--- | :--- |
| **SmolLM2 135M Instruct** | `Q4_K_M` | `110 MB` | Ultra-tiny test | `bartowski/SmolLM2-135M-Instruct-GGUF` |
| **SmolLM2 360M Instruct** | `IQ4_XS` | `~210 MB` | Compact mobile chat | `bartowski/SmolLM2-360M-Instruct-GGUF` |
| **SmolLM2 360M Instruct** | `Q4_0` | `230 MB` | **Default** safest iPhone model | `bartowski/SmolLM2-360M-Instruct-GGUF` |
| **Qwen 3 0.6B** | `Q4_K_M` | `397 MB` | Tiny reasoning | `unsloth/Qwen3-0.6B-GGUF` |
| **Qwen 3.5 0.8B** | `Q3_K_S` | `~410 MB` | Extra-compressed compact LLM | `unsloth/Qwen3.5-0.8B-GGUF` |
| **Qwen 2.5 Coder 0.5B** | `Q3_K_M` | `~420 MB` | Mobile code &amp; web snippets | `Qwen/Qwen2.5-Coder-0.5B-Instruct-GGUF` |
| **Qwen 2.5 0.5B Instruct** | `Q4_K_M` | `491 MB` | General mobile chat | `Qwen/Qwen2.5-0.5B-Instruct-GGUF` |

### 2. High-RAM Phone / Tablet LLMs (`.gguf` via `wllama`)
| Model | Quant | Size | Best Use Case | Repo |
| :--- | :--- | :--- | :--- | :--- |
| **Llama 3.2 1B Instruct** | `IQ3_M` | `660 MB` | 3-bit compressed assistant | `bartowski/Llama-3.2-1B-Instruct-GGUF` |
| **Llama 3.2 1B Instruct** | `Q4_K_M` | `808 MB` | Balanced 1B chat | `bartowski/Llama-3.2-1B-Instruct-GGUF` |
| **Gemma 3 1B IT** | `Q4_K_M` | `806 MB` | Google compact instruct | `unsloth/gemma-3-1b-it-GGUF` |
| **Qwen 2.5 Coder 1.5B** | `Q4_K_M` | `1.12 GB` | Strong mobile/tablet coding | `Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF` |
| **Qwen 3 1.7B** | `Q4_K_M` | `1.28 GB` | Compact reasoning &amp; chat | `unsloth/Qwen3-1.7B-GGUF` |
| **Qwen 3.5 2B** | `Q4_K_M` | `~1.3 GB` | Latest compact 2B | `unsloth/Qwen3.5-2B-GGUF` |

### 3. PC / Mac Desktop Compressed &amp; Sparse MoE (`.gguf` via `wllama`)
| Model | Quant | Size | Notes | Repo |
| :--- | :--- | :--- | :--- | :--- |
| **Qwen 2.5 Coder 3B** | `Q3_K_M` / `Q4_K_M` | `1.59 GB` / `1.93 GB` | Desktop coding &amp; translation | `Qwen/Qwen2.5-Coder-3B-Instruct-GGUF` |
| **Llama 3.2 3B Instruct** | `IQ3_M` / `Q4_K_M` | `1.60 GB` / `2.02 GB` | Balanced desktop chat | `bartowski/Llama-3.2-3B-Instruct-GGUF` |
| **SmolLM3 3B** | `Q4_K_M` | `1.92 GB` | Compact reasoning model | `ggml-org/SmolLM3-3B-GGUF` |
| **OLMoE 1B-7B (MoE)** | `IQ2_XXS` | `~2.1 GB` | **6.9B total / 1.3B active** per token | `bartowski/OLMoE-1B-7B-0125-Instruct-GGUF` |
| **Phi-4 Mini 3.8B** | `Q4_K_M` | `2.49 GB` | Strong logic &amp; coding | `bartowski/microsoft_Phi-4-mini-instruct-GGUF` |
| **Qwen 3 4B** | `Q4_K_M` | `2.50 GB` | Strong desktop reasoning | `unsloth/Qwen3-4B-GGUF` |
| **Gemma 3 4B IT** | `Q4_K_M` | `~2.5 GB` | Google 4B instruct | `unsloth/gemma-3-4b-it-GGUF` |
| **Qwen 3.5 4B** | `Q4_K_M` | `2.74 GB` | Latest 4B desktop | `unsloth/Qwen3.5-4B-GGUF` |

### 4. PC Browser WebGPU Heavyweights (`WebLLM` `3B – 9B`)
| Model | MLC WebGPU ID | Approx. VRAM | Companion `.gguf` |
| :--- | :--- | :--- | :--- |
| **Qwen 2.5 3B** | `Qwen2.5-3B-Instruct-q4f16_1-MLC` | `~2.4 GB` | `qwen2.5-3b-instruct-q4_k_m.gguf` |
| **Qwen 3 4B** | `Qwen3-4B-q4f16_1-MLC` | `~2.8 GB` | `Qwen3-4B-Q4_K_M.gguf` |
| **Mistral 7B v0.3** | `Mistral-7B-Instruct-v0.3-q4f16_1-MLC` | `~4.5 GB` | — |
| **Qwen 2.5 7B** | `Qwen2.5-7B-Instruct-q4f16_1-MLC` | `~5.0 GB` | `Qwen2.5-7B-Instruct-Q4_K_M.gguf` |
| **Qwen 2.5 Coder 7B** | `Qwen2.5-Coder-7B-Instruct-q4f16_1-MLC` | `~5.0 GB` | `qwen2.5-coder-7b-instruct-q4_k_m.gguf` |
| **Llama 3.1 8B** | `Llama-3.1-8B-Instruct-q4f16_1-MLC` | `~5.0 GB` | — |
| **DeepSeek-R1 Qwen 7B** | `DeepSeek-R1-Distill-Qwen-7B-q4f16_1-MLC` | `~5.1 GB` | — *(Thinking/Reasoning)* |
| **DeepSeek-R1 Llama 8B** | `DeepSeek-R1-Distill-Llama-8B-q4f16_1-MLC` | `~5.5 GB` | — *(Thinking/Reasoning)* |
| **Qwen 3 8B** | `Qwen3-8B-q4f16_1-MLC` | `~5.5 GB` | — |
| **Gemma 2 9B IT** | `gemma-2-9b-it-q4f16_1-MLC` | `~6.0 GB` | — |

### 5. Giant PC Workstation `.gguf` Downloads *(Native Apps: Ollama / LM Studio / `llama.cpp`)*
| Model | Quant | Size | Active Params / Notes |
| :--- | :--- | :--- | :--- |
| **Qwen 2.5 7B** | `IQ3_M` | `3.57 GB` | Compact 7B |
| **Qwen 2.5 Coder 7B** | `Q3_K_M` | `3.81 GB` | Compact 7B coding |
| **OLMoE 1B-7B (MoE)** | `Q4_K_M` | `4.20 GB` | **6.9B total / 1.3B active** |
| **Qwen 1.5 MoE A2.7B** | `Q2_K` | `5.51 GB` | **14.3B total / 2.7B active** |
| **Gemma 3 12B IT** | `Q4_K_M` | `7.30 GB` | Google 12B |
| **Qwen 2.5 Coder 14B** | `Q4_K_M` | `8.99 GB` | Pro software engineering |
| **Qwen 3 14B** | `Q4_K_M` | `9.00 GB` | Desktop reasoning &amp; chat |
| **Qwen 3 30B-A3B (MoE)** | `Q4_K_M` | `18.6 GB` | **30B total / 3B active** speed |
| **Qwen 3 32B** | `Q4_K_M` | `19.8 GB` | Workstation dense 32B |
| **Qwen 2.5 Coder 32B** | `Q4_K_M` | `19.9 GB` | Workstation coding 32B |

### 6. Optional Uncensored / Abliterated Models *(Locked Behind 18+ DOB Gate)*
| Model | Quant | Size | Repo |
| :--- | :--- | :--- | :--- |
| **Qwen 3 0.6B Abliterated** | `Q4_K_M` | Mobile | `bartowski/mlabonne_Qwen3-0.6B-abliterated-GGUF` |
| **Dolphin 3.0 Llama 3.2 1B** | `Q2_K_L` | `644 MB` | `bartowski/Dolphin3.0-Llama3.2-1B-GGUF` |
| **Qwen 3 1.7B Abliterated** | `Q4_K_M` | Tablet/PC | `bartowski/mlabonne_Qwen3-1.7B-abliterated-GGUF` |
| **Dolphin 3.0 Llama 3.2 3B** | `Q4_K_M` | `2.02 GB` | `bartowski/Dolphin3.0-Llama3.2-3B-GGUF` |

### 7. Image Generation, Real Video Hub &amp; Offline Helper Models
| Model | Tab / Role | Size | Storage &amp; Format |
| :--- | :--- | :--- | :--- |
| **SDXS-512 DreamShaper** | `🎨 Image` — 1-step FP16 Stable Diffusion (`onnxruntime-web` WebGPU) | `~880 MB` | `CacheStorage` + `.sdpack` export/restore + direct `.onnx` links + **up to 8K upscaled PNG** |
| **DeepSeek Janus-Pro 1B** | `🎨 Image` — Multimodal WebGPU image generator | `~2.2 GB` | IndexedDB v2 + `.atelierpack` export/restore + **up to 8K upscaled PNG** |
| **Wan 2.2 TI2V-5B** | `🎬 Video` — **Real T2V + I2V** (PC `stable-diffusion.cpp` / ComfyUI) | `2.55 GB` (`Q3_K_M`) / `3.87 GB` (`Q5_1`) *(+ VAE)* | Direct `.gguf` download + local PC `sd-server` bridge |
| **Whisper Tiny EN** | `📦 Offline` — Low-RAM `q8` WASM STT | `~41 MB` | IndexedDB v2 + `whisper-tiny-offline.atelierpack` |
| **SmolVLM-256M-Instruct** | `📦 Offline` — Vision AI (`q4`) for images/frames | `~350 MB` | IndexedDB v2 + `smolvlm-256m-offline.atelierpack` |
| **Tesseract.js OCR (`eng`)** | `📦 Offline` — Image &amp; scanned PDF text extraction | `~15 MB` | Tesseract IndexedDB + Service Worker cache |

---

## 📋 Skill System Verification Report (1,224+ Skills)

This report documents how the **1,224+ Skill System** (`24` Deep Flagship Skills + `20` Domains × `60` Specialized Roles = `1,200` Matrix Skills + Custom User Skills) operates in `index.html` (v8.0).

| Component | Verified Implementation | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Catalog Generation (`buildSkillCatalog`)** | Combines `customSkills` + `24` `FLAGSHIP_SKILLS` + `20 × 60 = 1,200` matrix entries (`1,224+` total). | ✅ Verified in Code | Dynamically updates `Skills (1224+)` badge and dropdown category counts. |
| **Full-Catalog Display (`renderSkillGrid`)** | Displays **all 1,224+ matching skills** using progressive `requestAnimationFrame` batching (`120` instant + `200`/frame) and event delegation. | ✅ Verified in Code | Smooth mobile scrolling without losing scroll position when pinning. |
| **Auto-Skill Router (`resolveActiveSkills`)** | Tokenizes prompt + attached file metadata (`name`, `kind`) and scores keywords across all `1,224+` skills. | ✅ Verified in Code | Injects up to 2 active skills (pinned + auto-routed) into `messages[0]`. |
| **Provenance Badge (`createAIMsg`)** | Renders `📜 <Skill Name>` at the top of each assistant reply. | ✅ Verified in Code | Transparently shows which skill(s) governed every response. |
| **Custom Skills &amp; JSON Backup** | Saves custom skills in `localStorage` (`atelier_custom_skills_v7`) with Export/Import `.json`. | ✅ Verified in Code | Survives reloads; portable across devices. |
| **Interactive Previews (`renderMarkdown`)** | Binds `▶ Preview` to ` ```html ` / ` ```svg ` blocks and `♪ Play` (Web Audio synth) to ` ```music ` / ` ```notes ` blocks. | ✅ Verified in Code | Web UI, Game, and Music Composer skills produce runnable/playable outputs offline. |
| **Context-Budgeted Multimodal Injection** | Caps extracted text from PDF, DOCX, XLSX, OCR, SmolVLM, Audio BPM/Pitch, Whisper, and Video keyframes to fit `Ctx: 1024/2048/4096`. | ✅ Verified in Code | Prevents context-window overflows on compact LLMs. |
| **Anti-Repetition Guard (`detectLoopReason`)** | Native sampling penalties + real-time tail truncation across both `wllama` and `WebLLM`. | ✅ Verified in Code | Stops looping outputs common in small quantized models. |

**Practical Caveat:** While routing, prompt injection, persistence, and preview hooks are structurally verified across the codebase, individual reasoning quality depends on the loaded model size (`135M–0.8B` for short Q&amp;A/snippets; `1.5B–3B` for balanced coding/analysis; `7B–9B WebGPU` / `14B–32B PC` for deep engineering and complex workflows). Individual accuracy across all 1,224 combinations has not been exhaustively benchmarked as an automated suite.

---

## 🚀 Setup &amp; Deployment (GitHub Pages)

```text
├── index.html   # Complete Atelier AI v8.0 application
├── sw.js        # Service Worker for offline UI shell & runtime caching
└── README.md    # Documentation, full model catalog & verification report
```

1. Upload `index.html`, `sw.js`, and `README.md` to the root of your public `Local-Ai-` repository.
2. Enable **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / (root)`).
3. Open **https://finalalpha1org-lab.github.io/Local-Ai-/** in **Safari (iOS)** or **Chrome/Edge (Desktop)**.
4. For best mobile stability, visit **📦 Offline** first to cache **Whisper EN (`q8 ~41 MB`)**, **OCR**, and optionally **SmolVLM Vision AI** before loading a chat LLM.

---

## ⚠️ Important Limitations &amp; Disclaimers

- **AI Accuracy:** Local AI models can make mistakes or produce inaccurate results. Always verify important information and generated code.
- **iOS Memory Ceiling &amp; Dictation:** iOS browser tabs enforce ~1.5–2.0 GB RAM limits—use `135M–600M` models with **CPU Safe** and **Ctx: 1024** on iPhone. Apple blocks Web Speech inside 3rd-party iOS browsers (use **Apple Safari** for `🎙️ Voice`, or **`🎙️ Whisper`** for offline local transcription).
- **Browser vs. Native PC Workloads:** Realistic **Text-to-Video / Image-to-Video (`Wan 2.2 TI2V-5B`)**, **Giant LLMs (`12B–32B` / `30B-A3B MoE`)**, and **8K PNG canvas exports** require PC/Mac hardware (8–32 GB+ VRAM/RAM) and native runners such as `stable-diffusion.cpp` (`sd-server`), `ComfyUI`, `Ollama`, or `LM Studio`.
- **18+ Gate &amp; Uncensored Models:** The Date-of-Birth confirmation is a client-side self-declaration UI prompt only. Unfiltered local models contain no built-in safety moderation; users are solely responsible for ensuring lawful and responsible use.

---

## 🛠️ Powered By

- [`@wllama/wllama`](https://github.com/ngxson/wllama) (`llama.cpp` WASM/WebGPU), [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm), &amp; [`stable-diffusion.cpp`](https://github.com/leejet/stable-diffusion.cpp)
- [`onnxruntime-web`](https://onnxruntime.ai/) &amp; [`@huggingface/transformers`](https://huggingface.co/docs/transformers.js)
- [`pdfjs-dist`](https://mozilla.github.io/pdf.js/), [`mammoth.js`](https://github.com/mwilliamson/mammoth.js), [`SheetJS`](https://sheetjs.com/), &amp; [`tesseract.js`](https://github.com/naptha/tesseract.js)
- Open-weight models by **HuggingFaceTB**, **Qwen**, **Meta**, **Google**, **DeepSeek**, **Mistral**, **Microsoft (Phi)**, **AllenAI (OLMoE)**, **OpenAI (Whisper)**, **Wan**, **Eric Hartford (Dolphin)**, **mlabonne**, **bartowski**, **Unsloth**, **QuantStack**, and **skillsafeai**.
