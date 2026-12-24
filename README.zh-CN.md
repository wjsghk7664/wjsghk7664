<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | CUDAXceed 统一上游枢纽 &amp; 原生 C++20/CUDA 推理引擎" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20(sm__61..sm__121a)-FC5401?style=flat-square" alt="CUDAXceed 统一枢纽" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <img src="https://img.shields.io/badge/Stack-C%2B%2B20%20%C2%B7%20CUDA%20%C2%B7%20PTX-050C33?style=flat-square" alt="技术栈 C++20 CUDA PTX" />
  <img src="https://img.shields.io/badge/Workloads-MoE%20%C2%B7%20Dense%2FVLM%20%C2%B7%20Video-0D9488?style=flat-square" alt="负载类型 MoE Dense VLM Video" />
</p>

<br />

独立系统工程师（`wjsghk7664`），致力于打造 **Xceed** 生态——以 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** 作为全架构权威 **C++20 / CUDA** 上游枢纽。

生态涵盖面向 **Volta (`sm_70`)**、**Ampere (`sm_80`/`sm_86`)** 与 **Blackwell (`sm_120a`/`sm_121a`)** 的架构专用推理引擎、Tensor Core 原生量化编解码器，以及芯片级 GPU 硬件工具链。

---

### 统一上游枢纽 — [CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)

> **如需使用全架构统一推理引擎（`vx` 套件），请从这里开始。**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** 在单一上游 C++20/CUDA 代码库中统一覆盖 **NVIDIA Pascal (`sm_61`) 至 Blackwell (`sm_121a`)**，全面支持 **MoE/混合架构与通用 Dense/VLM** 模型。

| 维度 | 核心亮点 |
| :--- | :--- |
| **权威 `vx` 套件** | 单一二进制工具套件（`vx`、`vx-serve`、`vx-prefill`、`vx-spec`、`vx-tier`），内置自动模型路由。 |
| **MoE / 混合架构覆盖** | `Qwen4-35B`、`Qwen3.8-Flash-Next 125.7B`、`Mistral 5 95B`、`Gemma 4 26B-A4B`、`DeepSeek-V4.1`。 |
| **通用 Dense / VLM** | `Muse-Glimmer-30B`、`Gemma 2/3/4`、`Llama 3/3.3`、`Qwen 2.5/3`、`Phi-3/4`、`EXAONE`。 |
| **2-Tier 始终可运行保障** | 胖二进制（`volta`+`ampere`+`blackwell`+`portable`）按 SM 自动分发：**`⭐ Native Specialized`** 原生专用 PTX/SASS 或 **`✅ Portable Compat`** 可移植兼容路径（`vx arch-matrix`）。 |
| **中心辐射式派生配置** | 通过 `CX_ARCH_PACKS × CX_MODEL_SCOPE` 构建 **6 种派生配置**（`-DCX_FORK_PROFILE=voltaxceed\|amperexceed\|blackwellxceed\|*-dense`）。 |

- 各架构专用派生仓库中研发的微架构内核优化，均可零冲突合流回上游 **CUDAXceed**。

---

### 架构专用引擎

需要精简的单代架构二进制程序或独立视频扩散引擎？下方每款 LLM/VLM 引擎均与 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** 直接配套协作：

| 引擎 | 目标架构 &amp; GPU | 负载类型 | 格式 &amp; 加速技术 | 实测验证亮点 |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | Dense LLM · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | **`1,034.5 tok/s`** 无损（5090）· `776.3 tok/s` Gemma 4 31B · 12–16 GB `0%` 卸载 |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 系列 · A40–A6000 · A100 · CMP 170HX</sub> | Dense LLM · Vision | `FITQ 1.0` · `FITQ-128` · `VTQ` · `FP4-KV` · `DFlash-2` | **`1,305 tok/s`** E2E / **`1,930`** dec（`C=16`, 3090）· **`527.6 tok/s`**（`C=1`） |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 系列</sub> | MoE LLM · VLM | `FITQ-128` · `FITQ 1.0` · `GGUF` · `DFlash2` / `DMTP` | **`799.8 tok/s`** 无损（`2× A100 NVLink`）· 95B–125B MoE &amp; Gemma 4 26B |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | Dense LLM · 50L Vision | 原生 `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | **`362.9 tok/s`**（`1× V100 16GB`）· **`482` 单路 / `962` 批处理**（`2× NVLink`） |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE LLM | 原生 `VTQ 1.0` `HMMA.884` · 3 级 `VRAM/RAM/SSD` | **`1,002.3 tok/s`**（V100）· 95B–120B MoE &amp; DeepSeek-V4.1 |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | 视频扩散（`Wan 2.1/2.2`）*(独立引擎)* | 混合 `VTQ_T5` · Tensor-Core 3D-VAE · 融合 `2×` HD 超分（SR） | `14B` `768×1024` 因果流式生成 · 纯 `C99/C11` ABI |

---

### 量化与硬件工具链

| 项目 | 领域 | 简介 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 量化格式 | 净室实现的 **VTQ 1.0** Tensor Core 格点量化规范（`FORMAT.md`）、纯头文件 C++17/CUDA `sm_70` 编解码器与多 GPU GGUF v3 转换器（`Apache-2.0`） |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 量化编码器 | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) 的 Volta（`sm_70`）派生版——基于 FP16 `HMMA` Tensor Core 加速（`8.9×` SYRK · `4.5×` forward）实现比特级精确的 `FITQ 1.0` |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | 模型实用工具 | 零依赖纯 Python 实现的 `FITQ 1.0` Engram / 查表（Lookup-Table）组装器与密码学校验器，以 SSD/NVMe 全速运行（无需 GPU） |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU 硬件套件 | 面向 V100（`GV100`）的零依赖内联 PTX 诊断、Zero-SBE HBM2 临界点探测器、免刷写 Soft-vBIOS/HBM2/NAFLL 解锁以及温控/ECC 保护套件 |

---

### 预量化模型

开箱即用的 **`VTQ 1.0`**、**`FITQ 1.0`**、**`FITQ-128`**、**`NVFP4+VTQ`** 模型包，以及 **`DFlash` / `DFlash-2` / `DMTP`** 投机解码草稿模型均托管在 HuggingFace：

&rarr; **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**

---

### 工程原则

- **中心辐射式统一架构（`CUDAXceed`）** — 单一权威上游引擎横跨 `sm_61..sm_121a`，提供始终可运行的 `Portable Compat` 兼容回退与零冲突派生合流机制。
- **零运行时原生执行** — 独立 C++20/CUDA/PTX 二进制文件与稳定 C ABI，彻底消除 Python 或 PyTorch 运行时开销。
- **芯片适配量化** — 权重与 KV 布局（`VTQ 1.0` `HMMA.884`、`FITQ 1.0`、`NVFP4`、4-bit `FP4-KV`）直接贴合每代 GPU 的 Tensor Core 与显存屋顶线（Roofline）设计。
- **无损投机解码与分层服务** — 经比特校验的 `DFlash`/`DFlash-2`/`DMTP`/`DSpark`、基于 Paged Radix KV 的连续批处理，以及 3 级 `VRAM ↔ RAM ↔ SSD` 分层卸载。
- **可逆硬件工具链** — 基于纯标准库 + 内联 PTX 的硬件诊断，以及配备严格 ECC 安全保护的易失性免刷写（Zero-Flash）调优。
