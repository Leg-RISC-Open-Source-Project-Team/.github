# Tested revisions

| ISA baseline | IP revision | SoC revision | Verification |
| --- | --- | --- | --- |
| Legv7Max 2026 · 01c006c | a180a31 (`Leg2026-27`) | 830c69a (`Leg2026-27`) | FP64 OoO + Radix-16 VDIV/VSQRT + 8B disambiguation (`nbody` 1.024 IPC, 7.43x), 54,287-step lockstep (`fp64_alias`), CoreMark 5.36 CM/MHz & OpenHW CVA6 GCC-14 comparison, 9/9 `ultra.NANO` SMP |
| Legv7Max 2026 · 01c006c | 1638bf7 (`Leg2026-26`) | e8155ee (`Leg2026-26`) | Full IEEE-754 VFPv3-D16 (`leg_vfp_fpu`), 54,247-step lockstep, 0-ULP hard-float `nbody`, 9/9 `ultra.NANO` SMP |
| Legv7Max 2026 · 817d63e | aefaf1a | 17f1335 | Max9 with 16 ROB entries, LegSCU and ultra.NANO mixed SMP |
| Legv7Max 2026 · f7a6c1b | 5c44907 | 1a1c55c | Historical source snapshots. That SoC lock still points to ae8e37c. |

Use the full commit in the SoC repository's `IP_REVISION` and the SHA-256
manifest in `ip-lock.json`. Run `python prepare.py` from the SoC root.
A series name alone does not identify an interface version. The Ultra read
request and response IDs widened from two bits to three in aefaf1a.
