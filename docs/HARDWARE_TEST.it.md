[English](HARDWARE_TEST.md) | **Italiano**

# SML: protocollo di prova su drive reale

Prove da fare su un asse vero, in ordine di rischio crescente. Se una prova fallisce, fermati: le successive la danno per
buona. Fuori da questo protocollo la libreria è verificata solo contro un emulatore CiA402.

> **Sicurezza.** Serve un **STO cablato, indipendente dal PLC**, a portata di mano e provato prima di cominciare.
> Prime prove a motore scollegato dal carico. Con un asse verticale serve anche un blocco meccanico.
> `Ctrl.xEmergencyStop` è un comando software: non sostituisce lo STO.

## 1. Dati della prova

| Dato | Valore |
|---|---|
| Commit della libreria | |
| PLC, runtime e versione | |
| Drive, motore, firmware | |
| Periodo del task / `Ctrl.CycleTime` | |
| Counts per giro motore, unità per giro | |
| `Scale` / `VelocityScale` / `AccelerationScale` | |
| Metodo di homing (0x6098) | |
| Opzioni di arresto (0x605A, 0x605B, 0x605C) | |
| `EnableTimeout` / `ModeTimeout` / `HomeStallTimeout` (0 = predefinito), tempo che il drive impiega ad abilitarsi | |

## 2. Preparazione, senza potenza

- [ ] **P1 STO**: provato, toglie coppia senza passare dal PLC.
- [ ] **P2 Limiti nel drive**: velocità massima (0x607F o 0x6080), coppia e finestra di inseguimento (0x6065) bassi,
      impostati **nel drive**. Proteggono anche da una scala sbagliata.
- [ ] **P3 PDO**: indispensabili 0x6040, 0x6060, 0x607A, 0x6081, 0x60FF, 0x6083, 0x6084 in uscita e 0x6041, 0x6061,
      0x6064, 0x606C in ingresso. Consigliati 0x603F e 0x60F4; 0x607C per l'homing; 0x60B8, 0x60B9, 0x60BA, 0x60BB per il
      touch probe. Collegamento: [GUIDA_IO_Linking](GUIDA_IO_Linking.it.md).
      Con il bridge: `GVL_IO.IO_LINK_ENABLE := TRUE`.
- [ ] **P4 Tempo**: `Ctrl.CycleTime` uguale al periodo reale del task. Per il CSP: Distributed Clocks attivi e periodo di
      interpolazione del drive (0x60C2) uguale al ciclo.
- [ ] **P5 Lettura**: drive in OP, nessun comando. Gira l'albero a mano di un giro: `Info.lrActualPosition` cambia delle
      unità attese, con il segno atteso. Annota la StatusWord a riposo.

### P6. Unità del drive: prima di ogni movimento

Leggi nel manuale del drive le unità di questi oggetti. I costruttori non usano tutti counts/s e counts/s².

| Oggetto | Uso | Unità nel manuale |
|---|---|---|
| 0x6081 | velocità in PP | |
| 0x60FF | velocità in PV e jog | |
| 0x606C | velocità reale | |
| 0x6083 / 0x6084 | rampe in PP, PV e jog | |

- counts/s e counts/s²: lascia `VelocityScale` e `AccelerationScale` a 0.
- Velocità in 0,1 giri/min: `VelocityScale := 600 / (unità per giro motore)`.
- 0x6081 e 0x60FF con unità diverse: la libreria ha **una sola** `VelocityScale`. Cambiala ad asse fermo fra PP e PV, e
  segnalalo.
- **Rampe in millisecondi** (tempo per arrivare a una velocità nominale): non sono un'accelerazione e nessuna scala le
  converte. Metti `AccelerationScale := 1.0` e scrivi i ms in `lrAcceleration` / `lrDeceleration` per PP, PV e jog. Per il
  CSP riscrivi `lrAcceleration` in unità/s². Senza questa correzione anche la rampa di `AXIS_STOP` può durare minuti.

- [ ] Con i valori scelti, calcola a mano i numeri che andranno al drive. In A2 confrontali con `Axis[n]`.

## 3. Regole durante le prove

