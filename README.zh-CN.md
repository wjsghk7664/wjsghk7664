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
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20v1.0.1-FC5401?style=flat-square" alt="CUDAXceed v1.0.1 统一枢纽" /></a>
  <a href="https://wjsghk7664.github.io/CUDAXceed/"><img src="https://img.shields.io/badge/Setup%20Hub-Interactive%20Guide-10B981?style=flat-square" alt="交互式配置中心" /></a>
  <a href="https://karwin7664-xceed-simulator.static.hf.space"><img src="https://img.shields.io/badge/XceedSimulator-v2.1.0%20(61%20GPUs)-8B5CF6?style=flat-square" alt="XceedSimulator v2.1.0" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664%20(140%2B)-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <a href="https://x.com/CudaXceed"><img src="https://img.shields.io/badge/X-@CudaXceed-0F172A?style=flat-square&amp;logo=x&amp;logoColor=white" alt="X @CudaXceed" /></a>
  <a href="https://github.com/sponsors/wjsghk7664"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-DB2777?style=flat-square&amp;logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors" /></a>
</p>

<br />

独立系统工程师（`wjsghk7664`），以 **[CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)** 为全架构权威 **C++20 / CUDA** 上游枢纽构建 **Xceed** 生态。

原生专精覆盖全部 **5 代 NVIDIA 架构**——**Volta (`sm_70`)**、**Turing (`sm_75`)**、**Ampere (`sm_80`/`sm_86`)**、**Ada Lovelace (`sm_89`)** 与 **Blackwell (`sm_100a`/`sm_120a`/`sm_121a`)**，并提供 **Pascal (`sm_61`)** 可移植兼容层，配套 Tensor Core 原生量化编解码器（`VTQ 1.0`、`TuringQ TQ4`、`FITQ 1.0/128`、`NVFP4/MXFP4/MXFP8`）及芯片级 GPU 硬件工具链。

---

### 统一上游枢纽 — [CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)

> **如需使用全架构统一推理引擎（`vx` 套件），请从这里开始。**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** 在单一 MIT 许可的 C++20/CUDA 单一事实源（SSOT）中统一覆盖 **5 大原生 NVIDIA 架构（`sm_70..sm_121a`）+ Pascal（`sm_61`）**，全面支持 **前沿 MoE/混合架构与通用 Dense/VLM** 模型。

| 维度 | 核心亮点 |
| :--- | :--- |
| **权威 `vx` 套件** | 单一全架构 7-SM 便携式 Linux CUDA 12.9 发行包（`< 500 MiB`，多入口 `vx` + `vx-serve`/`vx-prefill`/`vx-spec`/`vx-tier` 符号链接）与 Windows 四分包 zip；原生支持 OpenAI / Anthropic / Responses / Ollama 服务接口及原子级 Router Mode 热切换。 |
| **MoE / 混合架构覆盖** | `Hy4.1-flash (220B)`、`NemoChonk-Flash-422B` 与 `Nano-95B`、`DeepSeek-V4.1-Flash`、`Qwen4-35B`、`Qwen3.8-Flash-Next 125.7B`、`Gemma 4 26B-A4B`。 |
| **通用 Dense / VLM** | `Muse-Glimmer-1.5-30B`、`Gemma 2/3/4 12B/31B`、`Llama 3/3.3 70B`、`Qwen 2.5/3 32B`、`Phi-3/4`、`EXAONE`、`Mistral`、`Command-R`。 |
| **2-Tier 与异构多卡** | 5 大原生架构包（`volta`+`turing`+`ampere`+`ada`+`blackwell`+`portable`）按卡独立路由（`RankRoute`），支持 `RTX 5090 + 3090`、`A100 + V100` 跨代混插而不降级高算力卡。 |
| **10 分支 SSOT 生态** | 通过 `CX_ARCH_PACKS × CX_MODEL_SCOPE` 确定性导出 **10 个专用派生仓库（`5 MoE + 5 Dense`）**，并可零冲突合流回上游。 |

