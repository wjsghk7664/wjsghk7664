<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | Native C++20 / CUDA Inference Engines &amp; Quantization" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>한국어</strong>
</p>

<p align="center">
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664-FC5401?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <img src="https://img.shields.io/badge/Stack-C%2B%2B20%20%C2%B7%20CUDA%20%C2%B7%20PTX-050C33?style=flat-square" alt="Stack C++20 CUDA PTX" />
  <img src="https://img.shields.io/badge/Workloads-LLM%20%C2%B7%20VLM%20%C2%B7%20Video%20Diffusion-0D9488?style=flat-square" alt="Workloads LLM VLM Video Diffusion" />
</p>

<br />

NVIDIA **Volta (`sm_70`)**, **Ampere (`sm_80`/`sm_86`)**, **Blackwell (`sm_120a`/`sm_121a`)** 아키텍처를 대상으로 독립형 **C++20 / CUDA** 추론 엔진, Tensor Core 네이티브 양자화 포맷, 하드웨어 진단·제어 도구를 개발하는 **Xceed** 생태계(`wjsghk7664`)입니다.

---

### Xceed 추론 엔진

사용 중인 GPU 아키텍처와 워크로드에 맞춰 네이티브 최적화된 엔진을 선택할 수 있습니다.

| 엔진 | 대상 아키텍처 &amp; GPU | 워크로드 | 포맷 &amp; 가속 기술 | 주요 검증 성능 |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | Dense LLM · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | **`1,034.5 tok/s`** 무손실 (5090) · 12–16 GB `0%` 오프로드 |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 시리즈 · A40–A6000 · A100 · CMP 170HX</sub> | Dense LLM · Vision | `FITQ 1.0` · `FITQ-128` · `VTQ` · `FP4-KV` · `DFlash-2` | **`1,305 tok/s`** E2E (`C=16`, 3090) · **`527.6 tok/s`** (`C=1`) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 시리즈</sub> | MoE LLM | `FITQ-128` · `FITQ 1.0` · `GGUF` · `DFlash2` / `DMTP` | **`799.8 tok/s`** 무손실 (`2× A100 NVLink`) · 125B MoE |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | Dense LLM · 50L Vision | 네이티브 `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | **`362.9 tok/s`** (`1× V100 16GB`) · **`478 tok/s`** (`2× NVLink`) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE LLM | 네이티브 `VTQ 1.0` `HMMA.884` · 3계층 `VRAM/RAM/SSD` | **`1,002.3 tok/s`** (V100) · 95B–120B MoE |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | Video Diffusion (`Wan 2.1/2.2`) | Hybrid `VTQ_T5` · Tensor-Core 3D-VAE · Fused `2×` HD SR | `14B` `768×1024` 스트리밍 · 순수 `C99/C11` ABI |

---

### 양자화 &amp; 하드웨어 도구

| 프로젝트 | 분야 | 설명 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 양자화 포맷 | Volta(`sm_70`) Tensor Core 전용 클린룸 **VTQ 1.0** 규격(`FORMAT.md`), 헤더 전용 C++17/CUDA 코덱 및 멀티 GPU GGUF v3 변환기 (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 양자화 인코더 | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq)의 Volta(`sm_70`) 포크 — FP16 `HMMA` Tensor Core 가속(`8.9×` SYRK · `4.5×` forward)으로 비트 일치 `FITQ 1.0` 생성 |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | 모델 유틸리티 | 외부 의존성 없는 순수 Python 기반 `FITQ 1.0` Engram 룩업 테이블 조립기 및 무결성 검증기 (GPU 불필요, SSD/NVMe 속도) |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU 하드웨어 툴킷 | Tesla V100(`GV100`)용 무의존성 인라인 PTX 진단, Zero-SBE HBM2 수율 프로버, 제로 플래시 Soft-vBIOS/HBM2/NAFLL 언락 및 온도/ECC 가드 |

---

### 사전 양자화 모델 허브

바로 실행 가능한 **`VTQ 1.0`**, **`FITQ 1.0`**, **`NVFP4+VTQ`** 번들과 **`DFlash` / `DFlash-2` / `DMTP`** 스페큘레이티브 드래프터를 HuggingFace에서 제공합니다.  
&rarr; **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**

---

### 설계 원칙

- **제로 런타임 네이티브 실행** — Python/PyTorch 런타임 오버헤드 없는 독립형 C++20/CUDA/PTX 바이너리 및 안정적인 C ABI 지향
- **실리콘 맞춤형 양자화** — 각 세대 GPU의 Tensor Core와 메모리 루프라인에 직접 매핑되는 가중치·KV 레이아웃(`VTQ 1.0` `HMMA.884`, `FITQ 1.0`, `NVFP4`, 4-bit `FP4-KV`)
- **무손실 스페큘레이티브 &amp; 계층화 서빙** — 비트 검증된 `DFlash`/`DFlash-2`/`DMTP`, Paged Radix KV 연속 배칭, 3계층 `VRAM ↔ RAM ↔ SSD` 오프로딩
- **가역적 하드웨어 툴링** — 표준 라이브러리 + 인라인 PTX 기반 진단과 엄격한 ECC 가드를 갖춘 비영구(Zero-Flash) 튜닝
