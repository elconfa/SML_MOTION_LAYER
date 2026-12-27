# Changelog

All notable changes to SML_MOTION_LAYER are listed here.
Versions follow [Semantic Versioning](https://semver.org/); until 1.0 the API may still change.

## [1.0.0-rc.2] - 2026-12-27

Pre-release, **source only**. Verified in simulation on CODESYS and TwinCAT (146 checks against a CiA402 emulator); no
test on a real drive yet. Fixes defects found in a review of rc.1: a homing interrupted by another command no longer
counts as done, and leaving CSP during its mode switch no longer leaves the drive without torque.

### Removed
- The compiled libraries of rc.1 are no longer in `binaries/`: they do not contain the fixes below. Build the library
  from `library/src` (version `0.99.2.0`). The rc.1 files remain attached to the `v1.0.0-rc.1` release.


### Fixed
- `SML_Home`: **false home.** A homing interrupted by another command (`AXIS_JOG_*`, `AXIS_MOVE_*`, `AXIS_STOP`)
  kept Start Homing (bit 4) set and accepted bits 10 and 12 of the next mode as "homing attained": after a jog
  `Info.xHomed` became TRUE with no reference. The held bit 4 also blocked the setpoint of a following
  `AXIS_MOVE_ABS` (no rising edge), and `AXIS_STOP` ended in a homing error 10 s later. Withdrawing the command
  during a homing, or during its mode switch, now interrupts it (bit 4 cleared, drive left in Operation Enabled):
  not done, not in error. DONE also needs the drive to show the homing mode (6).
- `FB_AxisCtrl`: **drive left without torque.** `AXIS_MOVE_CSP` drops Enable Operation (bit 3) until the drive
  shows mode 8. Left in that window (command released, `AXIS_STOP`, or an OTG error such as `lrAcceleration` 0),
  nothing raised bit 3 again: the drive stayed in Switched On while `Info.xEnabled` was TRUE and `eState` IDLE, also
  after `AXIS_RESET`, until the next motion command. Now the drive is left Operation Enabled in the mode it shows,
  as the leaf FBs already did when their own mode switch failed. Not when the new command switches mode itself.
- `FB_AxisCtrl`: **step stop in CSP.** With `Data.lrVelocity` or `Data.lrAcceleration` 0 or negative the OTG
  refused the limits and froze the setpoint: an axis moving in CSP stopped within one cycle. A negative velocity is
  the likely case, left in `Data` by an `AXIS_MOVE_VELOCITY` in reverse. Now the sign is ignored; 0 is an error
  (`DIAG_OTG_ERROR`, 26) and the OTG ramps the axis to rest with the last valid limits.
- `FB_AxisCtrl`: a negative `Data.lrAcceleration` or `Data.lrDeceleration` reached the drive as a huge UDINT
  (-1000 became 4294966296 in 0x6083/0x6084), with no error: the move ran at the drive's maximum. The sign is now
  ignored.
- `SML_ProfilePosition`, `SML_ProfileVelocity`, `SML_ProfileVelocity_Jog`: a command withdrawn during the mode
  switch kept the FB switching the drive to its mode, against the next command's FB, until the drive showed it;
  in PP the withdrawn move could still be sent and executed. Now the FB returns to idle at once, without error and
  without a setpoint, and leaves the drive Operation Enabled in the mode it shows (as `SML_Home`). Fast command
  changes no longer bounce the drive between two modes.
- `FB_AxisCtrl`: an `eCmd` outside `E_AXIS_CTRL` (a bus master can write any number) enabled the drive, with no
  error. It now counts as `AXIS_NULL` and is a configuration error (`DIAG_CONFIG_ERROR`).
- `SML_Diagnostics`: the text of `DIAG_POWER_ERROR` said "timed out" also for a fault during the enable; the texts
  of the power, configuration and homing errors now name all their causes.
- `FB_CiA402_Emu` (test bench): with Halt during a homing, bit 10 now rises at standstill, as the header says.
- `FB_AxisCtrl`: internal variables `_eCmdOld` and `_xActiveFault`, written but never read, removed.
- `PLC_APP` (example): axis 2 never returned to 0. Its return was a second `AXIS_MOVE_ABS` without `AXIS_NULL` in
  between, which is not executed (and reports DONE for the previous target). Axis 2 now goes through `AXIS_NULL`
  before each move, and the forward move waits for the previous return to complete.
- `PLC_APP` (example): the piece was measured as soon as the photocell cleared, before the drive confirmed the
  falling capture: the measurement could use a stale value. It now waits for `Info.xTouchProbeDoneR` and
  `Info.xTouchProbeDoneF`.

### Added
- `Ctrl.EnableTimeout`, `Ctrl.ModeTimeout`, `Ctrl.HomeStallTimeout` (TIME, 0 = the previous fixed values: 500 ms,
  2 s, 10 s): for drives that take longer to enable (steppers with a phase search) or to switch mode, and for
  homing methods with long pauses. They are at the end of `ST_AXIS_CTRL`: the bus offsets of the other fields do not
  change, and the block still fits `MAP_SIZE_CTRL` (128 bytes). `SML_Home` has the new input `tModeTimeOut`;
  `tTimeOut` of `SML_Power` and `tModeTimeOut` of the PP/PV/jog FBs are now inputs.

### Changed (behavior)
- `AXIS_HOME` is a level command, like the others: release it (another command, `AXIS_NULL`) before the drive
  reports homing attained and the homing is interrupted, without error, and `Info.xHomed` keeps its previous value.
- The sign of `lrAcceleration`, `lrDeceleration` and `lrJerk` is ignored everywhere, and that of `lrVelocity`
  everywhere except `AXIS_MOVE_VELOCITY` (CSP included). In CSP, `lrVelocity` or `lrAcceleration` 0 is an error.
- `Ctrl.Scale` 0 is a configuration error (`DIAG_CONFIG_ERROR`), like a negative scale: before it was silently
  changed to 1.0 in `Ctrl`. A bus master that fills the `Ctrl` block with zeros must write `Scale`.

### Documentation
- Changing mode while moving: every command that needs another drive mode drops Enable Operation until the drive
  shows it, not only from CSP. The manual and `PLC_APP` promised a velocity→PP transition "without stopping": how
  much the axis slows depends on the drive (0x605C). Manual section 13 and the hardware test (B11a) now say so.
- A new `lrTargetPosition` written with `eCmd` still `AXIS_MOVE_ABS` is not executed and `State.xDone` stays TRUE for
  the previous target: said in manual section 13; hardware test B7 goes through `AXIS_NULL`.
- In CSP `lrAcceleration` also brakes and `lrDeceleration` is not used (manual section 3, API reference).

## [1.0.0-rc.1] - 2026-12-26

Pre-release. Verified in simulation on CODESYS and TwinCAT (127 checks against a CiA402 emulator); no test on a real drive
yet. `1.0.0` follows the first tests on real hardware, with [docs/HARDWARE_TEST.md](docs/HARDWARE_TEST.md).

### Migrating from 0.9
**Rename or change in your code**
- `GVL_AXIS.ItfSmlAxis[n]` is now `GVL_AXIS.Itf[n]` (application template: search and replace).
- `legacy/` is gone: `FB_SML`, `SML_AxisController`, `OpenSML_Control`, `SML_SyncPosition`, `SML_SyncVelocity` and
  `SML_TC3Link` remain only in tag `v0.9.0`, without the fixes below. Use `FB_AxisCtrl`; for the TwinCAT I/O use
  `FB_IoLink_In` / `FB_IoLink_Out`.
- An FB of yours that implements `I_Axis` needs the new properties: `Velocity`, `ActiveCommand`, `Progress`,
  `HasError`, `DiagCode`, `Homed`, `InPosition`.
- `STANDSTILL_THRESHOLD` of `SML_Status` is now the input `diStandstillVelocity`.

**Check your sequences**
- After a motion error send `AXIS_RESET`: changing the command no longer clears it, and new motion waits for it.
- `AXIS_RESET` does not enable the drive: after a drive or power error send `AXIS_ENABLE`.
- DONE comes later than before in three cases: moves (after the drive acknowledge), `AXIS_STOP` in PP (after the stop
  position is acknowledged), `AXIS_MOVE_CSP` (the drive itself in position, not only the trajectory).
- `Info.xMoving` reads the actual velocity: map 0x606C in the PDO and set `Ctrl.StandstillVelocity` just above the
  velocity noise of the drive at standstill.
- `AXIS_MOVE_REL` after a stop starts from the stop position, and the interrupted PP move no longer resumes.
- A negative `Ctrl.Scale` is an error: invert the axis with the drive polarity (0x607E).

- After a quick stop the axis no longer resumes the motion command left in `eCmd`: write `AXIS_NULL`, then the command.

**Only if you use the MAPPING layer (bus)**
- The `Ctrl` block of each axis is 128 bytes instead of 64 (`MAP_SIZE_CTRL`): from the second axis on its address
  changes, and so do the blocks that follow the `Ctrl` array. Update the process image of the bus master.
- `ST_AXIS_CTRL` has three new fields at the end: the offsets inside the block do not change. The master now
  writes them too: `VelocityScale` and `AccelerationScale` can stay 0, `StandstillVelocity` must be set (a block
  filled with zeros overwrites its 0.01 default).

### Fixed
- `SML_Status`: the standstill threshold was declared with `CONST ... END_CONST`, which is not IEC 61131-3
  and broke the build on both CODESYS and TwinCAT. It is now a `VAR CONSTANT ... END_VAR` block, as in the
  original PLC project. Found by the first automated CODESYS build.
- `FB_AxisCtrl` / `I_Axis`: the interface methods and properties no longer access the FB's `VAR_IN_OUT`
  contract (`Ctrl`, `Data`, `State`, `Info`). Calling a method before the FB had run once dereferenced
  unbound references and could stop the PLC; CODESYS flagged it with 32 C0371 warnings. The methods now store
  the request in an internal buffer that the FB copies into `Ctrl`/`Data` at its next call; the properties and
  the method results return copies taken at the end of the last call.
- `SML_Home`: homing failed immediately when repeated more than 2 s after the previous one, until the PLC was
  restarted. The mode-switch and stall timers were reset by assigning `IN := FALSE` without calling them, so
  they kept running. State 0 now calls both timers.
- `SML_Home`: a repeated homing reported DONE without reaching the drive. Bits 10 and 12 were still set from
  the previous homing, so the FB finished in the cycle it raised Start Homing and cleared it again before it
  was sent. DONE now needs the drive to show this homing in progress (bits 10/12 not both set), or, for a drive
  that homes within one cycle, Start Homing sent and the position already at the home offset.
- `SML_ProfileVelocity`: **unexpected motion.** After `AXIS_MOVE_VELOCITY` the FB stayed active and kept
  writing the old velocity to `Target_Velocity` when the command changed. `AXIS_STOP` holds the axis only with
  the Halt bit, so the next command (for example `AXIS_ENABLE`) released the Halt and the axis accelerated
  again to the old velocity. The FB now writes 0 and goes idle as soon as the command is released.
- `SML_ProfileVelocity_Jog`: after a jog the FB stayed active and wrote 0 to `Target_Velocity` every cycle,
  after `SML_ProfileVelocity`: a following `AXIS_MOVE_VELOCITY` never started. The FB now goes idle when no
  jog is requested.
- `SML_ProfilePosition`: a move could report DONE at once, before the drive had acknowledged the new setpoint,
  because StatusWord bit 10 was still set from the previous move (or meant "velocity reached" after a velocity
  move). Bit 10 now counts only after the acknowledge (bit 12). This also affected the belt of `PLC_APP`
  (velocity, then a relative move).
- `SML_TouchProbe`: the capture timeout was never reset between captures (same `IN := FALSE` without a call),
  so after a first capture the following ones could fail with a timeout. Arming a capture now calls the timer.
- `SML_Stop`: **unexpected motion.** `AXIS_STOP` during a PP move only held the axis with the Halt bit; CiA402
  does not cancel a halted positioning, so the next command released the Halt and the axis went on to the old
  target. Once the axis is at standstill in PP, `SML_Stop` now sends the actual position as the new setpoint
  (absolute, "change set immediately"). This also makes `AXIS_MOVE_REL` after a stop start from the stop
  position instead of the old target.
- `SML_Stop`: `AXIS_STOP` from a velocity move reported DONE at once, with the axis still running: StatusWord
  bit 10 means "velocity reached" in PV and was still set. In PV the FB now waits for bit 12 (speed = 0); in the
  other modes it still uses bit 10.
- `SML_Reset`: when idle it cleared ControlWord bit 7 every cycle, after `SML_Power`, so the fault reset of
  `SML_Power` never reached the drive: `AXIS_ENABLE` with a latched drive fault stayed in error. It now clears
  bit 7 only when it starts its own reset.
- `FB_AxisCtrl`: `AXIS_RESET` did not clear an error of `SML_Power` (drive fault while enabled, enable
  timeout), so the axis stayed in error until `AXIS_DISABLE`. `AXIS_RESET` now also clears it.
- `SML_Power`: after a quick stop with a drive that ends it in Switch On Disabled (0x605A option 0..4, the
  common default), releasing `xEmergencyStop` never re-enabled the drive: the FB sent Enable Operation, which
  CiA402 does not accept in that state, and timed out. It now restarts from Shutdown there; with options 5..8
  (drive stays in Quick Stop Active) it resumes as before. `Info.xEnabled` / `xDone` are now FALSE during and
  after the quick stop, instead of staying TRUE with the drive off.
- `SML_ProfilePosition`: a relative move took its reference from the drive (0x60F2, usually the previous
  target). If the stop position did not reach the drive (for example a gateway that blocks bit 4 while
  halted), `AXIS_MOVE_REL` after `AXIS_STOP` ran from the old target. Relative moves are now computed by the FB
  and sent as absolute targets (see Changed).
- `SML_ProfilePosition`, `SML_ProfileVelocity`, `SML_ProfileVelocity_Jog`, `SML_Home`: a mode switch that did
  not complete left the drive in Switched On (ControlWord bit 3 low) while `Info.xEnabled` stayed TRUE, so the
  next command failed at once. This happened when the drive refused the mode (the FB timed out) and, in PV and
  jog, when the command was released in the cycle the FB dropped bit 3. On a failed switch the FB now puts the
  drive back in Operation Enabled in the mode it shows (in CSP holding the actual position), and PV/jog keep
  bit 3 until their switch ends.
- `SML_ProfilePosition`, `SML_ProfileVelocity`, `SML_ProfileVelocity_Jog`: no timeout on the mode switch, so a
  drive that refused the mode left the command BUSY for ever. They now go to error after `tModeTimeOut`
  (2 s, as `SML_Home`).
- `SML_ProfilePosition`: **position jump** when a PP move followed a CSP move. The FB wrote the new target to
  `Target_Position` in the cycle it started, while the drive was still enabled in CSP and followed it at once.
  The target is now written together with the new-setpoint bit, once the drive shows PP.
- `SML_TouchProbe`: with the rising and the falling capture armed together only the rising edge was captured
  (the two captures were alternative states), so a pulse width could not be measured (`PLC_APP` measures this
  way). The two latches are now independent channels, each with its own capture timeout; inputs and outputs
  are unchanged.
- `FB_S7RTT_OTG`: **overshoot** in CSP. The OTG chose its braking point with `sqrt(2 * a * distance)`, which
  ignores the jerk limit, so the axis passed the target (59.9 on a move to 50 with a 1000, j 10000) and then
  oscillated around it without settling: `AXIS_MOVE_CSP` stayed BUSY. The OTG now replans every cycle with the
  real jerk-limited stopping distance and brakes so that it stops on the target; a new target during the move
  and a target behind the axis use the same rule. The velocity interface no longer overshoots the requested
  velocity either. The OTG no longer writes its `MaxJerk` input (a jerk of 0 still means no jerk limit).
- `FB_AxisCtrl`: **position jump** when `AXIS_MOVE_CSP` followed a jog or a velocity move. The drive was enabled in
  CSP while `Target_Position` still held an old value (for example the position at the last enable), and followed it
  at once. During the switch to CSP the target is now the actual position.
- `FB_AxisCtrl`: **step stop** on `AXIS_STOP` from CSP. The OTG stopped at once, so `Target_Position` froze
  while the axis was running: the drive stopped in one cycle, or on its own Halt ramp and then jumped back to
  the frozen target when the Halt dropped. The OTG now ramps the velocity to 0 with the CSP acceleration and
  jerk, and the Halt bit stays off in CSP (see Changed).
- `FB_S7RTT_OTG`: lowering `lrVelocity` during a CSP move cut the velocity in one cycle (a step in velocity,
  far beyond the acceleration limit). The OTG now ramps down to the new limit with the acceleration and jerk
  limits.
- `SML_ProfilePosition`, `SML_ProfileVelocity`, `SML_ProfileVelocity_Jog`, `FB_AxisCtrl`: `xMoving` came from
  StatusWord bit 14, which CiA402 leaves to the manufacturer: on a drive that uses it for something else
  `Info.xMoving` was wrong (`PLC_APP` waits for it). It also dropped while a STOP was still decelerating,
  because only the active command was considered. `xMoving` now comes from the actual velocity (0x606C)
  against a threshold (see Changed).
- Motion errors cleared inconsistently: PP kept its error until RESET, while PV, jog, homing and CSP dropped
  it as soon as the command changed, so an error could vanish unseen and the next command ran with the
  axis in an unknown condition. All motion errors now stay until RESET (see Changed).
- `SML_Power`: the header and the fault-reset comments said that a new `xExecute` pulse is needed after a
  fault reset; with `xExecute` held TRUE the FB resets a pending fault and enables the drive. Comments only.

- `FB_AxisCtrl`: **unexpected motion.** With a motion command still in `Ctrl.eCmd`, releasing `xEmergencyStop` started the
  axis again by itself; the same after the drive lost the enable without a fault (see Changed).
- `FB_AxisCtrl`: **step stop** when `AXIS_MOVE_CSP` was released during the move with `AXIS_NULL`, `AXIS_ENABLE` or
  `AXIS_RESET`: `Target_Position` froze at once. The OTG now ramps the axis to rest with the limits of the move.
- `SML_Power`: a drive that keeps StatusWord bit 5 at 1 in Switch On Disabled (CiA402 leaves it free there) was never
  enabled again after a quick stop. Bit 6 alone now restarts the enable sequence.

### Changed (behavior)
- After a quick stop (`xEmergencyStop` = FALSE), or an enable lost without being asked for, a motion command still in
  `Ctrl.eCmd` counts as `AXIS_NULL` until `Ctrl.eCmd` changes; `State.eCmdActive` shows `AXIS_NULL`. The drive is still
  enabled again by itself. The same holds for the `I_Axis` methods: calling the same one again is not a new command. The
  examples `PLC_APP` and `FB_AxisCycleDemo` wait in their step: stop and start the cycle.
- A method of `I_Axis` no longer writes `Ctrl.eCmd`/`Data` immediately: the FB applies it at its next call,
  which is also when it was executed before. If the application writes `Ctrl.eCmd` and calls a method in the
  same cycle, the method wins.
- `AXIS_MOVE_VELOCITY` and the jog commands no longer leave a velocity setpoint behind: when the command
  changes, `Target_Velocity` is set to 0 (the drive decelerates with its profile deceleration). An application
  that relied on the axis running on after switching to `AXIS_NULL` must keep `AXIS_MOVE_VELOCITY` active.
- `AXIS_MOVE_ABS` / `AXIS_MOVE_REL` report DONE only after the drive acknowledged the setpoint (StatusWord
  bit 12), which every CiA402 drive does in PP mode.
- `AXIS_RESET` no longer enables the drive. Before, it counted as a command that implies enable, so a RESET
  after `AXIS_DISABLE` powered the drive again. Now RESET keeps the drive as it is when only a motion FB is in
  error (an enabled axis stays enabled), and leaves it disabled after an error of `SML_Power`: send
  `AXIS_ENABLE` (or a motion command) afterwards. `DISABLE -> RESET -> ENABLE` works as before.
- After `AXIS_STOP` in PP, releasing the Halt no longer resumes the interrupted move (see Fixed). `AXIS_STOP`
  in PP reports DONE a few cycles later, after the drive acknowledged the stop position.
- `AXIS_MOVE_REL` (`xRelativeMode`) is sent to the drive as an absolute target (ControlWord bit 6 always 0).
  The distance is added to the target of the previous move when that move reached its target, and to the
  actual position otherwise (first move, after a stop, an error, a disable, another mode, or a move not
  completed). The drive's setting for relative moves (0x60F2) no longer matters.
- A position, velocity or jog command whose mode the drive does not show within 2 s now ends in error
  (`DIAG_MOVE_ERROR` / `DIAG_VEL_ERROR` / `DIAG_JOG_ERROR`) instead of staying BUSY.
- `AXIS_MOVE_CSP` reports DONE (`Info.xInPosition`) when the trajectory has ended on the target **and** the
  actual position of the drive is within `Ctrl.PositionWindow`. Before, it was enough for the trajectory
  (not the drive) to be within the window, so DONE came while the axis was still moving or lagging.
- `Info.xMoving` is TRUE when the actual velocity (0x606C, must be mapped in the PDO) is above the new
  `Ctrl.StandstillVelocity` [units/s, default 0.01], whatever the command (also during a STOP ramp), or while
  the CSP trajectory runs. It no longer reads StatusWord bit 14 and is no longer TRUE for the whole of
  `AXIS_MOVE_CSP` at rest. The leaf FBs have a new input `diStandstillVelocity` [drive units, default 10];
  `SML_Status` uses it in place of its constant `STANDSTILL_THRESHOLD`.
- A motion error (homing, PP, PV, jog, CSP) stays until `AXIS_RESET`, or until the axis loses enable (disable,
  quick stop, drive fault: these are reported by `SML_Power`). Changing the command no longer clears it. While
  it is latched, new motion commands are not executed (`AXIS_STOP`, `AXIS_DISABLE` and `AXIS_RESET` still are),
  and in CSP the OTG ramps the axis to rest. Before, PV, jog, homing and CSP left the error when the command
  changed. A leaf FB used on its own leaves its error only on `xReset` or when `xEnable` drops.
- A negative `Ctrl.Scale` is now a configuration error (`DIAG_CONFIG_ERROR`, 27): new motion commands are not
  executed until it is corrected. Before, positions were mirrored while velocities and accelerations, unsigned in
  the PDO, became meaningless. To invert an axis use the drive polarity (0x607E). The error clears by itself
  when the scales are valid; a motion command still present in `eCmd` is then executed.
- `ST_AXIS_CTRL` has three new fields at the end: the offsets of the existing ones do not change.
  `MAP_SIZE_CTRL` goes from 64 to 128 bytes, so that later fields will not move the bus blocks again.
- `AXIS_STOP` from CSP decelerates along the OTG (CSP `lrAcceleration`, `lrJerk`) and keeps ControlWord bit 8
  (Halt) off; DONE comes when the ramp reaches velocity 0. In the other modes `AXIS_STOP` still uses the Halt
  bit and the drive's deceleration.

### Documentation
- `docs/HARDWARE_TEST.md`: step-by-step test protocol on a real drive, with the known limits to respect.
- Library and application verified on TwinCAT 3.1 build 4026.29 too: 0 errors, and the regression benches give the
  same results as on CODESYS. `IMPORT_CHECKLIST` lists the platform differences.
- `library/README`: the CODESYS build steps start from a library template (an empty project has no Library
  Manager, so `Standard` is missing) and use *Check all pool objects*. Library + consumer setup verified on
  CODESYS SP18.

### Added
- Compiled libraries for CODESYS and TwinCAT in `binaries/`, version `0.99.1.0` (PLC libraries take only numbers).
- `Ctrl.VelocityScale` and `Ctrl.AccelerationScale`: for drives whose velocity (0x6081, 0x60FF, 0x606C) or
  acceleration (0x6083, 0x6084) objects are not in counts/s and counts/s² (rpm, 0.1 rpm, rev/s²...). Default 0 =
  use `Ctrl.Scale`, as before. `SML_Diagnostics` has a new input `xConfigError`.
- `I_Axis`: read-only properties `Velocity`, `ActiveCommand`, `Progress`, `HasError`, `DiagCode`, `Homed`,
  `InPosition`. An axis can now be supervised through the interface alone; reading never issues a command. The
  existing methods and properties do not change. If you have your own FB that implements `I_Axis`, add the new
  properties to it.
- Regression bench `PRG_Check_Supervise` (9 checks): a whole sequence driven only by the interface.
- Regression bench `PRG_Check_Scale` (19 checks); the emulated drive can use its own velocity and acceleration
  units (`lrVelUnit`, `lrAccUnit`).
- Test bench `PRG_Interface_Test`: commands an axis only through `I_Axis`, including a call before the first
  FB call and the method-versus-`Ctrl` priority.
- `FB_CiA402_Emu` (test benches only, not in the library): a CiA402 drive emulator with strict device
  control, PP/PV/HM/CSP, halt, touch probe and injectable faults (drive fault with error code, following error,
  homing stall, mode refused, communication lost). All five benches now run against it, with
  `Ctrl.xSimulation := FALSE`, instead of a few lines that derived the StatusWord from the ControlWord.
- Regression benches `PRG_Check_Power`, `PRG_Check_Motion`, `PRG_Check_Csp`, `PRG_Check_Probe`, `PRG_Check_Itf`,
  `PRG_Check_Bridge`, and `PRG_MultiAxis_Test` extended to four axes: 68 checks (`chk*`, each must end TRUE)
  covering enable, quick stop, reset, homing, PP, PV, jog, CSP + OTG, stop, command changes, touch probe,
  state decoding, `I_Axis` versus `Ctrl`, multi-axis and the I/O bridge, plus `DISABLE -> RESET -> ENABLE`
  and RESET not enabling the drive, relative moves after a stop the drive did not see and after a jog, mode refused in PP/PV and a command
  released before its mode switch, the CSP stop (no Halt, limits), CSP DONE waiting for the drive and a
  velocity limit lowered during a CSP move, `xMoving` with a drive that sets bit 14, motion errors kept until
  RESET: 91 checks, all passing (127 with `PRG_Check_Scale`, `PRG_Check_Supervise`, a CSP move after a jog, a CSP
  move released while moving, and no restart after a quick stop).
- Test bench `PRG_Sequence_Test`: command sequences that went wrong (homing repeated after more than 2 s, two
  PP moves in a row, jog then velocity, velocity then stop then enable, four touch-probe captures), against a
  mode-aware CiA402 emulator. It fails on the code before these fixes and passes after them.

### Removed
- `legacy/` (superseded facades, not used by the library and not built): see tag `v0.9.0`.

### Changed
- `FB_S7RTT_OTG`: the input `CycleTIme` is now spelled `CycleTime`. IEC names are not case-sensitive: existing calls
  still compile.
- `GVL_AXIS.ItfSmlAxis` renamed `GVL_AXIS.Itf` (application template and starter).
- Test benches `PRG_LevelB_Test` and `PRG_MultiAxis_Test` advance one step every 300 cycles instead of every
  300 ms. The OTG integrates `Ctrl.CycleTime` per call, so a timer-based sequence failed whenever the
  simulation could not keep the task period in real time. The benches are now deterministic.
- Internal development notes (per-version working changelogs and the OpenSML analysis) are no longer part of the
  public repository. They remain in the git history up to tag `v0.9.0`.

## [0.9.0] - 2026-09-04

First public baseline.

- Library (`library/src`, namespace `SML`): `FB_AxisCtrl` with the `Ctrl / Data / State / Info` contract and the
  `I_Axis` interface; CiA402 execution FBs derived from OpenSML (power, reset, homing, profile position,
  profile velocity, jog, stop, status, diagnostics, touch probe); CSP with the jerk-limited `FB_S7RTT_OTG`;
  combined state `E_AXIS_STATE` + `E_PROGRESS`; UNION-based MAPPING layer; I/O bridge FBs.
- Application template (`application/`): multi-axis `MAIN`, starter project, 2-axis example machine,
  simulation test benches.
- Documentation in English and Italian.
- Status: the execution FBs run in production; the layer on top is tested in simulation only.
