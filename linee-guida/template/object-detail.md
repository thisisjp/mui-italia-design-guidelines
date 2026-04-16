---
description: Template utilizzato per visualizzare il dettaglio di un’entità.
---

# Object detail

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93760" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035:93760&t=nTUw6tpcbdJDERvl-1&type=design" %}

## Cos'è il template object detail?

Il template _object detail_ rappresenta un modello di schermata utile per mostrare il dettaglio di un’entità, come ad esempio una persona o un buono sconto, al cui interno sono presenti maggiori informazioni e lo storico delle attività.

## Come è fatto il template?

Il template object detail è composto da tre aree principali:

* Intro della pagina (breadcrumb, titolo, sottotitolo, CTA, alert, ecc.);
* Sezione informativa con alcuni dettagli sull'entità;
* Storico delle attività.

### Informazioni sull'entità

La sezione contenente i dettagli sull'entità può essere composta da uno o più box informativi, che vengono disposti in modo da occupare tutto lo spazio orizzontale a disposizione.

<figure><img src="../../.gitbook/assets/Object detail (5).png" alt=""><figcaption><p>Esempio di sezione informativa composta da due box</p></figcaption></figure>

### Storico delle attività

Gli elementi dello storico sono visualizzati all'interno di una tabella, le cui colonne possono essere personalizzate in base alle informazioni da mostrare (per maggiori dettagli sulle tabelle, consulta il [template list view](list-view.md)).

Generalmente ogni elemento della lista può prevedere delle informazioni di dettaglio, per questo all'hover sull'intera riga della tabella questa viene evidenziata e al click viene visualizzato un drawer contenente i dettagli.

{% hint style="info" %}
La sezione dedicata alla visualizzazione dello storico può prevedere anche una call to action, ad esempio per il download dei dati.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Viewport (5).png" alt=""><figcaption><p>Interazione di hover su un'elemento dello storico</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer.png" alt=""><figcaption><p>Esempio di drawer contenente i dettagli dell'elemento</p></figcaption></figure></div>

## Differenza tra breakpoint

Il template varia dalla versione desktop (breakpoint LG e XL) a quella mobile e tablet (XS, SM e MD), in particolare per quanto riguarda la sezione informativa e la visualizzazione della lista di elementi dello storico.

### Informazioni sull'entità

Nella versione mobile e tablet del template, i box informativi sono visualizzati uno sotto l'altro.

<div><figure><img src="../../.gitbook/assets/Object detail (6).png" alt=""><figcaption><p>Template object detail in versione mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Object detail (7).png" alt=""><figcaption><p>Template object detail in versione tablet</p></figcaption></figure></div>

### Storico delle attività

Nella versione mobile e tablet gli elementi dello storico sono visualizzati sotto forma di lista e per ogni elemento è mostrato un set minimo di informazioni. Premendo gli elementi della lista viene aperto un drawer contenente i dettagli.

<div><figure><img src="../../.gitbook/assets/Viewport (6).png" alt=""><figcaption><p>Esempio di object detail su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (1).png" alt=""><figcaption><p>Esempio di drawer su mobile</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/Viewport (7).png" alt=""><figcaption><p>Esempio di object detail su tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (2).png" alt=""><figcaption><p>Esempio di drawer su tablet</p></figcaption></figure></div>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template object detail alle schermate di alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Portale esercenti - Dettaglio iniziativa.png" alt=""><figcaption><p>Dettaglio di un'iniziativa sul Portale Esercenti di ID Pay</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Portale Enti - Dettaglio richiededente (3).png" alt=""><figcaption><p>Dettaglio di un richiedente sul Portale Enti di ID Pay</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Area riservata - Dettaglio gruppo.png" alt=""><figcaption><p>Dettaglio di un gruppo su Area riservata</p></figcaption></figure></div>
