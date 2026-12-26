**English** | [Italiano](README.it.md)

# Compiled libraries

| Platform | File | Built with |
|---|---|---|
| CODESYS | `codesys/SML_0.99.1.0_CODESYS_3.5.18.library` | V3.5 SP18 Patch 3 |
| TwinCAT 3 | `twincat/SML_0.99.1.0_TwinCAT_3.1.4026.library` | 3.1 build 4026.29 |

Both are built from `library/src` of the same commit and contain the source code (GPL-3.0). Older versions of the
development environments may not open them: in that case import the sources ([library/README](../library/README.md)).

**Version.** PLC libraries take only numeric versions: `0.99.1.0` is the pre-release `v1.0.0-rc.1`. The final release
will be `1.0.0.0`.

**Download** them from the [Releases](https://github.com/elconfa/SML_MOTION_LAYER/releases) page. In the repository they are stored with [Git LFS](https://git-lfs.com):
without it, a clone or "Download ZIP" gives small text files instead of the libraries.

## Install

- **CODESYS**: *Tools → Library Repository → Install*, then in the application *Library Manager → Add Library → SML*.
- **TwinCAT**: *PLC → Library Repository → Install*, then in the PLC project *References → Add library → SML*.

The starter application uses the `SML.` prefix. The examples and the test benches do not: to use them with the CODESYS
library, turn off *Only allow qualified access to all identifiers* in the properties of the SML reference.

## SHA-256

```
53e7ca4878e3843b704d7d4ae032d26f641400c1c35e67989b911d136c149967  SML_0.99.1.0_CODESYS_3.5.18.library
2bfc491de5f8123a70eb29ec3323336cad957730470f217b49bb9f27652da32a  SML_0.99.1.0_TwinCAT_3.1.4026.library
```
