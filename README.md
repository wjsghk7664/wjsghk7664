<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | Native C++20 / CUDA Inference Engines &amp; Quantization" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664-FC5401?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <img src="https://img.shields.io/badge/Stack-C%2B%2B20%20%C2%B7%20CUDA%20%C2%B7%20PTX-050C33?style=flat-square" alt="Stack C++20 CUDA PTX" />
  <img src="https://img.shields.io/badge/Workloads-LLM%20%C2%B7%20VLM%20%C2%B7%20Video%20Diffusion-0D9488?style=flat-square" alt="Workloads LLM VLM Video Diffusion" />
</p>

<br />

Independent systems engineer (`wjsghk7664`) building the **Xceed** ecosystem — standalone **C++20 / CUDA** inference engines, Tensor-Core native quantization formats, and silicon-level GPU tooling across NVIDIA **Volta (`sm_70`)**, **Ampere (`sm_80`/`sm_86`)**, and **Blackwell (`sm_120a`/`sm_121a`)**.

---

### Xceed Inference Engines

Choose the engine built natively for your GPU architecture and workload:

| Engine | Target Architecture &amp; GPUs | Workload | Formats &amp; Acceleration | Verified Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | Dense LLM · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | **`1,034.5 tok/s`** lossless (5090) · 12–16 GB `0%` offload |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30-Series · A40–A6000 · A100 · CMP 170HX</sub> | Dense LLM · Vision | `FITQ 1.0` · `FITQ-128` · `VTQ` · `FP4-KV` · `DFlash-2` | **`1,305 tok/s`** E2E (`C=16`, 3090) · **`527.6 tok/s`** (`C=1`) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30-Series</sub> | MoE LLM | `FITQ-128` · `FITQ 1.0` · `GGUF` · `DFlash2` / `DMTP` | **`799.8 tok/s`** lossless (`2× A100 NVLink`) · 125B MoE |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | Dense LLM · 50L Vision | Native `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | **`362.9 tok/s`** (`1× V100 16GB`) · **`478 tok/s`** (`2× NVLink`) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE LLM | Native `VTQ 1.0` `HMMA.884` · 3-tier `VRAM/RAM/SSD` | **`1,002.3 tok/s`** on V100 · 95B–120B MoE |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | Video Diffusion (`Wan 2.1/2.2`) | Hybrid `VTQ_T5` · Tensor-Core 3D-VAE · Fused `2×` HD SR | `14B` `768×1024` causal streaming · Pure `C99/C11` ABI |

---

### Quantization &amp; Hardware Tooling

| Project | Domain | Summary |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | Quantization Format | Clean-room **VTQ 1.0** Tensor-Core lattice quantization spec (`FORMAT.md`), header-only C++17/CUDA `sm_70` codec &amp; multi-GPU GGUF v3 converter (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | Quantization Encoder | Volta (`sm_70`) fork of [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) — bit-exact `FITQ 1.0` with FP16 `HMMA` Tensor Core acceleration (`8.9×` SYRK · `4.5×` forward) |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | Model Utility | Zero-dependency pure-Python `FITQ 1.0` Engram / Lookup-Table assembler &amp; cryptographic verifier at SSD/NVMe speed (no GPU required) |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU Hardware Suite | Zero-dependency inline-PTX diagnostics, Zero-SBE HBM2 yield cliff prober, zero-flash Soft-vBIOS/HBM2/NAFLL unlock &amp; thermal/ECC guard for Tesla V100 (`GV100`) |

---

### Pre-Quantized Models

Ready-to-run **`VTQ 1.0`**, **`FITQ 1.0`**, **`NVFP4+VTQ`** bundles, and **`DFlash` / `DFlash-2` / `DMTP`** speculative drafters are hosted on HuggingFace:  
&rarr; **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**

---

### Engineering Principles

- **Zero-Runtime Native Execution** — Standalone C++20/CUDA/PTX binaries and stable C ABIs with no Python or PyTorch runtime overhead.
- **Silicon-Matched Quantization** — Weight &amp; KV layouts (`VTQ 1.0` `HMMA.884`, `FITQ 1.0`, `NVFP4`, 4-bit `FP4-KV`) designed directly around each GPU's Tensor Core and memory roofline.
- **Lossless Speculative &amp; Tiered Serving** — Bit-verified `DFlash`/`DFlash-2`/`DMTP`, continuous batching with Paged Radix KV, and 3-tier `VRAM ↔ RAM ↔ SSD` offloading.
- **Reversible Hardware Tooling** — Pure stdlib + inline PTX diagnostics and volatile zero-flash tuning with strict ECC safety guards.
