---
description: >-
  Template utilizzato per visualizzare dettagli aggiuntivi o eseguire azioni che
  hanno impatto sulla pagina.
---

# Drawer

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14045:93902" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14045:93902&t=nTUw6tpcbdJDERvl-1&type=design" %}

## Cos'è il template drawer?

Il template drawer rappresenta una modalità di visualizzazione delle informazioni e delle azioni secondarie in sovrapposizione alla pagina principale. Grazie a questa modalità è possibile ridurre il carico cognitivo dell'interfaccia, mostrando all'utente solo alcune opzioni più importanti in pagina e rivelando gradualmente informazioni o funzionalità più complesse (_Progressive Disclosure_).

Il drawer viene aperto da un'interazione in pagina, come il click su una call to action o la selezione di un elemento di una tabella, e può contenere informazioni di natura diversa, come il dettaglio di un'entità, informazioni aggiuntive o azioni che hanno effetto sulla pagina principale.

<div><figure><img src="../../.gitbook/assets/Dashboard (6).png" alt=""><figcaption><p>Esempio di azione che prevede l'apertura di un drawer</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (18).png" alt=""><figcaption><p>Esempio di drawer contenente il dettaglio di un entità</p></figcaption></figure></div>

### Drawer vs pagina

Per capire quando è opportuno utilizzare un drawer piuttosto che introdurre una pagina specifica nell'architettura del sito, è necessario analizzarne il contenuto. Se le informazioni sono piuttosto ridotte e omogenee e non sono previste azioni complesse, è consigliato l'utilizzo del template drawer.

La scelta può dipendere non solo dal contenuto, ma anche dalla modalità con cui l'utente interagisce con le informazioni. Ad esempio, se si ha una lista di elementi e l'utente desidera vederne velocemente i dettagli, l'uso del drawer è consigliato. Questo permette di rimanere concentrati sulla pagina principale e di esaminare i dettagli senza dover passare continuamente a una nuova schermata.

### Drawer vs dialog

Un template che ha un comportamento simile a quello descritto in questa pagina è il template [dialog](dialog.md), che si apre anch'esso in sovrapposizione alla pagina principale a partire da un'interazione specifica al suo interno. A differenza del drawer però, il template dialog viene utilizzato per chiedere all'utente conferma di un'azione (es. uscita da un flusso, eliminazione di un'entità, modifica di un dato, ecc.).

## Come è fatto il template?

Il template drawer è composto da due elementi principali:

* il **drawer**, l'elemento che ospita il contenuto e compare in sovrapposizione alla pagina;
* l'**overlay**, il layer che oscura il contenuto della pagina principale.

Il componente drawer entra in pagina da destra verso sinistra e resta ancorato nella parte destra dello schermo. Al di sotto di esso, appare un overlay che oscura il contenuto della pagina principale per mettere in evidenza il componente in primo piano.&#x20;

Il drawer ha una larghezza fissa di 320 px e un'altezza che si adatta allo schermo (full height), permettendo lo scroll.

Per rispondere a particolari esigenze di contenuto, è prevista una variante del template con il drawer di larghezza 417 px, che permette di sfruttare una porzione di schermo più ampia per visualizzare il contenuto.

<div><figure><img src="../../.gitbook/assets/Device=LG Desktop, CTA=False.png" alt=""><figcaption><p>Esempio di drawer in versione standard (320 px)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=LG Desktop, Active=False, Branch=False, Event=False.png" alt=""><figcaption><p>Esempio di drawer in versione large (417 px)</p></figcaption></figure></div>

{% hint style="info" %}
Per nascondere il drawer l'utente può utilizzare l'icona di chiusura, oppure cliccare in un punto qualsiasi dello schermo al di fuori del componente stesso.
{% endhint %}

### Accessibilità e interazione

Gli utenti possono interagire con il drawer anche utilizzando una tastiera:

* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari elementi interattivi;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus;
* il comando _Escape_ permette di chiudere il drawer.

## Differenza tra breakpoint

Il template varia da versione tablet e desktop (breakpoint SM, MD, LG e XL) a mobile (XS), in particolare per quanto riguarda la posizione del componente drawer.

Nella versione mobile del template, il drawer entra in pagina dal basso verso l'alto e resta ancorato nella parte inferiore dello schermo. Si estende per tutta la larghezza dello schermo del dispositivo (full width) e ha un'altezza variabile che si adatta al contenuto, permettendo anche lo scroll.

<figure><img src="../../.gitbook/assets/Drawer (17).png" alt="" width="320"><figcaption><p>Esempio di drawer in versione mobile</p></figcaption></figure>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template drawer alle schermate di alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Info aggiuntive.png" alt=""><figcaption><p>Motivi del rifiuto sul Back-office di IO</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Dettaglio entità.png" alt=""><figcaption><p>Dettaglio servizio sul Back-office di IO</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Aggiunta regola.png" alt=""><figcaption><p>Aggiunta regola sul Portale Enti di ID Pay</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Aggiunta configurazione (1).png" alt=""><figcaption><p>Configurazione regola sul Portale Enti di ID Pay</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template drawer all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
Quando è opportuno utilizzare il template drawer:

* Quando si devono mostrare informazioni ridotte e omogenee
* Quando si vuole mantenere il focus dell'utente sulla pagina principale
* Quando si devono gestire azioni che hanno effetto sulla pagina principale

<div><figure><img src="../../.gitbook/assets/Do&#x27;s1 (1).png" alt=""><figcaption><p>Visualizzazione di informazioni ridotte e omogenee</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Do&#x27;s2.png" alt=""><figcaption><p>Gestione di un'azione che ha effetto sulla pagina</p></figcaption></figure></div>
{% endtab %}

{% tab title="👎 Don'ts" %}
Quando NON è opportuno utilizzare il template drawer:

* Quando si devono mostrare molte informazioni di diversa natura
* Quando si devono gestire azioni complesse che non hanno effetto sulla pagina principale
* Quando si deve chiedere all'utente la conferma di un'azione

<div><figure><img src="../../.gitbook/assets/Don&#x27;ts1.png" alt=""><figcaption><p>Visualizzazione di informazioni e azioni complesse</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Don&#x27;ts2.png" alt=""><figcaption><p>Richiesta di conferma di un'azione</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}
