---
title: E-mail
feature: REST API
description: Utilizza Marketo Asset REST API per recuperare e-mail, gestirne il contenuto e lo stato di approvazione e controllare le dipendenze.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1631'
ht-degree: 10%
---
# E-mail

Le e-mail sono record di risorse che definiscono i metadati dei messaggi e la configurazione del contenuto. Inoltre, definiscono le impostazioni e lo stato di approvazione.

Per lo schema API completo, vedi [riferimento all&#39;endpoint e-mail](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)).

Le e-mail create con il nuovo e-mail designer possono essere visualizzate nelle risposte degli endpoint e-mail v1, ad esempio [Ottieni e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`). Alcuni campi possono essere nulli o incompleti. Per informazioni dettagliate sulla risorsa, utilizza gli endpoint in questo articolo. Per elencare le e-mail, utilizza l&#39;endpoint [filter](#filter) (`GET /rest/asset/v2/email/filter`).

Le e-mail sono identificate dal relativo ID e-mail Marketo (ad esempio, `146`). Utilizza questo ID nel percorso e nei campi seguenti:

* `contentId`
* `assetId`
* `assetIds`

## Intestazioni di richiesta {#access}

Per autenticare le richieste, invia un token di accesso nell&#39;intestazione `Authorization`. Per ulteriori dettagli, vedere [Autenticazione](authentication.md). Le richieste richiedono anche l&#39;intestazione `x-app-type`, impostata su `marketo`:

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## Autorizzazioni

Per gli utenti solo API, le autorizzazioni sono verificate per area di lavoro. Il ruolo API deve concedere l’autorizzazione nell’area di lavoro che contiene la risorsa.

| Endpoint | Autorizzazione necessaria |
| --- | --- |
| [Ricevi e-mail per ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | Assets di sola lettura o Assets di lettura e scrittura nell’area di lavoro dell’e-mail |
| [Ricevi e-mail in blocco](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | Assets di sola lettura o Assets di lettura e scrittura nell’area di lavoro di ogni e-mail |
| [Elenca e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | Assets di sola lettura o Assets di lettura/scrittura nell&#39;area di lavoro richiesta o nell&#39;area di lavoro di `folderId` |
| [Crea e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | Assets di lettura-scrittura nell’area di lavoro di destinazione |
| [Aggiorna e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | Assets di lettura e scrittura nell’area di lavoro dell’e-mail |
| [Clona e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | Assets di lettura e scrittura sia nell’area di lavoro dell’e-mail di origine che in quella di destinazione |
| [Aggiorna stato e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | Assets di lettura e scrittura nell’area di lavoro dell’e-mail |
| [Elimina e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | Assets di lettura e scrittura nell’area di lavoro dell’e-mail |
| [E-Mail Di Eliminazione In Blocco](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | Valore Assets di lettura/scrittura nell’area di lavoro di ogni e-mail |
| [Ricevi e-mail utilizzato da](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | Assets di sola lettura o Assets di lettura/scrittura |
| [Messaggi E-Mail In Blocco Utilizzati Da](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | Assets di sola lettura o Assets di lettura/scrittura |

Quando una richiesta fornisce `workspaceId` insieme a `folderId` o `programId`, `workspaceId` deve corrispondere all&#39;area di lavoro di tale cartella o programma.

## Risposte

Le risposte riuscite contengono `success`, `requestId` e, per la maggior parte degli endpoint, un `result`. La maggior parte degli endpoint restituisce `result` come array di [oggetti e-mail](#email-object). L&#39;endpoint del filtro restituisce invece un [oggetto page](#filter) e gli endpoint di eliminazione non restituiscono `result`.

### Oggetto e-mail

Gli oggetti E-mail contengono i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `id` | stringa | ID Marketo dell’e-mail. |
| `name` | stringa | Nome e-mail. |
| `description` | stringa | Descrizione e-mail. |
| `appType` | stringa | Tipo di applicazione della risorsa. |
| `headers` | oggetto | Intestazioni dei messaggi. Vedi [Intestazioni](#headers). |
| `metadata` | oggetto | Informazioni di audit per la risorsa. Vedi [Metadati](#metadata). |
| `settings` | oggetto | Impostazioni e-mail. Vedi [Impostazioni](#settings). |
| `status` | stringa | Stato dell’e-mail. |
| `state` | stringa | Stato di questa versione del messaggio e-mail. |
| `virtualId` | stringa | Identificatore condiviso da tutte le versioni dell’e-mail. |
| `associatedStates` | array | Versioni/stati della risorsa (ad esempio, bozza o approvata). Ogni voce contiene `contentId`, `externalId` e `state`. |
| `appData` | oggetto | Posizione e contesto del programma dell’e-mail. Vedi [Dati app](#app-data). |
| `templateId` | stringa | ID del modello e-mail su cui si basa l’e-mail. |
| `externalId` | stringa | Identificatore esterno dell’e-mail. |
| `editorContext` | oggetto | Contesto dell’editor. Contiene `dynamicContent` (oggetto). |
| `scriptEngine` | stringa | Motore di script utilizzato per l’e-mail. |
| `data` | oggetto | Contenuto e-mail. Contiene `html.body` (stringa), `text.body` (stringa) e `text.syncFromHtml` (booleano). Restituito da:<ul><li>Ottieni per ID</li><li>Recupero in blocco</li><li>Creare</li><li>Aggiornamento</li><li>Duplica</li><li>Aggiorna stato e-mail</li></ul>Non restituito dal filtro. |

#### Intestazioni

Le intestazioni dei messaggi contengono i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `subject` | stringa | Oggetto e-mail. Obbligatorio in fase di creazione. |
| `fromName` | stringa | Nome mittente. |
| `fromEmail` | stringa | Indirizzo e-mail del mittente. |
| `replyEmail` | stringa | Indirizzo e-mail di risposta. |
| `preheader` | stringa | Testo di preintestazione. |
| `ccEmails` | array di stringhe | Destinatari CC. |

#### Metadati

I metadati contengono i seguenti campi di audit:

| Campo | Tipo |
| --- | --- |
| `createdBy` | stringa |
| `createdAt` | stringa |
| `createdById` | stringa |
| `createdByAepId` | stringa |
| `modifiedBy` | stringa |
| `modifiedAt` | stringa |
| `modifiedById` | stringa |
| `modifiedByAepId` | stringa |

#### Impostazioni

La tabella seguente mostra le impostazioni accettate nelle richieste e restituite nelle risposte:

| Campo | Tipo | Richiesta | Risposta |
| --- | --- | --- | --- |
| `isOperational` | booleano | Sì | Sì |
| `isTextOnly` | booleano | Sì | Sì |
| `isWebPageView` | booleano | Sì | Sì |
| `enableUrlTracking` | booleano | Sì | Sì |
| `brandedDomain` | stringa | Sì | Sì |
| `dedicatedIp` | stringa | Sì | No |
| `disableOpenTracking` | booleano | No | Sì |

#### Dati app

I dati dell’app descrivono la posizione e il contesto del programma dell’e-mail:

| Campo | Tipo | Richiesta | Risposta | Descrizione |
| --- | --- | --- | --- | --- |
| `editorType` | stringa | Sì | Sì | Tipo di editor. |
| `workspaceId` | stringa | Sì | Sì | ID Workspace. |
| `folderId` | stringa | Sì | Sì | ID cartella. |
| `programId` | stringa | Sì | Sì | ID programma. Nelle risposte, è presente solo quando l’e-mail risiede in un programma. |
| `programName` | stringa | No | Sì | Nome del programma. Presente solo quando l’e-mail si trova sotto un programma. |
| `programType` | stringa | No | Sì | Tipo di programma. Presente solo quando l’e-mail si trova sotto un programma. |

### Errori

Le risposte di errore contengono `success`, `requestId` e un array `errors`. Ogni voce può contenere i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `key` | stringa | Chiave di errore. |
| `message` | stringa | Messaggio di errore |
| `code` | stringa | Codice di errore. |
| `dynamicMessage` | stringa | Messaggio di errore con valori dinamici. |
| `type` | stringa | Gravità della voce: `info`, `warning` o `error`. |
| `source` | stringa | Origine della voce. Gli esempi includono:<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | stringa | Messaggio di errore |
| `errorPosition` | oggetto | Posizione nel contenuto a cui si riferisce la voce (per errori di script/convalida). |

## Query

Recupera i metadati e-mail per ID e-mail Marketo, per un elenco di ID o con l’endpoint del filtro.

### Per ID

Restituisce una singola e-mail, compreso il relativo contenuto.

#### Richiesta

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### Risposta

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Recupero in blocco

Recupera più e-mail per ID in una singola richiesta, compreso il loro contenuto. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

#### Richiesta

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Risposta

La risposta ha lo stesso formato di [Per ID](#by-id), con un [oggetto e-mail](#email-object) per risorsa in `result`.

### Filtro

L’endpoint filtro esegue ricerche all’interno di un’area di lavoro e supporta parametri di query aggiuntivi. `workspaceId` è obbligatorio.

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `workspaceId` | stringa | Obbligatorio. Identificatore Workspace utilizzato per la richiesta di filtro. |
| `folderId` | stringa | Filtra i risultati in una singola cartella o programma. |
| `folderType` | stringa | Tipo di `folderId`: `Folder` o `Program`. |
| `status` | array di stringhe | Parametro ripetuto che filtra per uno o più stati e-mail. |
| `pageIndex` | intero | Indice di pagina a base zero per risultati impaginati. |
| `pageSize` | intero | Numero massimo di risultati da restituire per pagina. Il valore massimo è 50. |
| `createdAtStart` | stringa | Restituisce le risorse create in corrispondenza o dopo questa marca temporale. |
| `createdAtEnd` | stringa | Restituisce le risorse create in corrispondenza o prima di questa marca temporale. |
| `modifiedAtStart` | stringa | Restituisce le risorse modificate in corrispondenza o dopo questa marca temporale. |
| `modifiedAtEnd` | stringa | Restituisce le risorse modificate in corrispondenza o prima di questa marca temporale. |
| `name` | stringa | Filtra i risultati per nome e-mail. |
| `sortKey` | stringa | Seleziona il campo utilizzato per ordinare i risultati. |
| `sortOrder` | stringa | Imposta la direzione di ordinamento: `ASC` o `DESC`. |
| `isCreatedByMe` | booleano | Limita i risultati alle risorse create dall&#39;utente corrente. |
| `isModifiedByMe` | booleano | Limita i risultati all&#39;ultima modifica apportata dall&#39;utente corrente alle risorse. |
| `templateId` | stringa | Filtra i risultati in base all’identificatore del modello. |
| `scriptEngine` | stringa | Filtra i risultati in base alla configurazione del motore di script. |
| `isValueNonNullable` | stringa | Filtri basati sul fatto che il valore non sia nullable. |
| `includeArchived` | booleano | Include nei risultati le risorse archiviate. |

Per trovare un&#39;e-mail per nome, utilizzare il parametro `name`.

#### Richiesta

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Risposta

`result` è un oggetto pagina contenente `totalItems`, `pageSize`, `currentPage` e un array `items` di [oggetti e-mail](#email-object). Gli elementi non includono `data`.

Il conteggio di `totalItems` include varianti di test A/B. Tuttavia, le e-mail della variante di test A/B non vengono restituite in `items`.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Creare

Per creare un’e-mail, invia un payload JSON. `name`, `appData` e `headers` sono obbligatori. `headers.subject` è obbligatorio e `appData` deve includere almeno uno tra `folderId`, `workspaceId` o `programId`.

### Crea campi

La richiesta accetta i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `name` | stringa | Obbligatorio. Nome e-mail. |
| `description` | stringa | Descrizione e-mail. |
| `appData` | oggetto | Obbligatorio. Dove viene creata l’e-mail e come viene modificata. Vedi [Dati app](#app-data) per i campi di richiesta. |
| `headers` | oggetto | Obbligatorio. Intestazioni dei messaggi. `subject` è obbligatorio. Vedi [Intestazioni](#headers) per i campi. |
| `settings` | oggetto | Impostazioni e-mail. Consulta [Impostazioni](#settings) per i campi della richiesta. |
| `data` | oggetto | Contenuto e-mail: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | oggetto | Contesto editor: `dynamicContent`. |
| `templateId` | stringa | ID del modello e-mail da cui creare l’e-mail. Se fornito, il contenuto del modello sovrascrive qualsiasi `data` inviato nella richiesta. |

### Richiesta

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### Risposta

Restituisce l&#39;e-mail creata come [oggetto e-mail](#email-object), nello stesso formato di [Per ID](#by-id).

## Aggiornamento

Per aggiornare un’e-mail, specifica il relativo ID e-mail Marketo e invia i campi da modificare. Tutte le proprietà sono facoltative e non è richiesto alcun campo di intestazione. La richiesta accetta i campi seguenti, come descritto in [Crea](#create):

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

Quando viene fornito `templateId`, il contenuto del modello sovrascrive sia il contenuto esistente dell&#39;e-mail che qualsiasi `data` inviato nella richiesta.

### Richiesta

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### Risposta

Restituisce l&#39;e-mail aggiornata come [oggetto e-mail](#email-object), nello stesso formato di [Per ID](#by-id).

## Gestisci stato

Le e-mail utilizzano una bozza e un ciclo di vita approvato. Per modificare lo stato di approvazione di un’e-mail, utilizza l’endpoint di transizione dello stato. `contentId` e `action` sono obbligatori.

I valori `action` validi sono:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Richiesta

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### Risposta

Restituisce l&#39;e-mail dopo la transizione come [oggetto e-mail](#email-object), nello stesso formato di [Per ID](#by-id).

## Duplica

Per creare una copia di un messaggio e-mail esistente, utilizza l’endpoint clone. `assetId`, `newAsset.name` e `newAsset.appData` sono obbligatori. `newAsset.description` è facoltativo.

`newAsset.appData` identifica la cartella, il programma o l&#39;area di lavoro di destinazione. Deve includere almeno uno tra `folderId`, `workspaceId` o `programId`. Se `workspaceId` viene fornito insieme a `folderId` o `programId`, deve corrispondere all&#39;area di lavoro di tale cartella o programma.

### Richiesta

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### Risposta

Restituisce la nuova e-mail come [oggetto e-mail](#email-object), nello stesso formato di [Per ID](#by-id).

## Elimina

Per eliminare un’e-mail, specifica il relativo ID e-mail Marketo.

### Richiesta

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Questo endpoint accetta la risorsa `id` nel percorso e non definisce un corpo di richiesta.

### Risposta

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### Eliminazione in blocco

Elimina più e-mail per ID in una singola richiesta. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

Per eliminare le risorse anche se vi fanno riferimento altre risorse, impostare `ignoreUsedBy` su `true`.

#### Richiesta

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## Utilizzato da

Per recuperare le risorse che fanno riferimento a un messaggio e-mail, utilizza l&#39;endpoint `usedby`. `assetId` è obbligatorio. `pageIndex`, `pageSize` e `type` sono facoltativi.

### Richiesta

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### Risposta

`result` è un array di risorse di riferimento. Ogni voce contiene i campi seguenti:

* `id`
* `name`
* `appData`, contenente `editorType`, `folderId` e `workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails` contiene `totalItems`, `pageSize` e `currentPage`.

La seguente risposta si riferisce a un messaggio e-mail a cui nessun’altra risorsa fa riferimento:

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Bulk utilizzato da

Restituisce un valore che indica se ogni e-mail specificata viene utilizzata e il numero di posizioni in cui viene utilizzata (`count`). Non restituisce le risorse di riferimento stesse. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 50 risorse.

#### Richiesta

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Note

* Le funzioni di recupero in blocco e di eliminazione in blocco accettano un massimo di 20 risorse per richiesta. Il valore Bulk utilizzato da accetta un massimo di 50.
* Il valore massimo dell&#39;endpoint del filtro `pageSize` è 50.
* Utilizza il [riferimento endpoint](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) per lo schema completo dei campi disponibili.
