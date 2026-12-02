---
title: Operazioni MCP Marketo Engage ed esempi di prompt
description: Scopri come scoprire gli strumenti MCP di Marketo Engage e adattare esempi di prompt per programmi, campagne, tipi di pubblico, moduli e rapporti di marketing con un assistente AI.
autotag-review: '2026-06-02T13:31:42.084Z'
TQID: 'https://experienceleague.adobe.com/qvrWbHOCsCCHctduNDxMhkE8JAKxZk8FCYfKvzxfcYA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: e8c0d5ecda58ff6636cd630f50fc88aa1276f119
workflow-type: tm+mt
source-wordcount: '2242'
ht-degree: 0%
---

# [!DNL Marketo Engage] operazioni MCP ed esempi di prompt

Scopri [!DNL Marketo Engage] operazioni MCP e adatta questi prompt alla tua istanza.

Per l&#39;installazione, vedere [Server MCP](mcp-server.md).

## Scopri le operazioni disponibili {#supported-operations}

Chiedere all&#39;assistente connesso di individuare gli strumenti correnti:

* &quot;Utilizzare lo strumento Marketo MCP `list_tool_categories` per elencare le categorie di operazioni disponibili.&quot;
* &quot;Utilizzare lo strumento Marketo MCP `search_tools` per trovare le operazioni per la gestione delle campagne avanzate.&quot;

Sostituire la seconda attività in base alle esigenze. Se gli strumenti di individuazione non sono disponibili, chiedere all&#39;assistente di elencare i propri [!DNL Marketo] strumenti MCP.

I risultati dipendono dalle autorizzazioni, dalle funzionalità delle istanze e dalle restrizioni dei client. Non sono un riferimento API REST completo.

Per le connessioni che utilizzano le credenziali client [!DNL Marketo], le funzionalità seguenti non sono supportate:

* Strumenti SMS
* Strumenti di notifica push
* Messaggi in-app e strumenti del programma in-app
* Pianificazione delle campagne intelligenti con `schedule_smart_campaign`
* Strumenti di gestione utenti

L&#39;operazione `schedule_campaign` supportata pianifica le campagne batch nei programmi, non le attiva. Le modifiche possono richiedere conferma e autorizzazioni aggiuntive.

## Utilizza gli esempi di prompt

