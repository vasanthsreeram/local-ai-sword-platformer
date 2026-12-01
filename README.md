# 1 Prompt · 3 Models — 3D Sword Platformer Showdown

Built live for Vas Sreeram's **Tuesday AI Sharing Session (1 Dec 2026)**: *"Run AI on your own laptop"*.

We gave **one identical single prompt** (see [`PROMPT.txt`](PROMPT.txt)) with zero follow-ups to three models:

| Model | Where it ran | Agent / Runtime | Wall Time | Output Speed | Size | Play |
|---|---|---|---:|---:|---:|---|
| **Inkling 2 Mini** (26B looped MoE, ~5B active) | **Local MacBook Air M5 (32 GB, fanless)** | Pi agent + [`nanoattention`](https://github.com/justrach/nanoattention) v0.3.4 + DFlash 2 + LoopCD | 520.0 s decode (8.7 min) | 31.5 tok/s sustained (53.1 burst · 83% DFlash 2) | 32.1 KB (858 lines) | [`inkling/index.html`](inkling/index.html) |
| **GPT-6.1 Terra** | Cloud API | Codex CLI | 148.6 s | 45.7 tok/s eff. | 18.3 KB | [`terra/index.html`](terra/index.html) |
| **GPT-6.1 Sol** | Cloud API | Codex CLI | 193.5 s | 39.1 tok/s eff. | 19.4 KB | [`sol/index.html`](sol/index.html) |

## Play Online

Open the comparison launcher on GitHub Pages:
**https://vasanthsreeram.github.io/local-ai-sword-platformer/**

Or run locally:
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## MacBook Air M5 (32 GB) Local Speed Reference

Measured on the same fanless MacBook Air M5 (32 GB, AC power):
- **LM Studio (`Q4_K_M`, stock llama.cpp):** `22.8 tok/s`
- **`nanoattention` v0.3.4 (14 GB all-NVFP4, no draft):** `31.2 tok/s`
- **`inkling-apple-silicon` Metal patch (`tie64 + int8`):** `32.0 tok/s` (`462 tok/s` prefill)
- **`nanoattention` v0.3.4 + DFlash 2 + LoopCD (`batch=512`, original 19.5 GB NVFP4/MXFP8):** **`53.1 tok/s`** (`6.56 tok/step`)

Credits: [Thinking Machines Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini), [Inco AI DFlash 2 drafter](https://huggingface.co/incoai/Inkling-2-Mini-DFlash2), and [Rach Pradhan's `nanoattention`](https://github.com/justrach/nanoattention).