- Un asse solo, `Ctrl.xSimulation := FALSE`, comandi scritti online in `GVL_AXIS.Ctrl[n]` e `GVL_AXIS.Data[n]`.
- Scrivi `Data` prima di `eCmd`. Per ripetere lo stesso comando passa da `AXIS_NULL`.
- Per cambiare modo ad asse in moto passa da `AXIS_STOP` e attendi `State.xDone`. Vedi i limiti noti al punto 7.
- Registra: ControlWord, StatusWord, modo richiesto e mostrato, `Target_Position`, posizione e velocità reali, `eCmd`,
  `State.eState`, `State.DiagCode`.
- Scegli **V** (velocità bassa, circa il 5% della nominale) e **S** (corsa breve e sicura).

## 4. Prove senza movimento

| # | Azione | Esito atteso | Esito |
|---|---|---|---|
| A1 | `AXIS_ENABLE` | `eState` 306, `Info.xEnabled` TRUE, asse in coppia e fermo, nessuno scatto | |
| A2 | Imposta `Data` per una corsa S a velocità V, senza dare il comando | nessun movimento; i numeri calcolati in P6 sono piccoli rispetto ai limiti di P2 | |
| A3 | `AXIS_DISABLE` ad asse fermo | `eState` 206, coppia tolta | |
| A4 | `AXIS_ENABLE`, poi `Ctrl.xEmergencyStop := FALSE` ad asse fermo | `Info.xEnabled` FALSE. Annota la StatusWord e il **bit 5** quando il bit 6 è 1 | |
| A5 | `Ctrl.xEmergencyStop := TRUE` | il drive si riabilita da solo e resta fermo | |
| A6 | Asse abilitato e fermo: apri lo STO | coppia tolta; se il drive va in fault, `State.xError` TRUE e `DiagCode` 10 o 11 | |
| A7 | Chiudi lo STO, `AXIS_RESET` | dopo circa 500 ms fault sparito, drive **ancora disabilitato** se era in fault | |
| A8 | `AXIS_ENABLE` | `eState` 306, nessuno scatto | |

## 5. Prove di movimento

| # | Azione | Esito atteso | Esito |
|---|---|---|---|
| B1 | `AXIS_JOG_POS` a V per 1 s, poi `AXIS_STOP` | verso giusto, si ferma nella rampa prevista, `eState` 706 solo a fermo | |
| B2 | Come B1 per 5 s, cronometrando la corsa | corsa / tempo = V, `Info.lrActualVelocity` = V. Se no, correggi `VelocityScale` | |
| B3 | `AXIS_JOG_NEG`, poi `AXIS_STOP` | come B1, verso opposto | |
| B4 | `AXIS_ENABLE` dopo lo stop | l'asse **non** riparte | |
| B5 | `AXIS_HOME` | `eState` 406, `Info.xHomed` TRUE, posizione coerente con `HomeOffset` | |
| B6 | `AXIS_NULL`, poi di nuovo `AXIS_HOME` | l'homing si ripete davvero, DONE solo alla fine | |
| B6a | Avvia un homing che richiede corsa, poi `AXIS_STOP` a metà; `AXIS_NULL`; di nuovo con `AXIS_JOG_POS` al posto di `AXIS_STOP` | il drive interrompe l'homing (bit 4 a zero), nessun errore, `Info.xHomed` FALSE (o invariato se un homing era già riuscito). Poi di nuovo B5 | |
| B7 | `AXIS_MOVE_ABS` a S, `AXIS_NULL`, poi `AXIS_MOVE_ABS` a 0 | `eState` 506 a posizione raggiunta, rampe corrette | |
| B8 | `AXIS_MOVE_REL` di S/4, quattro volte (con `AXIS_NULL` in mezzo) | posizione finale S, nessuna deriva | |
| B9 | `AXIS_MOVE_ABS`, `AXIS_STOP` a metà, poi `AXIS_ENABLE` | si ferma e **non** riprende verso il vecchio target | |
| B10 | `AXIS_MOVE_REL` dopo B9 | parte dalla posizione di arresto | |
| B11 | `AXIS_MOVE_VELOCITY` a +V, poi `lrVelocity := -V` | `eState` 606 a regime, inversione con rampa | |
| B11a | `AXIS_MOVE_VELOCITY` a +V, poi `AXIS_MOVE_REL` di S in moto | l'asse arriva al target, nessun errore. Annota quanto rallenta durante il cambio modo, e 0x605C | |
| B12 | `AXIS_STOP`, poi `AXIS_ENABLE` | fermo, non riparte | |
| B13 | **Jog lontano dalla posizione di abilitazione, `AXIS_STOP`, poi `AXIS_MOVE_CSP`** con target vicino | parte dalla posizione reale, **nessuno scatto** | |
| B14 | `AXIS_MOVE_CSP` a S, nuovo target durante il moto | moto continuo, nessuna sovraelongazione, `Info.xInPosition` solo sul target | |
| B15 | Abbassa `lrVelocity` durante un moto CSP | rampa verso il nuovo limite | |
| B16 | `AXIS_STOP` durante un moto CSP, poi `AXIS_ENABLE` | rampa a zero, nessun ritorno indietro. Ripeti con `AXIS_NULL` al posto di `AXIS_STOP`: stessa rampa | |
| B17 | CSP, `AXIS_STOP`, poi `AXIS_MOVE_ABS` | cambio modo ad asse fermo, nessuno scatto | |
| B18 | Touch probe: fronte di salita e di discesa a velocità V | posizioni catturate ripetibili, `Info.xTouchProbeDoneR` / `DoneF` | |
| B19 | Touch probe armato senza fronte | dopo 5 s `Info.xTouchProbeError`; il moto non si ferma | |

