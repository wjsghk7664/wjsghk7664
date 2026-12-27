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
  <a href="https://github.com/wjsghk7664/CUDAXceed"><img src="https://img.shields.io/badge/Core%20Hub-CUDAXceed%20v1.0.1-FC5401?style=flat-square" alt="CUDAXceed v1.0.1 統合ハブ" /></a>
  <a href="https://wjsghk7664.github.io/CUDAXceed/"><img src="https://img.shields.io/badge/Setup%20Hub-Interactive%20Guide-10B981?style=flat-square" alt="インタラクティブセットアップハブ" /></a>
  <a href="https://karwin7664-xceed-simulator.static.hf.space"><img src="https://img.shields.io/badge/XceedSimulator-v2.1.0%20(61%20GPUs)-8B5CF6?style=flat-square" alt="XceedSimulator v2.1.0" /></a>
  <a href="https://huggingface.co/karwin7664"><img src="https://img.shields.io/badge/HuggingFace-karwin7664%20(140%2B)-F59E0B?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="HuggingFace karwin7664" /></a>
  <a href="https://x.com/CudaXceed"><img src="https://img.shields.io/badge/X-@CudaXceed-0F172A?style=flat-square&amp;logo=x&amp;logoColor=white" alt="X @CudaXceed" /></a>
  <a href="https://github.com/sponsors/wjsghk7664"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-DB2777?style=flat-square&amp;logo=githubsponsors&amp;logoColor=white" alt="GitHub Sponsors" /></a>
</p>

<br />

全アーキテクチャ統合の標準 **C++20 / CUDA** アップストリームハブ **[CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)** を中核に、**Xceed** エコシステムを開発している独立系システムエンジニア (`wjsghk7664`) です。

**5 つのネイティブ NVIDIA アーキテクチャ** — **Volta (`sm_70`)**・**Turing (`sm_75`)**・**Ampere (`sm_80`/`sm_86`)**・**Ada Lovelace (`sm_89`)**・**Blackwell (`sm_100a`/`sm_120a`/`sm_121a`)** ＋ **Pascal (`sm_61`)** 互換に加え、Tensor Core ネイティブの量子化コーデック（`VTQ 1.0`・`TuringQ TQ4`・`FITQ 1.0/128`・`NVFP4/MXFP4/MXFP8`）とシリコンレベルの GPU ツール群を提供しています。

---

### 統合アップストリームハブ — [CUDAXceed v1.0.1](https://github.com/wjsghk7664/CUDAXceed)

> **全アーキテクチャ統合エンジン (`vx` スイート) はここから始めてください。**
>
> **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** は、**5 つのネイティブ NVIDIA アーキテクチャ (`sm_70..sm_121a`) ＋ Pascal (`sm_61`)** 上で **フロンティア MoE/ハイブリッドおよび汎用 Dense/VLM** モデルを動かす MIT ライセンスの単一ソース (SSOT) C++20/CUDA コードベースです。

| 項目 | 主な特徴 |
| :--- | :--- |
| **標準 `vx` スイート** | 7 アーキテクチャ単一オールインワン Linux CUDA 12.9 tarball（`< 500 MiB`、マルチコール `vx` + `vx-serve`/`vx-prefill`/`vx-spec`/`vx-tier` シンボリックリンク）&amp; Windows 4 パック zip；OpenAI / Anthropic / Responses / Ollama 互換 API とアトミック Router Mode ホットスワップに対応。 |
| **MoE / ハイブリッド対応** | `Hy4.1-flash (220B)`, `NemoChonk-Flash-422B` &amp; `Nano-95B`, `DeepSeek-V4.1-Flash`, `Qwen4-35B`, `Qwen3.8-Flash-Next 125.7B`, `Gemma 4 26B-A4B`。 |
| **汎用 Dense / VLM** | `Muse-Glimmer-1.5-30B`, `Gemma 2/3/4 12B/31B`, `Llama 3/3.3 70B`, `Qwen 2.5/3 32B`, `Phi-3/4`, `EXAONE`, `Mistral`, `Command-R`。 |
| **2-Tier &amp; 混在マルチGPU** | 5 種のネイティブパック (`volta`+`turing`+`ampere`+`ada`+`blackwell`+`portable`) を GPU 単位で自動ルーティング (`RankRoute`)。`RTX 5090 + 3090` や `A100 + V100` の混在リグでも高速側をダウングレードせず実行。 |
| **10 フォーク SSOT 構成** | `CX_ARCH_PACKS × CX_MODEL_SCOPE` により **10 個の特化リポジトリ (`5 MoE + 5 Dense`)** を決定論的に生成し、コンフリクトなしでアップストリームへ統合。 |

