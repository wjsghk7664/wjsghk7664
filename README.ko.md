<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | CUDAXceed 통합 허브 &amp; 네이티브 C++20/CUDA 추론 엔진" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>한국어</strong> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20v1.0.1-FC5401?style=flat-square" alt="CUDAXceed v1.0.1 통합 허브" /></a>
  <a href="https://wjsghk7664.github.io/CUDAXceed/"><img src="https://img.shields.io/badge/Setup%20Hub-Interactive%20Guide-10B981?style=flat-square" alt="인터랙티브 셋업 허브" /></a>
  <a href="https://karwin7664-xceed-simulator.static.hf.space"><img src="https://img.shields.io/badge/XceedSimulator-v2.1.0%20(61%20GPUs)-8B5CF6?style=flat-square" alt="XceedSimulator v2.1.0" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664%20(140%2B)-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <a href="https://x.com/CudaXceed"><img src="https://img.shields.io/badge/X-@CudaXceed-0F172A?style=flat-square&amp;logo=x&amp;logoColor=white" alt="X @CudaXceed" /></a>
  <a href="https://github.com/sponsors/wjsghk7664"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-DB2777?style=flat-square&amp;logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors" /></a>
</p>

<br />

전 아키텍처 통합 업스트림 허브 **[CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)**를 중심축으로 **C++20 / CUDA** 추론 생태계를 개발하는 독립 시스템 엔지니어 **Xceed**(`wjsghk7664`)입니다.

NVIDIA **5개 네이티브 아키텍처** — **Volta (`sm_70`)**, **Turing (`sm_75`)**, **Ampere (`sm_80`/`sm_86`)**, **Ada Lovelace (`sm_89`)**, **Blackwell (`sm_100a`/`sm_120a`/`sm_121a`)** 및 **Pascal (`sm_61`)** 호환을 지원하며, 실리콘 맞춤형 Tensor Core 양자화 코덱(`VTQ 1.0`, `TuringQ TQ4`, `FITQ 1.0/128`, `NVFP4/MXFP4/MXFP8`)과 하드웨어 진단·튜닝 도구를 함께 제공합니다.

---

### 통합 업스트림 허브 — [CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)

> **전 아키텍처 통합 추론 엔진(`vx` 스위트)은 여기서 시작하세요.**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**는 **5개 네이티브 NVIDIA 아키텍처(`sm_70..sm_121a`) + Pascal(`sm_61`)** 위에서 **프론티어 MoE/하이브리드 및 범용 Dense/VLM** 모델을 실행하는 MIT 라이선스 단일 소스(SSOT) C++20/CUDA 본체입니다.

| 항목 | 핵심 내용 |
| :--- | :--- |
| **단일 표준 `vx` 스위트** | 7-아키텍처 단일 올인원 포터블 Linux CUDA 12.9 타볼(`< 500 MiB`, 멀티콜 `vx` + `vx-serve`/`vx-prefill`/`vx-spec`/`vx-tier` 심볼릭 링크) 및 Windows 4-팩 zip; OpenAI / Anthropic / Responses / Ollama API 및 원자적 Router Mode 핫스왑 지원. |
| **MoE / 하이브리드 지원** | `Hy4.1-flash (220B)`, `NemoChonk-Flash-422B` · `Nano-95B`, `DeepSeek-V4.1-Flash`, `Qwen4-35B`, `Qwen3.8-Flash-Next 125.7B`, `Gemma 4 26B-A4B`. |
| **범용 Dense / VLM 지원** | `Muse-Glimmer-1.5-30B`, `Gemma 2/3/4 12B/31B`, `Llama 3/3.3 70B`, `Qwen 2.5/3 32B`, `Phi-3/4`, `EXAONE`, `Mistral`, `Command-R`. |
| **2-Tier &amp; 혼종 멀티-GPU** | 5개 네이티브 팩(`volta`+`turing`+`ampere`+`ada`+`blackwell`+`portable`)을 GPU별로 독립 라우팅(`RankRoute`) — `RTX 5090 + 3090`, `A100 + V100` 등 이기종 혼종 리그도 하향 평준화 없이 구동. |
| **10-포크 SSOT 생태계** | `CX_ARCH_PACKS × CX_MODEL_SCOPE`로 **10개 특화 저장소(`5 MoE + 5 Dense`)**를 결정론적으로 내보내고 충돌 없이 업스트림에 합류. |