## 6. Prove di guasto

A velocità V, corsa libera nei due versi.

| # | Azione | Esito atteso | Esito |
|---|---|---|---|
| C1 | `Ctrl.xEmergencyStop := FALSE` durante un jog, poi TRUE **con il jog ancora scritto**. Tieni la mano sullo STO | arresto con la rampa di quick stop del drive; al rilascio si riabilita ma **non** si muove finché `eCmd` non cambia | |
| C2 | Riduci la finestra di inseguimento (0x6065) fino all'errore, in PP | errore, asse fermo, `State.xError` resta fino ad `AXIS_RESET` | |
| C3 | Con l'errore attivo, un comando di moto | nessun movimento | |
| C4 | `AXIS_RESET`, `AXIS_ENABLE`, `AXIS_MOVE_ABS` | l'asse torna a funzionare | |
| C5 | Asse fermo e abilitato: stacca il cavo EtherCAT | il drive toglie coppia da solo. Annota cosa mostra `State` | |
| C6 | **Scrivi `AXIS_DISABLE`**, ricollega, attendi OP, poi `AXIS_RESET`, `AXIS_ENABLE` | nessun movimento al ritorno; l'asse si riabilita | |
| C7 | Ripeti C5 e C6 durante un jog a V | il drive si ferma da solo; annota corsa e tempo di arresto | |

## 7. Limiti noti da rispettare

- **La libreria non vede la caduta della rete.** Senza comunicazione gli ingressi possono restare all'ultimo valore, e
  `State` sembrare buono. L'applicazione deve controllare lo stato dello slave (in TwinCAT `WcState` e `State`) e scrivere
  `AXIS_DISABLE` quando non è valido.
- **Il rilascio di `xEmergencyStop` riabilita il drive**, con coppia ma senza moto: un comando di moto rimasto in `eCmd`
  viene ignorato finché `eCmd` non cambia. Se neanche la coppia deve tornare da sola, scrivi `AXIS_DISABLE` prima del
  rilascio.
- **Cambiare modo ad asse in moto** (qualunque modo, non solo il CSP) toglie Enable Operation mentre l'asse si muove,
  finché il drive non mostra il nuovo modo. Come si comporta l'asse nel frattempo dipende da 0x605C. Passa da `AXIS_STOP`.
- **`AXIS_DISABLE` in moto** toglie l'abilitazione: come si ferma l'asse dipende dal drive (0x605B, 0x605C).

## 8. Riportare l'esito

Compila le tabelle e apri un [hardware report](../.github/ISSUE_TEMPLATE/hardware_report.yml) su GitHub, anche se è
andato tutto bene. Per ogni prova fallita servono: numero, valori di `Ctrl` e `Data`, StatusWord, `State.DiagCode`,
`State.FirstFaultCode`, codice 0x603F e, se possibile, la registrazione.
