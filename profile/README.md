<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="210" alt="Leg RISC Open Source Project Logo" />

# Leg RISC Open Source Project Working Group

### 原生 · 净室（Clean-Room）的 Leg 指令集、处理器 IP 核与开源软硬件生态
*Native, Clean-Room Leg Instruction Set Architecture, Processor IP Cores & Open Ecosystem*

[![ISA Repo](https://img.shields.io/badge/ISA_&_Toolchain-Leg_v7-16A34A)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)
[![IP Cores Repo](https://img.shields.io/badge/Processor_IP_Cores-Embedded3_%7C_RT4_%7C_Max9-2563EB)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP)
[![Patent Baseline](https://img.shields.io/badge/Patent_Epoch-2026--12-D97706)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md)
[![License](https://img.shields.io/badge/License-Apache--2.0_%2F_CC--BY--4.0-7C3AED)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/LICENSE)

</div>

---

## 工作组使命

**Leg RISC Open Source Project** 致力于构建一套**原生、100% 净室（Clean-Room）正向设计**的开放指令集（Leg ISA）、可综合处理器 IP 核与配套软硬件工具生态：

- **原生净室实现**：从微操作定义（`LegUop`）、前端变长译码器、乱序/双发射调度管线到总线与中断外设全部从零独立正向实现，不夹带任何受限闭源微架构代码或第三方未到期专利电路；
- **生态二进制兼容**：`Leg v7` 在指令编码与系统编程模型上兼容已过保护期的 ARMv7 生态，可直接运行标准 `arm-none-eabi-gcc` 编译的裸机固件、FreeRTOS 与 Linux 软件栈；
- **法定专利纪元门控**：严格核算专利申请日 + 20 年 + USPTO PTA 补偿天数，已失效技术直接纳入基线，未到期扩展按 **2026–2036 十年路线图**逐年解锁。

> **独立性声明**：本工作组与 Arm Limited 无任何关联，不使用受保护的第三方商标命名任何模块或产品。

---

## 工作组仓库矩阵

```mermaid
flowchart LR
    WG["Leg RISC Open Source Project<br/>项目工作组"] --> ISA["Leg-RISC-Open-Source-Project-ISA<br/>指令集规范 · 专利表 · 路线图 · 工具链"]
    WG --> IP["Leg-RISC-Open-Source-Project-IP<br/>原生净室处理器 IP 核 · SoC · 实板验证"]
    ISA --> E3["Embedded3 (v7-M 级)"]
    ISA --> R4["RT4 (v7-R 级双发射)"]
    ISA --> M9["Max9 (v7-A 级乱序双发射)"]
    E3 & R4 & M9 --- IP
```

| 仓库 | 职责定位 | 核心交付物 | 当前版本 |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | **指令集架构与软件生态** | `Leg v7` 三大 Profile 规范、2026–2036 十年“架构捡垃圾”路线图、47 项专利期满数据库（MD/CSV/JSON）、零依赖汇编/反汇编与专利门控审计 CLI | **`Leg2026-4`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | **原生净室处理器 IP 核与 SoC** | 厂商中立 SystemVerilog-2012 处理器核（`Embedded3` / `RT4` / `Max9`）、QEMU 逐指令锁步套件、FreeRTOS / Linux 实板验证平台 | **`Leg2026-1`**<br>*(实板闭环验收中)* |

---

## 原生净室处理器 IP 核一览

| IP 核代号 | 对应指令集配置 | 原生净室微架构 | 理论峰值 IPC | 实测算子持续 IPC | 操作系统与实板进展 |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **`Embedded3`** | `Legv7Embedded` | 3 级哈佛单周期访存管线 + `IT` 谓词 + `LegVIC` 优先级中断控制器 | `1.000` | **`0.879 IPC`** | Mizar Z7 (`xc7z020`) 实板通过；未修改版 **FreeRTOS V11.1.0** 三任务百万拍验收通过 |
| **`RT4`** | `Legv7RT` | 顺序双发射超标量 + 零等待 `ITCM`/`DTCM` + 8 区 `PMSAv7` MPU + 独立 `FIQ` 寄存器组 | `2.000` | **`1.602 IPC`** | Mizar Z7 (`xc7z020`) 实板通过；CoreMark / 嵌套 FIQ / WCET 验收推进中 |
| **`Max9`** | `Legv7Max` | 乱序双发射（Tomasulo RAT + 8 项双退休 ROB + 4 执行管道）+ `gshare` 预测 + 二级硬件 PTW `VMSAv7` MMU + `VFPv3-D16` | `2.000` | **`1.918 IPC`** | 仿真与虚拟内存页表验证通过；单核 FPGA 裁剪与 Zynq DDR3 Linux 引导子系统验证中 |

---

## 2026–2036 十年生态演进概览

```mermaid
flowchart LR
    V0["v7.0 (2026)<br/>Thumb-2/IT · VFPv3 · MMU"] --> V1["v7.1 (2027–28)<br/>非阻塞 D$ · 硬件尾链"] --> V2["v7.2 (2029–30)<br/>I$ 预译码 · SIMD 交织 · DSP"] --> V3["v7.3 (2031–32)<br/>128b SIMD 重排 · HVC · LPAE"] --> V4["v7.4 (2033–34)<br/>异构多簇一致性 · Walk-Cache"] --> V5["v7.5 (2035–36)<br/>融合 VFMA · 嵌套双阶段虚拟化"]
```

- **版本与提交规范**：所有工作组仓库统一采用 **`Leg<年份>-<当年序号>`**（如 `Leg2026-1`、`Leg2026-2`）记录每一次正式演进。
- **参与贡献**：提交新指令或 IP 模块前请先核对 [`CORE_PATENT_EXPIRATION_TABLE.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md) 与 [`CONTRIBUTING.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/CONTRIBUTING.md)。
