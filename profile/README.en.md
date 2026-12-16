<div align="center">

<img src="https://raw.githubusercontent.com/Leg-RISC-Open-Source-Project-Team/.github/main/assets/leg-risc-logo.jpg" width="200" alt="Leg RISC Open Source Project Logo" />

# Leg RISC Open Source Project Working Group

### Native, Clean-Room Leg Instruction Set Architecture, Processor IP Cores & Open Ecosystem

[**简体中文**](https://github.com/Leg-RISC-Open-Source-Project-Team) · **English** · [**日本語**](https://github.com/Leg-RISC-Open-Source-Project-Team/.github/blob/main/profile/README.ja.md)

[![ISA Repo](https://img.shields.io/badge/ISA_&_Toolchain-Leg_v7-16A34A)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA)
[![IP Cores Repo](https://img.shields.io/badge/Processor_IP_Cores-Embedded3_%7C_RT4_%7C_Max9-2563EB)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP)
[![Patent Baseline](https://img.shields.io/badge/Patent_Epoch-2026--12-D97706)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/docs/CORE_PATENT_EXPIRATION_TABLE.md)
[![License](https://img.shields.io/badge/License-Apache--2.0_%2F_CC--BY--4.0-7C3AED)](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/LICENSE)

</div>

---
## Mission

**Leg RISC Open Source Project** builds a **native, 100% clean-room** open instruction set architecture (Leg ISA), synthesizable processor IP cores, and an open hardware/software ecosystem:

- **Native Clean-Room Design**: Every layer—from internal micro-ops (`LegUop`) and variable-length decoders to dual-issue / out-of-order execution pipelines, MMU/MPU, and interrupt controllers—is designed from scratch using public-domain computer architecture literature and expired patents.
- **Binary Ecosystem Compatibility**: `Leg v7` preserves binary compatibility with the patent-expired ARMv7 ecosystem, running unmodified `arm-none-eabi-gcc` bare-metal firmware, FreeRTOS, and Linux software stacks.
- **Statutory Patent-Epoch Gating**: Every instruction and microarchitectural block is audited against earliest priority/filing date + 20 years + USPTO Patent Term Adjustment (PTA). Active post-2026 extensions are blocked by toolchain/hardware gates and unlocked wave-by-wave along our **2026–2036 Roadmap**.

> **Non-Affiliation Notice**: This working group is independent and is not affiliated with, endorsed by, or sponsored by Arm Limited.

| Repository | Scope | Key Deliverables | Release |
| :--- | :--- | :--- | :---: |
| [**`Leg-RISC-Open-Source-Project-ISA`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-ISA/blob/main/README.en.md) | **ISA Spec & Toolchain** | `Leg v7` specs (`Max`/`RT`/`Embedded`), 2026–2036 Patent Roadmap, 47-patent audit DB (MD/CSV/JSON), zero-dependency assembler & patent-gate CLI | **`Leg2026-7`** |
| [**`Leg-RISC-Open-Source-Project-IP`**](https://github.com/Leg-RISC-Open-Source-Project-Team/Leg-RISC-Open-Source-Project-IP/blob/main/README.en.md) | **Native Clean-Room IP Cores** | Vendor-neutral SystemVerilog-2012 processor cores (`Radix-Embedded3` / `Radix-RT4` / `Radix-Max9`), QEMU lockstep harness, FreeRTOS & Linux FPGA platforms | **`Leg2026-7`** |

| IP Core | Profile | Native Clean-Room Microarchitecture | Peak IPC | Measured Kernel IPC | Silicon & OS Status |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **`Radix-Embedded3`** | `Legv7Embedded` | 3-stage Harvard 0-wait pipeline + `IT` block + `LegVIC` priority controller | `1.000` | **`0.879 IPC`** | **Released (`Leg2026-3`)**: Mizar Z7 silicon **8.89M cycles** unmodified **FreeRTOS V11.1.0** 14/14 PASS + Full TRM |
| **`Radix-RT4`** | `Legv7Realtime` | 2-wide in-order superscalar + 0-wait `ITCM`/`DTCM` + 8-region `PMSAv7` MPU + banked `FIQ` | `2.000` | **`1.602 IPC`** | **Released (`Leg2026-7`)**: Mizar Z7 silicon PASS (`0xA704CAFE`); **All 4 Gates PASS** (CoreMark `3.92`/`3.74` CM/MHz · FreeRTOS `ARM_CRx` · 8-reg MPU · `FIQ` `1-10` cyc) |
| **`Radix-Max9`** | `Legv7Max` | 2-wide out-of-order (Tomasulo RAT + 8-entry dual-retire ROB + 4 pipes) + `gshare` + 2-level `VMSAv7` PTW + `VFPv3-D16` | `2.000` | **`1.918 IPC`** | **Released (`Leg2026-7`)**: Mizar Z7 silicon PASS (`0xA909CAFE`, `1.918 IPC`); Zynq `S_AXI_HP0` 64MB DDR3 Linux VMM + `/init` + COW + Lazy VFP PASS (`0x4C4E5839`) |
