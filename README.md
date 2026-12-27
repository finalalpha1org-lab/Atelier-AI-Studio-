# ⚡ Local AI Studio (No-API, On-Device LLM & Image Generation)

A zero-backend, privacy-first web application for running compressed **Large Language Models (LLMs)**, **Code Assistants**, and **Stable Diffusion Image Generation** 100% locally inside your browser—with no API keys, no subscriptions, and offline support.

🌐 **Live Site:** 
https://finalalpha1org-lab.github.io/Local-Ai-/

---

## ✨ Features

### 💬 Chat, Coding & Translation (GGUF + WebGPU)
- **Single-File `.gguf` Offline Workflow:** Download a compressed `.gguf` model once (`⬇ Save .gguf`) and load it directly from local storage (`📂 Open Local .gguf File`) anytime without re-downloading.
- **Direct In-Browser Caching:** Or click `☁️ Load Online` to stream and cache weights inside your browser.
- **3 Specialized Modes:**
  - `💬 Chat` — General conversation.
  - `💻 Web / Code Dev` — Generates formatted code blocks with copy support.
  - `🔄 Code Translator` — Translates code between programming languages.
- **Live Web Preview:** Built-in sandboxed `▶ Run Web Preview` modal to execute and preview generated HTML/SVG directly offline.
- **Offline App Shell (`sw.js`):** Caches the HTML UI and JS/WASM runtime so the interface opens even offline.

### 🎨 Local Image AI (Up to 8K Upscaled Export)
- **Compressed Stable Diffusion (`SDXS-512 DreamShaper`):** ~880 MB FP16 1-step diffusion model running locally via `onnxruntime-web` (WebGPU). Components (Text Encoder, UNet, Tiny VAE) load and release sequentially to reduce peak memory usage and are cached in browser `CacheStorage`.
- **DeepSeek `Janus-Pro 1B` (ONNX WebGPU):** Optional multimodal image generator (~2.2 GB).
- **High-Resolution Upscaler & Fullscreen Zoom Preview:**
  - Native `512×512` (SDXS) / `384×384` (Janus) output.
  - Client-side **3×3 Detail Sharpen + Progressive High-Quality Upscaler** supporting `1K (1024×1024)`, `2K (2048×2048)`, `4K (4096×4096 / 3840×2160)`, and `8K (7680×4320 / 7680×7680)` PNG exports.
  - Built-in **Fullscreen Zoom Modal** (`Fit`, `100%`, `200%`) to inspect upscaled details.

---

## 📦 Supported Models & Hardware Guide

| Tier | Models Included | Size | Recommended Device |
| :--- | :--- | :--- | :--- |
| **Mobile / iPhone Safe** | SmolLM2 `135M` / `360M`, Qwen 3 `0.6B`, Qwen 3.5 `0.8B`, Qwen 2.5 Coder `0.5B`, Qwen 2.5 `0.5B` | `110 MB – 491 MB` | iPhone Safari, Android, Low-RAM Devices |
| **High-RAM Mobile / Tablet** | Llama 3.2 `1B` (`IQ3_M` / `Q4_K_M`), Gemma 3 `1B`, Qwen 2.5 Coder `1.5B` | `660 MB – 1.12 GB` | High-RAM Android, Tablets, Thin Laptops |
| **PC / Mac Desktop (GGUF)** | Qwen 2.5 Coder `3B`, Llama 3.2 `3B`, Gemma 3 `4B` | `1.59 GB – 2.5 GB` | Desktop Browsers (8 GB+ RAM) |
| **PC High-VRAM 7B** | Qwen 2.5 `3B` / `7B` & Qwen 2.5 Coder `7B` (WebGPU MLC + Compressed `.gguf` Downloads) | `2.4 GB – 5.0 GB` | PC/Mac Chrome/Edge with Dedicated/Unified GPU (8–16 GB+ RAM) |
| **Image AI** | SDXS-512 DreamShaper (`~880 MB`), Janus-Pro 1B (`~2.2 GB`) | `880 MB – 2.2 GB` | WebGPU-enabled PC/Mac (or High-RAM devices) |

---

## 🚀 Setup & Deployment

This project requires **HTTPS** (such as GitHub Pages, Cloudflare Pages, or Netlify) because browsers restrict ES Modules, WebGPU, and Service Workers on `file://` URLs.

### Files
```text
├── index.html   # Complete single-page Local AI Studio UI & inference logic
├── sw.js        # Service Worker for offline shell & runtime caching
└── README.md    # Project documentation
```

### Deploy on GitHub Pages
1. Upload `index.html`, `sw.js`, and `README.md` to the root of your public repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**.
4. Open your published `https://` URL in **Safari (iOS)** or **Chrome/Edge (Desktop)**.
5. *(Optional for iPhone)* Tap **Share → Add to Home Screen** in Safari to install it like a native app.

---

## ⚠️ Known Browser & Hardware Limits

- **iOS Safari Memory Cap:** Apple WebKit enforces a strict ~1.5–2.0 GB memory ceiling per browser tab. On iPhone, use `135M–600M` models with **CPU Safe Engine** and **Context: 1024**, close background tabs, and turn off Low Power Mode during downloads.
- **Desktop 7B Models:** Due to 32-bit WebAssembly memory limits (~2–4 GB) in browsers, use the **WebGPU** options for live 7B inference inside PC browsers, or use **⬇ Save .gguf** to download the single compressed `.gguf` file for native desktop runners (`llama.cpp`, LM Studio, Ollama).
- **8K Canvas Export:** Native diffusion runs at `512×512` (or `384×384`) and upscales cleanly to 4K/8K. Very large `8K` (`7680×4320` / `7680×7680`) exports require desktop-class memory; mobile browsers may limit canvases above 4K.

---

## 🛠️ Powered By

- [`@wllama/wllama`](https://github.com/ngxson/wllama) (`llama.cpp` WebAssembly & WebGPU)
- [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm) (WebGPU LLM Inference)
- [`onnxruntime-web`](https://onnxruntime.ai/) & [`@huggingface/transformers`](https://huggingface.co/docs/transformers.js)
- Quantized open-weight models by **HuggingFaceTB**, **Qwen**, **Meta**, **Google**, **DeepSeek**, **bartowski**, **Unsloth**, and **skillsafeai**.
