<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg_risc_banner.svg" width="680" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

Open-source SystemVerilog processor IP cores, SoCs, and ISA specs built from scratch, compatible with patent-expired ARMv6 / ARMv7.  
Compile directly with standard `arm-none-eabi-gcc` — verified on Zynq-7020 and XSIM/QEMU across FreeRTOS and 2–8 CPU ultra.NANO SMP.

**English** · [简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.zh.md) · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)
[![SoC CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC/actions/workflows/ci.yml)

</div>

> Disclaimer: Independent open-source project unaffiliated with Arm Limited. Processor cores are named Leg Radix and implement only patent-expired features.  
> Unified Profiles: `Legv6Embedded` (v6-M) · `Legv6Max` (v6 MPCore) · `Legv7Embedded` (v7-M) · `Legv7Realtime` (v7-R) · `Legv7Max` (v7-A).

---

> Linux-Ready VMM/MMU behavior tests (no full kernel boot)

## Repositories

| Repository | Scope | Overview |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | 10 CPU cores, 3 interconnects (incl. LegSLC) & QEMU lockstep (Max9Ultra est. 5.36 CM/MHz · FP64 nbody 1.024 IPC · CVA6 comparison) |
| [**Leg-RISC-Open-Source-Project-SoC**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) | SoC & Systems | 2–8 CPU ultra.NANO SMP, AMP SoCs, firmware & FPGA projects |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA & Tools | Leg v6/v7 specifications, patent audit & zero-dependency assembler CLI |

---

## Where to Start

- **Core RTL & manuals**: visit [IP repo](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) and run `make sim` / `make lint` / `make lockstep`.
- **Multi-core systems & FPGA boards**: visit [SoC repo](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-SoC) and run `python prepare.py`.
- **Patent table & 10-year roadmap**: see [ISA repo](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA).

---

People own architecture decisions, patent review and sign-off. AI assists with RTL, test vectors and documentation in three languages. Results rely on QEMU lockstep, Verilator / XSIM simulations, synthesis or board reports.

[Compatibility](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/COMPATIBILITY.md) · [Contributing](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/CONTRIBUTING.md)
