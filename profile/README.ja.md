<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

特許期限切れの ARMv6 / ARMv7 と互換性を持つ、ゼロから設計したオープンソース SystemVerilog プロセッサ群と ISA 仕様です。  
標準 `arm-none-eabi-gcc` でそのままビルドでき、Zynq-7020 実機で純正 FreeRTOS と Linux の動作を確認済みです。

[简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.md) · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · **日本語**

</div>

> 免責事項：本プロジェクトは Arm Limited とは無関係の独立プロジェクトです。プロセッサ群は Leg Radix と命名し、特許期限切れ機能のみを実装します。

---

## リポジトリ一覧

| リポジトリ | 役割 | 主な内容 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | ハードウェア IP | 7 種の CPU コア、2 種のマルチコア接続、実機工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA・ツール | Leg v6/v7 仕様、特許満了表、アセンブラ CLI |

---

## 公開済み IP

### プロセッサコア

| コア名 | アーキテクチャ | 主な特徴 | 検証状況 |
| :--- | :--- | :--- | :--- |
| [**Radix-Embedded0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0) | v6-M (M0) | 3 段パイプライン + 32-IRQ | Zynq-7020 実機通過（FreeRTOS 通過） |
| [**Radix-Embedded0Plus**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus) | v6-M (M0+) | 2 段 + 1 周期 IOPORT + MPU | Zynq-7020 実機通過（2 コア 1.65 IPC） |
| [**Radix-Embedded3**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) | v7-M (M3) | 3 段ハーバード + 除算器 | Zynq-7020 1/4 コア実機通過（FreeRTOS） |
| [**Radix-RT4**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-rt4) | v7-R (R4) | 順序 2 発行 + TCM + 独立 FIQ | Zynq-7020 実機通過（CoreMark 3.92） |
| [**Radix-Max0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0) | v6 SMP (MPCore) | 1–4 コア SMP + MMU + VFP | Zynq-7020 実機通過（4 コア OS 2.96 IPC） |
| [**Radix-Max0Performance**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance) | v7-A (A7 級) | 部分 2 発行 + MMU + VFPv3 | シミュ通過（A7 ロックステップ 99.99%） |
| [**Radix-Max9**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max9) | v7-A (A9 級) | 順不同 2 発行 + MMU + VFPv3 | Zynq-7020 実機通過（1.92 IPC, Linux VMM） |

### マルチコア接続

| IP 名 | 役割 | 主な特徴 | 検証状況 |
| :--- | :--- | :--- | :--- |
| [**LegFabric-MC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc) | 2–8 コア共有接続 | 4 バンク SRAM + ロック + IPI | Zynq-7020 4 コア E3 実機通過 |
| [**LegSCU**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu) | 1–8 コア一貫性 SCU | 1 周期 D$ スヌープ + 排他監視 | シミュ通過（4,540 回スヌープ） |

---

## 歩き方

- **FreeRTOS 実機構成**：[`cores/radix-embedded3/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) または [`cores/radix-embedded0plus/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus) を参照してください。
- **マルチコア・キャッシュ一貫性**：[`cores/leg-scu/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu) や [`cores/radix-max0-performance/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance) を参照してください。
- **特許満了表・10 年ロードマップ**：[`CORE_PATENT_EXPIRATION_TABLE.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md) と [`ROADMAP_2026_2036.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/ROADMAP_2026_2036.md) を参照してください。
