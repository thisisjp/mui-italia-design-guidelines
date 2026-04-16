---
description: Template utilizzato per mostrare l’esito, positivo o negativo, di un processo.
---

# Thank you page

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93757" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035:93757&t=S7xVnIiURJhmHFAA-1&type=design" %}

## Cos'è il template thank you page?

È un template utile per visualizzare l'esito di vari processi, come l'autenticazione su un portale, l'adesione a un prodotto, la creazione di un'entità, la configurazione di un servizio, e altri flussi gestiti tramite template wizard o simili. L'esito può essere positivo o negativo.

## Come è fatto il template?

Il template thank you page è composto dai seguenti elementi principali:

* Un pittogramma che illustra l'esito positivo o negativo del processo;
* Un titolo, che deve essere breve e identificare in maniere chiara l'esito del processo;
* Un sottotitolo, se necessario, utile a comunicare maggiori informazioni sull'esito del processo;
* Una call to action che permette al cittadino di proseguire la navigazione sul portale.

<div><figure><img src="../../.gitbook/assets/OK.png" alt=""><figcaption><p>Esempio di thank you page con esito positivo</p></figcaption></figure> <figure><img src="../../.gitbook/assets/KO.png" alt=""><figcaption><p>Esempio di thank you page con esito negativo</p></figcaption></figure></div>

## Differenza tra breakpoint

Il template non subisce particolari variazioni nel passaggio da un breakpoint all'altro, il contenuto della pagina si adatta alla dimensione dello schermo in maniera responsive.

<div><figure><img src="../../.gitbook/assets/Thank you page.png" alt=""><figcaption><p>Thank you page in versione mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Thank you page (1).png" alt=""><figcaption><p>Thank you page in versione tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/OK (1).png" alt=""><figcaption><p>Thank you page in versione desktop</p></figcaption></figure></div>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template thank you page alle schermate di alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Area riservata (2).png" alt=""><figcaption><p>Esito adesione prodotto su Area Riservata</p></figcaption></figure> <figure><img src="../../.gitbook/assets/SEND (2).png" alt=""><figcaption><p>Esito generazione API Key su SEND</p></figcaption></figure> <figure><img src="../../.gitbook/assets/SEND 2 (1).png" alt=""><figcaption><p>Esito flusso di accesso su SEND</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template thank you page all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
È buona prassi comunicare sempre in maniera chiara l'esito negativo di un processo. Non sempre è necessario invece comunicare al cittadino un esito positivo in maniera così esplicita.

Ad esempio, durante la fase di accesso ad un portale, se il flusso di login non va a buon fine deve essere sempre mostrata una schermata che mostra l'errore di rifermento, se invece la login va a buon fine il cittadino deve atterrare direttamente sulla pagina iniziale del portale, il successo dell'esito del flusso di login è infatti implicito nell'accesso al portale.

<figure><img src="../../.gitbook/assets/Do&#x27;s.png" alt=""><figcaption><p>Esempio di comunicazione necessaria di un esito negativo</p></figcaption></figure>
{% endtab %}

{% tab title="👎 Don'ts" %}
Se l'esito positivo di un processo può essere implicito nel flusso stesso e non è necessario fornire all'utente informazioni aggiuntive, è preferibile non visualizzare una thank you page.

<figure><img src="../../.gitbook/assets/Do&#x27;s (1).png" alt=""><figcaption><p>Esempio di comunicazione non necessaria di un esito positivo</p></figcaption></figure>
{% endtab %}
{% endtabs %}
