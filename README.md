**English** | [Italiano](README.it.md)

# SML_MOTION_LAYER

**A license-free motion layer for CiA402 drives — CoDeSys 3.5 & TwinCAT 3, pure IEC 61131-3 Structured Text.**

Control EtherCAT servo/stepper drives that speak the **CiA402** profile (homing, profile position/velocity,
jog, cyclic-synchronous position with a jerk-limited online trajectory generator) **entirely in Structured Text** —
one function block per axis, commanded through a data struct *or* an interface. No vendor motion runtime underneath.

> **Built on two existing projects:** the CiA402 execution FBs of
> **[OpenSML](https://github.com/feecat/opensml)** (feecat) — of which SML is a derivative, hence GPL-3.0 — and the
> architectural pattern of **[PLC_MOTION_LAYER](https://github.com/haud-ba/PLC_MOTION_LAYER)** (haud-ba).
> See [Origin & credits](#origin--credits).

![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)
![Platform](https://img.shields.io/badge/PLC-CoDeSys%203.5%20%7C%20TwinCAT%203-informational)
![Language](https://img.shields.io/badge/IEC%2061131--3-Structured%20Text-orange)
![Field record](https://img.shields.io/badge/execution%20FBs-3%20machines%20%C2%B7%206%20axes%20in%20production-success)
![Status](https://img.shields.io/badge/layer%20on%20top-simulation--tested-yellow)

> **Pre-release `v1.0.0-rc.2`.** Verified only against a drive emulator: `v1.0.0` waits for the first tests on a real axis.
> This pre-release is **source only**: build the library from `library/src` ([`library/README.md`](library/README.md)).
> Sources are Structured Text exports (`.txt`): [`docs/IMPORT_CHECKLIST.md`](docs/IMPORT_CHECKLIST.md).

---

## 💡 No axis/motion license required

This is the headline. SML implements the **CiA402 drive state machine** and the **motion profiles** itself, in
plain IEC 61131-3 ST, commanding the drive **directly over the EtherCAT process image** (PDOs). Therefore:

- **CoDeSys** — you do **not** need **SoftMotion** (the paid, often per-axis motion add-on).
- **TwinCAT** — you do **not** need **TF5000 TC3 NC PTP** (the PLCopen `MC_*` motion library).

You keep only what you already have: the standard **PLC runtime** and an **EtherCAT master**. Motion — the part that
normally costs a license — lives in this open-source code.

> Honest scope: a base PLC-runtime license and the fieldbus still apply as usual on your platform. The point is that
> **no *motion* option** is needed. And, as with any motion code, **you are responsible for validating it on your own
> hardware and for machine safety** — see [Maturity & safety](#maturity--safety).

---

## Why you might want it

- **License-free motion** on both CoDeSys and TwinCAT (see above).
- **One entry point per axis** — `FB_AxisCtrl`: a command enum (`eCmd`) plus a clean `Ctrl / Data / State / Info`
  data contract. It's a **superset** of the classic profile FBs: PP/PV/Jog **and** CSP+OTG, **status decoding**
  and **touch-probe** all in one block.
- **Two ways to command it**, use whichever fits your style: a **data struct** (great for HMI/recipe-driven code) or
  an **interface** `I_Axis` (great for high-level coordinators).
- **Portable** — the *same* ST runs on CoDeSys and TwinCAT; only the I/O mapping to the drive differs.
- **Unified status model** — an `E_PROGRESS` progress enum and a combined `E_AXIS_STATE` so reading "where is this
  axis" is one field, not a scavenger hunt across flags.
- **Multi-axis by design** — an `ARRAY[1..MAX_AXIS]` orchestrated by one `MAIN`; scale by changing a single constant.
- **Bus-agnostic MAPPING layer** (UNION-based) to expose axis Ctrl/State over a fieldbus or ADS with a fixed-size raw
  image — optional, off by default.
- **Simulate without hardware** — test benches drive a CiA402 emulator, so you can bring the logic up before wiring.
- **Library + application split** — a reusable `library/` (namespace `SML`) and an `application/` template with a
  real, worked **2-axis example machine**.

---

## Architecture

```
   YOUR APPLICATION   (writes Ctrl + Data, reads State + Info)
        │
        ▼
   MAIN  ──►  FOR n := 1..MAX_AXIS ──►  GVL_AXIS.Control[n]  (FB_AxisCtrl)
                                             │  drives the CiA402 leaf FBs
                                             ▼
        Power / Reset / Home / ProfilePosition / ProfileVelocity /
        Jog / Stop / Status / Diagnostics / TouchProbe / CSP+OTG
                                             │
                                             ▼
   GVL_AXIS.Axis[n]  (OpenSML_Axis = CiA402 PDO image)  ──►  EtherCAT DRIVE
```

---

## Usage in 30 seconds

Command axis 1 through the **data struct**:

```pascal
// Enable, then home (issue commands as the axis becomes ready)
GVL_AXIS.Ctrl[1].eCmd := AXIS_ENABLE;
GVL_AXIS.Ctrl[1].eCmd := AXIS_HOME;

// Absolute move: go to 250.0 units at 100.0 units/s
GVL_AXIS.Data[1].lrTargetPosition := 250.0;
GVL_AXIS.Data[1].lrVelocity       := 100.0;
GVL_AXIS.Ctrl[1].eCmd             := AXIS_MOVE_ABS;

// Read where it is
IF GVL_AXIS.State[1].eProgress = PROGRESS_DONE THEN
    // move finished — GVL_AXIS.Info[1].lrActualPosition is at target
END_IF
IF GVL_AXIS.State[1].xError THEN
    GVL_AXIS.Ctrl[1].eCmd := AXIS_RESET;
END_IF
```

Or the exact same move through the **interface** `I_Axis`:

```pascal
GVL_AXIS.Itf[1].Enable();
GVL_AXIS.Itf[1].Home();
GVL_AXIS.Itf[1].MoveAbsolute(lrPosition := 250.0, lrVelocity := 100.0);
```

Continuous velocity, and a jerk-limited following move (CSP + OTG):

```pascal
GVL_AXIS.Data[1].lrVelocity := 80.0;                  // signed
GVL_AXIS.Ctrl[1].eCmd       := AXIS_MOVE_VELOCITY;

GVL_AXIS.Itf[1].MoveFollow(...);               // CSP with online trajectory generator
```

Commands (`eCmd`): `AXIS_ENABLE`, `AXIS_DISABLE`, `AXIS_RESET`, `AXIS_HOME`, `AXIS_MOVE_ABS`, `AXIS_MOVE_REL`,
`AXIS_MOVE_VELOCITY`, `AXIS_JOG_POS`, `AXIS_JOG_NEG`, `AXIS_MOVE_CSP`, `AXIS_STOP`.

Full variable list: [`docs/API_Reference.md`](docs/API_Reference.md). Command/usage guide:
[`docs/MANUALE_SML.md`](docs/MANUALE_SML.md).

---

## Repository layout (two levels)

| Folder | What's in it |
|---|---|
| **`library/`** | reusable core (enums, DUTs, `I_Axis`, `FB_AxisCtrl`, CiA402 leaf FBs, functions, OTG) — [README](library/README.md) |
| **`application/`** | machine template that references the library — [README](application/README.md) |
| `application/src/` | `GVL_App` (`MAX_AXIS`), `GVL_AXIS`, `MAIN`, MAPPING, optional I/O bridge |
| `application/examples/` | `FB_AxisCycleDemo`, `PLC_APP` (the 2-axis machine) |
| `application/tests/` | simulation benches (CiA402 emulator) |
| `docs/` | [API reference](docs/API_Reference.md), manual, I/O linking guide, import checklist, [hardware test protocol](docs/HARDWARE_TEST.md), design note |
| `binaries/` | where compiled libraries go, none in this pre-release — [README](binaries/README.md) |

---

## Getting started

1. Build the **library** for your platform from the sources ([`library/README.md`](library/README.md)), install it and add
   it to your project ([`binaries/`](binaries/README.md)).
2. Create the three objects of the [starter application](application/starter/README.md) and set `GVL_App.MAX_AXIS`.
3. Put `MAIN` in a cyclic task.
4. Map `GVL_AXIS.Axis[n]` to the drive PDOs — see [`docs/GUIDA_IO_Linking.md`](docs/GUIDA_IO_Linking.md).
5. Command with `GVL_AXIS.Ctrl[n].eCmd := ...` and read `GVL_AXIS.State[n]` / `Info[n]`.

**Try it without a drive:** with the library installed, create `FB_CiA402_Emu` and `PRG_LevelB_Test` from
`application/tests/` and call `PRG_LevelB_Test` in a 1 ms task instead of `MAIN`. The bench enables a simulated axis, moves
it in CSP, jogs and stops it: at the end `xTestPassed` is TRUE. On CoDeSys the benches need unqualified access to the
library: see [`binaries/`](binaries/README.md).

**Before the first motion on a real drive** follow the [hardware test protocol](docs/HARDWARE_TEST.md).

---

## Worked example — `application/examples/PLC_APP`

Not a hello-world: this is one of the three production machines mentioned above, simplified down to two axes and
stripped of everything site-specific.

A 2-axis measure-and-sort machine:

- **Axis 1** = a continuously rotating belt (velocity mode) with **touch-probe**;
- **Axis 2** = a positioner.

Cycle: home once → measure each piece via touch-probe between "photocell covered" and "photocell cleared" → if the
piece is **out of tolerance**, a **non-blocking reject** (belt keeps running, the piece is ejected and counted by a
parallel tracker, and the **next piece is already entering** — pipelined) → if **good**, axis 2 goes to +400 then
back to 0 while the belt restarts → **standby** with timeout (re-home with a command, resume on an external signal).
Clean machine I/O in and out. Details in [`docs/MANUALE_SML.md`](docs/MANUALE_SML.md) (Appendix B).

---

## Maturity & safety

This repository holds two layers with very different track records, and the difference is worth stating plainly.

- **The CiA402 execution FBs have field hours.** This motion code (the CiA402 state machine, homing, profile
  position, profile velocity, jog, touch probe) has been running for years on three machines built around a
  **Beckhoff CX8190** driving **six Delta brushless drives over EtherCAT**. TwinCAT NC PTP needs an EtherCAT
  master with **Distributed Clocks**, which that controller does not provide, so the NC was never an option and the
  motion had to live in the PLC code. (Beckhoff makes the same point when introducing `Tc3_DriveMotionControl`,
  whose stated use case is a controller without Distributed Clocks.)
- **The layer on top is new, and simulation-tested.** `FB_AxisCtrl`, the `Ctrl / Data / State / Info` contract,
  `I_Axis`, the multi-axis array and the MAPPING layer are the reorganization of that field code into a reusable
  library. They compile in CoDeSys 3.5 and TwinCAT 3 (build 4026) and, on both, run against a CiA402 emulator in the
  test benches with the same results, but they have not yet moved a real machine.
- **Only one drive family has been exercised.** The field record is on Delta drives. Vendors differ on homing
  methods, touch-probe behaviour and scaling, so expect some adjustment on other hardware, and please report what
  you find.
- **Motion control is safety-relevant.** This code moves real hardware. **Validate every function on your own
  drive**, keep a hardware **STO / emergency-stop** path independent of this logic, and respect the machinery safety
  rules that apply to you. The license disclaims warranty (GPL-3.0, "as is").

Feedback, issues and real-world reports are very welcome. There is an issue template specifically for reports from
real hardware, and at this stage those are the most useful thing anyone can send.

---

## Origin & credits

This project stands openly on two shoulders, and it was built with the help of an AI assistant. None of that is hidden:

- **[OpenSML](https://github.com/feecat/opensml)** (feecat) — the "SoftMotion Light" CiA402 execution FBs this layer
  drives. SML is a **derivative of OpenSML**, which is why this repo is **GPL-3.0** (see [License](#license)).
- **[PLC_MOTION_LAYER](https://github.com/haud-ba/PLC_MOTION_LAYER)** (haud-ba) — the **architectural pattern**
  (Ctrl/State/Info/Data contract, combined progress state, per-axis FB, array orchestration, UNION mapping) was
  extracted from this TwinCAT NC/PLCopen project and re-applied on top of SML.
- **AI-assisted development.** The design extraction, the porting to SML, the multi-axis and MAPPING layers, the
  example machine and this documentation were produced in collaboration with **Anthropic's Claude**. A human reviewed
  and directed the work; the AI wrote and refactored code and docs under that direction. The value on offer is the
  *integration* — a coherent, license-free motion layer for two runtimes — not a claim of hand-crafted novelty.

So: what's new here is putting OpenSML's execution FBs behind PLC_MOTION_LAYER's contract, on both CoDeSys and TwinCAT,
with no motion license. The OTG (`FB_S7RTT_OTG`) and any vendor libraries keep their own licenses.

---

## License

**GPL-3.0** — see [`LICENSE`](LICENSE). Because SML derives from OpenSML (GPL-3.0), the whole work is GPL-3.0 by
copyleft (a permissive license would not be compatible, and a closed compiled-library redistributed to third parties
would violate the GPL).

> Copyright (C) 2024-2026 Massimo Confalonieri. This is free software; you can redistribute it and/or modify it under
> the terms of the GNU General Public License version 3 as published by the Free Software Foundation.