- **インタラクティブセットアップハブ**: [wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/) · **物理シミュレーター（`v2.1.0`、61 種 GPU、4 言語 UI）**: [XceedSimulator](https://karwin7664-xceed-simulator.static.hf.space) · **コミュニティ**: [Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)

---

### アーキテクチャ特化型エンジン (`v1.0.1` · 10 フォーク + 動画拡散)

特定世代向けの軽量な専用バイナリや独立した動画拡散エンジンが必要な場合は、以下のリポジトリを選択できます。全 10 個の LLM/VLM リポジトリは **[CUDAXceed](https://github.com/wjsghk7664/CUDAXceed)** から直接同期されています：

| エンジン | 対象アーキテクチャ &amp; GPU | ワークロード | フォーマット &amp; 高速化技術 | 実機シリコンハイライト |
| :--- | :--- | :--- | :--- | :--- |
| **[BlackwellXceed](https://github.com/wjsghk7664/BlackwellXceed)** | **Blackwell** `sm_100a` / `sm_120a` / `sm_121a`<br/><sub>RTX 5060 Ti · 5070 · 5080 · 5090 · DGX Spark</sub> | MoE · Dense · VLM | `NVFP4` · `MXFP4` · `MXFP8` · `FITQ` · `DFlash2` / `MTP` | `1× 5090` Qwen4-35B **`866.7`** (`C=16` **`3,984.3`**, 32K PF **`25,670`**) · `2× 5090` `422B MXFP4` (`swap=0`) |
| **[BlackwellXceed-Dense](https://github.com/wjsghk7664/BlackwellXceed-Dense)** (`bxd`) | **Blackwell** `sm_120a` / `sm_121a`<br/><sub>RTX 50 シリーズ · DGX Spark ARM64 UMA</sub> | 軽量 Dense · Vision | `NVFP4` · `MXFP4/8` · `VTQ` · `DFlash` / `DFlash-2` | `1× 5090` Muse-30B **`1,034.5`** · Gemma-4-31B **`870.3`** (`C=16` **`4,133.6`**) · `12–16 GB` `0%` スピル |
| **[AdaXceed](https://github.com/wjsghk7664/AdaXceed)** | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S · RTX 6000 Ada</sub> | MoE · Dense · VLM | `Ada-Dual-8` (`IMMA` + `FP8 E4M3/128`) · 適応 L2 | `1× 4090` Qwen4-35B **`772.4`** (`C=16` **`3,178.7`**, 32K PF **`17,272`**) · `4060 Ti` **`322.3`** |
| **[AdaXceed-Dense](https://github.com/wjsghk7664/AdaXceed-Dense)** (`adx`) | **Ada Lovelace** `sm_89`<br/><sub>RTX 4060 Ti–4090 · L40S</sub> | 軽量 Dense · Vision | `Ada-Dual-8` · ゼロスクラッチ `NVFP4→FP8` QMMA | `1× 4090` Gemma-4-12B **`916.4`** (`C=16` **`3,087.2`**) · Muse-30B **`744.7`** (`C=16` **`2,591.1`**) |
| **[AmpereXceed](https://github.com/wjsghk7664/AmpereXceed)** | **Ampere** `sm_80` / `sm_86`<br/><sub>A100 40/80GB · CMP 170HX · RTX 30 シリーズ</sub> | MoE · Dense · VLM | `FITQ 1.0/128` · `Lamport` NVLink · `DFlash2` / `DSpark` / `DFly2.1` | `2× A100` `422B` **`254.3`** (`C=16` **`1,282.0`**, `0 B` スピル) · `Hy4 220B` **`217.5`** · `Qwen4` **`799.8`** |
| **[AmpereXceed-Dense](https://github.com/wjsghk7664/AmpereXceed-Dense)** (`axd`) | **Ampere** `sm_86` / `sm_80`<br/><sub>RTX 30 シリーズ · A40–A6000 · A100</sub> | 軽量 Dense · Vision | `FITQ 1.0/128` · `VTQ` · `FP4-KV` · 3-Way ハイブリッド | `1× 3090` Muse-30B **`527.6`** (`C=16` **`1,929.7`** dec) · `1× 3060 12GB` Win11 ハイブリッド **`125.9`** |
| **[TuringXceed](https://github.com/wjsghk7664/TuringXceed)** | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 シリーズ · T4</sub> | MoE · Dense · VLM | ネイティブ **`TuringQ TQ4`** (`IMMA.8832`) · `<= 64 KiB` SMEM | `2× RTX 6000` NemoChonk-95B **`161.7`** (`MTP`, `0 B` スピル) · 4K プリフィル **`2,033 tok/s`** |
| **[TuringXceed-Dense](https://github.com/wjsghk7664/TuringXceed-Dense)** (`txd`) | **Turing** `sm_75`<br/><sub>Quadro RTX 6000 · RTX 20 シリーズ · T4</sub> | 軽量 Dense · Vision | ネイティブ **`TuringQ TQ4`** · `VTQ` · `DFlash-2` | `1× RTX 6000` Gemma-4-12B **`358.4`** ロスレス `DFlash2` (4K プリフィル **`1,623`**) |
| **[VoltaXceed](https://github.com/wjsghk7664/VoltaXceed)** | **Volta** `sm_70`<br/><sub>Tesla V100 16/32GB · Titan V</sub> | MoE · Dense · VLM | ネイティブ `VTQ 1.0` `HMMA.884` · 3階層 `VRAM/RAM/SSD` | `6× V100` `Hy4 220B` **`180.9`** · Qwen4-35B 定格 **`742.0`** / チューン **`1,002.3`** · `120B` **`405.1`** |
| **[VoltaXceed-Dense](https://github.com/wjsghk7664/VoltaXceed-Dense)** (`vxd`) | **Volta** `sm_70` (+ Ampere)<br/><sub>Tesla V100 16/32GB · Titan V</sub> | 軽量 Dense · 50L Vision | ネイティブ `VTQ 1.0` Quadpair · `FITQ-128` · `DFlash-2` | `1× V100` Muse-30B **`339.9`** (`C=16` **`544.8`** pure) · `2× NVLink` **`482`** 単体 / **`962`** バッチ |
| **[VoltaXceed-Diffusion](https://github.com/wjsghk7664/VoltaXceed-Diffusion)** (`vxd`) | **Volta** `sm_70`<br/><sub>1–4× Tesla V100 · Titan V</sub> | 動画拡散 (`Wan 2.1/2.2`) *(スタンドアロン)* | ハイブリッド `VTQ_T5` · Tensor-Core 3D-VAE · 融合 `2×` HD SR | `14B` `768×1024` 因果ストリーミング · 純粋 `C99/C11` ABI |

---

### 量子化 &amp; ハードウェアツール

| プロジェクト | 分野 | 概要 |
| :--- | :--- | :--- |
| **[VTQ](https://github.com/wjsghk7664/VTQ)** | 量子化フォーマット | クリーンルーム設計の **VTQ 1.0** Tensor Core 格子量子化仕様 (`FORMAT.md`)、ヘッダーオンリー C++17/CUDA `sm_70` コーデック、マルチ GPU 対応 GGUF v3 コンバータ (`Apache-2.0`) |
| **[fitq-Volta](https://github.com/wjsghk7664/fitq-Volta)** | 量子化エンコーダ | [`Morrowmake/fitq`](https://github.com/Morrowmake/fitq) の Volta (`sm_70`) 向けフォーク — FP16 `HMMA` Tensor Core 高速化 (`8.9×` SYRK · `4.5×` forward) によるビット完全一致 `FITQ 1.0` 生成 |
| **[fitq-engram-assembler](https://github.com/wjsghk7664/fitq-engram-assembler)** | モデルユーティリティ | 依存関係ゼロの純粋 Python 製 `FITQ 1.0` Engram / ルックアップテーブルアセンブラ＆暗号学的検証ツール（SSD/NVMe 速度で動作、GPU 不要） |
| **[volta-doctor](https://github.com/wjsghk7664/volta-doctor)** | GPU ハードウェアスイート | V100 (`GV100`) 向けの依存ゼロ・インライン PTX 診断、Zero-SBE HBM2 クリフプローバ、ゼロフラッシュ Soft-vBIOS/HBM2/NAFLL アンロック＆温度/ECC 保護機能 |
| **[gpu-gate-lite](https://github.com/wjsghk7664/gpu-gate-lite)** | クラウド GPU 診断 | レンタル Linux GPU の電力制限・残留 VRAM・スロットル・PCIe レーンを 1 秒で確認するインストール不要の `nvidia-smi` スクリプト (`MIT`) |
| **[gpu-roofline-calc](https://wjsghk7664.github.io/gpu-roofline-calc/)** | Web 計算機 | ブラウザ上で即使えるインストール不要の VRAM・KV キャッシュ・ルーフライン・電気代計算機 ([GitHub](https://github.com/wjsghk7664/gpu-roofline-calc)) |

---

### 事前量子化モデル・シミュレーター・ツールキット・コミュニティ

- **140+ 事前量子化チェックポイント＆4大 GPU コレクション** (`VTQ 1.0`, `FITQ 1.0/128`, `NVFP4/MXFP4`, `DFlash-2`/`DMTP`): **[huggingface.co/karwin7664](https://huggingface.co/karwin7664)**
- **インタラクティブセットアップハブ**: **[wjsghk7664.github.io/CUDAXceed](https://wjsghk7664.github.io/CUDAXceed/)** · **XceedSimulator `v2.1.0`**（`61` 種 GPU、4 言語 UI）: **[Web アプリ](https://karwin7664-xceed-simulator.static.hf.space)** · **[GitHub](https://github.com/wjsghk7664/XceedSimulator)** · **Web ルーフライン計算機**: **[今すぐ開く](https://wjsghk7664.github.io/gpu-roofline-calc/)**
- **依存ゼロのローカル AI ツールキット＆PC ライブモニター（買い切り永久ライセンス）**: **[Complete Local-AI Server Bundle (`$7` / チーム `$19`)](https://buy.polar.sh/polar_cl_heMQBNNvYCehHSRxexo3MEbbeOpRAwTxbMycj3KZCVO)** · **[GPU-Gate Pro (`$5`)](https://buy.polar.sh/polar_cl_PHRjTEZ7kzDGUW3drDxPa5TruY4CT1u0aFP4V2S1VhT)** · **[Local-LLM Ops Kit (`$5`)](https://buy.polar.sh/polar_cl_n5QW1tYVVbAvRNQeS3FZCcVgZ17Jsy57aOvRp0rrV0o)** · **Cyber Bunk &amp; Tea Salon PC ライブモニター**: **[Polar (`$4.99`)](https://buy.polar.sh/polar_cl_vA6AR3mcH1mP4FXR70U0cv1to5GOo35JBpK1136n7f0)** / **[itch.io (`$4.99`)](https://wjsghk7664.itch.io/cyber-bunk-tea-salon-live-monitor)** / **[BOOTH (`¥800`)](https://karwin.booth.pm/items/9533474)**
- **技術記事＆コミュニティ**: **[Medium: The Hidden Cloud GPU Tax](https://medium.com/@karwin7664/the-hidden-cloud-gpu-tax-power-caps-deverified-hosts-and-why-i-never-rent-without-a-5-second-b85826b78391)** · **[CUDAXceed Discussions](https://github.com/wjsghk7664/CUDAXceed/discussions)** · **X**: **[@CudaXceed](https://x.com/CudaXceed)** · **[GitHub Sponsors](https://github.com/sponsors/wjsghk7664)**

---

### エンジニアリング原則

- **ハブ＆スポーク統合アーキテクチャ (`CUDAXceed`)** — `sm_61..sm_121a` を横断する単一の標準アップストリームエンジン、常時動作する `Portable Compat` フォールバック、コンフリクトのない 10 フォーク同期構造。
- **ゼロランタイム・ネイティブ実行** — Python や PyTorch のランタイムオーバーヘッドを排した、独立型 C++20/CUDA/PTX バイナリおよび安定した C ABI。
- **シリコン最適化量子化** — 各世代 GPU の Tensor Core とメモリルーフラインに直接合わせて設計された重み・KV レイアウト (`VTQ 1.0`, `TuringQ TQ4`, `FITQ 1.0`, `NVFP4`/`MXFP4`, 4-bit `FP4-KV`)。
- **ロスレス投機的デコーディング &amp; 階層化サービング** — ビット検証済みの `DFlash`/`DFlash-2`/`DMTP`/`DSpark`/`DFly2.1`、Paged Radix KV を用いた連続バッチング、3階層 `VRAM ↔ RAM ↔ SSD` オフロード。
- **可逆的ハードウェアツール** — 標準ライブラリ + インライン PTX のみで構成された診断機能と、厳格な ECC 安全ガードを備えた揮発性ゼロフラッシュチューニング。
