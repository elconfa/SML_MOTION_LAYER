[English](README.md) | **Italiano**

# Librerie compilate

| Piattaforma | File | Compilata con |
|---|---|---|
| CODESYS | `codesys/SML_0.99.1.0_CODESYS_3.5.18.library` | V3.5 SP18 Patch 3 |
| TwinCAT 3 | `twincat/SML_0.99.1.0_TwinCAT_3.1.4026.library` | 3.1 build 4026.29 |

Sono compilate entrambe da `library/src` dello stesso commit e contengono il codice sorgente (GPL-3.0). Versioni
precedenti degli ambienti di sviluppo potrebbero non aprirle: in quel caso importa i sorgenti
([library/README](../library/README.it.md)).

**Versione.** Le librerie PLC accettano solo versioni numeriche: `0.99.1.0` è la pre-release `v1.0.0-rc.1`. La versione
definitiva sarà `1.0.0.0`.

**Scaricale** dalla pagina [Releases](https://github.com/elconfa/SML_MOTION_LAYER/releases). Nel repository sono gestite con [Git LFS](https://git-lfs.com):
senza, un clone o "Download ZIP" dà piccoli file di testo al posto delle librerie.

## Installazione

- **CODESYS**: *Tools → Library Repository → Install*, poi nell'applicazione *Library Manager → Add Library → SML*.
- **TwinCAT**: *PLC → Library Repository → Install*, poi nel progetto PLC *References → Add library → SML*.

L'applicazione starter usa il prefisso `SML.`. Gli esempi e i banchi di prova no: per usarli con la libreria CODESYS,
togli *Only allow qualified access to all identifiers* nelle proprietà del riferimento SML.

## SHA-256

```
53e7ca4878e3843b704d7d4ae032d26f641400c1c35e67989b911d136c149967  SML_0.99.1.0_CODESYS_3.5.18.library
2bfc491de5f8123a70eb29ec3323336cad957730470f217b49bb9f27652da32a  SML_0.99.1.0_TwinCAT_3.1.4026.library
```
