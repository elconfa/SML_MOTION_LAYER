# Changelog

All notable changes to SML_MOTION_LAYER are listed here.
Versions follow [Semantic Versioning](https://semver.org/); until 1.0 the API may still change.

## [Unreleased]

### Fixed
- `SML_Status`: the standstill threshold was declared with `CONST ... END_CONST`, which is not IEC 61131-3
  and broke the build on both CODESYS and TwinCAT. It is now a `VAR CONSTANT ... END_VAR` block, as in the
  original PLC project. Found by the first automated CODESYS build.

### Changed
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
