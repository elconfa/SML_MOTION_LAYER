**English** | [Italiano](README.it.md)

# Compiled libraries

**`v1.0.0-rc.2` has no compiled library.** Build it from the sources in `library/src`, with the steps in
[library/README](../library/README.md): you see exactly what goes into it, and it opens in your version of the
development environment. The version to set is `0.99.2.0` (PLC libraries take only numbers; the final release will be
`1.0.0.0`).

The compiled libraries of `v1.0.0-rc.1` (`0.99.1.0`) remain attached to its
[release](https://github.com/elconfa/SML_MOTION_LAYER/releases/tag/v1.0.0-rc.1), but they **do not contain the fixes**
listed in the [CHANGELOG](../CHANGELOG.md) under `1.0.0-rc.2`: do not use them for new tests.

## Install

- **CODESYS**: *Tools → Library Repository → Install*, then in the application *Library Manager → Add Library → SML*.
- **TwinCAT**: *PLC → Library Repository → Install*, then in the PLC project *References → Add library → SML*.

The starter application uses the `SML.` prefix. The examples and the test benches do not: to use them with the CODESYS
library, turn off *Only allow qualified access to all identifiers* in the properties of the SML reference.
