# Optimized Ollama for AMD Instinct MI50 (gfx906)

Update: v0.40.21 (Date: 06.12.2026) — first release that can run **Qwen4** (`qwen4:35b-a3b`): Ollama pins llama.cpp **b12973** and refuses the pull below engine 0.40.21. Hybrid build — the Go binary and the 14 `libggml-cpu-*.so` variants come from the official `ollama/ollama:0.40.21`, while `libggml-hip.so` (85 MB, gfx906 only, `v_dot4=56`) is our own HIP build of the pinned llama.cpp tree (`llama.cpp-b12973-compat`; sonames `libggml-base.so.1`, `libllama.so.1.1.0`). The hybrid exists because `ggml-cpu/amx/mmq.cpp` for sapphirerapids took over 80 minutes on a single core at `-O3` and blocked the CPU stage. Verified: `/api/version` = 0.40.21, GPU `gfx906` 32 GB, `lfm3-omni:2b` 166 tok/s, and `qwen4:35b-a3b` passes the version gate. Measured on one MI50 (Q4_K_M, 22.3 GB fully offloaded, KV `q8_0`, ctx 262144): **PP 859 tok/s, TG 33–46 tok/s**; the same GGUF on llama.cpp v1.1.1 gives PP 930 / TG 45.3, and 62 tok/s with `draft-mtp`.
Update: v0.40.14 (Date: 05.11.2026) - same llama.cpp pin (`b11963`) as v0.40.13, so the gfx906 engine is identical; Go-side fixes only (OpenAI `/v1/responses` content, sampler defaults, cloud web-search decode, ChatGPT retries, Claude Code output limits). 13 CPU variants and the compat layer unchanged. Measured `lfm3-omni:2b` 161.3 tok/s.
Update: v0.40.13 (Date: 30.10.2026) — rebuilt on Ollama 0.40.13 (llama.cpp b11963, the v0.8.x line): CPU backend now ships 13 arch variants, so models load again on CPUs older than Haswell (`make_cpu_buft_list: no CPU backend found`, issue #6); first release with LiquidAI LFM3 (text / vision / audio / omni)
Update: v0.40.2 (Date: 11.10.2026) — Ollama 0.40.2 (llama.cpp b11351)
Update: v0.35.1 (Date: 04.10.2026) — rebuilt on Ollama 0.35.1 (llama.cpp b11232); two tags now (clean / omni)
Update: v0.32.14 (Date: 26.08.2026) — MTP / speculative decoding works, new benchmarks
Update: v0.30.0-rc17 (Date: 17.05.2026) (add -e OLLAMA_LLM_LIBRARY=rocm)
Update: v0.24.0 (Date: 17.05.2026)
Update: v0.23.0 (Date: 05.05.2026)

This repository contains a high-performance Docker image for **Ollama (v0.40.21)**, specifically optimized for the **AMD Instinct MI50 (32GB HBM2)**.

The build utilizes **ROCm 7.2** to fix critical issues found in standard deployments, such as text corruption ("garbage output") in recurrent models like **Qwen 3.5**.

## 🏷️ Which tag should I use?

- **`v0.40.21`** (and `latest`) — use this by default. Engine v0.40.21 (llama.cpp b12973): first tag that runs `qwen4:35b-a3b`, and the one to use for Qwen4.
- **`v0.35.1-omni`** — an old 0.35.1 build that existed because the compatibility layer (`llama/compat`) had to be linked separately. Since **v0.40.2** the shim is part of the default build, so newer tags have no `-omni` suffix: `v0.40.2` and `v0.40.13` both include it. It is what lets you load published ollama-format GGUFs whose architecture is not registered in mainline llama.cpp (e.g. `nemotron_h_omni`; single blob: text + vision + audio). Without it you get `error loading model: unknown model architecture: '<arch>'`.

Since **v0.40.13** the CPU backend is built as 13 `libggml-cpu-<arch>.so` variants (`x64`, `sse42`, `sandybridge`, `ivybridge`, `piledriver`, `haswell`, `skylakex`, `cannonlake`, `cascadelake`, `icelake`, `cooperlake`, `zen4`, `alderlake`), and the loader picks the best one for the host CPU. Earlier tags up to **v0.40.2** shipped a single library compiled for x86-64-v3, which ggml refuses to register on anything older than Haswell — that is the `make_cpu_buft_list: no CPU backend found` failure reported in issue #6.

## 🌟 Key Improvements

- **Text Stability**: Fixed the recurrent layer (SSM) bugs that caused corrupted output.
- **Memory Management**: Optimized to keep models entirely within the 32GB HBM2 VRAM, avoiding slow system RAM spillover.
- **Advanced Features**: Flash Attention enabled and KV Cache set to `q8_0` for best speed/precision balance.
- **Multi-Token Prediction (MTP)**: Gemma 4 models run with speculative decoding out of the box (see below).

## 🚀 Performance (MI50 32GB)

Numbers below were measured on the **v0.32.14 engine** (clean GPU, nothing else occupying VRAM, KV cache `q8_0`, flash attention on, all layers fully offloaded). The v0.40.13 engine uses the same `draft-mtp` speculative path; re-measure if you need exact v0.40.13 figures.

| model | long generation | short answers |
|---|---|---|
| Qwen 3.5 35B (Q6_K) | ~52 tok/s | ~541 tok/s prompt eval |
| gemma4:26b without MTP (Q4_0) | ~53 tok/s | — |
| gemma4:26b official (Q4_K_M, auto MTP) | ~65-68 tok/s | ~95 tok/s |
| bvassie/gemma4:26b-a4b-it-qat-mtp (QAT Q4_0) | ~78 tok/s | ~115 tok/s |
| lfm3-omni:2b (2B, Q4) | **159.7 tok/s** | — |
| qwen3.8:27b + draft-mtp | **25.2 tok/s** | — (0.35.1 had 24.5) |

With `sudo rocm-smi --setpoweroverdrive 160` (SCLK 1143 → 1606 MHz): add another +8-9%.

## 🔮 Multi-Token Prediction (MTP) — it just works

Gemma 4 models ship with an MTP draft head included in the official Ollama tags (a separate `image.draft` manifest layer). Ollama ≥0.32.x detects it automatically and launches llama-server with `--spec-type draft-mtp`. No Modelfile needed:

```
ollama pull gemma4:26b
ollama run gemma4:26b --verbose
```

Verify in container logs — you should see:

```
cmd="... --spec-type draft-mtp --spec-draft-n-max 3 ... --spec-draft-model ..."
spec common_specu: adding speculative implementation 'draft-mtp'
```

Measured speedup on gfx906: **+20-28%** (draft acceptance 0.48-0.91 depending on text difficulty).

To attach an MTP head manually to a model that doesn't have one in its manifest, use `DRAFT` (NOT `ADAPTER` — that registers a LoRA and crashes with `Gemma4Assistant requires ctx_other`) with local file paths in the Modelfile. Requires Ollama ≥0.32.x.

### ⚠️ Benchmarking pitfall

If anything else is using VRAM (e.g. a standalone llama.cpp server), Ollama silently offloads part of the layers to CPU — throughput drops ~3x and MTP looks broken. Always check `ollama ps` (PROCESSOR column must be 100%) before comparing numbers.

## ⚡ Pro tip: power limits

Stock VBIOS power cap is usually 225-250W (design TDP is 300W), but you can run the card well below it with no performance loss during LLM inference:

```
sudo rocm-smi --setpoweroverdrive 160    # SMI limit 160W (stock: depends on VBIOS)
```

Optionally, a permanent TDC limit via UPP (`TdcLimitGfx=150A` in pp_table). With these set, the card draws only ~113-155W during decoding while boosting SCLK from 1143 to 1606 MHz — free performance at low power and temperature (junction stays under ~85°C).

## 🛠️ Usage

To run the container with full hardware acceleration on your MI50:

(you can use `-e OLLAMA_KV_CACHE_TYPE=q4_0` for minimum VRAM usage or `q8_0` for higher precision cache):

```
docker rm -f ollama-mi50
docker run -d --name ollama-mi50 \
  --device=/dev/kfd \
  --device-cgroup-rule='c 226:* rmw' \
  --network ai-network \
  -v /dev/dri:/dev/dri \
  -v ollama_models:/models \
  -p 11434:11434 \
  -e OLLAMA_MODELS=/models \
  -e OLLAMA_LLM_LIBRARY=rocm \
  -e OLLAMA_NUM_PARALLEL=1 \
  -e OLLAMA_KV_CACHE_TYPE=q8_0 \
  -e OLLAMA_FLASH_ATTENTION=1 \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  -e LD_LIBRARY_PATH="/usr/lib/ollama/rocm" \
  xxdoman/ollama-mi50:latest
```

`latest` is the rolling tag — it always points at the newest build (currently v0.40.13).
Pin a specific version (`:v0.40.13`) if you want reproducible pulls.

---

My Portainer (Stack)

```
services:
  ollama-mi50:
    image: xxdoman/ollama-mi50:v0.40.13
    container_name: ollama-mi50
    restart: unless-stopped
    shm_size: 16g
    devices:
      - /dev/kfd:/dev/kfd
      - /dev/dri:/dev/dri
    device_cgroup_rules:
      - 'c 226:* rmw'
    ports:
      - "11430:11434"
    environment:
      - OLLAMA_MODELS=/models
      - OLLAMA_NUM_PARALLEL=1
      - OLLAMA_KV_CACHE_TYPE=q8_0
      - OLLAMA_FLASH_ATTENTION=1
      - OLLAMA_LLM_LIBRARY=rocm
      - HSA_OVERRIDE_GFX_VERSION=9.0.6
      - LD_LIBRARY_PATH=/usr/lib/ollama/rocm
    volumes:
      - /home/models/ollama/:/models
      - /home/ollama_data:/root
      - /home/ai_work:/workspace
    networks:
      - ai-net
networks:
  ai-net:
    external: true
```

### 📂 Model Storage Configuration

To ensure Ollama uses your existing models and doesn't download them inside the container, you must map your host directory correctly.

#### Method 1: Docker Compose (Recommended)

Edit the `volumes` section in your `docker-compose.yml` to match your local path:

```
services:
  ollama-mi50:
    ...
    volumes:
      - /home/models/ollama:/models # Path on your host : Path in container
    environment:
      - OLLAMA_MODELS=/models # Tells Ollama where to find the files
```

#### Method 2: Docker Run (Manual CLI)

If you are running the command manually, you must use the `-v` flag for the mapping and `-e` for the environment variable:

```
docker run -d --name ollama-mi50 \
  --device=/dev/kfd \
  --device-cgroup-rule='c 226:* rmw' \
  -v /dev/dri:/dev/dri \
  -v /home/models/ollama:/models \
  -e OLLAMA_MODELS=/models \
  -e HSA_OVERRIDE_GFX_VERSION=9.0.6 \
  ...
```

## 📥 Importing custom GGUF models

To use a custom `.gguf` model downloaded directly from HuggingFace, create a `Modelfile`:

1. Create a text file named `Modelfile`:

```
FROM /models/your-model-file.gguf
```

2. Import it into Ollama:

```
docker exec -it ollama-mi50 ollama create my-custom-model -f /models/Modelfile
```

### ⚠️ Important Note

- **Path Alignment**: The host path (e.g., `/home/models/ollama`) must exist and contain your models before starting the container.
- **Environment Sync**: You **must** set `-e OLLAMA_MODELS=/models` so the application knows to look in the mounted directory instead of the default location.

### Explain Importing .gguf models

Place models in the volume directory (e.g., `/home/models/ollama`) on the host (e.g `Qwen3.5-27B.Q4_K_M.gguf` - [link](https://huggingface.co/Jackrong/Qwen3.5-27B-Claude-4.6-Opus-Reasoning-Distilled-GGUF?show_file_info=Qwen3.5-27B.Q4_K_M.gguf)

Create new directory `modelfiles` and file `.Modelfile` (e.g `/home/models/ollama/modelfiles/Qwen35.Modelfile`)

Set contents with path to .gguf as in the container mounted path

```
FROM /models/Qwen3.5-27B.Q4_K_M.gguf
TEMPLATE """{{ .Prompt }}"""
PARAMETER temperature 0.7
```

Enter docker container and create ollama `qwen35` model from Modelfile

```
docker run -it <hash> /bin/bash
#check files exist
ls /models && ls /models/modelfiles
ollama create qwen35 -f /models/modelfiles/Qwen35.Modelfile
```

Now your .gguf model will appear as the `qwen35` in the list in connected OpenWebUI or other interface

### Qwen4 (`qwen4exp`) imports: tools need `RENDERER`/`PARSER`, not a `TEMPLATE`

Qwen4 is the one family in this image where a hand-written `TEMPLATE` does the wrong thing. Ollama 0.40.21 ships a Go-side Qwen4 encoder/parser, and the published model carries it explicitly (visible in `ollama show qwen4:35b-a3b`):

```
RENDERER qwen4
PARSER qwen4
```

That pair writes the encoder's mandatory leading system turn (`Reasoning effort is set to high.`), the `<tools>` registry and the `<tool_call><function=...><parameter=...>` markup, and parses the call back into `message.tool_calls`. Without it a hand-imported GGUF falls back to a Go `TEMPLATE` that knows nothing about tools; force that path (`OLLAMA_GO_TEMPLATE=1`) and tools requests fail with `does not support tools`.

```dockerfile
FROM /models/Qwen4-35B-A3B-UD-Q3_K_XL-0000*.gguf
# second FROM /models/mmproj-F16.gguf if the repo ships a projector (vision)

RENDERER qwen4
PARSER qwen4

PARAMETER temperature 1.0
PARAMETER top_k 20
PARAMETER top_p 0.95
PARAMETER min_p 0
PARAMETER presence_penalty 0
PARAMETER repeat_penalty 1
PARAMETER draft_num_predict 4   # MTP head (nextn tensors) -> --spec-type draft-mtp
PARAMETER num_ctx 32768
```

Verify with `curl -s localhost:11434/api/show -d '{"model":"<name>"}' | jq .capabilities` (must list `tools`) and `docker logs <container> 2>&1 | grep "template selection"` (must say `selected=renderer_parser renderer=qwen4 parser=qwen4`).

Measured on one MI50, `qwen4:35b-a3b` Q4_K_M, ctx 8192, KV `q8_0`, warm, v0.40.21 (issue #8): tool calls work on the renderer/parser path at **46.8-49.0 tok/s** (MTP on), and on the GGUF-chat_template fallback without MTP at 45.1 tok/s. `num_ctx 262144` does not fit next to a 35B-A3B in 32 GB, so Ollama splits to CPU; start at 32768. Keeping MoE experts in RAM is not free either — `LLAMA_ARG_N_CPU_MOE=41` (honoured, passed through to llama-server) drops decode to 21.2 tok/s and prefill from 278 to 34 tok/s. Any tag below v0.40.21 cannot load Qwen4 at all: `unknown pre-tokenizer type: 'qwen4'`.

### Critical Environment Variables:

- **`HSA_OVERRIDE_GFX_VERSION=9.0.6`**: Mandatory for MI50 (gfx906) to be recognized by the ROCm stack.
- **`OLLAMA_KV_CACHE_TYPE=q8_0`**: Reduces VRAM footprint for long contexts.
- **`OLLAMA_FLASH_ATTENTION=1`**: Enables optimized attention kernels for significant speedup.

## 🌍 Architecture Scope (read this before using on another card)

This image is built **for gfx906 (Vega 20: MI50 / MI60 / Radeon VII)**. The inference engine itself — `libggml-hip.so` — is compiled with `AMDGPU_TARGETS=gfx906` and contains **only gfx906 device code**. It is the engine (not rocBLAS) that performs the model math, so this image runs accelerated **only on gfx906**.

What `rocBLAS` adds: the bundled `rocBLAS`/Tensile library does ship pre-compiled kernels for a wider set of AMD targets (`gfx1030`, `gfx1100`, `gfx1101`, `gfx1102`, `gfx1150`, `gfx1151`, `gfx1200`, `gfx1201`, `gfx908`, `gfx90a`, `gfx942`, `gfx950`). Those kernels only help GEMM-heavy paths and only *if* the inference engine can load on that card — which, as built here, it cannot for non-gfx906 targets.

**Bottom line:**

- ✅ Tested and supported: **gfx906** (Instinct MI50, MI60, Radeon VII).
- ⚠️ Other gfx targets (RDNA 2/3/4, MI100/MI200/MI300): **not built and not tested.** Running there would require rebuilding `libggml-hip.so` with that target added (`-DAMDGPU_TARGETS="gfx906;<target>"`); the bundled rocBLAS kernels alone are not enough. Do not expect it to just work.
- **Pre-compiled for Vega 20:** Includes specialized `LLAMA_HIP` libraries targeting the `gfx906` instruction sets.
- **Optimized for 32GB HBM2:** Memory reporting and buffer management leverage the MI50's specific memory layout.

If you need this image on a non-gfx906 card and can test it, open an issue with your results — that is how the scope can grow.

### License

This project is licensed under the MIT License.
