<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Xceed — wjsghk7664 | CUDAXceed 統合ハブ &amp; ネイティブ C++20/CUDA 推論エンジン" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;|&nbsp; <a href="README.ko.md">한국어</a> &nbsp;|&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;|&nbsp; <strong>日本語</strong>
</p>

<p align="center">
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20(sm__61..sm__121a)-FC5401?style=flat-square" alt="CUDAXceed 統合ハブ" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <img src="https://img.shields.io/badge/Stack-C%2B%2B20%20%C2%B7%20CUDA%20%C2%B7%20PTX-050C33?style=flat-square" alt="Stack C++20 CUDA PTX" />
  <img src="https://img.shields.io/badge/Workloads-MoE%20%C2%B7%20Dense%2FVLM%20%C2%B7%20Video-0D9488?style=flat-square" alt="Workloads MoE Dense VLM Video" />
</p>

<br />

全アーキテクチャ統合の標準 **C++20 / CUDA** アップストリームハブである **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** を中核に、**Xceed** エコシステムを開発している独立系システムエンジニア (`wjsghk7664`) です。

**Volta (`sm_70`)**、**Ampere (`sm_80`/`sm_86`)**、**Blackwell (`sm_120a`/`sm_121a`)** の各アーキテクチャに特化したエンジンに加え、Tensor Core ネイティブの量子化コーデックやシリコンレベルの GPU ツール群を提供しています。

---

### 統合アップストリームハブ — [CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)

> **全アーキテクチャ統合エンジン (`vx` スイート) はここから始めてください。**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** は、**NVIDIA Pascal (`sm_61`) から Blackwell (`sm_121a`)** までを対象に、**MoE/ハイブリッドおよび汎用 Dense/VLM** モデルを単一のアップストリーム C++20/CUDA コードベースへ統合しています。

| 項目 | 主な特徴 |
| :--- | :--- |
| **標準 `vx` スイート** | モデル自動ルーティング機能を備えた単一バイナリ群 (`vx`, `vx-serve`, `vx-prefill`, `vx-spec`, `vx-tier`)。 |
| **MoE / ハイブリッド対応** | `Qwen4-35B`, `Qwen3.8-Flash-Next 125.7B`, `Mistral 5 95B`, `Gemma 4 26B-A4B`, `DeepSeek-V4.1`。 |
| **汎用 Dense / VLM** | `Muse-Glimmer-30B`, `Gemma 2/3/4`, `Llama 3/3.3`, `Qwen 2.5/3`, `Phi-3/4`, `EXAONE`。 |
| **2-Tier 常時実行保証** | ファットバイナリ (`volta`+`ampere`+`blackwell`+`portable`) が SM に応じて自動ディスパッチ：**`⭐ Native Specialized`** PTX/SASS または **`✅ Portable Compat`** (`vx arch-matrix`)。 |
| **ハブ＆スポーク派生構成** | `CX_ARCH_PACKS × CX_MODEL_SCOPE` により **6 種類のフォークプロファイル** (`-DCX_FORK_PROFILE=voltaxceed\|amperexceed\|blackwellxceed\|*-dense`) をビルド可能。 |

- 各特化フォークで開発されたマイクロアーキテクチャ向けカーネル最適化は、コンフリクトなしでアップストリームの **CUDAXceed** にマージされます。

---

### アーキテクチャ特化型エンジン

特定世代向けの軽量な専用バイナリや独立した動画拡散エンジンが必要な場合は、以下のリポジトリを選択できます。記載されたすべての LLM/VLM エンジンは **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** と直接連携します：

