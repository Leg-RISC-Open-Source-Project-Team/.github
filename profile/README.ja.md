<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="200" alt="Leg RISC Open Source Project Logo" />

# Leg RISC Open Source Project Working Group

### クリーンルーム設計によるネイティブ Leg 命令セット・プロセッサ IP コア・オープンエコシステム

[**简体中文**](https://github.com/Leg-RISC-Open-Source-Project-Team) · [**English**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · **日本語**

[![ISA Repo](https://img.shields.io/badge/ISA_&_Toolchain-Leg_v7-16A34A)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)
[![IP Cores Repo](https://img.shields.io/badge/Processor_IP_Cores-Embedded3_%7C_RT4_%7C_Max9-2563EB)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP)
[![Patent Baseline](https://img.shields.io/badge/Patent_Epoch-2026--12-D97706)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md)
[![License](https://img.shields.io/badge/License-Apache--2.0_%2F_CC--BY--4.0-7C3AED)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/LICENSE)

</div>

---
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
