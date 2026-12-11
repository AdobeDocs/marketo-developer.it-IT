---
title: Modelli e-mail
feature: REST API
description: Utilizza Marketo Asset REST API per recuperare i modelli e-mail, gestirne il contenuto e lo stato di approvazione e controllare le dipendenze.
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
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
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# Modelli e-mail

I modelli e-mail definiscono la struttura e il layout riutilizzabile utilizzati per creare le e-mail.

Per lo schema API completo, consulta il [riferimento all&#39;endpoint del modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)).

I modelli e-mail creati con il nuovo e-mail designer vengono visualizzati nelle risposte all&#39;endpoint del modello e-mail v1, ad esempio [Ottieni modelli e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`). Alcuni campi sono nulli o incompleti. Per informazioni dettagliate sulla risorsa, utilizza gli endpoint in questo articolo. Per elencare i modelli di posta elettronica, utilizzare l&#39;endpoint [filter](#filter) (`GET /rest/asset/v2/emailtemplate/filter`).

La risorsa `id` (ad esempio, `699d693f27db741b95231274`) identifica i modelli e-mail. Utilizza questo ID nel percorso e nei campi seguenti:

* `contentId`
* `assetId`
* `assetIds`

L&#39;ID Marketo del modello viene restituito in `externalId`.

## Intestazioni di richiesta

Per autenticare le richieste, invia un token di accesso nell&#39;intestazione `Authorization`. Per ulteriori dettagli, vedere [Autenticazione](authentication.md). Le richieste richiedono anche l&#39;intestazione `x-app-type`, impostata su `marketo`:

I modelli e-mail sono identificati dalla relativa risorsa `id` (ad esempio, `699d693f27db741b95231274`). Utilizza questo ID nel percorso e nei campi seguenti:

* `contentId`
* `assetId`
* `assetIds`

L&#39;ID Marketo del modello viene restituito in `externalId`.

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
| [Ottieni modello e-mail per ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | Assets di sola lettura o Assets di lettura e scrittura nell’area di lavoro del modello |
| [Recupero in blocco dei modelli di posta elettronica](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | Assets di sola lettura o Assets di lettura e scrittura nell’area di lavoro di ciascun modello |
| [Elenca modelli e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | Assets di sola lettura o Assets di lettura/scrittura nell&#39;area di lavoro richiesta o nell&#39;area di lavoro di `folderId` |
| [Crea modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | Assets di lettura-scrittura nell’area di lavoro di destinazione |
| [Aggiorna modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | Assets di lettura-scrittura nell’area di lavoro del modello |
| [Clona modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | Assets di lettura-scrittura sia nell&#39;area di lavoro del modello di origine che in quella di destinazione |
| [Aggiorna stato modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | Assets di lettura-scrittura nell’area di lavoro del modello |
| [Elimina modello e-mail](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | Assets di lettura-scrittura nell’area di lavoro del modello |
| [Modelli e-mail per eliminazione in blocco](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | Assets di lettura e scrittura nell’area di lavoro di ciascun modello |
| [Ottieni Modello E-Mail Utilizzato Da](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) | Assets di sola lettura o Assets di lettura/scrittura |
| [Recupero in blocco dei modelli di posta elettronica utilizzati da](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate) | Assets di sola lettura o Assets di lettura/scrittura |

Quando una richiesta fornisce `workspaceId` insieme a `folderId`, `workspaceId` deve corrispondere all&#39;area di lavoro di quella cartella.

## Risposte

Le risposte riuscite contengono `success`, `requestId` e, per la maggior parte degli endpoint, un `result`. La maggior parte degli endpoint restituisce `result` come array di [oggetti modello e-mail](#email-template-object). L&#39;endpoint del filtro restituisce invece un [oggetto page](#filter) e gli endpoint di eliminazione non restituiscono `result`.

### Oggetto modello e-mail

Gli oggetti modello e-mail contengono i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `id` | stringa | ID risorsa del modello e-mail. |
| `name` | stringa | Nome del modello e-mail. |
| `description` | stringa | Descrizione del modello e-mail. |
| `appType` | stringa | Tipo di applicazione della risorsa. |
| `metadata` | oggetto | Informazioni di audit per la risorsa. Vedi [Metadati](#metadata). |
| `status` | stringa | Stato del modello e-mail. |
| `state` | stringa | Stato di questa versione del modello e-mail. |
| `virtualId` | stringa | Identificatore condiviso da tutte le versioni del modello e-mail. |
| `associatedStates` | array | Versioni/stati della risorsa (ad esempio, bozza o approvata). Ogni voce contiene `contentId`, `externalId` e `state`. |
| `version` | intero | Numero di versione del modello e-mail. |
| `appData` | oggetto | Posizione del modello e-mail. Contiene `editorType`, `folderId` e `workspaceId`. |
| `externalId` | stringa | ID Marketo del modello e-mail. |
| `scriptEngine` | stringa | Motore di script utilizzato per il modello e-mail. |
| `data` | oggetto | Contenuto del modello e-mail. Contiene `html.body` (stringa), `text.body` (stringa) e `text.syncFromHtml` (booleano). Restituito da:<ul><li>Ottieni per ID</li><li>Recupero in blocco</li><li>Creare</li><li>Aggiornamento</li><li>Duplica</li><li>Aggiorna stato modello e-mail</li></ul>Non restituito dal filtro. |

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

Puoi recuperare i metadati del modello e-mail per ID risorsa, per un elenco di ID o con l’endpoint del filtro.

### Per ID

Restituisce un singolo modello e-mail, incluso il relativo contenuto.

#### Richiesta

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### Risposta

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Recupero in blocco

Recupera più modelli e-mail per ID in un’unica richiesta, compreso il loro contenuto. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

#### Richiesta

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Risposta

La risposta ha lo stesso formato di [Per ID](#by-id), con un [oggetto modello e-mail](#email-template-object) per risorsa in `result`.

### Filtro

L’endpoint del filtro esegue ricerche all’interno di un’area di lavoro. Il parametro `workspaceId` è obbligatorio.

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| `workspaceId` | stringa | Obbligatorio. Identificatore Workspace utilizzato per la richiesta di filtro. |
| `folderId` | stringa | Filtra i risultati in una singola cartella o programma. |
| `folderType` | stringa | Tipo di `folderId`: `Folder` o `Program`. |
| `status` | array di stringhe | Parametro ripetuto che filtra per uno o più stati. |
| `pageIndex` | intero | Indice di pagina a base zero per risultati impaginati. |
| `pageSize` | intero | Numero massimo di risultati da restituire per pagina. Il valore massimo è 50. |
| `createdAtStart` | stringa | Restituisce le risorse create in corrispondenza o dopo questa marca temporale. |
| `createdAtEnd` | stringa | Restituisce le risorse create in corrispondenza o prima di questa marca temporale. |
| `modifiedAtStart` | stringa | Restituisce le risorse modificate in corrispondenza o dopo questa marca temporale. |
| `modifiedAtEnd` | stringa | Restituisce le risorse modificate in corrispondenza o prima di questa marca temporale. |
| `name` | stringa | Filtra i risultati per nome del modello e-mail. |
| `sortKey` | stringa | Seleziona il campo utilizzato per ordinare i risultati. |
| `sortOrder` | stringa | Imposta la direzione di ordinamento: `ASC` o `DESC`. |
| `isCreatedByMe` | booleano | Limita i risultati alle risorse create dall&#39;utente corrente. |
| `isModifiedByMe` | booleano | Limita i risultati all&#39;ultima modifica apportata dall&#39;utente corrente alle risorse. |
| `scriptEngine` | stringa | Filtra i risultati in base alla configurazione del motore di script. |
| `isValueNonNullable` | stringa | Filtri basati sul fatto che il valore non sia nullable. |
| `includeArchived` | booleano | Include nei risultati le risorse archiviate. |

Per trovare un modello per nome, utilizzare il parametro `name`.

#### Richiesta

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Risposta

`result` è un oggetto pagina contenente `totalItems`, `pageSize`, `currentPage` e un array `items` di [oggetti modello e-mail](#email-template-object). Gli elementi non includono `data`.

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Creare

Per creare un modello e-mail, invia un payload JSON. `name` e `appData` sono obbligatori. `appData` deve includere almeno uno di `folderId` o `workspaceId`.

### Crea campi

La richiesta accetta i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `name` | stringa | Obbligatorio. Nome del modello e-mail. |
| `description` | stringa | Descrizione del modello e-mail. |
| `appData` | oggetto | Obbligatorio. Dove è archiviato il modello e come è modificato: `editorType`, `folderId`, `workspaceId`. |
| `data` | oggetto | Contenuto modello e-mail: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | oggetto | Contesto editor: `dynamicContent`. |

### Richiesta

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### Risposta

Restituisce il modello e-mail creato come [oggetto modello e-mail](#email-template-object), nello stesso formato di [Per ID](#by-id).

## Aggiornamento

Per aggiornare un modello, specifica il relativo ID risorsa e invia i campi da modificare. Tutte le proprietà sono facoltative. La richiesta accetta i campi seguenti, come descritto in [Crea](#create):

* `name`
* `description`
* `data`
* `editorContext`

### Richiesta

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### Risposta

Restituisce il modello e-mail aggiornato come [oggetto modello e-mail](#email-template-object), nello stesso formato di [Per ID](#by-id).

## Gestisci stato

I modelli e-mail utilizzano una bozza e un ciclo di vita approvato. Per modificare lo stato di approvazione di un modello, utilizza l’endpoint di transizione dello stato. `contentId` e `action` sono obbligatori.

I valori `action` validi sono:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Richiesta

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### Risposta

Restituisce il modello e-mail dopo la transizione come [oggetto modello e-mail](#email-template-object), nello stesso formato di [Per ID](#by-id).

## Duplica

Per creare una copia di un modello esistente, utilizza l’endpoint clone. `assetId`, `newAsset.name` e `newAsset.appData` sono obbligatori. `newAsset.description` è facoltativo.

`newAsset.appData` identifica la cartella o l&#39;area di lavoro di destinazione. Deve includere almeno uno di `folderId` o `workspaceId`. Se vengono forniti entrambi, `workspaceId` deve corrispondere all&#39;area di lavoro della cartella.

### Richiesta

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### Risposta

Restituisce il nuovo modello e-mail come [oggetto modello e-mail](#email-template-object), nello stesso formato di [Per ID](#by-id).

## Elimina

Per eliminare un modello, specifica il relativo ID risorsa.

### Richiesta

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Questo endpoint accetta l’ID del modello nel percorso e non definisce un corpo della richiesta.

### Risposta

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### Eliminazione in blocco

Elimina più modelli e-mail per ID in una singola richiesta. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

Per eliminare le risorse anche se vi fanno riferimento altre risorse, impostare `ignoreUsedBy` su `true`.

#### Richiesta

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## Utilizzato da

Per recuperare le risorse che fanno riferimento a un modello, utilizza l&#39;endpoint `usedby`. `assetId` è obbligatorio. `pageIndex`, `pageSize` e `type` sono facoltativi.

### Richiesta

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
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

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Bulk utilizzato da

Restituisce un valore che indica se viene utilizzato ogni modello di posta elettronica specificato e il numero di posizioni in cui viene utilizzato (`count`). Non restituisce le risorse di riferimento stesse. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 50 risorse.

#### Richiesta

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Note

* Le funzioni di recupero in blocco e di eliminazione in blocco accettano un massimo di 20 risorse per richiesta. Il valore Bulk utilizzato da accetta un massimo di 50.
* Il valore massimo dell&#39;endpoint del filtro `pageSize` è 50.
* Utilizza il [riferimento endpoint](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) per lo schema completo dei campi disponibili.
