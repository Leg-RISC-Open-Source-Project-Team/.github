<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="200" alt="Leg RISC Open Source Project Logo" />

# Leg RISC Open Source Project Working Group

### 原生 · 净室（Clean-Room）的 Leg 指令集、多核互联、处理器 IP 核与开源软硬件生态
*Native Clean-Room Leg ISA (v7 & Backward-Compatible v6), Multi-Core Interconnect, Processor IP Cores & Open Ecosystem*

**简体中文** · [**English**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.en.md) · [**日本語**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![ISA Repo](https://img.shields.io/badge/ISA_&_Toolchain-Leg_v7_%2B_Leg_v6_(Leg2026--8)-16A34A)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)
[![IP Cores Repo](https://img.shields.io/badge/Hardware_IPs-7_Released_Cores_%26_Interconnect_(Leg2026--9)-2563EB)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP)
[![Patent Baseline](https://img.shields.io/badge/Patent_Epoch-2026--12-D97706)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md)
[![License](https://img.shields.io/badge/License-Apache--2.0_%2F_CC--BY--4.0-7C3AED)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/LICENSE)

</div>

---

## 工作组仓库矩阵

| 仓库 | 职责定位 | 核心交付物 | 当前版本 |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | **指令集架构与软件生态** | `Leg v7`（`Legv7Max` / `Legv7Realtime` / `Legv7Embedded`）与向下兼容 **`Leg v6`（`Legv6Embedded` / `Legv6SMP`）** 规范、2026–2036 十年路线图、47 项核实专利期满库、零依赖汇编与专利门控 CLI | **`Leg2026-8`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | **原生净室处理器核与多核互联 IP** | **`LegFabric-MC`**（2–8 核共享一致性互联）+ **`Leg v7` 三核**（`Radix-Embedded3` / `Radix-RT4` / `Radix-Max9`）+ **`Leg v6` 三核**（`Radix-Embedded0` M0 / `Radix-Embedded0Plus` M0+ 单双核 / `Leg11-MPCore` 1–4 核缓存一致 SMP）及三语 TRM | **`Leg2026-9`** |

---

## 全系已开源硬件 IP 一览（7 大原生净室 IP 模块）

| IP 代号 | 架构配置 | 原生净室微架构特征 | 实测持续 / 集群吞吐 | 验证与交付状态 |
| :--- | :---: | :--- | :---: | :--- |
| **[`LegFabric-MC`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc)** | `2..8` 核互联 | 4 体轮转交织纯 LUTRAM 共享 SRAM + 全局 `LDREX`/`STREX` + 32 路硬件原子自旋锁 + IPI 门铃矩阵 | **4 核 E3 `3.298 IPC`** | **已开源 (`Leg2026-9`)**：`Radix-Embedded3` 2 核 (`1.609`) / 3 核 (`2.445`) / 4 核 (`3.298`) 与双核 M0+ 全通过 |
| **[`Radix-Embedded0`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0)** | `Legv6Embedded` (M0) | v7 兼容 3 级极简管线 + 2-bit `0xC0` 32-IRQ `LegVIC` + 单核 MCU SoC | **`0.807 IPC`** | **已开源 (`Leg2026-9`)**：`-mcpu=cortex-m0` 双模式（v7 兼容 + 严格 v6-M）嵌套中断与 CRC32 全通过 |
| **[`Radix-Embedded0Plus`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus)** | `Legv6Embedded` (M0+) | **2 级零气泡管线** + SRAM `VTOR` + **1 拍 `IOPORT` 快口** + **8 区 `PMSAv6` MPU** + RP2040 级双核 SoC | **`0.977` / 双核 `1.906 IPC`** | **已开源 (`Leg2026-9`)**：`-mcpu=cortex-m0plus` SRAM `VTOR` + MPU 精确异常恢复 + 双核快口并发全通过 |
| **[`Leg11-MPCore`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg11-mpcore)** | `Legv6SMP` (`ARM11 MPCore` 级) | **1–4 核硬件缓存一致 SMP**（`PERIPHBASE` `LegSCU` L1 D$ 跨核写侦听 + `LegDIC` 三维 `SGI`/`PPI #29` + 私有定时器）+ 二级 MMU + VFP | **4 核 `2.706 IPC`** | **已开源 (`Leg2026-9`)**：`-mcpu=mpcore -mfpu=vfp` 4 核 `1,813` 次硬件缓存侦听失效 + 1,200 次原子锁 + VFP 全通过 |
| **[`Radix-Embedded3`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3)** | `Legv7Embedded` | 3 级哈佛零等待管线 + `SDIV`/`UDIV` + 4-bit `BASEPRI` `LegVIC` | **`0.879 IPC`** | **已开源 (`Leg2026-3/9`)**：Mizar Z7 实板未修改 **FreeRTOS V11.1.0 连续 888.69 万拍零故障** + 2~4 核 SMP 就绪 |
| **[`Radix-RT4`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-rt4)** | `Legv7Realtime` | 顺序双发射超标量 + `ITCM`/`DTCM` + 8 区 `PMSAv7` MPU + 独立 `FIQ` | **`1.602 IPC`** | **已开源 (`Leg2026-7`)**：Mizar Z7 实板通过；**CoreMark `3.92`/`3.74` CM/MHz** + FreeRTOS `ARM_CRx` 通过 |
| **[`Radix-Max9`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max9)** | `Legv7Max` | 乱序双发射（Tomasulo RAT + 8 项 ROB）+ 二级 `VMSAv7` MMU + `VFPv3-D16` | **`1.918 IPC`** | **已开源 (`Leg2026-7`)**：Mizar Z7 实板 `1.918 IPC` 通过；Zynq `S_AXI_HP0` 64MB DDR3 Linux VMM 通过 |
