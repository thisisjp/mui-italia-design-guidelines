---
description: >-
  Framework che permette di orientarsi e navigare all'interno della struttura
  gerarchica di un sito.
---

# Breadcrumb

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="6572:50395" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=6572:50395&t=CX5wEp8DdmVdROgQ-1&type=design" %}

## Cos'è la breadcrumb?

La breadcrumb è un **componente trasversale** a tutte le pagine e sottopagine di tutte le sezioni della piattaforma e permette di:

* tenere traccia della posizione in cui ci si trova;
* navigare rapidamente tra le sottopagine di una sezione;&#x20;
* tornare indietro rapidamente seguendo il percorso di navigazione.&#x20;

## Come è fatta la breadcrumb?

La breadcrumb si compone di 3 elementi:&#x20;

1. **link verso le pagine precedenti**: riportano il titolo delle pagine "genitori" e ne permettono la navigazione;
2. **frecce**: funzionano come separatori tra le pagine e indicando il percorso di navigazione;
3. **indicazione pagina corrente**: riporta il titolo della pagina su cui si trova l’utente, la label non è quindi selezionabile.

<figure><img src="../../.gitbook/assets/Screenshot 2023-12-19 alle 10.41.39.png" alt=""><figcaption><p>Esempio di breadcrumb</p></figcaption></figure>

La breadcrumb mostra in ordine di navigazione i link cliccabili delle sezioni precedenti a quella corrente.  Soltanto il livello della sezione corrente non è cliccabile, dunque visualizzata come "disabilitata".

Data la sua funzione, la breadcrumb va utilizzata come elemento di navigazione secondaria ed è posizionata in alto a sinistra, dopo l’header e la navigazione, ma prima del titolo di pagina.

La breadcrumb non si visualizza nelle pagine di primo livello, ma a partire dal secondo livello in poi, cioè nelle sottopagine di sezione.

<figure><img src="../../.gitbook/assets/breadcrumb.png" alt=""><figcaption><p>Esempio di posizionamento in pagina della breadcrumb</p></figcaption></figure>

### Accessibilità e interazione

#### Interazione standard

Mouse: gli utenti cliccano sui link delle breadcrumb per raggiungere le pagine corrispondenti.

#### Interazione con tastiera

Tastiera: gli utenti navigano tra i link delle breadcrumb premendo _Tab_ e _Shift-Tab_ e raggiungono le pagine corrispondenti premendo _Invio_, una volta che il link è in focus.

## Differenza tra breakpoint

La versione del componente utilizzata per dispositivi mobile e tablet in modalità portrait non riporta per esteso tutta la navigazione ma solo il livello precedente.

Pertanto cambia il modello di interazione: la breadcrumb assume un ruolo simile al tasto "back", permettendo all'utente di navigare all'indietro una pagina alla volta, seguendo il percorso che ha fatto.

<div align="center"><figure><img src="../../.gitbook/assets/Screenshot 2024-01-18 alle 10.45.51.png" alt=""><figcaption><p>Esempio di breadcrumb mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/breadcrumb tablet (1).png" alt=""><figcaption><p>Esempio di breadcrumb tablet</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del componente breadcrumb all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
* I titoli delle breadcrumb devono corrispondere ai titoli delle pagine a cui si riferiscono.
* Dove è presente un wizard, utilizzare la breadcrumb “esci” con colore primario.

<div><figure><img src="../../.gitbook/assets/bradcrumb standard.png" alt=""><figcaption><p>Esempio di breadcrumb di navigazione</p></figcaption></figure> <figure><img src="../../.gitbook/assets/bradcrumb wizard.png" alt=""><figcaption><p>Esempio di breadcrumb di uscita</p></figcaption></figure></div>
{% endtab %}

{% tab title="👎 Don'ts" %}
* Non usarla per sostituire il menu di navigazione principale.
* Non usarla per indicare il progresso di un flusso transazionale lineare, come il flusso di creazione di un'iniziativa o un pagamento.
* Non usarla per una sezione che presenta un solo livello di architettura.
* Non aggiungere la voce “indietro”.
{% endtab %}
{% endtabs %}

