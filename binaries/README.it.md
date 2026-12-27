[English](README.md) | **Italiano**

# Librerie compilate

**La `v1.0.0-rc.2` non ha una libreria compilata.** Creala dai sorgenti in `library/src`, con i passi di
[library/README](../library/README.it.md): vedi esattamente cosa contiene, e si apre con la tua versione dell'ambiente
di sviluppo. La versione da impostare è `0.99.2.0` (le librerie PLC accettano solo numeri; la versione definitiva sarà
`1.0.0.0`).

Le librerie compilate della `v1.0.0-rc.1` (`0.99.1.0`) restano allegate alla sua
[release](https://github.com/elconfa/SML_MOTION_LAYER/releases/tag/v1.0.0-rc.1), ma **non contengono le correzioni**
elencate nel [CHANGELOG](../CHANGELOG.md) sotto `1.0.0-rc.2`: non usarle per nuove prove.

## Installazione

- **CODESYS**: *Tools → Library Repository → Install*, poi nell'applicazione *Library Manager → Add Library → SML*.
- **TwinCAT**: *PLC → Library Repository → Install*, poi nel progetto PLC *References → Add library → SML*.

L'applicazione starter usa il prefisso `SML.`. Gli esempi e i banchi di prova no: per usarli con la libreria CODESYS,
togli *Only allow qualified access to all identifiers* nelle proprietà del riferimento SML.
