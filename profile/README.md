<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg_risc_banner.svg" width="680" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

一套从零编写的开源 SystemVerilog 处理器 IP Cores、SoC 与指令集，兼容已过专利期的 ARMv6 / ARMv7。  
直接用标准 `arm-none-eabi-gcc` 编译，已在 Zynq-7020 与 XSIM/QEMU 上验证 FreeRTOS 与 2–8 核大小核 SMP。

**简体中文** · [English](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)
[![SoC CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml)

</div>

> 独立声明：本项目与 Arm Limited 无关；处理器统一命名为 Leg Radix，仅实现已到期专利特性。  
> 统一架构口径：`Legv6Embedded`（v6-M） · `Legv6Max`（v6 MPCore） · `Legv7Embedded`（v7-M） · `Legv7Realtime`（v7-R） · `Legv7Max`（v7-A）。

---

> Linux-Ready VMM/MMU 行为验收（未引导完整内核）

## 仓库列表

| 仓库 | 定位 | 说明 |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | 10 款处理器核、3 款互联（含 LegSLC）与 QEMU 锁步（Max9Ultra 单轮估算 5.36 CM/MHz · FP64 nbody 1.024 IPC · 含 CVA6 同口径对照） |
| [**Leg-RISC-Open-Source-Project-SoC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) | SoC & 系统 | 2–8 核大小核 SMP、异构 AMP、固件与板级工程 |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA & 工具 | Leg v6/v7 规范、专利到期表与零依赖汇编工具 |

---

## 怎么逛仓库

- **核级验证与手册**：进 [IP 仓库](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) 执行 `make sim` / `make lint` / `make lockstep`。
- **多核系统与实板工程**：进 [SoC 仓库](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) 执行 `python prepare.py` 后跑 `ultra.NANO` / `RT4+E3` 回归。
- **专利到期表与十年路线图**：见 [ISA 仓库](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)。

---

架构取舍、专利核验和验收由人负责。AI 协助编写 RTL、测试向量和三语文档。验证结论以 QEMU 锁步、Verilator / XSIM 仿真、综合或实板报告为准。

[Compatibility](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/COMPATIBILITY.md) · [Contributing](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/CONTRIBUTING.md)
