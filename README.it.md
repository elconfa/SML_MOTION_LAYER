[English](README.md) | **Italiano**

# SML_MOTION_LAYER

**Un motion layer senza licenze per drive CiA402 — CoDeSys 3.5 e TwinCAT 3, puro Structured Text IEC 61131-3.**

Controlla drive servo/passo EtherCAT che parlano il profilo **CiA402** (homing, profile position/velocity, jog,
posizione ciclica sincrona con generatore di traiettoria online jerk-limited) **interamente in Structured Text** —
un function block per asse, comandato tramite una struttura dati *oppure* un'interfaccia. Nessun runtime di
motion del produttore sotto.

> **Costruito su due progetti esistenti:** le FB di esecuzione CiA402 di
> **[OpenSML](https://github.com/feecat/opensml)** (feecat) — di cui SML è un derivato, da qui la GPL-3.0 — e il
> pattern architetturale di **[PLC_MOTION_LAYER](https://github.com/haud-ba/PLC_MOTION_LAYER)** (haud-ba).
> Vedi [Origine e crediti](#origine-e-crediti).

![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)
![Platform](https://img.shields.io/badge/PLC-CoDeSys%203.5%20%7C%20TwinCAT%203-informational)
![Language](https://img.shields.io/badge/IEC%2061131--3-Structured%20Text-orange)
![Field record](https://img.shields.io/badge/execution%20FBs-3%20machines%20%C2%B7%206%20axes%20in%20production-success)
![Status](https://img.shields.io/badge/layer%20on%20top-simulation--tested-yellow)

> **Pre-release `v1.0.0-rc.2`.** Verificata solo contro un emulatore di drive: la `v1.0.0` aspetta le prime prove su un asse
> vero. Questa pre-release contiene **solo i sorgenti**: la libreria si crea da `library/src`
> ([`library/README.it.md`](library/README.it.md)). I sorgenti sono export Structured Text (`.txt`):
> [`docs/IMPORT_CHECKLIST.it.md`](docs/IMPORT_CHECKLIST.it.md).

---

## 💡 Nessuna licenza asse/motion richiesta

È il punto centrale. SML implementa **da sé** la macchina a stati **CiA402** e i **profili di moto**, in puro ST
IEC 61131-3, comandando il drive **direttamente sull'immagine di processo EtherCAT** (PDO). Di conseguenza:

- **CoDeSys** — **non** serve **SoftMotion** (l'add-on di motion a pagamento, spesso per-asse).
- **TwinCAT** — **non** serve **TF5000 TC3 NC PTP** (la libreria di motion PLCopen `MC_*`).

Ti tieni solo ciò che hai già: il **runtime PLC** standard e un **master EtherCAT**. Il motion — la parte che
normalmente costa una licenza — sta in questo codice open-source.

> Ambito onesto: sul tuo sistema restano comunque una licenza base di runtime PLC e il fieldbus, come sempre. Il
> punto è che **nessuna opzione *motion*** è necessaria. E, come per qualunque codice di moto, **sei responsabile
> della validazione sul tuo hardware e della sicurezza macchina** — vedi [Maturità e sicurezza](#maturità-e-sicurezza).

---

## Perché ti può interessare

- **Motion senza licenze** sia su CoDeSys sia su TwinCAT (vedi sopra).
- **Un solo punto d'ingresso per asse** — `FB_AxisCtrl`: un enum comando (`eCmd`) più un contratto dati pulito
  `Ctrl / Data / State / Info`. È un **superset** delle classiche FB di profilo: PP/PV/Jog **e** CSP+OTG, **decodifica
  di stato** e **touch-probe** tutto in un unico blocco.
- **Due modi per comandarlo**, usa quello che preferisci: una **struttura dati** (ottima per codice HMI/ricette) o
  un'**interfaccia** `I_Axis` (ottima per coordinatori di alto livello).
- **Portabile** — lo *stesso* ST gira su CoDeSys e TwinCAT; cambia solo il mapping I/O verso il drive.
- **Modello di stato unificato** — un enum di avanzamento `E_PROGRESS` e uno stato combinato `E_AXIS_STATE`: leggere
  "dov'è quest'asse" è un campo solo, non una caccia tra i flag.
- **Multi-asse nativo** — un `ARRAY[1..MAX_AXIS]` orchestrato da un solo `MAIN`; scali cambiando una costante.
- **Layer MAPPING bus-agnostico** (basato su UNION) per esporre Ctrl/State degli assi su fieldbus o ADS con
  un'immagine grezza a dimensione fissa — opzionale, disattivo di default.
- **Simulazione senza hardware** — i banchi di test pilotano un emulatore CiA402: porti su la logica prima di cablare.
- **Split libreria + applicazione** — un `library/` riusabile (namespace `SML`) e un template `application/` con una
  vera **macchina d'esempio a 2 assi**.

---

## Architettura

```
   LA TUA APPLICAZIONE   (scrive Ctrl + Data, legge State + Info)
        │
        ▼
   MAIN  ──►  FOR n := 1..MAX_AXIS ──►  GVL_AXIS.Control[n]  (FB_AxisCtrl)
                                             │  pilota le FB foglia CiA402
                                             ▼
        Power / Reset / Home / ProfilePosition / ProfileVelocity /
        Jog / Stop / Status / Diagnostics / TouchProbe / CSP+OTG
                                             │
                                             ▼
   GVL_AXIS.Axis[n]  (OpenSML_Axis = immagine PDO CiA402)  ──►  DRIVE EtherCAT
```

---

## Uso in 30 secondi

Comando dell'asse 1 tramite **struttura dati**:

```pascal
// Abilita, poi homing (dai i comandi man mano che l'asse è pronto)
GVL_AXIS.Ctrl[1].eCmd := AXIS_ENABLE;
GVL_AXIS.Ctrl[1].eCmd := AXIS_HOME;

// Movimento assoluto: vai a 250.0 unità a 100.0 unità/s
GVL_AXIS.Data[1].lrTargetPosition := 250.0;
GVL_AXIS.Data[1].lrVelocity       := 100.0;
GVL_AXIS.Ctrl[1].eCmd             := AXIS_MOVE_ABS;

// Leggi dov'è
IF GVL_AXIS.State[1].eProgress = PROGRESS_DONE THEN
    // movimento finito — GVL_AXIS.Info[1].lrActualPosition è al target
END_IF
IF GVL_AXIS.State[1].xError THEN
    GVL_AXIS.Ctrl[1].eCmd := AXIS_RESET;
END_IF
```

Oppure lo stesso movimento tramite l'**interfaccia** `I_Axis`:

```pascal
GVL_AXIS.Itf[1].Enable();
GVL_AXIS.Itf[1].Home();
GVL_AXIS.Itf[1].MoveAbsolute(lrPosition := 250.0, lrVelocity := 100.0);
```

Velocità continua e movimento inseguitore jerk-limited (CSP + OTG):

```pascal
GVL_AXIS.Data[1].lrVelocity := 80.0;                  // con segno
GVL_AXIS.Ctrl[1].eCmd       := AXIS_MOVE_VELOCITY;

GVL_AXIS.Itf[1].MoveFollow(...);               // CSP con generatore di traiettoria online
```

Comandi (`eCmd`): `AXIS_ENABLE`, `AXIS_DISABLE`, `AXIS_RESET`, `AXIS_HOME`, `AXIS_MOVE_ABS`, `AXIS_MOVE_REL`,
`AXIS_MOVE_VELOCITY`, `AXIS_JOG_POS`, `AXIS_JOG_NEG`, `AXIS_MOVE_CSP`, `AXIS_STOP`.

Elenco completo variabili: [`docs/API_Reference.it.md`](docs/API_Reference.it.md). Guida comandi/uso:
[`docs/MANUALE_SML.it.md`](docs/MANUALE_SML.it.md).

---

## Struttura del repository (due livelli)

| Cartella | Contenuto |
|---|---|
| **`library/`** | core riusabile (enum, DUT, `I_Axis`, `FB_AxisCtrl`, FB foglia CiA402, funzioni, OTG) — [README](library/README.it.md) |
| **`application/`** | template macchina che referenzia la libreria — [README](application/README.md) |
| `application/src/` | `GVL_App` (`MAX_AXIS`), `GVL_AXIS`, `MAIN`, MAPPING, bridge I/O opzionale |
| `application/examples/` | `FB_AxisCycleDemo`, `PLC_APP` (la macchina a 2 assi) |
| `application/tests/` | banchi di simulazione (emulatore CiA402) |
| `docs/` | [riferimento API](docs/API_Reference.it.md), manuale, guida collegamento I/O, checklist, [protocollo di prova hardware](docs/HARDWARE_TEST.it.md), nota di design |
| `binaries/` | posto delle librerie compilate, nessuna in questa pre-release — [README](binaries/README.it.md) |

---

## Avvio rapido

1. Crea la **libreria** per la tua piattaforma dai sorgenti ([`library/README.it.md`](library/README.it.md)), installala e
   aggiungila al progetto ([`binaries/`](binaries/README.it.md)).
2. Crea i tre oggetti dell'[applicazione starter](application/starter/README.md) e imposta `GVL_App.MAX_AXIS`.
3. Metti `MAIN` in un task ciclico.
4. Mappa `GVL_AXIS.Axis[n]` sui PDO del drive — vedi [`docs/GUIDA_IO_Linking.it.md`](docs/GUIDA_IO_Linking.it.md).
5. Comanda con `GVL_AXIS.Ctrl[n].eCmd := ...` e leggi `GVL_AXIS.State[n]` / `Info[n]`.

**Provalo senza drive:** con la libreria installata, crea `FB_CiA402_Emu` e `PRG_LevelB_Test` da `application/tests/` e
chiama `PRG_LevelB_Test` in un task da 1 ms al posto di `MAIN`. Il banco abilita un asse simulato, lo muove in CSP, in jog
e lo ferma: alla fine `xTestPassed` è TRUE. Su CoDeSys i banchi richiedono l'accesso non qualificato alla libreria: vedi
[`binaries/`](binaries/README.it.md).

**Prima del primo movimento su un drive vero** segui il [protocollo di prova hardware](docs/HARDWARE_TEST.it.md).

---

## Esempio reale — `application/examples/PLC_APP`

Non è un "hello world": è una delle tre macchine in produzione citate sopra, semplificata a due assi e ripulita di
tutto ciò che era specifico dell'impianto.

Una macchina di misura e selezione a 2 assi:

- **Asse 1** = nastro a rotazione continua (modo velocità) con **touch-probe**;
- **Asse 2** = posizionatore.

Ciclo: homing una volta → misura di ogni pezzo via touch-probe tra "fotocellula coperta" e "fotocellula liberata" →
se il pezzo è **fuori tolleranza**, **scarto non bloccante** (il nastro prosegue, il pezzo viene espulso e contato da
un tracker parallelo, e **il pezzo successivo sta già entrando** — pipelining) → se **buono**, l'asse 2 va a +400 poi
torna a 0 mentre il nastro riparte → **standby** con timeout (ri-azzeri con un comando, riprendi con un segnale
esterno). I/O macchina puliti in ingresso e in uscita. Dettagli in [`docs/MANUALE_SML.it.md`](docs/MANUALE_SML.it.md)
(Appendice B).

---

## Maturità e sicurezza

In questo repository convivono due livelli con storie molto diverse alle spalle, e vale la pena dirlo chiaramente.

- **Le FB di esecuzione CiA402 hanno ore di campo.** Questo codice di moto (macchina a stati CiA402, homing, profile
  position, profile velocity, jog, touch probe) gira da anni su tre macchine costruite attorno a un **Beckhoff
  CX8190** che comanda **sei brushless Delta in EtherCAT**. L'NC PTP di TwinCAT richiede un master EtherCAT con
  **Distributed Clocks**, che quel controllore non offre: l'NC non è mai stato un'opzione e il motion è dovuto
  stare nel codice PLC. (Lo stesso punto lo fa Beckhoff presentando `Tc3_DriveMotionControl`, il cui caso d'uso
  dichiarato è proprio un controllore senza Distributed Clocks.)
- **Il livello sopra è nuovo, ed è testato in simulazione.** `FB_AxisCtrl`, il contratto `Ctrl / Data / State / Info`,
  `I_Axis`, l'array multi-asse e il livello MAPPING sono la riorganizzazione di quel codice di campo in una libreria
  riutilizzabile. Compilano in CoDeSys 3.5 e in TwinCAT 3 (build 4026) e, su entrambi, girano contro un emulatore CiA402
  nei banchi di test con gli stessi esiti, ma non hanno ancora mosso una macchina vera.
- **È stata provata una sola famiglia di drive.** Le ore di campo sono su drive Delta. I costruttori differiscono su
  metodi di homing, comportamento del touch probe e scalatura: su altro hardware aspettati qualche aggiustamento, e
  per favore segnala cosa trovi.
- **Il motion control è rilevante per la sicurezza.** Questo codice muove hardware reale. **Valida ogni funzione sul
  tuo drive**, mantieni un percorso hardware di **STO / arresto d'emergenza** indipendente da questa logica, e
  rispetta le norme di sicurezza macchina che ti riguardano. La licenza esclude ogni garanzia (GPL-3.0, "as is").

Feedback, issue e segnalazioni dal campo sono benvenuti. C'è un modello di issue apposta per i report da hardware
reale: in questa fase sono la cosa più utile che si possa mandare.

---

## Origine e crediti

Questo progetto poggia apertamente su due spalle, ed è stato costruito con l'aiuto di un assistente AI. Nulla di
tutto ciò è nascosto:

- **[OpenSML](https://github.com/feecat/opensml)** (feecat) — le FB di esecuzione CiA402 "SoftMotion Light" che questo
  layer pilota. SML è un **derivato di OpenSML**, ed è per questo che il repo è **GPL-3.0** (vedi [Licenza](#licenza)).
- **[PLC_MOTION_LAYER](https://github.com/haud-ba/PLC_MOTION_LAYER)** (haud-ba) — il **pattern architetturale**
  (contratto Ctrl/State/Info/Data, stato di avanzamento combinato, FB per-asse, orchestrazione ad array, mapping a
  UNION) è stato estratto da questo progetto TwinCAT NC/PLCopen e ri-applicato sopra SML.
- **Sviluppo assistito da AI.** L'estrazione del design, il porting su SML, i layer multi-asse e MAPPING, la macchina
  d'esempio e questa documentazione sono stati prodotti in collaborazione con **Claude di Anthropic**. Una persona ha
  rivisto e diretto il lavoro; l'AI ha scritto e rifattorizzato codice e documentazione sotto quella direzione. Il
  valore offerto è l'*integrazione* — un motion layer coerente e senza licenze per due runtime — non la pretesa di una
  novità artigianale.

Quindi: ciò che è nuovo qui è mettere le FB di esecuzione di OpenSML dietro il contratto di PLC_MOTION_LAYER, sia su
CoDeSys sia su TwinCAT, senza licenza di motion. L'OTG (`FB_S7RTT_OTG`) e le eventuali librerie del produttore
mantengono le proprie licenze.

---

## Licenza

**GPL-3.0** — vedi [`LICENSE`](LICENSE). Poiché SML deriva da OpenSML (GPL-3.0), per copyleft l'intera opera è GPL-3.0
(una licenza permissiva non sarebbe compatibile, e una compiled-library chiusa ridistribuita a terzi violerebbe la GPL).

> Copyright (C) 2024-2026 Massimo Confalonieri. Questo è software libero: puoi ridistribuirlo e/o modificarlo secondo i
> termini della GNU General Public License versione 3, pubblicata dalla Free Software Foundation.
