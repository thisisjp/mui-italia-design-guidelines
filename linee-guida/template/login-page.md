---
description: Template utilizzato per i flussi di accesso al portale con SPID o CIE.
---

# Login page

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93753" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035-93753&t=NqcE8VYUPj8ZFvvS-4&type=design" %}

## Cos'è il template login page?

Il template login page viene utilizzato per mostrare gli entry point verso i flussi di accesso ad un portale con SPID o CIE.

## Come è fatto il template?

Il template login page è composto da tre aree principali:

1. intro della pagina (titolo e sottotitolo);
2. card con pulsanti di accesso (Entra con SPID e Entra con CIE);
3. paragrafo con le condizioni di accesso (accettazione Termini e condizioni e Informativa Privacy)

{% hint style="info" %}
I due pulsanti di accesso devono seguire delle regole definite da organismi terzi:

* il pulsante “**Entra con SPID**” deve essere implementato seguendo delle specifiche [linee guida per le interfacce](https://chrome-extension/efaidnbmnnnibpcajpcglclefindmkaj/https://www.spid.gov.it/wp-content/uploads/2021/07/agid-spid-lg-interfacce-informazioni-idp-sp.pdf) definite da [AgID](https://www.agid.gov.it/it/piattaforme/spid);
* il pulsante "**Entra con CIE**" viene importato direttamente con l'implementazione della federazione, seguendo le linee guida del Ministero dell'Interno.
{% endhint %}

Gli elementi del template sono disposti in modo gerarchico, con il titolo principale che fornisce contesto alla pagina (e all'azione), seguito da un sottotitolo.

I pulsanti sono contenuti all'interno di una card che risalta rispetto allo sfondo, in modo da enfatizzare le azioni che può compiere l'utente.

Il paragrafo contenente l'accettazione implicita dei Termini e condizioni e dell'Informativa Privacy del portale è posto in conclusione della pagina e contiene i link per la loro consultazione. La consultazione avviene su pagine specifiche, che possono vivere anche su piattaforme diverse rispetto a quella a cui si sta accedendo. Per questo è buona pratica impostare l'apertura dei link su una nuova scheda del browser, in modo da non interrompere la navigazione dell'utente sul portale.

<figure><img src="../../.gitbook/assets/Thank you page (2).png" alt=""><figcaption><p>Esempio di login page</p></figcaption></figure>

### Selezione dello SPID provider

Per accedere a un portale tramite SPID è necessario selezionare l'Identity Provider con il quale effettuare il flusso di identificazione. Il pulsante "**Entra con SPID**" permette di visualizzare la lista degli Identity Provider SPID all'interno di una particolare versione di [dialog](dialog.md).

Il dialog per la selezione dell'Identity Provider, a differenza di quelli standard, non presenta delle call to action ma, per proseguire con il flusso, è necessario premere su una delle card che identifica il provider con una label testuale e il relativo logo. In caso di scroll, il titolo e l'icona per chiudere il dialog sono sempre visibili, ancorandosi nella parte alta del dialog.

{% hint style="info" %}
Secondo le linee guida definite da AgID, il pulsante deve generare la lista dei fornitori di SPID con un ordinamento randomico, per non creare disparità. Per approfondire leggi le [linee guida sulle interfacce e sulle informazioni IDP/SP](https://www.spid.gov.it/wp-content/uploads/2021/07/agid-spid-lg-interfacce-informazioni-idp-sp.pdf).
{% endhint %}

<figure><img src="../../.gitbook/assets/desktop.png" alt=""><figcaption><p>Dialog per la selezione dello SPID provider</p></figcaption></figure>

## Differenza tra breakpoint

Il template non subisce particolari variazioni nel passaggio da un breakpoint all'altro, il contenuto della pagina si adatta alla dimensione dello schermo in maniera responsive.

<div data-full-width="false"><figure><img src="../../.gitbook/assets/Thank you page_mobile.png" alt=""><figcaption><p>Esempio di login page su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=SM Tablet.png" alt=""><figcaption><p>Esempio di login page su tablet</p></figcaption></figure></div>

### Selezione dello SPID provider

Il dialog per la selezione dell'Identity Provider sui dispositivi mobile occupa tutto lo schermo. In caso di scroll, il titolo e l'icona per chiudere il dialog sono sempre visibili, ancorandosi nella parte alta dello schermo.

<div><figure><img src="../../.gitbook/assets/Default.png" alt=""><figcaption><p>Template dialog su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Scroll=True, Device=XS Mobile.png" alt=""><figcaption><p>Dialog per selezione IdP su mobile</p></figcaption></figure></div>
