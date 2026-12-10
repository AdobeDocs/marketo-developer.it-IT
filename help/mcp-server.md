---
title: Server Marketo Engage MCP
description: Scopri come collegare un assistente AI al server Marketo Engage MCP e configurare le credenziali client.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2548'
ht-degree: 1%
---

# Server MCP [!DNL Marketo Engage]

Model Context Protocol (MCP) è uno standard aperto che collega gli strumenti di intelligenza artificiale a servizi esterni. Il server MCP [!DNL Marketo Engage] collega l&#39;assistente AI a [!DNL Marketo]. Utilizzare questa pagina per configurare e verificare la connessione. Per l&#39;individuazione degli strumenti, i requisiti di disponibilità e gli esempi di prompt di marketing, vedere [Operazioni MCP ed esempi di prompt](mcp-server-operations.md).

Quando lo strumento di intelligenza artificiale chiama il server MCP, il server utilizza le credenziali in tale richiesta per eseguire la chiamata API REST corrispondente. Non è necessario installare, distribuire o eseguire software lato server.

>[!IMPORTANT]
>
>Il Model Context Protocol (MCP) è uno standard open source emergente e presenta rischi per la sicurezza o l&#39;affidabilità. Le integrazioni server MCP di Adobe e la relativa documentazione vengono fornite &quot;così come sono&quot;, senza garanzie di alcun tipo.
>La connessione di client o server MCP ai prodotti Adobe è una configurazione scelta dal cliente e i clienti sono responsabili della valutazione della sicurezza e dell’idoneità di qualsiasi integrazione MCP. Adobe non è responsabile dei problemi derivanti da configurazione errata, utilizzo errato di MCP, vulnerabilità in implementazioni di terze parti o azioni non intenzionali eseguite tramite flussi di lavoro abilitati per MCP.
>Per ridurre i rischi, Adobe incoraggia a testare le integrazioni in un ambiente sandbox prima di utilizzarle in modo produttivo e a rivedere e convalidare attentamente tutte le azioni e le risposte avviate da MCP prima di confermarle o di fare affidamento su di esse.

## Casi di utilizzo

