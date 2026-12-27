**English** | [Italiano](HARDWARE_TEST.it.md)

# SML: test protocol on a real drive

Tests to run on a real axis, in order of increasing risk. If a test fails, stop: the following ones rely on it. Outside
this protocol the library is verified only against a CiA402 emulator.

> **Safety.** You need a **hard-wired STO, independent of the PLC**, within reach and tested before you start.
> Run the first tests with the motor disconnected from the load. A vertical axis also needs a mechanical lock.
> `Ctrl.xEmergencyStop` is a software command: it does not replace the STO.

## 1. Test data

| Item | Value |
|---|---|
| Library commit | |
| PLC, runtime and version | |
| Drive, motor, firmware | |
| Task period / `Ctrl.CycleTime` | |
| Counts per motor revolution, units per revolution | |
| `Scale` / `VelocityScale` / `AccelerationScale` | |
| Homing method (0x6098) | |
| Stop options (0x605A, 0x605B, 0x605C) | |
| `EnableTimeout` / `ModeTimeout` / `HomeStallTimeout` (0 = default), time the drive takes to enable | |

## 2. Preparation, without power

- [ ] **P1 STO**: tested, removes torque without going through the PLC.
- [ ] **P2 Limits in the drive**: low maximum velocity (0x607F or 0x6080), torque and following error window (0x6065),
      set **in the drive**. They also protect you from a wrong scale.
- [ ] **P3 PDO**: required 0x6040, 0x6060, 0x607A, 0x6081, 0x60FF, 0x6083, 0x6084 as outputs and 0x6041, 0x6061, 0x6064,
      0x606C as inputs. Recommended 0x603F and 0x60F4; 0x607C for homing; 0x60B8, 0x60B9, 0x60BA, 0x60BB for the touch
      probe. Linking: [GUIDA_IO_Linking](GUIDA_IO_Linking.md). With the bridge: `GVL_IO.IO_LINK_ENABLE := TRUE`.
- [ ] **P4 Time**: `Ctrl.CycleTime` equal to the real task period. For CSP: Distributed Clocks active and drive
      interpolation period (0x60C2) equal to the cycle.
- [ ] **P5 Reading**: drive in OP, no command. Turn the shaft one revolution by hand: `Info.lrActualPosition` changes by
      the expected units, with the expected sign. Write down the StatusWord at rest.

### P6. Drive units: before any motion

Look up the units of these objects in the drive manual. Not every vendor uses counts/s and counts/s².

| Object | Use | Unit in the manual |
|---|---|---|
| 0x6081 | velocity in PP | |
| 0x60FF | velocity in PV and jog | |
| 0x606C | actual velocity | |
| 0x6083 / 0x6084 | ramps in PP, PV and jog | |

- counts/s and counts/s²: leave `VelocityScale` and `AccelerationScale` at 0.
- Velocity in 0.1 rpm: `VelocityScale := 600 / (units per motor revolution)`.
- 0x6081 and 0x60FF in different units: the library has **one** `VelocityScale`. Change it with the axis at rest between
  PP and PV, and report it.
- **Ramps in milliseconds** (time to reach a rated speed): they are not an acceleration and no scale converts them. Set
  `AccelerationScale := 1.0` and write the ms into `lrAcceleration` / `lrDeceleration` for PP, PV and jog. For CSP write
  `lrAcceleration` in units/s² again. Without this, the ramp of `AXIS_STOP` can also last minutes.

- [ ] With the chosen values, work out by hand the numbers that will reach the drive. In A2 compare them with `Axis[n]`.

## 3. Rules during the tests

- One axis only, `Ctrl.xSimulation := FALSE`, commands written online in `GVL_AXIS.Ctrl[n]` and `GVL_AXIS.Data[n]`.
- Write `Data` before `eCmd`. To repeat the same command go through `AXIS_NULL`.
- To change mode with the axis moving, go through `AXIS_STOP` and wait for `State.xDone`. See the known limits in section 7.
- Record: ControlWord, StatusWord, requested and displayed mode, `Target_Position`, actual position and velocity, `eCmd`,
  `State.eState`, `State.DiagCode`.
- Choose **V** (low velocity, about 5% of rated) and **S** (short, safe travel).

## 4. Tests without motion

| # | Action | Expected | Result |
|---|---|---|---|
| A1 | `AXIS_ENABLE` | `eState` 306, `Info.xEnabled` TRUE, axis holding torque and still, no jerk | |
| A2 | Set `Data` for a travel S at velocity V, without the command | no motion; the numbers worked out in P6 are small compared with the limits of P2 | |
| A3 | `AXIS_DISABLE` with the axis at rest | `eState` 206, torque removed | |
| A4 | `AXIS_ENABLE`, then `Ctrl.xEmergencyStop := FALSE` with the axis at rest | `Info.xEnabled` FALSE. Write down the StatusWord and **bit 5** while bit 6 is 1 | |
| A5 | `Ctrl.xEmergencyStop := TRUE` | the drive enables again by itself and stays still | |
| A6 | Axis enabled and at rest: open the STO | torque removed; if the drive goes into fault, `State.xError` TRUE and `DiagCode` 10 or 11 | |
| A7 | Close the STO, `AXIS_RESET` | after about 500 ms the fault is gone, drive **still disabled** if it was in fault | |
| A8 | `AXIS_ENABLE` | `eState` 306, no jerk | |

## 5. Motion tests