| エンジン | 対象アーキテクチャ &amp; GPU | ワークロード | フォーマット &amp; 高速化技術 | 検証済みハイライト |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | Dense LLM · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | **`1,034.5 tok/s`** ロスレス (5090) · `776.3 tok/s` Gemma 4 31B · 12–16 GB `0%` オフロード |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 シリーズ · A40–A6000 · A100 · CMP 170HX</sub> | Dense LLM · Vision | `FITQ 1.0` · `FITQ-128` · `VTQ` · `FP4-KV` · `DFlash-2` | **`1,305 tok/s`** E2E / **`1,930`** dec (`C=16`, 3090) · **`527.6 tok/s`** (`C=1`) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 シリーズ</sub> | MoE LLM · VLM | `FITQ-128` · `FITQ 1.0` · `GGUF` · `DFlash2` / `DMTP` | **`799.8 tok/s`** ロスレス (`2× A100 NVLink`) · 95B–125B MoE &amp; Gemma 4 26B |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | Dense LLM · 50L Vision | ネイティブ `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | **`362.9 tok/s`** (`1× V100 16GB`) · **`482` 単体 / `962` バッチ** (`2× NVLink`) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE LLM | ネイティブ `VTQ 1.0` `HMMA.884` · 3階層 `VRAM/RAM/SSD` | **`1,002.3 tok/s`** (V100) · 95B–120B MoE &amp; DeepSeek-V4.1 |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | 動画拡散 (`Wan 2.1/2.2`) *(スタンドアロン)* | ハイブリッド `VTQ_T5` · Tensor-Core 3D-VAE · 融合 `2×` HD SR | `14B` `768×1024` 因果ストリーミング · 純粋 `C99/C11` ABI |

---

### 量子化 &amp; ハードウェアツール

| プロジェクト | 分野 | 概要 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 量子化フォーマット | クリーンルーム設計の **VTQ 1.0** Tensor Core 格子量子化仕様 (`FORMAT.md`)、ヘッダーオンリー C++17/CUDA `sm_70` コーデック、マルチ GPU 対応 GGUF v3 コンバータ (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 量子化エンコーダ | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) の Volta (`sm_70`) 向けフォーク — FP16 `HMMA` Tensor Core 高速化 (`8.9×` SYRK · `4.5×` forward) によるビット完全一致 `FITQ 1.0` 生成 |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | モデルユーティリティ | 依存関係ゼロの純粋 Python 製 `FITQ 1.0` Engram / ルックアップテーブルアセンブラ＆暗号学的検証ツール（SSD/NVMe 速度で動作、GPU 不要） |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU ハードウェアスイート | V100 (`GV100`) 向けの依存ゼロ・インライン PTX 診断、Zero-SBE HBM2 クリフプローバ、ゼロフラッシュ Soft-vBIOS/HBM2/NAFLL アンロック＆温度/ECC 保護機能 |

---

### 事前量子化済みモデル

すぐに実行できる **`VTQ 1.0`**、**`FITQ 1.0`**、**`FITQ-128`**、**`NVFP4+VTQ`** バンドルおよび **`DFlash` / `DFlash-2` / `DMTP`** 投機的デコーディング用ドラフタを HuggingFace にて公開しています：

&rarr; **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**

---

### エンジニアリング原則

- **ハブ＆スポーク統合アーキテクチャ (`CUDAXceed`)** — `sm_61..sm_121a` を横断する単一の標準アップストリームエンジン、常時動作する `Portable Compat` フォールバック、コンフリクトのないフォーク合流構造。
- **ゼロランタイム・ネイティブ実行** — Python や PyTorch のランタイムオーバーヘッドを排した、独立型 C++20/CUDA/PTX バイナリおよび安定した C ABI。
- **シリコン最適化量子化** — 各世代 GPU の Tensor Core とメモリルーフラインに直接合わせて設計された重み・KV レイアウト (`VTQ 1.0` `HMMA.884`, `FITQ 1.0`, `NVFP4`, 4-bit `FP4-KV`)。
- **ロスレス投機的デコーディング &amp; 階層化サービング** — ビット検証済みの `DFlash`/`DFlash-2`/`DMTP`/`DSpark`、Paged Radix KV を用いた連続バッチング、3階層 `VRAM ↔ RAM ↔ SSD` オフロード。
- **可逆的ハードウェアツール** — 標準ライブラリ + インライン PTX のみで構成された診断機能と、厳格な ECC 安全ガードを備えた揮発性ゼロフラッシュチューニング。
