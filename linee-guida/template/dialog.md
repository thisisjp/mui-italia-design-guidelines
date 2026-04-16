---
description: Template utilizzato per confermare o annullare operazioni.
---

# Dialog

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93749" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035:93749&t=CX5wEp8DdmVdROgQ-1&type=design" %}

## Cos'è il template dialog?

Il template dialog è una finestra che appare sopra al contenuto principale della pagina. Viene usato per l'input di dati specifici da parte dell'utente o per fornire informazioni importanti sul flusso che sta eseguendo.&#x20;

Nella quasi totalità dei casi, il dialog viene attivata da un'azione dell'utente. Quando un dialog è attivo, il contenuto della pagina sottostante è oscurato e non accessibile fino a quando l'utente non completa il task o chiude il dialog stesso.

## Come è fatto il template?

Il dialog è composto dai seguenti elementi:

* un **titolo**, che dovrebbe essere breve e descrivere chiaramente il compito o lo scopo della finestra di dialogo;
* un **corpo**, che contiene le informazioni necessarie per completare l'azione richiesta. Può includere un testo e altri componenti come alert o campi di input;
* due **pulsanti**, per completare o annullare l'azione della finestra di dialogo. La posizione e il  raggruppamento dei pulsanti cambiano in base alla versione - mobile e tablet (breakpoints XS, SM e MD) o desktop (LG e XL);
* l'**overlay**, il layer che va in sovrapposizione e oscura il contenuto della pagina principale.

{% hint style="info" %}
Se l'azione secondaria non provoca alcun effetto (es.: "Annulla" o "Chiudi"), è possibile chiudere il dialog anche cliccando in un punto qualsiasi dello schermo al di fuori della finestra stessa.
{% endhint %}

<figure><img src="../../.gitbook/assets/Drawer.jpg" alt="" width="563"><figcaption><p>Esempio di dialog che contiene un alert</p></figcaption></figure>

### Accessibilità e interazione

Gli utenti possono interagire con il dialog anche utilizzando una tastiera:

* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari elementi interattivi;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus;
* il comando _Escape_ permette di chiudere il dialog.

## Differenza tra breakpoint&#x20;

La principale differenza tra versione desktop e tablet (breakpoints MD, LG e XL) e la versione mobile (XS e SM) è costituita dalla disposizione dei pulsanti.&#x20;

* Nei breakpoints MD, LG e XL, i pulsanti sono sempre allineati a destra. "Annulla" è sempre il pulsante più a sinistra, mentre l'azione principale è sempre quella più a destra;
* Nei breakpoints XS e SM, i pulsanti sono centrati e a tutta larghezza. "Annulla" è sempre il pulsante in basso, mentre l'azione principale è sempre quello in alto.

{% hint style="info" %}
Dovrebbe esserci sempre un'unica azione principale per ogni finestra di dialogo.&#x20;
{% endhint %}

<figure><img src="../../.gitbook/assets/Drawer (1).jpg" alt="" width="375"><figcaption><p>Esempio di dialog in versione mobile</p></figcaption></figure>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template dialog alle schermate dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Drawer (2).jpg" alt=""><figcaption><p>Esempio di dialog per l'input di un codice</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer1.jpg" alt=""><figcaption><p>Esempio di dialog per accettazione condizioni</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template dialog all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍Do's" %}
I dialog sono componenti che, di fatto, interrompono il flusso e se non utilizzate correttamente possono distogliere l'attenzione dell'utente dal task. Ecco alcuni esempi di buon utilizzo:&#x20;

* Per completare task brevi e concisi (fatti di un unico o pochi step);
* Per concentrare l'attenzione dell'utente;
* Per raccogliere specifici dati in input, necessari per proseguire nel flusso;
* Per far visualizzare all'utente informazioni rilevanti.
{% endtab %}

{% tab title="👎Dont's" %}
Ecco invece alcuni esempi di cattivo utilizzo:

* Far visualizzare dati complessi o grandi quantità di informazioni;
* Attivare i dialog in automatico, senza un'azione dell'utente;
* Far visualizzare un contenuto non correlato con flusso in atto o con la pagina che l'utente sta vedendo.&#x20;
{% endtab %}
{% endtabs %}