| # | Action | Expected | Result |
|---|---|---|---|
| B1 | `AXIS_JOG_POS` at V for 1 s, then `AXIS_STOP` | right direction, stops within the expected ramp, `eState` 706 only at rest | |
| B2 | As B1 for 5 s, timing the travel | travel / time = V, `Info.lrActualVelocity` = V. If not, fix `VelocityScale` | |
| B3 | `AXIS_JOG_NEG`, then `AXIS_STOP` | as B1, opposite direction | |
| B4 | `AXIS_ENABLE` after the stop | the axis does **not** start again | |
| B5 | `AXIS_HOME` | `eState` 406, `Info.xHomed` TRUE, position consistent with `HomeOffset` | |
| B6 | `AXIS_NULL`, then `AXIS_HOME` again | homing really runs again, DONE only at the end | |
| B6a | Start a homing that needs travel, then `AXIS_STOP` halfway; `AXIS_NULL`; again with `AXIS_JOG_POS` instead of `AXIS_STOP` | the drive stops homing (bit 4 cleared), no error, `Info.xHomed` FALSE (or unchanged if a homing had already completed). Then B5 again | |
| B7 | `AXIS_MOVE_ABS` to S, `AXIS_NULL`, then `AXIS_MOVE_ABS` to 0 | `eState` 506 on position, correct ramps | |
| B8 | `AXIS_MOVE_REL` of S/4, four times (with `AXIS_NULL` in between) | final position S, no drift | |
| B9 | `AXIS_MOVE_ABS`, `AXIS_STOP` halfway, then `AXIS_ENABLE` | stops and does **not** resume toward the old target | |
| B10 | `AXIS_MOVE_REL` after B9 | starts from the stop position | |
| B11 | `AXIS_MOVE_VELOCITY` at +V, then `lrVelocity := -V` | `eState` 606 at speed, ramped reversal | |
| B11a | `AXIS_MOVE_VELOCITY` at +V, then `AXIS_MOVE_REL` of S while moving | the axis reaches the target, no error. Write down how much it slows during the mode switch, and 0x605C | |
| B12 | `AXIS_STOP`, then `AXIS_ENABLE` | at rest, does not start again | |
| B13 | **Jog away from the position where the axis was enabled, `AXIS_STOP`, then `AXIS_MOVE_CSP`** to a near target | starts from the actual position, **no jump** | |
| B14 | `AXIS_MOVE_CSP` to S, new target during the move | continuous motion, no overshoot, `Info.xInPosition` only on the target | |
| B15 | Lower `lrVelocity` during a CSP move | ramps to the new limit | |
| B16 | `AXIS_STOP` during a CSP move, then `AXIS_ENABLE` | ramps to zero, does not move back. Repeat with `AXIS_NULL` instead of `AXIS_STOP`: same ramp | |
| B17 | CSP, `AXIS_STOP`, then `AXIS_MOVE_ABS` | mode change at rest, no jump | |
| B18 | Touch probe: rising and falling edge at velocity V | repeatable captured positions, `Info.xTouchProbeDoneR` / `DoneF` | |
| B19 | Touch probe armed with no edge | `Info.xTouchProbeError` after 5 s; the motion does not stop | |

## 6. Fault tests

At velocity V, with free travel in both directions.

| # | Action | Expected | Result |
|---|---|---|---|
| C1 | `Ctrl.xEmergencyStop := FALSE` during a jog, then TRUE **with the jog still written**. Keep a hand on the STO | stops with the quick stop ramp of the drive; on release it enables again but does **not** move until `eCmd` changes | |
| C2 | Reduce the following error window (0x6065) until the error trips, in PP | error, axis at rest, `State.xError` stays until `AXIS_RESET` | |
| C3 | A motion command while the error is active | no motion | |
| C4 | `AXIS_RESET`, `AXIS_ENABLE`, `AXIS_MOVE_ABS` | the axis works again | |
| C5 | Axis at rest and enabled: unplug the EtherCAT cable | the drive removes torque by itself. Write down what `State` shows | |
| C6 | **Write `AXIS_DISABLE`**, plug it back, wait for OP, then `AXIS_RESET`, `AXIS_ENABLE` | no motion when it comes back; the axis enables again | |
| C7 | Repeat C5 and C6 during a jog at V | the drive stops by itself; write down stopping distance and time | |

## 7. Known limits

- **The library does not see a lost network.** Without communication the inputs can keep their last value, and `State` can
  look healthy. The application must check the slave state (`WcState` and `State` in TwinCAT) and write `AXIS_DISABLE` when
  it is not valid.
- **Releasing `xEmergencyStop` enables the drive again**, with torque but no motion: a motion command left in `eCmd` is
  ignored until `eCmd` changes. If torque must not come back by itself either, write `AXIS_DISABLE` before the release.
- **Changing mode while moving** (any mode, not only CSP) drops Enable Operation with the axis moving, until the drive
  shows the new mode. How the axis behaves meanwhile depends on 0x605C. Go through `AXIS_STOP`.
- **`AXIS_DISABLE` while moving** removes the enable: how the axis stops depends on the drive (0x605B, 0x605C).

## 8. Reporting the result

Fill in the tables and open a [hardware report](../.github/ISSUE_TEMPLATE/hardware_report.yml) on GitHub, even if
everything worked. For each failed test we need: number, `Ctrl` and `Data` values, StatusWord, `State.DiagCode`,
`State.FirstFaultCode`, 0x603F code and, if possible, the recording.
