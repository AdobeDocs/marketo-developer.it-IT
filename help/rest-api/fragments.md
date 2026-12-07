---
title: Frammenti
feature: REST API
description: Utilizza Marketo Asset REST API per recuperare frammenti, gestirne il contenuto e lo stato di approvazione e controllare le dipendenze.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-wordcount: '1401'
ht-degree: 8%
---
# Frammenti

I frammenti sono risorse di contenuto riutilizzabili a cui possono fare riferimento altre risorse, ad esempio le e-mail.

Per lo schema API completo, consulta il riferimento all&#39;endpoint [frammento](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)).

I frammenti creati con il nuovo e-mail designer possono essere visualizzati nelle risposte degli endpoint snippet v1, ad esempio [Get Snippets](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`). Alcuni campi possono essere nulli o incompleti. Per informazioni dettagliate sulla risorsa, utilizza gli endpoint in questo articolo. Per elencare i frammenti, utilizzare l&#39;endpoint [filter](#filter) (`GET /rest/asset/v2/fragment/filter`).

I frammenti sono identificati dalla relativa risorsa `id` (ad esempio, `699d6a06ee4ffd32f6a3604a`). Utilizza questo ID nel percorso e nei campi seguenti:

* `contentId`
* `assetId`
* `assetIds`

L&#39;ID Marketo del frammento viene restituito in `externalId`.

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
| [Ottieni frammento per ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | Assets di sola lettura o Assets di lettura/scrittura nell’area di lavoro del frammento |
| [Frammenti di recupero in blocco](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | Assets di sola lettura o Assets di lettura e scrittura nell’area di lavoro di ciascun frammento |
| [Frammenti di elenco](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | Assets di sola lettura o Assets di lettura/scrittura nell&#39;area di lavoro richiesta o nell&#39;area di lavoro di `folderId` |
| [Crea frammento](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | Assets di lettura-scrittura nell’area di lavoro di destinazione |
| [Aggiorna frammento](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | Assets di lettura-scrittura nell’area di lavoro del frammento |
| [Clona frammento](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | Assets di lettura-scrittura sia nell’area di lavoro del frammento di origine che in quella di destinazione |
| [Aggiorna stato frammento](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | Assets di lettura-scrittura nell’area di lavoro del frammento |
| [Elimina frammento](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | Assets di lettura-scrittura nell’area di lavoro del frammento |
| [Frammenti di eliminazione in blocco](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | Assets di lettura-scrittura nell’area di lavoro di ciascun frammento |
| [Ottieni frammento utilizzato da](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | Assets di sola lettura o Assets di lettura/scrittura |
| [Frammenti di recupero in blocco utilizzati da](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment) | Assets di sola lettura o Assets di lettura/scrittura |

Quando una richiesta fornisce `workspaceId` insieme a `folderId`, `workspaceId` deve corrispondere all&#39;area di lavoro di quella cartella.

## Risposte

Le risposte riuscite contengono `success`, `requestId` e, per la maggior parte degli endpoint, un `result`. La maggior parte degli endpoint restituisce `result` come array di [oggetti frammento](#fragment-object). L&#39;endpoint del filtro restituisce invece un [oggetto page](#filter) e gli endpoint di eliminazione non restituiscono `result`.

### Oggetto Frammento

Gli oggetti frammento contengono i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `id` | stringa | ID risorsa del frammento. |
| `name` | stringa | Nome del frammento. |
| `description` | stringa | Descrizione del frammento. |
| `appType` | stringa | Tipo di applicazione della risorsa. |
| `metadata` | oggetto | Informazioni di audit per la risorsa. Vedi [Metadati](#metadata). |
| `settings` | oggetto | Impostazioni frammento. Contiene `fragmentType` (stringa), `fragmentSubType` (stringa) e `supportedChannels` (matrice di stringhe). |
| `thumbnail` | oggetto | Contiene `url`: l&#39;immagine miniatura, in genere un URI dati con codifica base64. |
| `status` | stringa | Stato del frammento. |
| `state` | stringa | Stato di questa versione del frammento. |
| `virtualId` | stringa | Identificatore condiviso da tutte le versioni del frammento. |
| `associatedStates` | array | Versioni/stati della risorsa (ad esempio, bozza o approvata). Ogni voce contiene `contentId`, `externalId` e `state`. |
| `appData` | oggetto | Posizione del frammento. Contiene `editorType`, `folderId` e `workspaceId`. |
| `externalId` | stringa | ID Marketo del frammento. |
| `editorContext` | oggetto | Contesto dell’editor. Contiene `dynamicContent` (oggetto). |
| `scriptEngine` | stringa | Motore di script utilizzato per il frammento. |
| `themeId` | stringa | ID del tema associato al frammento. |
| `data` | oggetto | Contenuto del frammento. Contiene `html.body` (stringa), `text.body` (stringa) e `text.syncFromHtml` (booleano). Restituito da:<ul><li>Ottieni per ID</li><li>Recupero in blocco</li><li>Creare</li><li>Aggiornamento</li><li>Duplica</li><li>Aggiorna stato frammento</li></ul>Non restituito dal filtro. |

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

Puoi recuperare i metadati dei frammenti per ID risorsa, per un elenco di ID o con l’endpoint del filtro.

### Per ID

Restituisce un singolo frammento, compreso il relativo contenuto.

#### Richiesta

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### Risposta

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Recupero in blocco

Recupera più frammenti per ID in una singola richiesta, compreso il loro contenuto. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

#### Richiesta

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Risposta

La risposta ha lo stesso formato di [Per ID](#by-id), con un [oggetto frammento](#fragment-object) per risorsa in `result`.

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
| `name` | stringa | Filtra i risultati per nome del frammento. |
| `fragmentType` | stringa | Filtra i risultati per tipo di frammento. |
| `sortKey` | stringa | Seleziona il campo utilizzato per ordinare i risultati. |
| `sortOrder` | stringa | Imposta la direzione di ordinamento: `ASC` o `DESC`. |
| `isCreatedByMe` | booleano | Limita i risultati alle risorse create dall&#39;utente corrente. |
| `isModifiedByMe` | booleano | Limita i risultati all&#39;ultima modifica apportata dall&#39;utente corrente alle risorse. |
| `scriptEngine` | stringa | Filtra i risultati in base alla configurazione del motore di script. |
| `isValueNonNullable` | stringa | Filtri basati sul fatto che il valore non sia nullable. |
| `includeArchived` | booleano | Include nei risultati le risorse archiviate. |

Per trovare un frammento per nome, utilizzare il parametro `name`.

#### Richiesta

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Risposta

`result` è un oggetto pagina contenente `totalItems`, `pageSize`, `currentPage` e una matrice `items` di [oggetti frammento](#fragment-object). Gli elementi non includono `data`.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Creare

Per creare un frammento, invia un payload JSON. `name`, `appData` e `settings` sono obbligatori. `appData` deve includere almeno uno di `folderId` o `workspaceId` e `settings` deve includere `fragmentType` e `supportedChannels`.

### Crea campi

La richiesta accetta i campi seguenti:

| Campo | Tipo | Descrizione |
| --- | --- | --- |
| `name` | stringa | Obbligatorio. Nome del frammento. |
| `description` | stringa | Descrizione del frammento. |
| `appData` | oggetto | Obbligatorio. Dove è archiviato il frammento e come viene modificato: `editorType`, `folderId`, `workspaceId`. |
| `settings` | oggetto | Obbligatorio. `fragmentType` (obbligatorio) identifica la categoria del frammento. `fragmentSubType` definisce ulteriormente il formato del frammento. `supportedChannels` (obbligatorio) elenca i canali in cui è possibile utilizzare il frammento. |
| `data` | oggetto | Contenuto frammento: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | oggetto | Contesto editor: `dynamicContent`. |

### Richiesta

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### Risposta

Restituisce il frammento creato come [oggetto frammento](#fragment-object), nello stesso formato di [Per ID](#by-id).

## Aggiornamento

Per aggiornare un frammento, specifica il relativo ID risorsa e invia i campi da modificare. Tutte le proprietà sono facoltative e non è richiesto alcun campo `settings`. La richiesta accetta i campi seguenti, come descritto in [Crea](#create):

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### Richiesta

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### Risposta

Restituisce il frammento aggiornato come [oggetto frammento](#fragment-object), nello stesso formato di [Per ID](#by-id).

## Gestisci stato

I frammenti utilizzano una bozza e un ciclo di vita approvato. Per modificare lo stato di approvazione di un frammento, utilizza l’endpoint di transizione dello stato. `contentId` e `action` sono obbligatori.

I valori `action` validi sono:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Richiesta

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### Risposta

Restituisce il frammento dopo la transizione come [oggetto frammento](#fragment-object), nello stesso formato di [Per ID](#by-id).

## Duplica

Per creare una copia di un frammento esistente, utilizza l’endpoint clone. `assetId`, `newAsset.name` e `newAsset.appData` sono obbligatori. `newAsset.description` è facoltativo.

`newAsset.appData` identifica la cartella o l&#39;area di lavoro di destinazione. Deve includere almeno uno di `folderId` o `workspaceId`. Se vengono forniti entrambi, `workspaceId` deve corrispondere all&#39;area di lavoro della cartella.

### Richiesta

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### Risposta

Restituisce il nuovo frammento come [oggetto frammento](#fragment-object), nello stesso formato di [Per ID](#by-id).

## Elimina

Per eliminare un frammento, specifica il relativo ID risorsa.

### Richiesta

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Questo endpoint accetta l’ID del frammento nel percorso e non definisce il corpo di una richiesta.

### Risposta

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### Eliminazione in blocco

Elimina più frammenti per ID in una singola richiesta. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 20 risorse.

Per eliminare le risorse anche se vi fanno riferimento altre risorse, impostare `ignoreUsedBy` su `true`.

#### Richiesta

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## Utilizzato da

Per recuperare le risorse che fanno riferimento a un frammento, utilizzare l&#39;endpoint `usedby`. `assetId` è obbligatorio. `pageIndex`, `pageSize` e `type` sono facoltativi.

### Richiesta

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

Restituisce se viene utilizzato ogni frammento specificato e il numero di posizioni in cui viene utilizzato (`count`). Non restituisce le risorse di riferimento stesse. `assetIds` è obbligatorio. Ogni richiesta accetta un massimo di 50 risorse.

#### Richiesta

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Risposta

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Note

* Le funzioni di recupero in blocco e di eliminazione in blocco accettano un massimo di 20 risorse per richiesta. Il valore Bulk utilizzato da accetta un massimo di 50.
* Il valore massimo dell&#39;endpoint del filtro `pageSize` è 50.
* Utilizza il [riferimento endpoint](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) per lo schema completo dei campi disponibili.
