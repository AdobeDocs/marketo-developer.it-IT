---
title: Tipi di campi
feature: REST API
description: Elenco completo dei tipi di campo Marketo con definizioni, esempi e formati, inclusi datetime ISO 8601, limiti dell'area di testo, valuta e booleano.
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8987917abd2a56b0a10101667a69c195f813c6e5
workflow-type: tm+mt
source-wordcount: '473'
ht-degree: 6%
---
# Tipi di campi

Nella tabella seguente sono descritti i tipi di campi disponibili in Marketo. Per ulteriori informazioni, vedere il [glossario del tipo di campo personalizzato](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary) e [limiti dei campi di Marketo per tipo di campo](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613).

| Tipo di campo | Descrizione | Esempio |
| --- | --- | --- |
| Data e ora | Utilizzato per immettere una data e un’ora. Segue il formato [W3C](https://www.w3.org/TR/NOTE-datetime) (ISO 8601). Si consiglia di includere la compensazione del fuso orario. Data di completamento più ore e minuti: YYYY-MM-DDThh:mm:ssTZD dove TZD è &quot;+hh:mm&quot; o &quot;-hh:mm&quot; Nota: alcune API Asset restituiscono &quot;Z+0000&quot; come TZD per `updatedAt` e `createdAt`. | 05/05/2010 T15:41:32-05:00 |
| E-mail | Campo stringa che accetta indirizzi e-mail | <example@example.com> |
| Mobile | Campo numerico che contiene numeri reali e può utilizzare una cifra decimale. | 10,4 |
| Intero | Numero intero | 10 |
| Formula | Campi i i cui valori vengono generati manipolando i dati di altri campi presenti in un record lead. Non vengono esportati e non possono essere utilizzati in una campagna avanzata. | Vedi questo [articolo](https://experienceleague.adobe.com/it/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) |
| Percentuale | Una percentuale espressa come numero intero | 30 |
| URL | Campo di testo che limita l’input agli URL, incluso il protocollo dell’URL. | <http://example.com/> |
| Telefono | Numero di telefono | 111-111-1111 |
| Area di testo | Testo più lungo. | Supporta fino a 30.000 byte. I caratteri ASCII standard utilizzano 1 byte per carattere (fino a 30.000 caratteri). I caratteri Unicode possono utilizzare fino a 4 byte per carattere (riducendo il numero di caratteri consentito a meno di 30.000 caratteri). |
| Stringa | Testo più breve | Testo fino a 255 caratteri |
| Punteggio | Un campo intero che può essere manipolato con il passaggio di flusso Change Score | 10 |
| Booleano (precedentemente casella di controllo) | Consente agli utenti di selezionare un valore True (selezionato) o False (non selezionato). | True |
| Valuta | Campo float che rappresenta il tipo di valuta predefinito selezionato per l’abbonamento Marketo | 10,40 |
| Data | Utilizzato per la data. Segue il formato W3C. | 2010-05-07 |
| Riferimenti | Campo stringa contenente una chiave di un altro record (chiave esterna). | Contatta l&#39;azienda |

I valori di Date e DateTime devono essere compresi tra `1000-01-01` e `9999-12-31`.
L&#39;intervallo DateTime inclusivo è compreso tra `1000-01-01T00:00:00` e `9999-12-31T23:59:59`, dopo la conversione in America/Chicago. I valori di data non vengono convertiti in base al fuso orario.

Nelle scritture dirette del servizio oggetti, i valori Date e DateTime a forma di ISO al di fuori di questo intervallo vengono ignorati. Gli aggiornamenti mantengono il valore esistente e vengono creati utilizzando il normale valore predefinito. Gli altri valori malformati mantengono la gestione esistente. L&#39;invio di `null` esplicito imposta solo l&#39;attributo in SQL `NULL` e non elimina il record. Per le scritture MktSync, i valori Date e DateTime non compresi nell&#39;intervallo vengono inviati come `null` esplicito.