- **인터랙티브 셋업 허브**: [wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/) · **정밀 물리 시뮬레이터 (`v2.1.0`, 61종 GPU, 4개국어 UI)**: [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · **커뮤니티**: [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

---

### 아키텍처 특화 파생 엔진 (`v1.0.1` · 10개 포크 + 비디오 디퓨전)

특정 GPU 세대에 맞춘 경량 전용 바이너리나 독립 비디오 확산 엔진이 필요하다면 아래 특화 저장소를 선택할 수 있습니다. 10개 LLM/VLM 저장소는 모두 **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)**에서 동기화됩니다.

| 엔진 | 대상 아키텍처 &amp; GPU | 워크로드 | 포맷 &amp; 가속 기술 | 주요 실리콘 실측 성능 |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed](https://github.com/wjsghk7664/BlackwellXceed)** | **Blackwell** `sm_100a` / `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | MoE · Dense · VLM | `NVFP4` · `MXFP4` · `MXFP8` · `FITQ` · `DFlash2` / `MTP` | `1× 5090` Qwen4-35B **`866.7`** (`C=16` **`3,984.3`**, 32K PF **`25,670`**) · `2× 5090` `422B MXFP4` (`swap=0`) |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 50 시리즈 · DGX Spark ARM64 UMA</sub> | 경량 Dense · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | `1× 5090` Muse-30B **`1,034.5`** · Gemma-4-31B **`870.3`** (`C=16` **`4,133.6`**) · `12–16 GB` `0%` 스필 |
| **[AdaXceed](https://github.com/wjsghk7664/AdaXceed)** | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S · RTX 6000 Ada</sub> | MoE · Dense · VLM | `Ada-Dual-8` (`IMMA` + `FP8 E4M3/128`) · Adaptive L2 | `1× 4090` Qwen4-35B **`772.4`** (`C=16` **`3,178.7`**, 32K PF **`17,272`**) · `4060 Ti` **`322.3`** |
| **[AdaXceed-Dense](https://github.com/wjsghk7664/AdaXceed-Dense)** (`adx`) | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S</sub> | 경량 Dense · Vision | `Ada-Dual-8` · 제로-스크래치 `NVFP4→FP8` QMMA | `1× 4090` Gemma-4-12B **`916.4`** (`C=16` **`3,087.2`**) · Muse-30B **`744.7`** (`C=16` **`2,591.1`**) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 시리즈</sub> | MoE · Dense · VLM | `FITQ 1.0/128` · `Lamport` NVLink · `DFlash2` / `DSpark` / `DFly2.1` | `2× A100` `422B` **`254.3`** (`C=16` **`1,282.0`**, `0 B` 스필) · `Hy4 220B` **`217.5`** · `Qwen4` **`799.8`** |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 시리즈 · A40–A6000 · A100</sub> | 경량 Dense · Vision | `FITQ 1.0/128` · `VTQ` · `FP4-KV` · 3-Way 하이브리드 | `1× 3090` Muse-30B **`527.6`** (`C=16` **`1,929.7`** dec) · `1× 3060 12GB` Win11 하이브리드 **`125.9`** |
| **[TuringXceed](https://github.com/wjsghk7664/TuringXceed)** | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 시리즈 · T4</sub> | MoE · Dense · VLM | 네이티브 **`TuringQ TQ4`** (`IMMA.8832`) · `<= 64 KiB` SMEM | `2× RTX 6000` NemoChonk-95B **`161.7`** (`MTP`, `0 B` 스필) · 4K 프리필 **`2,033 tok/s`** |
| **[TuringXceed-Dense](https://github.com/wjsghk7664/TuringXceed-Dense)** (`txd`) | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 시리즈 · T4</sub> | 경량 Dense · Vision | 네이티브 **`TuringQ TQ4`** · `VTQ` · `DFlash-2` | `1× RTX 6000` Gemma-4-12B **`358.4`** 무손실 `DFlash2` (4K 프리필 **`1,623`**) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE · Dense · VLM | 네이티브 `VTQ 1.0` `HMMA.884` · 3계층 `VRAM/RAM/SSD` | `6× V100` `Hy4 220B` **`180.9`** · Qwen4-35B 순정 **`742.0`** / 튜닝 **`1,002.3`** · `120B` **`405.1`** |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | 경량 Dense · 50L Vision | 네이티브 `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | `1× V100` Muse-30B **`339.9`** (`C=16` **`544.8`** pure) · `2× NVLink` **`482`** 단독 / **`962`** 배치 |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | Video Diffusion (`Wan 2.1/2.2`) *(독립 엔진)* | Hybrid `VTQ_T5` · Tensor-Core 3D-VAE · Fused `2×` HD SR | `14B` `768×1024` 스트리밍 · 순수 `C99/C11` ABI |

---

### 양자화 &amp; 하드웨어 도구

| 프로젝트 | 분야 | 설명 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 양자화 포맷 | Volta(`sm_70`) Tensor Core 전용 클린룸 **VTQ 1.0** 규격(`FORMAT.md`), 헤더 전용 C++17/CUDA 코덱 및 멀티 GPU GGUF v3 변환기 (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 양자화 인코더 | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq)의 Volta(`sm_70`) 포크 — FP16 `HMMA` Tensor Core 가속(`8.9×` SYRK · `4.5×` forward)으로 비트 일치 `FITQ 1.0` 생성 |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | 모델 유틸리티 | 외부 의존성 없는 순수 Python 기반 `FITQ 1.0` Engram 룩업 테이블 조립기 및 무결성 검증기 (GPU 불필요, SSD/NVMe 속도) |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU 하드웨어 툴킷 | Tesla V100(`GV100`)용 무의존성 인라인 PTX 진단, Zero-SBE HBM2 수율 프로버, 제로 플래시 Soft-vBIOS/HBM2/NAFLL 언락 및 온도/ECC 가드 |
| **[gpu-gate-lite](https://github.com/wjsghk7664/gpu-gate-lite)** | 클라우드 GPU 점검 | 대여 Linux GPU의 전력 제한·유휴 VRAM·스로틀·PCIe 레인을 1초 만에 확인하는 무설치 `nvidia-smi` 스크립트 (`MIT`) |
| **[gpu-roofline-calc](https://wjsghk7664.github.io/gpu-roofline-calc/)** | 웹 계산기 | 브라우저에서 바로 쓰는 무설치 VRAM·KV 캐시·하드웨어 루프라인·전기세 계산기 ([GitHub](https://github.com/wjsghk7664/gpu-roofline-calc)) |

---

### 사전 양자화 모델, 시뮬레이터, 툴킷 &amp; 커뮤니티

- **140+ 사전 양자화 모델 &amp; 4대 GPU 컬렉션** (`VTQ 1.0`, `FITQ 1.0/128`, `NVFP4/MXFP4`, `DFlash-2`/`DMTP`): **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**
- **인터랙티브 셋업 허브**: **[wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/)** · **XceedSimulator `v2.1.0`** (`61`종 GPU, 4개국어 UI): **[웹 앱](https://karwin7664-xceed-simulator.static.hf.space)** · **[GitHub](https://github.com/wjsghk7664/XceedSimulator)** · **웹 루프라인 계산기**: **[바로 실행](https://wjsghk7664.github.io/gpu-roofline-calc/)**
- **무의존 로컬 AI 서버 툴킷 &amp; PC 라이브 모니터 (1회 결제 영구 라이선스)**: **[Complete Local-AI Server Bundle (`$7` / 팀 `$19`)](https://buy.polar.sh/polar_cl_heMQBNNvYCehHSRxexo3MEbbeOpRAwTxbMycj3KZCVO)** · **[GPU-Gate Pro (`$5`)](https://buy.polar.sh/polar_cl_PHRjTEZ7kzDGUW3drDxPa5TruY4CT1u0aFP4V2S1VhT)** · **[Local-LLM Ops Kit (`$5`)](https://buy.polar.sh/polar_cl_n5QW1tYVVbAvRNQeS3FZCcVgZ17Jsy57aOvRp0rrV0o)** · **Cyber Bunk &amp; Tea Salon PC 라이브 모니터**: **[Polar (`$4.99`)](https://buy.polar.sh/polar_cl_vA6AR3mcH1mP4FXR70U0cv1to5GOo35JBpK1136n7f0)** / **[itch.io (`$4.99`)](https://wjsghk7664.itch.io/cyber-bunk-tea-salon-live-monitor)** / **[BOOTH (`¥800`)](https://karwin.booth.pm/items/9533474)**
- **기술 아티클 &amp; 커뮤니티**: **[Medium: The Hidden Cloud GPU Tax](https://medium.com/@karwin7664/the-hidden-cloud-gpu-tax-power-caps-deverified-hosts-and-why-i-never-rent-without-a-5-second-b85826b78391)** · **[CUDAXceed Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)** · **X**: **[@CudaXceed](https://x.com/CudaXceed)** · **[GitHub Sponsors](https://github.com/sponsors/wjsghk7664)**

---

### 설계 원칙

- **허브-앤-스포크 통합 아키텍처 (`CUDAXceed`)** — `sm_61..sm_121a` 전 세대를 아우르는 단일 업스트림 코어, 상시 실행 `Portable Compat` 보장, 무충돌 10개 포크 동기화 구조
- **제로 런타임 네이티브 실행** — Python/PyTorch 런타임 오버헤드 없는 독립형 C++20/CUDA/PTX 바이너리 및 안정적인 C ABI 지향
- **실리콘 맞춤형 양자화** — 각 세대 GPU의 Tensor Core와 메모리 루프라인에 직접 매핑되는 가중치·KV 레이아웃(`VTQ 1.0`, `TuringQ TQ4`, `FITQ 1.0`, `NVFP4`/`MXFP4`, 4-bit `FP4-KV`)
- **무손실 스페큘레이티브 &amp; 계층화 서빙** — 비트 검증된 `DFlash`/`DFlash-2`/`DMTP`/`DSpark`/`DFly2.1`, Paged Radix KV 연속 배칭, 3계층 `VRAM ↔ RAM ↔ SSD` 오프로딩
- **가역적 하드웨어 툴링** — 표준 라이브러리 + 인라인 PTX 기반 진단과 엄격한 ECC 가드를 갖춘 비영구(Zero-Flash) 튜닝
