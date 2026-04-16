---
description: Componente che permette di guidare l'utente all'interno di un flusso.
---

# Stepper

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="6576:50917" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=6576:50917&t=3OX1ZZcqmAHUjPWg-1&type=design" %}

## Cos'è il componente stepper?

Il componente stepper viene utilizzato per identificare le diverse fasi di un processo, come l'adesione a un prodotto o la configurazione di un servizio, con l'obiettivo di guidare l'utente aiutandolo a navigare tra i diversi passaggi. Questo componente aiuta a mantenere l'utente informato e sicuro durante il procedimento, è infatti progettato per rendere chiaro:

* quante e quali fasi compongono il processo;
* il punto del processo in cui ci si trova.

Lo stepper viene utilizzato principalmente nel [template wizard](../template/wizard.md)—utilizzato per rappresentare un qualsiasi processo—quando quest'ultimo prevede più passaggi.

<figure><img src="../../.gitbook/assets/Group 1135.png" alt=""><figcaption><p>Template wizard con stepper</p></figcaption></figure>

## Come è fatto il componente?

Lo stepper è strutturato in base al numero di fasi che compongono il processo. Ogni fase è identificata dai seguenti elementi principali:

* l'indicazione del numero della fase;
* un titolo identificativo;
* una breve descrizione, se necessaria.

<figure><img src="../../.gitbook/assets/Stepper BG.png" alt=""><figcaption><p>Esempio di stepper</p></figcaption></figure>

Il componente, oltre a identificare i diversi passaggi del flusso, dà anche un'indicazione sullo stato del sistema. L'aspetto di ogni step, infatti, varia in base al suo stato:

* quando una fase deve ancora essere affrontata, l'elemento è identificato con il colore grigio;
* quando una fase è in corso, l'elemento è identificato con il colore blu;
* quando una fase è completata, il numero dello step viene sostituito da un'icona.

Generalmente per rappresentare lo stato di completamento di una fase viene utilizzata un'icona di successo su fondo blu. In caso di necessità, è possibile identificare gli step con diversi stati: success, error, warning e info.

<figure><img src="../../.gitbook/assets/Stepper error.png" alt=""><figcaption><p>Esempio di stepper con diversi stati</p></figcaption></figure>

Lo stepper può essere anche interattivo, per consentire all'utente di saltare da uno step all'altro senza seguire necessariamente la linearità del processo o di tornare allo step iniziale senza dover cliccare ripetutamente sul pulsante 'Indietro'.

### Accessibilità e interazione

Gli utenti possono interagire con gli elementi dello stepper anche utilizzando una tastiera:

* le _Frecce_ permettono di spostarsi da uno step all'altro;
* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari step;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus.

## Differenza tra breakpoint

Nei breakpoint mobile e tablet, lo stepper è visualizzato in una versione compressa: presenta il numero e il titolo del singolo step in cui l'utente si trova, accompagnati da un progress circle che indica il numero totale degli step.

<figure><img src="../../.gitbook/assets/Scroll=True, Orientation=Circular.png" alt=""><figcaption><p>Esempio di stepper in versione mobile e tablet</p></figcaption></figure>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al componente stepper utilizzato in alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Stepper - IO BO.png" alt=""><figcaption><p>Stepper per creazione servizio sul Back-office di IO</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Stepper - Portale Bonus (1).png" alt=""><figcaption><p>Stepper per creazione iniziativa sul Portale Bonus di ID Pay</p></figcaption></figure></div>
