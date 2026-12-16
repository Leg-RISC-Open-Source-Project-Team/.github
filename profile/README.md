<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="200" alt="Leg RISC Open Source Project Logo" />

# Leg RISC Open Source Project Working Group

### 原生 · 净室（Clean-Room）的 Leg 指令集、处理器 IP 核与开源软硬件生态
*Native Clean-Room Leg ISA, Processor IP Cores & Open Ecosystem* · *クリーンルーム設計によるネイティブ Leg 命令セット・IP コア・オープンエコシステム*

**简体中文** · [**English**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · [**日本語**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![ISA Repo](https://img.shields.io/badge/ISA_&_Toolchain-Leg_v7-16A34A)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)
[![IP Cores Repo](https://img.shields.io/badge/Processor_IP_Cores-Embedded3_%7C_RT4_%7C_Max9-2563EB)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP)
[![Patent Baseline](https://img.shields.io/badge/Patent_Epoch-2026--12-D97706)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md)
[![License](https://img.shields.io/badge/License-Apache--2.0_%2F_CC--BY--4.0-7C3AED)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/LICENSE)

</div>

---

## 工作组使命

**Leg RISC Open Source Project** 致力于构建一套**原生、100% 净室（Clean-Room）正向设计**的开放指令集（Leg ISA）、可综合处理器 IP 核与配套软硬件工具生态：

- **原生净室实现**：从内部微操作（`LegUop`）、前端变长译码器、双发射/乱序调度管线到 MMU/MPU 与中断外设均基于公有领域经典体系结构论文与已期满专利从零独立实现，不夹带任何受限微架构代码；
- **生态二进制兼容**：`Leg v7` 在指令编码与特权编程模型上兼容已过保护期的 ARMv7 生态，可直接运行标准 `arm-none-eabi-gcc` 编译的裸机固件、未修改版 FreeRTOS 与 Linux 软件栈；
- **法定专利纪元门控**：逐条核算专利申请日 + 20 年 + USPTO PTA 补偿天数，未到期扩展由工具链与硬件双重拦截，按 **2026–2036 十年路线图**逐波解锁。

> **独立性声明**：本工作组与 Arm Limited 无任何关联，不使用受保护的第三方商标命名任何模块或产品。

---

## 工作组仓库矩阵

```mermaid
flowchart LR
    WG["Leg RISC Open Source Project<br/>Working Group"] --> ISA["Leg-RISC-Open-Source-Project-ISA<br/>ISA Spec · Patent DB · Roadmap · Toolchain"]
    WG --> IP["Leg-RISC-Open-Source-Project-IP<br/>Clean-Room Processor IP Cores · SoC · Silicon Verif"]
    ISA --> E3["Radix-Embedded3 (v7-M)"]
    ISA --> R4["Radix-RT4 (v7-R 2-Wide)"]
    ISA --> M9["Radix-Max9 (v7-A 2-Wide OoO)"]
    E3 & R4 & M9 --- IP
```

| 仓库 | 职责定位 | 核心交付物 | 当前版本 |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | **指令集架构与软件生态** | `Leg v7` 三大 Profile 规范、2026–2036 十年路线图、47 项核实专利期满库（MD/CSV/JSON）、零依赖汇编/反汇编与专利门控审计 CLI（中/英/日文档） | **`Leg2026-7`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | **原生净室处理器 IP 核与 SoC** | 厂商中立 SystemVerilog-2012 处理器核（`Radix-Embedded3` / `Radix-RT4` / `Radix-Max9` 三核全员开源 + 三语 TRM）、FreeRTOS / Zynq Linux SoC 平台 | **`Leg2026-8`** |

---

## `Leg Radix` 系列原生净室处理器 IP 核一览

| IP 核代号 | 对应指令集配置 | 原生净室微架构 | 理论峰值 IPC | 实测算子持续 IPC | 操作系统与实板进展 |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **`Radix-Embedded3`** | `Legv7Embedded` | 3 级哈佛零等待管线 + `IT` 谓词 + `LegVIC` 优先级中断控制器 | `1.000` | **`0.879 IPC`** | **已开源发布 (`Leg2026-3`)**：Mizar Z7 实板未修改版 **FreeRTOS V11.1.0** 连续 **888.69 万拍** 14/14 零故障通过 + 完整技术参考手册 |
| **`Radix-RT4`** | `Legv7Realtime` | 顺序双发射超标量 + `ITCM`/`DTCM` + 8 区 `PMSAv7` MPU + 独立 `FIQ` 寄存器组 | `2.000` | **`1.602 IPC`** | **已开源发布 (`Leg2026-7`)**：Mizar Z7 实板通过 (`0xA704CAFE`)；**四关全过**（CoreMark `3.92`/`3.74` CM/MHz · FreeRTOS `ARM_CRx` · 8 区 MPU · `FIQ` `1~10` 拍） |
| **`Radix-Max9`** | `Legv7Max` | 乱序双发射（Tomasulo RAT + 8 项双退休 ROB + 4 执行管道）+ `gshare` + 二级硬件 PTW `VMSAv7` MMU + `VFPv3-D16` | `2.000` | **`1.918 IPC`** | **已开源发布 (`Leg2026-7`)**：Mizar Z7 实板 JTAG 通过 (`0xA909CAFE`, `1.918 IPC`)；Zynq `S_AXI_HP0` DDR3 Linux VMM + `/init` + COW + 惰性 VFP 通过 (`0x4C4E5839`) |

---

## 2026–2036 十年生态演进概览

```mermaid
flowchart LR
    V0["v7.0 (2026)<br/>Thumb-2/IT · VFPv3 · MMU"] --> V1["v7.1 (2027–28)<br/>Non-blocking D$ · Tail-chain"] --> V2["v7.2 (2029–30)<br/>I$ Predecode · SIMD Interleave · DSP"] --> V3["v7.3 (2031–32)<br/>128b SIMD Permute · HVC · LPAE"] --> V4["v7.4 (2033–34)<br/>Multi-Cluster Coherency · Walk-Cache"] --> V5["v7.5 (2035–36)<br/>Fused VFMA · 2-Stage Virtualization"]
```

---

<details>
<summary><b>🌐 Click to expand English Overview (Full Page: <code>README.en.md</code>)</b></summary>

<br/>

## Mission

**Leg RISC Open Source Project** builds a **native, 100% clean-room** open instruction set architecture (Leg ISA), synthesizable processor IP cores, and an open hardware/software ecosystem:

- **Native Clean-Room Design**: Every layer—from internal micro-ops (`LegUop`) and variable-length decoders to dual-issue / out-of-order execution pipelines, MMU/MPU, and interrupt controllers—is designed from scratch using public-domain computer architecture literature and expired patents.
- **Binary Ecosystem Compatibility**: `Leg v7` preserves binary compatibility with the patent-expired ARMv7 ecosystem, running unmodified `arm-none-eabi-gcc` bare-metal firmware, FreeRTOS, and Linux software stacks.
- **Statutory Patent-Epoch Gating**: Every instruction and microarchitectural block is audited against earliest priority/filing date + 20 years + USPTO Patent Term Adjustment (PTA). Active post-2026 extensions are blocked by toolchain/hardware gates and unlocked wave-by-wave along our **2026–2036 Roadmap**.

> **Non-Affiliation Notice**: This working group is independent and is not affiliated with, endorsed by, or sponsored by Arm Limited.

| Repository | Scope | Key Deliverables | Release |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/README.en.md) | **ISA Spec & Toolchain** | `Leg v7` specs (`Max`/`RT`/`Embedded`), 2026–2036 Patent Roadmap, 47-patent audit DB (MD/CSV/JSON), zero-dependency assembler & patent-gate CLI | **`Leg2026-7`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/blob/main/README.en.md) | **Native Clean-Room IP Cores** | Vendor-neutral SystemVerilog-2012 processor cores (`Radix-Embedded3` / `Radix-RT4` / `Radix-Max9`), QEMU lockstep harness, FreeRTOS & Linux FPGA platforms | **`Leg2026-7`** |

| IP Core | Profile | Native Clean-Room Microarchitecture | Peak IPC | Measured Kernel IPC | Silicon & OS Status |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **`Radix-Embedded3`** | `Legv7Embedded` | 3-stage Harvard 0-wait pipeline + `IT` block + `LegVIC` priority controller | `1.000` | **`0.879 IPC`** | **Released (`Leg2026-3`)**: Mizar Z7 silicon **8.89M cycles** unmodified **FreeRTOS V11.1.0** 14/14 PASS + Full TRM |
| **`Radix-RT4`** | `Legv7Realtime` | 2-wide in-order superscalar + 0-wait `ITCM`/`DTCM` + 8-region `PMSAv7` MPU + banked `FIQ` | `2.000` | **`1.602 IPC`** | **Released (`Leg2026-7`)**: Mizar Z7 silicon PASS (`0xA704CAFE`); **All 4 Gates PASS** (CoreMark `3.92`/`3.74` CM/MHz · FreeRTOS `ARM_CRx` · 8-reg MPU · `FIQ` `1-10` cyc) |
| **`Radix-Max9`** | `Legv7Max` | 2-wide out-of-order (Tomasulo RAT + 8-entry dual-retire ROB + 4 pipes) + `gshare` + 2-level `VMSAv7` PTW + `VFPv3-D16` | `2.000` | **`1.918 IPC`** | **Released (`Leg2026-7`)**: Mizar Z7 silicon PASS (`0xA909CAFE`, `1.918 IPC`); Zynq `S_AXI_HP0` 64MB DDR3 Linux VMM + `/init` + COW + Lazy VFP PASS (`0x4C4E5839`) |


</details>

<details>
<summary><b>🌐 クリックして日本語概要を展開（フルページ: <code>README.ja.md</code>）</b></summary>

<br/>

## ワーキンググループの使命

**Leg RISC Open Source Project** は、**ネイティブかつ 100% クリーンルーム設計**によるオープン命令セットアーキテクチャ（Leg ISA）、論理合成可能なプロセッサ IP コア、およびオープンなハードウェア／ソフトウェアエコシステムを構築するプロジェクトです。

- **ネイティブ・クリーンルーム実装**：内部マイクロ命令（`LegUop`）、可変長デコーダ、2命令同時発行／アウトオブオーダ実行パイプライン、MMU/MPU、割り込みコントローラに至るまで、公知の計算機アーキテクチャ論文および保護期間満了特許のみに基づきゼロから独自設計しています。
- **バイナリエコシステム互換**：`Leg v7` は特許満了済みの ARMv7 エコシステムとバイナリ互換性を持ち、標準の `arm-none-eabi-gcc` でビルドしたベアメタルファームウェア、未改変の FreeRTOS、Linux ソフトウェアスタックをそのまま実行できます。
- **法定特許満了エポック管理**：出願日＋20年＋米国特許庁審査遅延延長（USPTO PTA）を1件ずつ厳密に監査し、未満了の拡張機能はアセンブラとハードウェアの双方でブロックした上で、**2026〜2036年ロードマップ**に沿って段階的に解禁します。

> **独立性に関する声明**：当ワーキンググループは Arm Limited とは一切関係がなく、第三者の登録商標をモジュール名や製品名に使用しません。

| リポジトリ | 役割 | 主な成果物 | リリース |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/README.ja.md) | **命令セット仕様・ツールチェーン** | `Leg v7` 仕様書（`Max`/`RT`/`Embedded`）、2026–2036 ロードマップ、検証済み特許満了表（47件・MD/CSV/JSON）、依存ゼロのアセンブラ＆監査 CLI | **`Leg2026-7`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/blob/main/README.ja.md) | **ネイティブ・クリーンルーム IP コア** | ベンダ非依存 SystemVerilog-2012 プロセッサコア（`Radix-Embedded3` / `Radix-RT4` / `Radix-Max9`）、QEMU ロックステップ検証環境、FreeRTOS / Linux 実機検証環境 | **`Leg2026-7`** |

| IP コア | プロファイル | クリーンルーム・マイクロアーキテクチャ | 理論ピーク IPC | 実測カーネル IPC | FPGA 実機・OS 検証状況 |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **`Radix-Embedded3`** | `Legv7Embedded` | 3段ハーバード 0ウェイトパイプライン + `IT` 条件実行 + `LegVIC` 優先度割り込み制御 | `1.000` | **`0.879 IPC`** | **公開済み (`Leg2026-3`)**：Mizar Z7 実機 未改変 **FreeRTOS V11.1.0** 連続 **888.69万サイクル** 14/14 PASS + 技術マニュアル |
| **`Radix-RT4`** | `Legv7Realtime` | 2命令インオーダ・スーパスカラ + `ITCM`/`DTCM` + 8領域 `PMSAv7` MPU + バンク化 `FIQ` | `2.000` | **`1.602 IPC`** | **公開済み (`Leg2026-7`)**：Mizar Z7 実機 PASS (`0xA704CAFE`)；**全4関門 PASS**（CoreMark `3.92`/`3.74` CM/MHz · FreeRTOS `ARM_CRx` · 8領域 MPU · `FIQ` `1-10` cyc） |
| **`Radix-Max9`** | `Legv7Max` | 2命令アウトオブオーダ（Tomasulo RAT + 8エントリ ROB + 4実行パイプ）+ `gshare` + 2段 `VMSAv7` ハードウェア PTW + `VFPv3-D16` | `2.000` | **`1.918 IPC`** | **公開済み (`Leg2026-7`)**：Mizar Z7 実機 PASS (`0xA909CAFE`, `1.918 IPC`)；Zynq `S_AXI_HP0` DDR3 Linux VMM + `/init` + COW + 遅延 VFP PASS (`0x4C4E5839`) |


</details>
