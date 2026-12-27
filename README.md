<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | CUDAXceed Unified Hub &amp; Native C++20/CUDA Inference Engines" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20v1.0.1-FC5401?style=flat-square" alt="CUDAXceed v1.0.1 Unified Hub" /></a>
  <a href="https://wjsghk7664.github.io/CUDAXceed/"><img src="https://img.shields.io/badge/Setup%20Hub-Interactive%20Guide-10B981?style=flat-square" alt="Interactive Setup Hub" /></a>
  <a href="https://karwin7664-xceed-simulator.static.hf.space"><img src="https://img.shields.io/badge/XceedSimulator-v2.1.0%20(61%20GPUs)-8B5CF6?style=flat-square" alt="XceedSimulator v2.1.0" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664%20(140%2B)-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <a href="https://x.com/CudaXceed"><img src="https://img.shields.io/badge/X-@CudaXceed-0F172A?style=flat-square&amp;logo=x&amp;logoColor=white" alt="X @CudaXceed" /></a>
  <a href="https://github.com/sponsors/wjsghk7664"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-DB2777?style=flat-square&amp;logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors" /></a>
</p>

<br />

Independent systems engineer (`wjsghk7664`) building the **Xceed** ecosystem — anchored by **[CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)** as the canonical all-architecture **C++20 / CUDA** upstream hub.

Natively specialized across all **5 NVIDIA architectures** — **Volta (`sm_70`)**, **Turing (`sm_75`)**, **Ampere (`sm_80`/`sm_86`)**, **Ada Lovelace (`sm_89`)**, and **Blackwell (`sm_100a`/`sm_120a`/`sm_121a`)** plus **Pascal (`sm_61`)** portable compatibility — with hardware-matched Tensor-Core quantization codecs (`VTQ 1.0`, `TuringQ TQ4`, `FITQ 1.0/128`, `NVFP4/MXFP4/MXFP8`) and silicon-level GPU tooling.

---

### Unified Upstream Hub — [CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)

> **Start here for the unified all-architecture engine (`vx` suite).**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** unifies **5 native NVIDIA architectures (`sm_70..sm_121a`) + Pascal (`sm_61`)** across **Frontier MoE/Hybrid and Universal Dense/VLM** models in one MIT-licensed C++20/CUDA Single Source of Truth.

| Dimension | Highlights |
| :--- | :--- |
| **Canonical `vx` Suite** | Single all-in-one 7-arch portable Linux CUDA 12.9 tarball (`< 500 MiB`, multicall `vx` + symlinks for `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`) &amp; Windows 4-pack zips; OpenAI / Anthropic / Responses / Ollama serving &amp; atomic Router Mode hot-swap. |
| **MoE / Hybrid Scope** | `Hy4.1-flash (220B)`, `NemoChonk-Flash-422B` &amp; `Nano-95B`, `DeepSeek-V4.1-Flash`, `Qwen4-35B`, `Qwen3.8-Flash-Next 125.7B`, `Gemma 4 26B-A4B`. |
| **Universal Dense / VLM** | `Muse-Glimmer-1.5-30B`, `Gemma 2/3/4 12B/31B`, `Llama 3/3.3 70B`, `Qwen 2.5/3 32B`, `Phi-3/4`, `EXAONE`, `Mistral`, `Command-R`. |
| **2-Tier &amp; Mixed-GPU** | All 5 native arch packs (`volta`+`turing`+`ampere`+`ada`+`blackwell`+`portable`) dispatch per GPU (`RankRoute`) — supports heterogeneous mixed-GPU rigs (`RTX 5090 + 3090`, `A100 + V100`) without downgrading faster cards. |
| **10-Fork SSOT Ecosystem** | Deterministically exports **10 specialized repos** (`5 MoE + 5 Dense`) via `CX_ARCH_PACKS × CX_MODEL_SCOPE` with zero-conflict upstream merge-back. |