Per trovare un prompt per il ruolo, vedere [Esempi di prompt per persona](mcp-server-operations.md#prompt-examples).

Il server fornisce l&#39;accesso ai dati e alle operazioni [!DNL Marketo]. L’assistente AI utilizza i dati restituiti per analizzare i risultati o coordinare un flusso di lavoro. Gli esempi includono:

| Ruolo | Obiettivo | Esempio di flusso di lavoro |
| ---- | ---- | ---------------- |
| Utente marketing | Comprendere l’istanza | Controllare programmi, cartelle, canali e le attività registrate di un lead. |
| Utente marketing | Analizzare le prestazioni | Confronta il coinvolgimento delle e-mail in un intervallo di reporting definito e prepara un rapporto scaricabile. |
| Utente marketing | Preparare le risorse di marketing | Crea un programma, crea un pubblico o prepara un modulo di registrazione per la revisione. |
| Amministratore | Gestire le risorse condivise | Rivedi i tag del programma, le copie dei programmi regionali e gli elenchi avanzati utilizzati da più campagne prima di modificarli. |
| Sviluppatore | Aggiornare la configurazione della campagna | Esamina le regole dell’elenco avanzato o le impostazioni del flusso della campagna e applica una modifica approvata. |
| Amministratore o sviluppatore | Combinare i dati tra i sistemi | Confrontare l&#39;attività di marketing con i risultati CRM o preparare un riepilogo dei lead per una destinazione [!DNL Slack] approvata. |

L&#39;accesso CRM, la messaggistica [!DNL Slack] e la generazione di file richiedono strumenti e autorizzazioni separati nell&#39;assistente AI. Non sono funzionalità fornite dal server MCP [!DNL Marketo]. Scopri gli strumenti disponibili prima di tentare un flusso di lavoro e rivedi le modifiche e le destinazioni di condivisione dei dati prima di approvarle.

## Funzionamento di [!DNL Marketo Engage] MCP

Comprendere l’ambito di MCP consente di impostare le aspettative prima di collegare lo strumento AI.

**Operazione MCP:**

* Fornisce l&#39;accesso ai dati e alle funzionalità [!DNL Marketo] tramite API REST standard
* Eseguire chiamate API per conto dell’utente utilizzando le credenziali fornite con ogni richiesta
* Supporto di più utenti simultanei, ciascuno connesso con le proprie credenziali
* Gestisci aggiornamento token OAuth automaticamente. Non è necessario gestire la scadenza del token
* Operare in ambienti isolati dal tenant in modo che i dati non intersechino mai con la sessione di un altro utente

**MCP non:**

* Utilizza, ospita o esegui qualsiasi modello di intelligenza artificiale o apprendimento automatico. Lo strumento di intelligenza artificiale esegue tutte le operazioni di elaborazione dell’intelligenza artificiale, non MCP
* Formazione o apprendimento da qualsiasi dato, inclusi i dati dei clienti
* Genera previsioni, consigli o decisioni. Il processo decisionale è responsabilità dello strumento di IA a valle o dell&#39;utente
* Memorizza o mantieni credenziali, dati di richiesta o stato di sessione tra le richieste
* Richiede l&#39;installazione, la distribuzione o la gestione di qualsiasi software lato server

Le richieste e le risposte MCP possono includere dati a livello di lead e informazioni personali. Richiedi solo i campi necessari per l’attività e segui i criteri della tua organizzazione prima di esportare i dati o di condividerli con un altro servizio.

## Prerequisiti

* Un&#39;istanza [!DNL Marketo] con accesso REST API abilitato
* Accesso MCP abilitato per l’ID account Munchkin
* Accesso amministratore per creare credenziali API in [!DNL Marketo] LaunchPoint
* Un client di intelligenza artificiale compatibile con MCP che supporta intestazioni di richiesta HTTP e personalizzate semplificabili
* Accesso di rete all&#39;URL del server MCP: `https://marketo-mcp.adobe.io/mcp`

## Ottieni credenziali Marketo

Sono necessari i seguenti valori dall&#39;istanza [!DNL Marketo]:

* **ID client**
* **Segreto client**
* **ID account Munchkin**

Se ne hai già uno, passa a [Configura il tuo strumento di intelligenza artificiale](#configure-your-ai-tool).

### ID client e segreto client

1. Vai a **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**.
1. Select il tuo servizio API. Se non ne hai uno, seleziona **[!UICONTROL New]** > **[!UICONTROL New Service]**, scegli **[!UICONTROL Custom]** come tipo di servizio e assegna un utente API dedicato.
1. Select **[!UICONTROL View Details]** e copia i valori **[!UICONTROL Client ID]** e **[!UICONTROL Client Secret]**.

### ID account Munchkin

1. Vai a **[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**.
1. Copia **[!UICONTROL Munchkin Account ID]**. Il formato è `XXX-XXX-XXX` e corrisponde al prefisso dell&#39;URL istanza.

## Configurare lo strumento AI

Le configurazioni variano leggermente a seconda dello strumento. In questa sezione vengono forniti esempi di connessione per gli strumenti comuni.

>[!TIP]
>
>Per connettersi a più istanze di [!DNL Marketo], aggiungere voci separate nella configurazione MCP con nomi univoci: `marketo-prod` e `marketo-staging`, ciascuna con le credenziali corrispondenti.

>[!BEGINTABS]

>[!TAB Claude Desktop]

### Claude Desktop/Web {#claude-desktop}

Claude si connette direttamente al server MCP ospitato. Non è necessario installare Node.js, scaricare un bridge o modificare `claude_desktop_config.json`.

1. Vai a **[!UICONTROL Customize]** > **[!UICONTROL Connectors]**.
1. Select **[!UICONTROL Add]** > **[!UICONTROL Add custom connector]**.
1. Immettere `https://marketo-mcp.adobe.io/mcp`, quindi selezionare **[!UICONTROL Continue]**.
1. Immettere un nome di connettore e selezionare **[!UICONTROL No sign-in]** per il metodo di accesso.
1. In **[!UICONTROL Other options]**, selezionare **[!UICONTROL Add extra header]**, scorrere fino a Intestazione personalizzata... e aggiungere ogni intestazione richiesta:

   | Intestazione | Valore |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | ID client |
   | `X-Marketo-Client-Secret` | Segreto client |
   | `X-Marketo-Munchkin-Id` | ID del tuo account Munchkin |

1. Seleziona **[!UICONTROL Add]**.

Per i piani Team ed Enterprise, un proprietario o un amministratore autorizzato deve aggiungere il connettore in **[!UICONTROL Organization settings]** > **[!UICONTROL Connectors]** prima che i membri possano connettersi ad esso. Se Claude non approva un nome di intestazione personalizzato, contatta il supporto Antropico per richiedere l’approvazione.

Dopo aver aggiunto il connettore, abilitarlo dal compositore chat per ogni conversazione in cui si desidera utilizzarlo. Consulta la [Guida del connettore MCP remoto di Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}.

>[!TAB Cursore]

### Cursore {#cursor}

Aggiungi la voce `marketo` in `mcpServers` in `~/.cursor/mcp.json` per il tuo account utente o `.cursor/mcp.json` nella directory del progetto. Mantenere i server esistenti e sostituire i segnaposto delle credenziali con i valori:

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

Verificare che il server sia acceso nelle impostazioni MCP del client. Consulta la [Guida MCP del cursore](https://docs.grok.com/build/agents-window/mcp){target="_blank"}.

>[!TAB CLI codice Claude]

### Codice Claude (CLI) {#claude-code}

Esegui il comando seguente nel terminale, sostituendo le credenziali:

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

Il comando aggiunge il server per il progetto corrente e l&#39;account utente. Per renderla disponibile in più progetti, aggiungere `--scope user`. Per verificare la connessione in Claude Code, eseguire `/mcp`. Consulta la Guida MCP di [Claude Code](https://code.claude.com/docs/en/mcp){target="_blank"}.

Il comando memorizza i valori di intestazione forniti nella configurazione client.

>[!TAB Codice OpenAI]

### Codice OpenAI {#codex}

Aggiungi quanto segue a `~/.codex/config.toml`, mantenendo eventuali configurazioni esistenti:

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Impostare `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` e `MARKETO_MUNCHKIN_ID` nell&#39;ambiente del processo che esegue Codex. I valori in `env_http_headers` sono nomi di variabili di ambiente, non credenziali.

Avviare una nuova sessione Codex ed eseguire `/mcp` per verificare la connessione. Consulta la Guida di [OpenAI Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}.

>[!TAB CLI Gemini]

### CLI Gemini

Per aggiungere il server MCP [!DNL Marketo Engage] alla configurazione utente, impostare `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` e `MARKETO_MUNCHKIN_ID` nell&#39;ambiente shell. Quindi esegui il seguente comando:

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

I valori di intestazione salvati sono credenziali, non riferimenti a variabili di ambiente. Proteggere il file di configurazione e non eseguirne il commit nel controllo delle versioni.

Per aggiungere il server a un progetto, omettere `-s user` ed eseguire il comando dalla directory del progetto. Per configurare manualmente il server, aggiungere gli stessi valori di server e intestazione in `mcpServers` in `.gemini/settings.json` o `~/.gemini/settings.json`.

Riavviare la sessione ed eseguire `/mcp` per verificare la connessione. Consulta la Guida MCP di [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}.

>[!TAB Codice VS con Copilot GitHub]

### Codice VS con GitHub Copilot {#vscode}

Per aggiungere il server a Copilot con la configurazione guidata:

1. In una sessione di chat Copilot, selezionare l&#39;interfaccia Copilot.
1. Eseguire **[!UICONTROL Chat: Open Customizations]**, quindi selezionare **[!UICONTROL MCP Servers]** > **[!UICONTROL Add Server]**.
1. Immettere un nome di server e `https://marketo-mcp.adobe.io/mcp`.
1. Select **[!UICONTROL HTTP]** e scegliere **[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**.
1. Aggiungi le tre intestazioni richieste:

   | Intestazione | Valore |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. Impostare le tre variabili di ambiente nell&#39;ambiente che esegue Codice VS o nell&#39;host remoto.
1. Salva la configurazione e avvia una nuova sessione Copilot.

Esaminare eventuali richieste di attendibilità del server. Chiedere quindi a Copilot di elencare i canali disponibili [!DNL Marketo] per verificare la connessione.

Per configurare il server senza la configurazione guidata, aggiungere questa voce a `mcpServers` in `~/.copilot/mcp-config.json` o in `$COPILOT_HOME/mcp-config.json` se si imposta `COPILOT_HOME`. Mantieni i server esistenti:

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

La configurazione del Copilot nativo utilizza `mcpServers` e `${MARKETO_CLIENT_ID}` riferimenti. I file gestiti dall&#39;editor come `.vscode/mcp.json` utilizzano il formato `servers` e i riferimenti `${env:MARKETO_CLIENT_ID}` separati. La configurazione del Copilot non legge direttamente tali file; è possibile inoltrare solo le definizioni idonee. Non mescolare i due formati. Consulta la Guida alla configurazione MCP di [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}.

>[!TAB Copilot Studio]

### Copilot Studio

Attiva l&#39;orchestrazione generativa per l&#39;agente prima di aggiungere strumenti MCP. Utilizzare un connettore personalizzato per definire tutte e tre le intestazioni [!DNL Marketo] richieste. L’intestazione di una singola chiave API della procedura guidata di onboarding MCP non fornisce tutti e tre i valori.

Nella pagina **[!UICONTROL Tools]** del tuo agente, seleziona **[!UICONTROL Add a tool]** > **[!UICONTROL New tool]** > **[!UICONTROL Custom connector]**. In Power Apps, creare un connettore personalizzato e utilizzare **[!UICONTROL Swagger editor]** per immettere la seguente definizione:

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

Salva o aggiorna il connettore, quindi torna a Copilot Studio. Aggiungi il connettore all&#39;agente e apri la sezione **[!UICONTROL Inputs]** del connettore. Aggiungi ogni intestazione come input e fornisci il relativo valore dalla connessione o da un&#39;espressione Power Fx controllata. Non includere le credenziali nella definizione OpenAPI e nelle istruzioni dell’agente.

Se aggiorni la definizione OpenAPI di un connettore esistente, rimuovi e aggiungi nuovamente il connettore in ogni agente che lo utilizza. L&#39;agente deve aggiornare gli input del connettore prima che le modifiche siano disponibili.

>[!IMPORTANT]
>
>Problemi durante l&#39;inoltro dei nomi di intestazione che iniziano con `X-`. Supporto per intestazione personalizzata di Copilot Studio. Verifica che tutti e tre i nomi di intestazione di Marketo raggiungano il server. Se un&#39;intestazione non viene inoltrata, contattare il supporto tecnico Microsoft; non rinominarla perché il server MCP Marketo richiede questi nomi.

Consulta la [Guida di Microsoft per la connessione di un agente a un server MCP esistente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} e [l&#39;aggiunta di intestazioni personalizzate ai connettori MCP in Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}.

>[!TAB Glean]

### Glean {#glean}

Per aggiungere `https://marketo-mcp.adobe.io/mcp`, seguire la [Guida alla configurazione del server MCP di Glean](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}. Controllare prima il catalogo **[!UICONTROL Connectors]**. Per un server personalizzato o non elencato, utilizzare **[!UICONTROL Admin console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**.

Il team del supporto tecnico [Glean deve configurare le intestazioni personalizzate](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"} di seguito. Includi il nome del server, l’URL e i nomi di intestazione richiesti nella richiesta di supporto e coordina la gestione sicura dei valori delle credenziali. Una connessione chiave API standard da sola non fornisce tutte e tre le intestazioni.

| Intestazione | Valore |
| ------ | ----- |
| `X-Marketo-Client-Id` | ID client |
| `X-Marketo-Client-Secret` | Segreto client |
| `X-Marketo-Munchkin-Id` | ID del tuo account Munchkin |

Dopo che Glean conferma che le intestazioni sono attive, verifica la connessione con una richiesta di sola lettura prima di rendere gli strumenti disponibili ad altri utenti.

>[!TAB Altri strumenti]

### Altri strumenti {#other-tools}

Adobe ospita il server MCP [!DNL Marketo] e lo espone a un URL pubblico. Qualsiasi client MCP che supporta server remoti tramite il trasporto HTTP semplificabile si connette ad esso.
I client che supportano connessioni HTTP remote dirette non richiedono un bridge o un software server installato localmente. Se lo strumento non è elencato sopra, utilizza i dettagli di connessione riportati di seguito per configurarlo manualmente.

**Dettagli connessione:**

| Impostazione | Valore |
| ------- | ----- |
| Trasporto | HTTP (HTTP semplificabile) |
| URL server | `https://marketo-mcp.adobe.io/mcp` |

**Intestazioni di autenticazione:**

Invia tutte e tre le intestazioni con ogni richiesta. La posizione in cui inserisci l’URL del server e le intestazioni dipende dallo strumento, quindi consulta la relativa documentazione MCP.

| Intestazione | Valore |
| ------ | ----- |
| `X-Marketo-Client-Id` | ID client |
| `X-Marketo-Client-Secret` | Segreto client |
| `X-Marketo-Munchkin-Id` | ID del tuo account Munchkin |

Se lo strumento accetta una configurazione JSON, inizia con gli esempi di [Cursore](#cursor) o [Codice VS](#vscode) e regola le chiavi e la sintassi della variabile di ambiente in modo che corrispondano allo schema dello strumento.

>[!ENDTABS]

Dopo la connessione, chiedere all&#39;assistente AI di utilizzare il server MCP [!DNL Marketo] per elencare i canali disponibili senza modificare i dati. Ispeziona la chiamata dello strumento e la relativa risposta per verificare che la richiesta utilizzi il server previsto e restituisca i dati senza un errore di connessione o autenticazione.

## Operazioni disponibili {#available-operations}

Utilizzare l&#39;assistente connesso per individuare gli strumenti correnti anziché affidarsi a un elenco di comandi fisso. Per i prompt di individuazione e le limitazioni delle credenziali client, vedere [Individuazione delle operazioni disponibili](mcp-server-operations.md#supported-operations).

Per esempi orientati alle attività che includono programmi, campagne, tipi di pubblico, moduli e rapporti, vedi [Esempi di prompt](mcp-server-operations.md#prompt-examples).

## Risoluzione dei problemi

| Errore | Causa | Correggi |
| ------- | ------- | ----- |
| &quot;Credenziali Marketo non fornite&quot; | Uno o più di `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` o `X-Marketo-Munchkin-Id` sono mancanti. | Verifica che tutte le intestazioni delle credenziali del client Marketo siano presenti nella configurazione. |
| &quot;401 Non autorizzato&quot; | Credenziali mancanti, non valide o scadute. Con le credenziali client di Marketo, l’ID client o il segreto client non è corretto. Con un token IMS, il token non è valido o è scaduto. | Verifica le credenziali per il metodo di autenticazione. Per le credenziali client, ricontrolla **[!UICONTROL Client ID]** e **[!UICONTROL Client Secret]** in **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**. Per un token IMS, genera un nuovo token e aggiorna l&#39;intestazione `Authorization`. |
| &quot;403 Forbidden&quot; | Le credenziali sono valide, ma l&#39;istanza [!DNL Marketo] non è abilitata per l&#39;accesso MCP. | Contatta l&#39;amministratore MCP di [!DNL Marketo] per abilitare l&#39;accesso MCP per il tuo ID account Munchkin. |
| &quot;Troppe richieste&quot; (limite di tariffa) | Hai inviato troppe richieste in un breve periodo o troppe richieste contemporaneamente e hai raggiunto i limiti API dell&#39;istanza [!DNL Marketo]. | Riduci la frequenza e il numero di richieste inviate contemporaneamente e attendi un breve periodo di tempo prima di riprovare. Utilizza un utente API dedicato per tenere traccia e gestire la tua quota. |
| Timeout o rifiuto della connessione | Il server MCP non è raggiungibile dalla rete. | Conferma di poter raggiungere l’URL del server dal tuo ambiente. Se applicabile, controlla i requisiti VPN. |
| Le chiamate allo strumento restituiscono risultati vuoti | L’utente API non dispone delle autorizzazioni necessarie per il tipo di risorsa richiesto. | Chiedi all&#39;amministratore di [!DNL Marketo] di rivedere il ruolo utente API e le autorizzazioni. |

## Considerazioni sulla sicurezza

>[!IMPORTANT]
>
>Utilizza un utente API dedicato in [!DNL Marketo] con solo le autorizzazioni necessarie per il tuo lavoro. Non riutilizzare le credenziali di amministratore per l’accesso API.

* **Credenziali per richiesta.** L’ID client, il segreto client e l’ID Munchkin vengono trasmessi nelle intestazioni HTTP a ogni richiesta. Il server non mantiene le credenziali del cliente.
* **Isolamento multi-tenant.** Ogni richiesta utilizza il proprio set di credenziali. I dati non si intersecano con la sessione di un altro utente.
* **Munchkin DI ID inserire nell&#39;elenco Consentiti.** Il server accetta solo richieste per [!DNL Marketo] istanze approvate. Le richieste che utilizzano un Munchkin ID non autorizzato vengono rifiutate con un errore 403.
* **Limiti di velocità API.** Il server MCP eredita i limiti di velocità API dell&#39;istanza [!DNL Marketo]. Utilizza un utente API dedicato per monitorare e gestire il consumo di quote.
* **Mantieni le credenziali al di fuori del controllo della versione.** Utilizza la sintassi supportata dal client per la gestione segreta o per le variabili di ambiente. La sintassi varia in base al client e l&#39;espansione della shell in un comando di installazione può comunque salvare le credenziali letterali in un file di configurazione. Protezione dei file di configurazione personali e dei file del repository.

## Governance e conservazione dei dati

### Gestione delle credenziali

* Il servizio non mantiene le credenziali del cliente e il cliente le fornisce per richiesta, il che consente di limitare l’esposizione delle credenziali all’interno del servizio.

### Modello di interazione API

* Utilizzo agente: gli agenti utilizzano il server MCP per richiamare le API Marketo supportate.
* Allineamento modello di autenticazione: il servizio utilizza lo stesso modello di autenticazione API esterna documentato per le API Marketo.

### Autenticazione e autorizzazione

* Privilegi minimi: le autorizzazioni effettive vengono ereditate dall&#39;utente Marketo solo API assegnato al servizio LaunchPoint del cliente, consentendo l&#39;amministrazione dei privilegi minimi nella configurazione Marketo del cliente.
* Nessuna persistenza dei token lato server: il servizio continua a evitare l’archiviazione lato server delle credenziali del cliente o dei token.  

### Registrazione e monitoraggio

* Registrazione di sicurezza: i registri JSON strutturati vengono instradati attraverso Fluent Bit a Splunk, con mascheramento dei dati sensibili e filtro aggiuntivo per supportare i requisiti di conformità.
* Supporto di audit: questi controlli supportano il monitoraggio continuo della disponibilità dei servizi, degli eventi relativi alla sicurezza e della qualità operativa.
* Nessun archivio segreto lato server: la distribuzione MCP non memorizza le credenziali del cliente e i client devono fornirle per richiesta.
* Gestione dei token: i token di accesso hanno vita breve, le risposte dei token sono contrassegnate come non archiviate e i token sono accettati tramite meccanismi di autorizzazione standard anziché tramite la trasmissione di stringhe di query.
* Accesso operativo basato sul ruolo: l’accesso all’implementazione amministrativa è gestito tramite i ruoli dell’infrastruttura Adobe e i controlli basati sul gruppo, mentre le autorizzazioni del piano dati vengono ereditate dalla configurazione utente dell’API Marketo del cliente.
* Audit e osservabilità: la registrazione, il mascheramento, il monitoraggio e gli avvisi di sicurezza sono abilitati per supportare l’indagine, il tracciamento dello stato del servizio e la supervisione operativa.
