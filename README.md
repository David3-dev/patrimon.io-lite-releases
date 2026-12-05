# patrimon.io Lite

**Il tuo patrimonio, sul tuo computer.**

patrimon.io Lite è un'applicazione locale per organizzare conti, carte, risparmi, investimenti, crediti e debiti e seguirne l'evoluzione nel tempo. Si usa dal browser: il programma e i dati rimangono sul computer, senza account online e senza collegamento alla banca.

> **Stato del progetto:** versione 0.x (anteprima). La prima release pubblica Windows è `v0.1.1`; per le nuove installazioni scarica sempre l'[ultima release](https://github.com/David3-dev/patrimon.io-lite-releases/releases/latest). Il canale degli aggiornamenti usa un manifesto firmato. La compatibilità con i singoli dispositivi mobili è ancora da collaudare.

## Cosa puoi fare

- **Riunire i conti** in contenitori, anche in valute diverse, e registrare crediti e debiti.
- **Concludere il mese** con una revisione guidata di saldi, posizioni, entrate, spese e fondi.
- **Consultare storico e grafici** e confrontare le fotografie mensili del patrimonio.
- **Registrare entrate e spese**, senza l'obbligo di inserire ogni singola operazione.
- **Pianificare obiettivi di risparmio** e ripartire una somma con la lavagna dei flussi.
- **Seguire gli investimenti**, inserendo i prezzi a mano o usando provider di mercato facoltativi.
- **Creare profili separati**, ciascuno con password, dati e backup propri.
- **Importare ed esportare dati** e creare backup verificati.

La panoramica mostra una stima basata sui dati disponibili: non è il saldo ufficiale della banca. La variazione del patrimonio comprende anche entrate e prelievi e non equivale a un rendimento.

## Requisiti

- Un computer **Windows x64** e un browser web aggiornato.
- Per l'installazione può essere necessaria l'autorizzazione di Windows, a seconda della cartella scelta.
- Node.js e npm **non sono necessari** per usare il pacchetto Windows.
- La connessione Internet serve solo per scaricare l'app e per le funzioni di rete che scegli di usare, come i prezzi di mercato o il controllo degli aggiornamenti.

## Scaricare e installare

Scarica l'ultima versione dalla [pagina delle release](https://github.com/David3-dev/patrimon.io-lite-releases/releases/latest).

### Setup consigliato

1. Nella release scegli `patrimon-io-lite-setup-x64.exe`.
2. Apri il file scaricato e segui le istruzioni, scegliendo la cartella di installazione.
3. Avvia **patrimon.io Lite** dal menu Start.
4. Attendi che la finestra di controllo apra l'app nel browser.

Windows potrebbe mostrare un avviso di sicurezza se il setup non è firmato con Authenticode. Verifica sempre la provenienza del file e non ignorare avvisi su file di origine incerta.

### Archivio ZIP

In alternativa scarica `patrimon-io-lite-windows-x64.zip`, estrai **tutto** il contenuto in una cartella e apri `Patrimon.exe` nella cartella principale. Non avviare l'eseguibile direttamente dall'archivio compresso.

La finestra di controllo deve rimanere aperta mentre usi l'app. Scrivi `esci` nella finestra, oppure chiudila, per fermare il programma.

## Primo avvio

1. Crea una password di almeno 12 caratteri e conservala in un luogo sicuro.
2. Scegli la valuta base. Dopo la prima chiusura mensile non è più modificabile.
3. Segui il tutorial iniziale.
4. Crea i contenitori necessari e registra i saldi.
5. Apri **Revisione** per completare la prima fotografia mensile.

Ogni fotografia chiusa resta immutabile. Per correggerla si crea una rettifica con il motivo. I valori mancanti sono indicati come «n/d» e non vengono considerati pari a zero.

## Backup, ripristino e dati

I dati del pacchetto Windows si trovano in `%LOCALAPPDATA%\patrimon.io Lite\data`, separati dai file del programma. La disinstallazione non li elimina.

Nella pagina **Dati** puoi creare un backup verificato, scegliere una cartella locale e programmare il ripristino di un backup del profilo. Il ripristino avviene al riavvio, dopo una copia di sicurezza dello stato corrente.

Conserva una copia dei backup su un altro supporto e prova periodicamente il ripristino. Prima di un aggiornamento crea un backup.