- **Interactive Setup Hub**: [wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/) · **Physics Simulator (`v2.1.0`, 61 GPUs, 4-Lang UI)**: [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · **Community**: [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

---

### Specialized Architecture Engines (`v1.0.1` · 10 Forks + Video Diffusion)

Prefer a lean, single-generation binary or independent video diffusion engine? All 10 LLM/VLM repos sync directly from **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**:

| Engine | Target Architecture &amp; GPUs | Workload | Formats &amp; Acceleration | Verified Silicon Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed](https://github.com/wjsghk7664/BlackwellXceed)** | **Blackwell** `sm_100a` / `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | MoE · Dense · VLM | `NVFP4` · `MXFP4` · `MXFP8` · `FITQ` · `DFlash2` / `MTP` | `1× 5090` Qwen4-35B **`866.7`** (`C=16` **`3,984.3`**, 32K PF **`25,670`**) · `2× 5090` `422B MXFP4` (`swap=0`) |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 50-Series · DGX Spark ARM64 UMA</sub> | Lean Dense · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | `1× 5090` Muse-30B **`1,034.5`** · Gemma-4-31B **`870.3`** (`C=16` **`4,133.6`**) · `12–16 GB` `0%` spill |
| **[AdaXceed](https://github.com/wjsghk7664/AdaXceed)** | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S · RTX 6000 Ada</sub> | MoE · Dense · VLM | `Ada-Dual-8` (`IMMA` + `FP8 E4M3/128`) · Adaptive L2 | `1× 4090` Qwen4-35B **`772.4`** (`C=16` **`3,178.7`**, 32K PF **`17,272`**) · `4060 Ti` **`322.3`** |
| **[AdaXceed-Dense](https://github.com/wjsghk7664/AdaXceed-Dense)** (`adx`) | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S</sub> | Lean Dense · Vision | `Ada-Dual-8` · Zero-Scratch `NVFP4→FP8` QMMA | `1× 4090` Gemma-4-12B **`916.4`** (`C=16` **`3,087.2`**) · Muse-30B **`744.7`** (`C=16` **`2,591.1`**) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30-Series</sub> | MoE · Dense · VLM | `FITQ 1.0/128` · `Lamport` NVLink · `DFlash2` / `DSpark` / `DFly2.1` | `2× A100` `422B` **`254.3`** (`C=16` **`1,282.0`**, `0 B` spill) · `Hy4 220B` **`217.5`** · `Qwen4` **`799.8`** |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30-Series · A40–A6000 · A100</sub> | Lean Dense · Vision | `FITQ 1.0/128` · `VTQ` · `FP4-KV` · 3-Way Hybrid | `1× 3090` Muse-30B **`527.6`** (`C=16` **`1,929.7`** dec) · `1× 3060 12GB` Win11 Hybrid **`125.9`** |
| **[TuringXceed](https://github.com/wjsghk7664/TuringXceed)** | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20-Series · T4</sub> | MoE · Dense · VLM | Native **`TuringQ TQ4`** (`IMMA.8832`) · `<= 64 KiB` SMEM | `2× RTX 6000` NemoChonk-95B **`161.7`** (`MTP`, `0 B` spill) · `2,033 tok/s` 4K prefill |
| **[TuringXceed-Dense](https://github.com/wjsghk7664/TuringXceed-Dense)** (`txd`) | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20-Series · T4</sub> | Lean Dense · Vision | Native **`TuringQ TQ4`** · `VTQ` · `DFlash-2` | `1× RTX 6000` Gemma-4-12B **`358.4`** lossless `DFlash2` (`1,623` 4K prefill) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE · Dense · VLM | Native `VTQ 1.0` `HMMA.884` · 3-tier `VRAM/RAM/SSD` | `6× V100` `Hy4 220B` **`180.9`** · Qwen4-35B stock **`742.0`** / tuned **`1,002.3`** · `120B` **`405.1`** |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | Lean Dense · 50L Vision | Native `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | `1× V100` Muse-30B **`339.9`** (`C=16` **`544.8`** pure) · `2× NVLink` **`482`** solo / **`962`** batch |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | Video Diffusion (`Wan 2.1/2.2`) *(standalone)* | Hybrid `VTQ_T5` · Tensor-Core 3D-VAE · Fused `2×` HD SR | `14B` `768×1024` causal streaming · Pure `C99/C11` ABI |

---

### Quantization &amp; Hardware Tooling

| Project | Domain | Summary |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | Quantization Format | Clean-room **VTQ 1.0** Tensor-Core lattice spec (`FORMAT.md`), header-only C++17/CUDA `sm_70` codec &amp; multi-GPU GGUF v3 converter (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | Quantization Encoder | Volta (`sm_70`) fork of [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) — bit-exact `FITQ 1.0` with FP16 `HMMA` Tensor Core acceleration (`8.9×` SYRK · `4.5×` forward) |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | Model Utility | Zero-dependency pure-Python `FITQ 1.0` Engram / Lookup-Table assembler &amp; cryptographic verifier at SSD/NVMe speed (no GPU required) |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU Hardware Suite | Zero-dep inline-PTX diagnostics, Zero-SBE HBM2 cliff prober, zero-flash Soft-vBIOS/HBM2/NAFLL unlock &amp; thermal/ECC guard for V100 (`GV100`) |
| **[gpu-gate-lite](https://github.com/wjsghk7664/gpu-gate-lite)** | Cloud GPU Check | 1-second zero-install Linux `nvidia-smi` sanity check for rented cloud GPUs (TDP caps, idle VRAM, throttle flags, PCIe lanes; `MIT`) |
| **[gpu-roofline-calc](https://wjsghk7664.github.io/gpu-roofline-calc/)** | Web Calculator | Zero-install interactive browser VRAM, KV-cache, hardware roofline, and electricity cost calculator ([GitHub](https://github.com/wjsghk7664/gpu-roofline-calc)) |

---

### Pre-Quantized Models, Simulators, Toolkits &amp; Community

- **140+ Pre-Quantized Checkpoints &amp; 4 GPU Collections** (`VTQ 1.0`, `FITQ 1.0/128`, `NVFP4/MXFP4`, `DFlash-2`/`DMTP`): **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**
- **Interactive Setup Hub**: **[wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/)** · **XceedSimulator `v2.1.0`** (`61` GPUs, 4-Language UI): **[Web App](https://karwin7664-xceed-simulator.static.hf.space)** · **[GitHub](https://github.com/wjsghk7664/XceedSimulator)** · **Web Roofline Calculator**: **[Live App](https://wjsghk7664.github.io/gpu-roofline-calc/)**
- **Zero-Dependency Local-AI Toolkits &amp; Desktop Monitor (One-Time License)**: **[Complete Local-AI Server Bundle (`$7` / `$19` Team)](https://buy.polar.sh/polar_cl_heMQBNNvYCehHSRxexo3MEbbeOpRAwTxbMycj3KZCVO)** · **[GPU-Gate Pro (`$5`)](https://buy.polar.sh/polar_cl_PHRjTEZ7kzDGUW3drDxPa5TruY4CT1u0aFP4V2S1VhT)** · **[Local-LLM Ops Kit (`$5`)](https://buy.polar.sh/polar_cl_n5QW1tYVVbAvRNQeS3FZCcVgZ17Jsy57aOvRp0rrV0o)** · **Cyber Bunk &amp; Tea Salon Live PC Monitor**: **[Polar (`$4.99`)](https://buy.polar.sh/polar_cl_vA6AR3mcH1mP4FXR70U0cv1to5GOo35JBpK1136n7f0)** / **[itch.io (`$4.99`)](https://wjsghk7664.itch.io/cyber-bunk-tea-salon-live-monitor)** / **[BOOTH (`¥800`)](https://karwin.booth.pm/items/9533474)**
- **Technical Writing &amp; Community**: **[Medium: The Hidden Cloud GPU Tax](https://medium.com/@karwin7664/the-hidden-cloud-gpu-tax-power-caps-deverified-hosts-and-why-i-never-rent-without-a-5-second-b85826b78391)** · **[CUDAXceed Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)** · **X**: **[@CudaXceed](https://x.com/CudaXceed)** · **[GitHub Sponsors](https://github.com/sponsors/wjsghk7664)**

---

### Engineering Principles

- **Hub-and-Spoke Unification (`CUDAXceed`)** — One canonical upstream engine spanning `sm_61..sm_121a` with always-runnable `Portable Compat` fallbacks and conflict-free 10-fork synchronization.
- **Zero-Runtime Native Execution** — Standalone C++20/CUDA/PTX binaries and stable C ABIs with no Python or PyTorch runtime overhead.
- **Silicon-Matched Quantization** — Weight &amp; KV layouts (`VTQ 1.0`, `TuringQ TQ4`, `FITQ 1.0`, `NVFP4`/`MXFP4`, 4-bit `FP4-KV`) designed directly around each GPU's Tensor Core and memory roofline.
- **Lossless Speculative &amp; Tiered Serving** — Bit-verified `DFlash`/`DFlash-2`/`DMTP`/`DSpark`/`DFly2.1`, continuous batching with Paged Radix KV, and 3-tier `VRAM ↔ RAM ↔ SSD` offloading.
- **Reversible Hardware Tooling** — Pure stdlib + inline PTX diagnostics and volatile zero-flash tuning with strict ECC safety guards.