Sostituisci i segnaposto tra parentesi con i valori. Per Analytics, includi le [definizioni di reporting](#reporting-definitions-and-limits) pertinenti. La disponibilità dello strumento varia.

Avvia ogni attività con questa istruzione condivisa:

&quot;Utilizza Marketo MCP. Scopri gli strumenti e gli schemi richiesti, risolvi i nomi in ID e chiedi informazioni sulle corrispondenze ambigue. Mostra le modifiche e attendi l’approvazione, quindi rileggi le impostazioni salvate. Richiedi un’autorizzazione separata per attivare, approvare risorse, pianificare, inviare o condividere dati esternamente. Segnala gli errori e le azioni non supportate senza sostituire un’altra azione.&quot;

* Se possibile, esegui il test in un’area di lavoro di test. I prompt non sostituiscono le autorizzazioni o i controlli di approvazione client.
* Verificare tipi di oggetto e ID. Gli ID per diversi tipi di oggetti non sono intercambiabili.
* Mantieni i report di sola lettura. Recupera tutte le pagine, deduplica per ID stabili e rivela i risultati incompleti.
* Richiedi solo i campi necessari. Per impostazione predefinita, conserva le esportazioni dei lead nelle ubicazioni approvate e condividi gli aggregati.
* I file e le dashboard richiedono strumenti separati, così come le integrazioni CRM e [!DNL Slack].

## Esempi di richiesta per persona {#prompt-examples}

Scegliere un&#39;attività e anteporre l&#39;istruzione condivisa.

| Utente tipo | Esempi di prompt |
| ------- | --------------- |
| Utente marketing | [Crea un programma per webinar](#create-a-webinar-program)<br>[Crea un pubblico interessato](#build-an-engaged-audience)<br>[Report sull&#39;acquisizione di lead](#report-on-lead-acquisition)<br>[Confronta le prestazioni delle e-mail](#compare-email-performance)<br>[Verifica un percorso di lead](#investigate-a-lead-journey) |
| Amministratore | [Clona un programma regionale](#clone-a-regional-program)<br>[Aggiorna i metadati della campagna](#update-campaign-metadata)<br>[Controlla un pubblico nuovo coinvolgimento](#audit-a-re-engagement-audience)<br>[Esamina un percorso di lead](#investigate-a-lead-journey) |
| Sviluppatore | [Modifica un passaggio di attesa campagna](#change-a-campaign-wait-step)<br>[Rapporto sull&#39;acquisizione del lead](#report-on-lead-acquisition)<br>[Prepara una revisione modulo](#prepare-a-form-revision) |

### Creare un programma di webinar

&quot;Prepara un programma webinar denominato [nome programma] in [cartella marketing principale] all&#39;interno di [area di lavoro] per [data e ora webinar, incluso il fuso orario].

1. Controlla i tipi supportati, i canali e i tag richiesti. Utilizza Event o EventWithWebinar solo con un canale e un’integrazione compatibili.
1. Verificare che l&#39;elemento padre contenga `folderType='Marketing Folder'`, `isSystem=false` e un elemento padre non Null. Verificare la presenza di nomi di programmi duplicati.
1. Proponi le impostazioni e i tag del programma per [area], [prodotto] e [proprietario]. Dopo l’approvazione, crea la shell e restituisce il relativo ID, le impostazioni salvate e l’URL, se disponibile.
1. Elencare la configurazione rimanente e i controlli di qualità. Non descrivi la shell come webinar configurato.&quot;

### Clona un programma regionale

&quot;Preparare una copia regionale del [programma modello] come [nuovo nome programma] in [cartella di destinazione], [area di lavoro].

1. Ispeziona le risorse di origine e secondarie, inclusi i token. Controlla i canali validi, i tag richiesti e i duplicati di destinazione.
1. Proponi tag per [area], [prodotto] e [proprietario]. Contrassegna i collegamenti ereditati e i dettagli del mittente, oltre alle campagne attive o pianificate.
1. Dopo l’approvazione, clona una volta. Controlla la destinazione prima di riprovare con risultati incerti. Crea [token name, value, and type] solo se assente; non presumere `create_token` token di aggiornamento.
1. Restituisce l&#39;ID del programma, l&#39;inventario delle risorse e le modifiche regionali rimanenti. Verificare gli stati ereditati della campagna. Non avviare&quot;.

### Aggiornare i metadati della campagna

&quot;Controllare il nome o l&#39;ID [campagna] in [area di lavoro], incluso il relativo programma padre, l&#39;elenco smart di proprietà della campagna con regole configurate, flusso ed esecuzioni pianificate.

1. Proponi nome [nuovo nome], descrizione [nuova descrizione] e `dedupByEmail` [vero o falso]. Spiegare in che modo la deduplicazione influisce sui record che condividono un messaggio e-mail.
1. Dopo l’approvazione, aggiorna solo i metadati. Mantiene il pubblico e il flusso e verifica i valori salvati.
1. Valuta un&#39;esecuzione separata alle [data, ora e fuso orario] solo per una campagna batch in un programma. Verifica l’idoneità del pubblico, la preparazione delle risorse e le esecuzioni duplicate. Restituisce il conteggio qualificato, i blocchi, le pianificazioni esistenti e l’ora UTC proposta.
1. Richiedi un’approvazione separata della pianificazione e verifica l’esecuzione salvata. La pianificazione batch non si applica alle campagne di attivazione.&quot;

### Modificare un passaggio di attesa della campagna

&quot;Modificare solo la scelta predefinita di [Passaggio di attesa o posizione] nella campagna [ID campagna], [area di lavoro], in [durata e unità].

1. Identifica il passaggio e gli ID di scelta predefiniti. Controlla le impostazioni supportate e i vincoli di durata. Utilizza gli ID vincolo a livello di tipo, non gli ID attributo dell’istanza e la codifica dei valori richiesta.
1. Mostra la differenza. Se attivo o pianificato, concorda prima un approccio di manutenzione. Non presumere che la disattivazione sia supportata o che riprogrammi persone già in attesa.
1. Dopo l’approvazione, aggiorna la scelta predefinita e verificane la durata e l’unità. Verifica che i rami, le condizioni e gli altri passaggi siano invariati.&quot;

### Creare un pubblico coinvolto

&quot;Prepara il nome dell&#39;elenco avanzato [list] in [cartella principale o programma], [area di lavoro], per gli utenti idonei al marketing in [paese o area geografica] che hanno fatto clic su un collegamento in [ID e-mail prodotto] o hanno compilato [ID modulo prodotto] nei 90 giorni che terminano alle [date e ore, compreso il fuso orario].

1. Risolvi i filtri e gli ID risorsa. Applica il [criterio di consenso o il campo]; un indirizzo e-mail da solo non stabilisce il consenso.
1. Proporre regole di idoneità con eliminazioni non valide per abbonamento, marketing sospeso e e-mail. Utilizza idoneità `AND` (fare clic e-mail `OR` sulla compilazione del modulo). Definire la gestione null.
1. Dopo l’approvazione, configura tutte le regole e la logica personalizzata con la finestra UTC esatta, sostituendo i vincoli di data predefiniti.
1. Verifica le regole e le date salvate prima di restituire il conteggio qualificato. Non utilizzare un elenco vuoto o non verificato come pubblico.&quot;

### Controllare un pubblico di ricoinvolgimento

&quot;Controlla l&#39;elenco smart [ID elenco smart] nell&#39;[area di lavoro] per le persone idonee nell&#39;[area] create prima della finestra di 90 giorni che termina alle [date e ore, incluso il fuso orario], che non hanno fatto clic su un&#39;e-mail di marketing né compilato un modulo di marketing durante tale finestra.

1. Controlla regole, date e dipendenze. Confronta il consenso e le eliminazioni con [criteri di consenso]. Rivelare i consumatori sconosciuti.
1. Logica proposta: `AND` idonei creati prima che la finestra `AND NOT` su cui si fa clic nella finestra `AND NOT` compilasse un modulo nella finestra. Ciò non esclude altri impegni.
1. Mantenere criteri non correlati. Per gli elenchi condivisi o live, chiedi se duplicare in [destinazione approvata] o modificare direttamente.
1. Dopo l’approvazione, applica le modifiche, verifica le impostazioni e confronta i conteggi. Segnala le dipendenze non risolte. Non ricablare le campagne o inviare messaggi.&quot;

### Rapporto sull&#39;acquisizione di lead

&quot;Genera un report di acquisizione e coinvolgimento lead di sola lettura per l&#39;area di lavoro o l&#39;ambito &rbrack; per i 90 giorni che terminano alle [date e ore, incluso il fuso orario]. &lbrack;Utilizza [fuso orario per la generazione di rapporti] per i gruppi settimanali.

1. Conferma campi, tipi di attività e ambito. Segnala le restrizioni di ambito non supportate anziché includere dati non correlati.
1. Estrai lead per tempo di creazione in blocchi di massimo 31 giorni. Accoda ed esegui il polling dei processi con backoff limitato, quindi recupera i file. Deduplica per ID lead e applica la finestra UTC.
1. Mostra l&#39;acquisizione settimanale e [gruppi di campi origine, area geografica o prodotto]. Includi le percentuali di campo mancanti e la qualifica corrente utilizzando [definizione di qualifica].
1. Recupera le attività di clic della coorte e di compilazione dei moduli. Separa i conteggi degli eventi da persone univoche e calcola la condivisione impegnata. Non generalizzare all&#39;intero database.
1. Tabelle di ritorno, mappature dei campi, copertura e tre risultati. Includi un file CSV se sono disponibili strumenti di file.&quot;

### Confrontare le prestazioni delle e-mail

&quot;Analizza l&#39;[ambito e-mail o programma] nei 90 giorni che terminano alle [date e ore, compreso il fuso orario], con tendenze settimanali nel [fuso orario di reporting]. Non modificare le risorse o i record dei lead.

1. Risolvi gli ID e-mail e i tipi di attività. Recupera tutte le pagine per invii, consegne, aperture, clic, mancati recapiti e annullamenti di abbonamenti all’interno della finestra UTC e dell’ambito della risorsa.
1. Segnala i conteggi degli eventi e le persone distinte per e-mail. Separa i tassi di apertura e clic non elaborati dalla frequenza coorte destinatario definita di seguito.
1. Classifica le e-mail che soddisfano [il numero minimo di recapiti]. Restituisci e-mail e tabelle settimanali, un CSV se disponibile e tre consigli.
1. Visualizzare i limiti di tracciamento e attribuzione. Filtra i bot o attribuisci invii individuali solo con campi affidabili. Non richiedere parità con il rapporto Prestazioni e-mail nativo.&quot;

### Esaminare un percorso di lead

&quot;Crea una panoramica dell&#39;interazione di sola lettura di 90 giorni per l&#39;e-mail o l&#39;ID &rbrack; del lead &lbrack;, che termina alle [date e ore, incluso il fuso orario], facoltativamente limitato all&#39;[ambito del programma].

1. Risolvi l’ID lead e i tipi di attività disponibili. Chiedi a quale persona controllare se l&#39;e-mail corrisponde a più ID.
1. Recupera le interazioni registrate, incluse le attività di programma ed elenco. Includi le modifiche del ciclo di vita o del punteggio solo se disponibili.
1. Crea una timeline nel [fuso orario di reporting] e risolvi gli ID risorsa. Riepiloga i conteggi e il primo e l’ultimo impegno osservato, con i campi correnti rilevanti.
1. Distinguere la cronologia registrata dallo stato corrente e individuare le lacune. Restituisce un CSV di riepilogo e timeline, se disponibile. Ometti le informazioni personali non correlate. Non iscrivere, valutare o contattare il lead.&quot;

### Preparare una revisione del modulo

&quot;Preparare una copia rivista del nome o dell&#39;ID [modulo di origine] come [nuovo nome modulo] in [cartella di destinazione o programma], [area di lavoro], senza pubblicarla.

1. Controllare le impostazioni e le dipendenze. Risolvi i campi API e-mail e aziendale e verifica la presenza di duplicati di destinazione.
1. Proponi e-mail obbligatoria, società facoltativa ed etichette sopra gli input con [etichette approvate per la privacy e testo di aiuto]. Mantenere tutte le altre impostazioni, compreso il comportamento di consenso e ringraziamento.
1. Dopo l’approvazione, clona e applica le modifiche concordate. Verifica rispetto all’origine e restituisce l’ID modulo, l’URL se disponibile ed eventuali lacune di verifica.
1. Elenca i controlli manuali di invio per la convalida del campo, lo stato del visitatore e il consenso. Includi valori nascosti e navigazione grazie. Lascia in sospeso la pubblicazione e la sostituzione di incorporamento; le letture della configurazione non verificano gli invii.&quot;

## Altri esempi di flusso di lavoro

Utilizza questi prompt con l’istruzione condivisa.

| Attività | Esempio di prompt |
| ---- | -------------- |
| Esamina l’istanza | &quot;Nell&#39;[area di lavoro], riepiloga le cartelle, i tipi di programma, i canali e i tag disponibili per l&#39;[attività di marketing]. Non modificare i dati.&quot; |
| Creare un programma e una campagna | &quot;Proporre il nome del programma [programma] con il tipo di programma [e il canale] in [area di lavoro e cartella] e il nome della campagna [smart campaign] al suo interno. Scopri come configurare la campagna come eseguibile e fai riferimento a [Nome o ID elenco avanzato]. Mostra i passaggi e i blocchi supportati, quindi attendi l’approvazione. Non eseguirlo o pianificarlo.&quot; |
| Aggiornare elenchi avanzati condivisi | &quot;Trovare gli elenchi avanzati utilizzati da [programmi] e proporre di aggiungere [filtri]. Segnala i consumatori noti e le lacune di individuazione. Mostra ogni regola e logica diff e propone cloni per gli elenchi condivisi live. Attendi l’approvazione prima delle modifiche.&quot; |
| Spostare un elenco statico | &quot;Nel Workspace predefinito, ispezionare l&#39;elenco statico dei direttori di marketing NA in un programma di sviluppo in Programmi di marketing attivi. Proponi di trasferirlo al programma US Nurture. Controllare le dipendenze e i conflitti di destinazione, verificare che esista un&#39;operazione di spostamento e attendere l&#39;approvazione. Non sostituire la copia o l’eliminazione.&quot; |
| Importare un elenco statico | &quot;Controllare il file allegato per l&#39;importazione nell&#39;elenco statico NA Marketing Directors in US Nurture Program, Default Workspace. Proporre mappature dei campi, gestione dei duplicati, creazione di elenchi obbligatori e aggiornamenti delle appartenenze. Attendi l’approvazione prima di eseguire l’importazione. Se il caricamento o l’importazione dei file non è disponibile, segnala i passaggi manuali.&quot; |
| Creare un modulo | &quot;Proponi un modulo denominato Invite Tech Leads in NA Nurture Program in Active Marketing Programs. Risolvi i nomi API dei campi per Nome, Cognome, Società, Indirizzo e-mail e Qualifica. Conferma con me i campi obbligatori e i requisiti del consenso. Attendi l’approvazione prima della creazione e lascia il modulo non pubblicato.&quot; |
| Confrontare i risultati del CRM | &quot;Utilizzando le connessioni approvate di Marketo e CRM, confronta [programmi] per [metrica delle prestazioni e finestra di date]. Proponi le chiavi di unione e spiega i limiti di attribuzione. Segnala risultati di conversione aggregati e record senza corrispondenza. Non affermare che un&#39;interazione di marketing abbia causato una vendita.&quot; |
| Preparare un passaggio di consegne | &quot;Trova lead nell&#39;[ambito approvato] con punteggi superiori alla [soglia] creati più di [età nei giorni] fa. Restituire solo [campi approvati] e un riepilogo di copertura. Se il file approvato e gli strumenti di Slack sono connessi, preparare un foglio di calcolo in [posizione approvata] e una bozza di messaggio per [destinatario o canale]. Verifica il destinatario e attendi un’approvazione separata prima di condividerlo.&quot; |

## Definizioni e limiti di reporting

Includi queste definizioni nelle richieste di Analytics.

### Intervalli temporali e copertura

Una finestra di 90 giorni è 90 volte 24 ore, non tre mesi di calendario. Includi l’inizio ed escludi la fine. Segnala i limiti UTC e il fuso orario del raggruppamento settimanale.

Utilizza `createdAt` per l&#39;acquisizione; `updatedAt` misura la modifica, non il coinvolgimento. Gli estratti di lead non sono esportazioni di attività.

Controlla i limiti di recupero, recupera tutte le pagine e deduplica per ID attività. Segnala la copertura e l’ambito effettivi, con campi mancanti e limiti di recupero. Etichettare i risultati incompleti come parziali.

### Metriche e-mail

Misura le persone univoche per e-mail all’interno della finestra, non i singoli invii:

* **Destinatari inviati:** ID lead distinti con un invio in finestra per l&#39;e-mail.
* **Destinatari recapitati:** destinatari inviati che dispongono anche di una consegna in-window per quell&#39;e-mail.
* **Moduli di apertura:** Destinatari recapitati con una finestra aperta per l&#39;e-mail.
* **Clic:** Destinatari consegnati con un clic in finestra per l&#39;e-mail.

| Metrica | Definizione |
| ------ | ---------- |
| Percentuale di consegna univoca osservata | Destinatari consegnati divisi per destinatari inviati, espressi in percentuale. |
| Percentuale aperture univoche | Aperture divise per destinatari consegnati, espresse in percentuale. |
| Percentuale di click-through univoca | I selettori sono divisi per i destinatari consegnati, espressi in percentuale. |
| Percentuale di clic per apertura univoci | Persone nei gruppi di apertura e di clic divise per elementi di apertura, espresse come percentuale. |

Utilizzare N/A per i denominatori zero. Includere conteggi distinti non elaborati e conteggi di eventi. Non stimare le consegne sottraendo i mancati recapiti dagli invii.

Segnala gli eventi senza corrispondenza e il limite di risposta; gli invii e le risposte possono trovarsi ai lati opposti della finestra. Scopri le consegne mancanti e i limiti di tracciamento da proxy, scanner o invii ripetuti.

### Stato e cronologia correnti

I campi correnti e i conteggi degli elenchi smart non stabiliscono lo stato passato. Utilizza le attività conservate per la cronologia. Gli eventi con elenco statico non stabiliscono la cronologia di appartenenza all’elenco smart e gli eventi mancanti non dimostrano che non si sia mai verificata un’interazione.

Per informazioni sulla gestione dei dati con l&#39;intelligenza artificiale [!DNL Marketo] e il server MCP [!DNL Marketo Engage], vedere [Informazioni sui dati](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/marketo-ai/data-information).