L'esportazione è disponibile in Excel, CSV e JSON; l'importazione supporta Excel `.xlsx`, CSV, JSON e XML per i tipi di dati previsti dall'app. Le esportazioni sono **sempre in chiaro**.

## Password e cifratura

La password protegge l'accesso all'app. Per impostazione predefinita il database non è cifrato: proteggi il computer e limita l'accesso alla cartella dei dati.

In **Dati → Cifratura** puoi attivare la cifratura del profilo e dei suoi backup. Durante l'attivazione viene mostrata una **chiave di recupero**: conservala fuori dal computer, separata dai dati. Senza password e senza chiave di recupero, un profilo cifrato non può essere recuperato.

Quando conservi i backup cifrati su un altro supporto, conserva anche il file delle chiavi del profilo `patrimon.keys.json`. Le esportazioni restano in chiaro anche quando il profilo è cifrato.

## Prezzi di mercato e privacy

L'app non usa telemetria e non invia saldi, importi o dati dei profili ai provider di mercato. I prezzi possono essere inseriti manualmente.

I provider sono facoltativi. Se li configuri, l'app invia loro identificatori di strumenti o valute per richiedere prezzi e cambi. Le eventuali chiavi si gestiscono in **Impostazioni → Provider**.

Il controllo degli aggiornamenti contatta GitHub **solo su richiesta**, senza inviare i dati del profilo. GitHub può comunque ricevere le normali informazioni di connessione, come l'indirizzo IP.

## Aggiornamenti

La release `0.1.1` è predisposta per gli aggiornamenti firmati. Quando è pubblicata una versione successiva:

1. Crea un backup dalla pagina **Dati**.
2. Apri **Impostazioni → Aggiornamenti** e seleziona **Controlla gli aggiornamenti**. In alternativa scrivi `aggiorna` nella finestra di controllo.
3. Se è disponibile una nuova versione, leggi la richiesta e conferma l'installazione.

L'app verifica la firma del manifesto e l'integrità del pacchetto. Se la prova di avvio della nuova versione non riesce, tenta di tornare alla versione precedente. I profili cifrati si aggiornano al primo accesso, dopo un backup automatico.

Il controllo è disponibile solo se la build è stata predisposta con la chiave pubblica di rilascio. Una versione troppo vecchia o non predisposta può richiedere l'installazione manuale del nuovo setup.

## Usare l'app dal telefono

Per impostazione predefinita l'app è accessibile solo dal computer. Su una rete domestica fidata puoi attivare **Impostazioni → Rete locale** oppure usare il comando `lan` nella finestra di controllo.

Il collegamento dalla rete locale usa HTTPS con un'autorità di certificazione creata dall'app. La prima volta segui le istruzioni sullo schermo e confronta l'impronta del certificato con quella mostrata sul computer prima di installarlo. Installa un certificato solo se ne riconosci la provenienza.

Usa questa funzione solo su reti fidate; se non serve, lasciala disattivata. Alla riapertura dell'app la rete locale è spenta. La compatibilità con i singoli dispositivi mobili è ancora da collaudare.

## Problemi comuni

| Problema | Indicazione |
|---|---|
| Il browser non apre l'app | Verifica che la finestra di controllo sia aperta e usa il comando `apri`. |
| L'app segnala che un'altra istanza usa i dati | Chiudi l'altra istanza e riprova. |
| Il telefono non si collega | Verifica che PC e telefono siano sulla stessa rete privata, che la rete locale sia attiva e che il firewall consenta il collegamento. |
| Un prezzo non si aggiorna | Controlla configurazione e limiti del provider, oppure inserisci il prezzo manualmente. |
| Hai dimenticato la password di un profilo cifrato | Usa «Password dimenticata?» nella pagina di accesso e inserisci la chiave di recupero. |
| Il controllo aggiornamenti non è disponibile | La build potrebbe non essere predisposta; consulta la pagina delle release per il setup più recente. |

Non condividere database, backup, esportazioni, password o chiavi quando segnali un problema.

## Licenza e avvertenze

patrimon.io Lite è distribuito con licenza **MIT**. La licenza dell'app e gli avvisi di terze parti sono inclusi nel pacchetto.

Il software è fornito senza garanzie e **non costituisce consulenza finanziaria, fiscale o legale**. Verifica i dati inseriti e conserva backup indipendenti.
