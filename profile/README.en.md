<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

Open-source SystemVerilog processor cores and ISA specs built from scratch, compatible with patent-expired ARMv6 / ARMv7.  
Compile directly with standard `arm-none-eabi-gcc` — verified on Zynq-7020 FPGA running unmodified FreeRTOS and Linux.

[简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.md) · **English** · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

</div>

> Disclaimer: Independent open-source project unaffiliated with Arm Limited. Processor cores are named Leg Radix and implement only patent-expired features.

---

## Repositories

| Repository | Scope | Highlights |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | Hardware IPs | 7 processor cores, 2 interconnects, FPGA projects |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA & Tools | Leg v6/v7 specs, patent table, assembler CLI |

---

## Open-Source IPs

### Processor Cores

| Core | Profile | Key Features | Verification Status |
| :--- | :--- | :--- | :--- |
| [**Radix-Embedded0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0) | v6-M (M0) | 3-stage pipeline + 32-IRQ | Zynq-7020 passed (FreeRTOS passed) |
| [**Radix-Embedded0Plus**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus) | v6-M (M0+) | 2-stage + 1-cycle IOPORT + MPU | Zynq-7020 passed (Dual-core 1.65 IPC) |
| [**Radix-Embedded3**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) | v7-M (M3) | 3-stage Harvard + HW divide | Zynq-7020 1/4-core passed (FreeRTOS) |
| [**Radix-RT4**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-rt4) | v7-R (R4) | In-order dual-issue + TCM + FIQ | Zynq-7020 passed (CoreMark 3.92) |
| [**Radix-Max0**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0) | v6 SMP (MPCore) | 1–4 core coherent SMP + MMU + VFP | Zynq-7020 passed (4-core OS 2.96 IPC) |
| [**Radix-Max0Performance**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance) | v7-A (A7-class) | Partial dual-issue + MMU + VFPv3 | Sim passed (A7 lockstep 99.99%) |
| [**Radix-Max9**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max9) | v7-A (A9-class) | Out-of-order dual-issue + MMU | Zynq-7020 passed (1.92 IPC, Linux VMM) |

### Multi-Core Interconnects

| IP | Scope | Key Features | Verification Status |
| :--- | :--- | :--- | :--- |
| [**LegFabric-MC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc) | 2–8 Core Fabric | 4-bank SRAM + spinlocks + IPI | Zynq-7020 4-core E3 passed |
| [**LegSCU**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu) | 1–8 Core SCU | 1-cycle D$ snoop + exclusive mon | Sim passed (4,540 HW snoops) |

---

## Where to Start

- **FreeRTOS on FPGA**: check [`cores/radix-embedded3/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded3) or [`cores/radix-embedded0plus/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-embedded0plus).
- **Multi-Core & Coherency**: check [`cores/leg-scu/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-scu), [`cores/leg-fabric-mc/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/leg-fabric-mc), or [`cores/radix-max0-performance/`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/tree/main/cores/radix-max0-performance).
- **Patent Table & 10-Year Roadmap**: check [`CORE_PATENT_EXPIRATION_TABLE.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md) and [`ROADMAP_2026_2036.md`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/ROADMAP_2026_2036.md).
