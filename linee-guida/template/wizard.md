---
description: Template utilizzato per rappresentare un processo di uno o più step.
---

# Wizard

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93761" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035:93761&t=CX5wEp8DdmVdROgQ-1&type=design" %}

## Cos'è il template wizard?

Il template wizard è utilizzato per rappresentare un qualsiasi processo (iscrizione, generazione, configurazione, ecc.) che prevede un compito preciso da parte dell'utente. Può essere composto di uno o più step.

## Come è fatto il template?

Il template wizard è pensato per occupare l'intera pagina, in modo da favorire il focus sul task in corso. Per tale ragione, non prevede la visualizzazione della side nav—il componente che contiene il menu di navigazione della piattaforma.

Il wizard viene sempre attivato da un'azione dell'utente, ed è composto da due aree principali:

1. una intro della pagina (breadcrumb, titolo, sottotitolo, alert, ecc.);
2. un'area operativa, composta da uno stepper (solo se il flusso è composto da più passaggi), un blocco tematico relativo allo step attivo e dei pulsanti che consentono di procedere, tornare indietro o salvare una bozza.

<figure><img src="../../.gitbook/assets/Wizard (7).jpg" alt="" width="375"><figcaption><p>Esempio di template wizard</p></figcaption></figure>

### Stepper

Lo stepper è un componente che identifica i diversi passaggi del flusso, evidenziando il numero dello step e il titolo. Questo elemento offre una vista complessiva sull'intero processo, anticipando all'utente la tipologia di dati che saranno richiesti nei diversi step.&#x20;

{% hint style="info" %}
Nello svolgimento di un task composto da diversi passaggi, lo stepper è molto utile per trasmettere all'utente un senso di controllo su ciò che sta facendo e sullo stato del sistema. Inoltre, suddividendo l'obiettivo finale in compiti più piccoli, si diminuisce il carico cognitivo e lo svolgimento del task può risultare più semplice.
{% endhint %}

Lo stepper può essere anche interattivo, per consentire all'utente di saltare da uno step all'altro senza seguire necessariamente la linearità del processo o di tornare allo step iniziale senza dover cliccare ripetutamente sul bottone 'Indietro'.

{% hint style="info" %}
Se il flusso viene iniziato e concluso in un unico passaggio, lo stepper non deve essere visualizzato.
{% endhint %}

<figure><img src="../../.gitbook/assets/Desktop.jpg" alt=""><figcaption><p>Esempio di stepper</p></figcaption></figure>

### Visualizzazione dei blocchi tematici

Ogni blocco tematico è dedicato a un argomento specifico ed è composto dai seguenti elementi:

* **Titolo** del blocco, che può corrispondere al titolo evidenziato nello stepper, se per quello step è presente un solo blocco tematico;
* **Descrizione** corredata di eventuali link, se necessaria;
* **Sottosezioni**, identificate da un titolo e da un'icona, che contengono i campi e le informazioni da fornire per procedere nello svolgimento del task. Ogni sottosezione è contenuta in un blocco definito da uno stroke. Qui possono essere presenti call to action che agiscono sulla singola sottosezione, per esempio per aggiungere dati opzionali.

A seconda delle esigenze e della tipologia di informazioni da raccogliere, l'inserimento dei dati all'interno dei blocchi tematici può avvenire in vari modi—per esempio tramite campi di input, select, aree drag\&drop, caricamento file ecc.

Per ogni step del flusso possono essere previsti più blocchi tematici. In tal caso, i blocchi saranno separati in card distinte, in sequenza, ciascuna con il proprio titolo.

I pulsanti per spostarsi tra uno step e l'altro sono collocati al di fuori dei blocchi tematici, a fondo pagina.

<div><figure><img src="../../.gitbook/assets/Wizard-1.jpg" alt=""><figcaption><p>Esempio di wizard con due blocchi tematici in pagina, senza stepper</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Wizard (1).jpg" alt=""><figcaption><p>Esempio di wizard con un unico blocco tematico in pagina, con stepper</p></figcaption></figure></div>

## Differenza tra breakpoint

### Stepper

Nella versione mobile e tablet, lo stepper è visualizzato nella sua versione compressa: presenta il numero e il titolo del singolo step in cui l'utente si trova, accompagnati da un progress circle che indica il numero totale degli step.

Allo scroll della pagina, lo stepper rimane sempre visibile, ancorato nella parte alta dello schermo.

<div><figure><img src="../../.gitbook/assets/Scroll=True, Device=XS Mobile (2).jpg" alt=""><figcaption><p>Comportamento dello stepper allo scroll su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Scroll=True, Device=SM Tablet.jpg" alt=""><figcaption><p>Comportamento dello stepper allo scroll su tablet</p></figcaption></figure></div>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template wizard alle schermate di alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Crea nuovo canale - wizard - BO pagoPA.png" alt=""><figcaption><p>Creazione canale su Piattaforma pagoPA</p></figcaption></figure> <figure><img src="../../.gitbook/assets/API genera.png" alt=""><figcaption><p>Generazione API Key su Firma con IO</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Step 1 - empty.png" alt=""><figcaption><p>Creazione iniziativa su Portale Esercenti</p></figcaption></figure></div>
