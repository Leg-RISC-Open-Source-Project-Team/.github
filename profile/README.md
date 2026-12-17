<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

一套从零编写的开源 SystemVerilog 处理器核与指令集，兼容已过专利期的 ARMv6 / ARMv7。  
直接用标准 `arm-none-eabi-gcc` 编译，已在 Zynq-7020 上实板跑通原版 FreeRTOS 和 Linux。

**简体中文** · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

</div>

> 独立声明：本项目与 Arm Limited 无关；处理器统一命名为 Leg Radix，所有特性均基于已到期专利实现。

---

## 仓库列表

| 仓库 | 定位 | 主要内容 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | 硬件 IP 核 | 7 款处理器核、2 款多核互联与实板工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | 指令集与工具 | Leg v6/v7 规范、专利到期表与汇编工具 |

---

## 已开源 IP

### 处理器核

| 代号 | 架构定位 | 核心特点 | 验证状态 |
| :--- | :--- | :--- | :--- |
| [**Radix-Embedded0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0) | v6-M (M0) | 3 级极简管线 + 32-IRQ | Zynq-7020 实板通过（FreeRTOS 通过） |
| [**Radix-Embedded0Plus**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus) | v6-M (M0+) | 2 级管线 + 1 拍快口 + MPU | Zynq-7020 实板通过（双核仿真 1.65 IPC） |
| [**Radix-Embedded3**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) | v7-M (M3) | 3 级哈佛 + 硬件除法 | Zynq-7020 单/四核实板通过（FreeRTOS 通过） |
| [**Radix-RT4**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-rt4) | v7-R (R4) | 顺序双发 + TCM + 独立 FIQ | Zynq-7020 实板通过（CoreMark 3.92） |
| [**Radix-Max0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0) | v6 SMP (MPCore) | 1–4 核一致 SMP + MMU + VFP | Zynq-7020 实板通过（4 核 OS 2.96 IPC） |
| [**Radix-Max0Performance**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance) | v7-A (A7 级) | 受限双译 + 部分双发 + MMU | 仿真通过（A7 锁步 99.99%，双核 1.84 IPC） |
| [**Radix-Max9**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max9) | v7-A (A9 级) | 乱序双发 + MMU + VFPv3 | Zynq-7020 实板通过（1.92 IPC，Linux VMM） |

### 多核互联

| 代号 | 定位 | 核心特点 | 验证状态 |
| :--- | :--- | :--- | :--- |
| [**LegFabric-MC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc) | 2–8 核共享互联 | 4 体交织 SRAM + 原子锁 + IPI | Zynq-7020 4 核 E3 实板通过 |
| [**LegSCU**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu) | 1–8 核一致性 SCU | 1 拍 D$ 侦听失效 + 全局独占监控 | 仿真通过（4 核 4,540 次侦听） |

---

## 怎么逛仓库

- 想看 **FreeRTOS 实板工程**：进 IP 仓库的 [`cores/radix-embedded3/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) 或 [`cores/radix-embedded0plus/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus)。
- 想看 **多核互联与 SMP**：进 [`cores/leg-scu/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu)、[`cores/leg-fabric-mc/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc) 或 [`cores/radix-max0-performance/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance)。
- 想查 **专利到期表与十年路线图**：进 ISA 仓库的 [`CORE_PATENT_EXPIRATION_TABLE.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md) 与 [`ROADMAP_2026_2036.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/ROADMAP_2026_2036.md)。