- **交互式配置中心**：[wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/) · **物理模拟器（`v2.1.0`，61 款 GPU，四语界面）**：[XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · **社区讨论**：[Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

---

### 架构专用引擎（`v1.0.1` · 10 大分支 + 视频扩散）

需要精简的单代架构二进制程序或独立视频扩散引擎？下方全部 10 款 LLM/VLM 引擎均由 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** 直接同步导出：

| 引擎 | 目标架构 &amp; GPU | 负载类型 | 格式 &amp; 加速技术 | 实机硬件亮点 |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed](https://github.com/wjsghk7664/BlackwellXceed)** | **Blackwell** `sm_100a` / `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | MoE · Dense · VLM | `NVFP4` · `MXFP4` · `MXFP8` · `FITQ` · `DFlash2` / `MTP` | `1× 5090` Qwen4-35B **`866.7`**（`C=16` **`3,984.3`**，32K PF **`25,670`**）· `2× 5090` `422B MXFP4`（`swap=0`） |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 50 系列 · DGX Spark ARM64 UMA</sub> | 精简 Dense · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | `1× 5090` Muse-30B **`1,034.5`** · Gemma-4-31B **`870.3`**（`C=16` **`4,133.6`**）· `12–16 GB` `0%` 溢出 |
| **[AdaXceed](https://github.com/wjsghk7664/AdaXceed)** | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S · RTX 6000 Ada</sub> | MoE · Dense · VLM | `Ada-Dual-8`（`IMMA` + `FP8 E4M3/128`）· 自适应 L2 | `1× 4090` Qwen4-35B **`772.4`**（`C=16` **`3,178.7`**，32K PF **`17,272`**）· `4060 Ti` **`322.3`** |
| **[AdaXceed-Dense](https://github.com/wjsghk7664/AdaXceed-Dense)** (`adx`) | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S</sub> | 精简 Dense · Vision | `Ada-Dual-8` · 零暂存 `NVFP4→FP8` QMMA | `1× 4090` Gemma-4-12B **`916.4`**（`C=16` **`3,087.2`**）· Muse-30B **`744.7`**（`C=16` **`2,591.1`**） |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 系列</sub> | MoE · Dense · VLM | `FITQ 1.0/128` · `Lamport` NVLink · `DFlash2` / `DSpark` / `DFly2.1` | `2× A100` `422B` **`254.3`**（`C=16` **`1,282.0`**，`0 B` 溢出）· `Hy4 220B` **`217.5`** · `Qwen4` **`799.8`** |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 系列 · A40–A6000 · A100</sub> | 精简 Dense · Vision | `FITQ 1.0/128` · `VTQ` · `FP4-KV` · 三路混合卸载 | `1× 3090` Muse-30B **`527.6`**（`C=16` **`1,929.7`** dec）· `1× 3060 12GB` Win11 混合 **`125.9`** |
| **[TuringXceed](https://github.com/wjsghk7664/TuringXceed)** | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 系列 · T4</sub> | MoE · Dense · VLM | 原生 **`TuringQ TQ4`**（`IMMA.8832`）· `<= 64 KiB` SMEM | `2× RTX 6000` NemoChonk-95B **`161.7`**（`MTP`，`0 B` 溢出）· 4K 预填充 **`2,033 tok/s`** |
| **[TuringXceed-Dense](https://github.com/wjsghk7664/TuringXceed-Dense)** (`txd`) | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 系列 · T4</sub> | 精简 Dense · Vision | 原生 **`TuringQ TQ4`** · `VTQ` · `DFlash-2` | `1× RTX 6000` Gemma-4-12B **`358.4`** 无损 `DFlash2`（4K 预填充 **`1,623`**） |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE · Dense · VLM | 原生 `VTQ 1.0` `HMMA.884` · 3 级 `VRAM/RAM/SSD` | `6× V100` `Hy4 220B` **`180.9`** · Qwen4-35B 默认 **`742.0`** / 调优 **`1,002.3`** · `120B` **`405.1`** |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | 精简 Dense · 50L Vision | 原生 `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | `1× V100` Muse-30B **`339.9`**（`C=16` **`544.8`** pure）· `2× NVLink` **`482`** 单路 / **`962`** 批处理 |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | 视频扩散（`Wan 2.1/2.2`）*(独立引擎)* | 混合 `VTQ_T5` · Tensor-Core 3D-VAE · 融合 `2×` HD 超分 | `14B` `768×1024` 因果流式生成 · 纯 `C99/C11` ABI |

---

### 量化与硬件工具链

| 项目 | 领域 | 简介 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 量化格式 | 净室实现的 **VTQ 1.0** Tensor Core 格点量化规范（`FORMAT.md`）、纯头文件 C++17/CUDA `sm_70` 编解码器与多 GPU GGUF v3 转换器（`Apache-2.0`） |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 量化编码器 | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) 的 Volta（`sm_70`）派生版——基于 FP16 `HMMA` Tensor Core 加速（`8.9×` SYRK · `4.5×` forward）实现比特级精确的 `FITQ 1.0` |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | 模型实用工具 | 零依赖纯 Python 实现的 `FITQ 1.0` Engram / 查表（Lookup-Table）组装器与密码学校验器，以 SSD/NVMe 全速运行（无需 GPU） |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU 硬件套件 | 面向 V100（`GV100`）的零依赖内联 PTX 诊断、Zero-SBE HBM2 临界点探测器、免刷写 Soft-vBIOS/HBM2/NAFLL 解锁以及温控/ECC 保护套件 |
| **[gpu-gate-lite](https://github.com/wjsghk7664/gpu-gate-lite)** | 云端 GPU 体检 | 1 秒免安装 Linux `nvidia-smi` 检测脚本，排查租用云端 GPU 的限电、残留显存、降频与 PCIe 降级（`MIT`） |
| **[gpu-roofline-calc](https://wjsghk7664.github.io/gpu-roofline-calc/)** | 在线计算器 | 零安装浏览器端显存、KV 缓存、硬件屋顶线与电费成本计算器（[GitHub](https://github.com/wjsghk7664/gpu-roofline-calc)） |

---

### 预量化模型、模拟器、工具套件与社区

- **140+ 预量化模型与 4 大 GPU 合集**（`VTQ 1.0`、`FITQ 1.0/128`、`NVFP4/MXFP4`、`DFlash-2`/`DMTP`）：**[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**
- **交互式配置中心**：**[wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/)** · **XceedSimulator `v2.1.0`**（`61` 款 GPU，四语界面）：**[在线应用](https://karwin7664-xceed-simulator.static.hf.space)** · **[GitHub](https://github.com/wjsghk7664/XceedSimulator)** · **在线 Roofline 计算器**：**[立即打开](https://wjsghk7664.github.io/gpu-roofline-calc/)**
- **零依赖本地 AI 服务器工具包与桌面实时监控（一次性永久授权）**：**[Complete Local-AI Server Bundle（`$7` / 团队 `$19`）](https://buy.polar.sh/polar_cl_heMQBNNvYCehHSRxexo3MEbbeOpRAwTxbMycj3KZCVO)** · **[GPU-Gate Pro（`$5`）](https://buy.polar.sh/polar_cl_PHRjTEZ7kzDGUW3drDxPa5TruY4CT1u0aFP4V2S1VhT)** · **[Local-LLM Ops Kit（`$5`）](https://buy.polar.sh/polar_cl_n5QW1tYVVbAvRNQeS3FZCcVgZ17Jsy57aOvRp0rrV0o)** · **Cyber Bunk &amp; Tea Salon PC 实时监控**：**[Polar（`$4.99`）](https://buy.polar.sh/polar_cl_vA6AR3mcH1mP4FXR70U0cv1to5GOo35JBpK1136n7f0)** / **[itch.io（`$4.99`）](https://wjsghk7664.itch.io/cyber-bunk-tea-salon-live-monitor)** / **[BOOTH（`¥800`）](https://karwin.booth.pm/items/9533474)**
- **技术文章与社区**：**[Medium：The Hidden Cloud GPU Tax](https://medium.com/@karwin7664/the-hidden-cloud-gpu-tax-power-caps-deverified-hosts-and-why-i-never-rent-without-a-5-second-b85826b78391)** · **[CUDAXceed Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)** · **X**：**[@CudaXceed](https://x.com/CudaXceed)** · **[GitHub Sponsors](https://github.com/sponsors/wjsghk7664)**

---

### 工程原则

- **中心辐射式统一架构（`CUDAXceed`）** — 单一权威上游引擎横跨 `sm_61..sm_121a`，提供始终可运行的 `Portable Compat` 兼容回退与零冲突 10 分支同步机制。
- **零运行时原生执行** — 独立 C++20/CUDA/PTX 二进制文件与稳定 C ABI，彻底消除 Python 或 PyTorch 运行时开销。
- **芯片适配量化** — 权重与 KV 布局（`VTQ 1.0`、`TuringQ TQ4`、`FITQ 1.0`、`NVFP4`/`MXFP4`、4-bit `FP4-KV`）直接贴合每代 GPU 的 Tensor Core 与显存屋顶线（Roofline）设计。
- **无损投机解码与分层服务** — 经比特校验的 `DFlash`/`DFlash-2`/`DMTP`/`DSpark`/`DFly2.1`、基于 Paged Radix KV 的连续批处理，以及 3 级 `VRAM ↔ RAM ↔ SSD` 分层卸载。
- **可逆硬件工具链** — 基于纯标准库 + 内联 PTX 的硬件诊断，以及配备严格 ECC 安全保护的易失性免刷写（Zero-Flash）调优。
