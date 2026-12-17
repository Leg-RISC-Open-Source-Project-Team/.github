<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

特許期限切れの ARMv6 / ARMv7 と互換性を持つ、ゼロから設計したオープンソース SystemVerilog IP Cores と ISA 仕様です。  
標準 `arm-none-eabi-gcc` でそのままビルドでき、Zynq-7020 実機で純正 FreeRTOS と Linux の動作を確認済みです。

[简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.md) · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · **日本語**

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)

</div>

> 免責事項：本プロジェクトは Arm Limited とは無関係の独立プロジェクトです。プロセッサ群は Leg Radix と命名し、特許期限切れ機能のみを実装します。

---

## リポジトリ一覧

| リポジトリ | 役割 | 概要 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | Leg Radix CPU コア群、マルチコア接続、異種 SoC、実機工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA・ツール | Leg v6/v7 仕様、特許満了表、ゼロ依存アセンブラ CLI |

---

## 歩き方

- **ワンコマンド検証**：[`Leg-RISC-Open-Source-Project-IP`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) をクローンして `make sim` / `make lint` を実行してください。
- **公開済み IP 一覧と実機結果**：[IP リポジトリ](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) に一元管理しています。
- **特許満了表・10 年ロードマップ**：[ISA リポジトリ](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) をご覧ください。
