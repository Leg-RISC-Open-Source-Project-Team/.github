<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

一套从零编写的开源 SystemVerilog 处理器 IP Cores 与指令集，兼容已过专利期的 ARMv6 / ARMv7。  
直接用标准 `arm-none-eabi-gcc` 编译，已在 Zynq-7020 上实板跑通原版 FreeRTOS 和 Linux。

**简体中文** · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)

</div>

> 独立声明：本项目与 Arm Limited 无关；处理器统一命名为 Leg Radix，仅实现已到期专利特性。

---

## 仓库列表

| 仓库 | 定位 | 说明 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | 全系 Leg Radix 处理器核、多核互联、异构 SoC 与实板工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA & 工具 | Leg v6/v7 指令集规范、专利到期表与零依赖汇编工具 |

---

## 怎么逛仓库

- **一键跑通仿真**：克隆 [`Leg-RISC-Open-Source-Project-IP`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) 后直接执行 `make sim` 或 `make lint`。
- **查看全系 IP 列表与实板成绩**：统一在 [IP 仓库主页](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) 实时维护。
- **查询专利到期表与十年路线图**：见 [ISA 仓库](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)。
