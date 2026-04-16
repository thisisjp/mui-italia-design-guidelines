---
description: Componente che permette di mostrare set di dati di varia natura.
---

# Table

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="6594:46294" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=6594:46294&t=s1i36ZWY56Jeo8o1-1&type=design" %}

## Cos'è il componente table?

Il componente table, o tabella, viene utilizzato per visualizzare in pagina e gestire una lista di elementi composti da un set di dati di varia natura (ad esempio una lista di utenti, di transazioni, di comunicazioni, ecc.).

## **Come è fatto il componente?**

Il componente table è composto dai seguenti elementi principali:

* l'intestazione della tabella, che rappresenta la parte superiore del componente e solitamente contiene i titoli delle colonne;
* le righe della tabella, che corrispondono agli elementi dell'elenco e riportano i dati corrispondenti alle varie colonne;
* la paginazione, che rappresenta la parte inferiore del componente e consente di visualizzare gli elementi su più pagine.

<figure><img src="../../.gitbook/assets/Table (2).png" alt=""><figcaption><p>Esempio di componente table</p></figcaption></figure>

### Intestazione della tabella

La riga di intestazione della tabella permette di visualizzare il set di dati mostrato per ogni elemento e, se previsto in fase di progettazione, di modificare l'ordinamento degli elementi.

Se la funzionalità di ordinamento è abilitata, viene visualizzata un'icona di fianco al nome della colonna. L'interazione con l'icona permette di impostare l'ordinamento crescente o decrescente degli elementi, a seconda della direzione della freccia.

{% hint style="info" %}
L'interazione di hover sull'icona permette di visualizzare un testo descrittivo dell'azione.
{% endhint %}

<figure><img src="../../.gitbook/assets/Table hover (1).png" alt=""><figcaption><p>Interazione di hover sull'icona per la modifica dell'ordinamento degli elementi</p></figcaption></figure>

### Righe della tabella

Le righe della tabella sono composte da un numero di celle corrispondente alle colonne, ognuna di queste può contenere dati di varia natura (un testo, un link, un badge, un'icona, ecc.).&#x20;

Ad ogni riga della tabella può essere associata una o più azioni:

* se sulla riga è prevista una singola azione, come l'apertura di un drawer o di una pagina di dettaglio, viene abilitata l'interazione sull'intero elemento e mostrata una freccia sulla destra;
* se sulla riga sono previste più azioni, l'interazione viene abilitata sui singoli elementi interattivi.

{% hint style="info" %}
Per raggruppare una serie di azioni sullo stesso elemento, è possibile utilizzare un'icona di menu contestuale che permette di aprire un dropdown menu.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Table row hover (1).png" alt=""><figcaption><p>Esempio di tabella con azione singola sugli elementi</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Table contextual action (1).png" alt=""><figcaption><p>Esempio di tabella con più azioni contestuali sugli elementi</p></figcaption></figure></div>

Se un dato non può essere visualizzato interamente all'interno della cella, questo può essere troncato con dei puntini di sospensione e all'hover viene mostrato un tooltip che permette di visualizzare l'intero contenuto.

<figure><img src="../../.gitbook/assets/Table tooltip (1).png" alt=""><figcaption><p>Esempio di interazione di hover su una cella con contenuto troncato</p></figcaption></figure>

### Paginazione

Quando le tabelle contengono un elevato numero di elementi, per facilitarne la consultazione viene abilitata una funzione di paginazione. Questa permette di dividere i dati in più pagine navigabili, rendendo più agevole la loro gestione.

{% hint style="info" %}
Un valore di riferimento per l'abilitazione della paginazione è 16 elementi, ma può essere personalizzato in base a specifiche esigenze.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Table (2).png" alt=""><figcaption><p>Esempio di tabella con paginazione</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Table no pagination (1).png" alt=""><figcaption><p>Esempio di tabella senza paginazione</p></figcaption></figure></div>

### Accessibilità e interazione

Gli utenti possono interagire con gli elementi della tabella anche utilizzando una tastiera:

* le _Frecce_ permettono di spostarsi su e giù da una riga all'altra;
* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari elementi interattivi di una riga;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus.

## **Differenza tra breakpoint**

Per garantire una buona leggibilità dei dati, nei brekpoint tablet e mobile gli elementi vengono visualizzati sotto forma di lista. Per ogni elemento viene mostrato il relativo set di dati composto da una label, che corrisponde all'intestazione della colonna della tabella, e dal suo valore, che corrisponde al contenuto della cella.

In base al contenuto e alla modalità di navigazione prevista sul portale, per ogni elemento della lista sui breakpoint tablet e mobile può essere riportato un sub set di dati rispetto alla tabella desktop.&#x20;

{% hint style="info" %}
Questo comportamento è consigliato quando esistono delle modalità alternative per accedere al set completo di dati (ad esempio su una pagina di dettaglio dedicata).
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Table mobile.png" alt=""><figcaption><p>Esempio di lista su breakpoint mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Table tablet.png" alt=""><figcaption><p>Esempio di lista su breakpoint tablet</p></figcaption></figure></div>

Come nella versione desktop, anche su mobile e tablet gli elementi della lista possono prevedere una o più azioni. Nel caso in cui siano previste più azioni contestuali, queste possono essere inserite in un menu dropdown accessibile tramite la relativa icona.

<div><figure><img src="../../.gitbook/assets/Table mobile contextual action (1).png" alt=""><figcaption><p>Lista con azioni contestuali su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Table tablet contextual action.png" alt=""><figcaption><p>Lista con azioni contestuali su tablet</p></figcaption></figure></div>

## **Esempi di applicazione**

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al componente table utilizzato in alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Portale esercenti (4).png" alt=""><figcaption><p>Lista iniziative sul portale esercenti di ID Pay</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Back-office IO (1).png" alt=""><figcaption><p>Lista servizi sul portale back-office di IO</p></figcaption></figure></div>
