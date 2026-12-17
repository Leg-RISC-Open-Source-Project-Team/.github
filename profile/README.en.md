<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="180" alt="Leg RISC Logo" />

# Leg RISC Open Source Project

Open-source SystemVerilog processor IP cores and ISA specifications built from scratch, compatible with patent-expired ARMv6 / ARMv7.  
Compile directly with standard `arm-none-eabi-gcc` — verified on Zynq-7020 FPGA running unmodified FreeRTOS and Linux.

[简体中文](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.md) · **English** · [日本語](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![IP CI](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml/badge.svg)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/actions/workflows/ci.yml)

</div>

> Disclaimer: Independent open-source project unaffiliated with Arm Limited. Processor cores are named Leg Radix and implement only patent-expired features.

---

## Repositories

| Repository | Scope | Overview |
| :--- | :--- | :--- |
| [**Leg-RISC-Open-Source-Project-IP**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) | IP Cores | Leg Radix processor cores, multi-core interconnects, heterogeneous SoCs & FPGA projects |
| [**Leg-RISC-Open-Source-Project-ISA**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA) | ISA & Tools | Leg v6/v7 specifications, patent expiration audit & zero-dependency assembler CLI |

---

## Where to Start

- **Run smoke sim in one command**: clone [`Leg-RISC-Open-Source-Project-IP`](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP) and run `make sim` or `make lint`.
- **Full IP catalog & FPGA results**: maintained as the single source of truth in the [IP repository](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP).
- **Patent table & 10-year roadmap**: see the [ISA repository](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA).
