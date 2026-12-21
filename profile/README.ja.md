<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg_risc_banner.svg" width="680" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

特許期限切れの ARMv6 / ARMv7 と互換性を持つ、ゼロから設計したオープンソース SystemVerilog IP Cores・SoC・ISA 仕様です。  
標準 `arm-none-eabi-gcc` でビルドでき、Zynq-7020 実機および XSIM/QEMU で FreeRTOS・2–8 コア大小核 SMP を検証済みです。

[简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.md) · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · **日本語**

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)
[![SoC CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml)

</div>

> 免責事項：本プロジェクトは Arm Limited とは無関係の独立プロジェクトです。  
> 統一プロファイル名：`Legv6Embedded`（v6-M） · `Legv6Max`（v6 MPCore） · `Legv7Embedded`（v7-M） · `Legv7Realtime`（v7-R） · `Legv7Max`（v7-A）。

---

> Linux-Ready VMM/MMU 動作検証（カーネル全体の起動は未検証）

## リポジトリ一覧

| リポジトリ | 役割 | 概要 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | 10 CPU コア・3 相互接続（LegSLC 含む）・QEMU ロックステップ（Max9Ultra 推定 5.36 CM/MHz・FP64 nbody 1.024 IPC・CVA6 比較付） |
| [**Leg-RISC-Open-Source-Project-SoC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) | SoC・システム | 2–8 コア大小核 SMP、異種 AMP、ファームウェア、FPGA 実機工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA・ツール | Leg v6/v7 仕様、特許満了表、ゼロ依存アセンブラ CLI |

---

## 歩き方

- **コア RTL・マニュアル**：[IP リポジトリ](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) で `make sim` / `make lint` / `make lockstep`。
- **マルチコア SoC・実機**：[SoC リポジトリ](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) で `python prepare.py`。
- **特許満了表・10 年ロードマップ**：[ISA リポジトリ](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) を参照してください。

---

設計判断、特許確認、検証結果の承認は人が担当します。RTL、テストベクトル、3 言語の文書作成には AI を活用します。結果の根拠は QEMU ロックステップ、Verilator / XSIM、合成または実機の報告です。

[Compatibility](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/COMPATIBILITY.md) · [Contributing](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/CONTRIBUTING.md)
