---
description: Template utilizzato per mostrare un elenco di elementi.
---

# List view

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14040:93765" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14040:93765&t=nTUw6tpcbdJDERvl-1&type=design" %}

## Cos'è il template list view?

Il template list view rappresenta un modello di schermata utile per mostrare un elenco di elementi (come una lista di richiedenti, di iniziative, di notifiche, ecc.) in cui, per ciascuno di questi, vengono riportati alcuni dati principali.&#x20;

## Come è fatto il template?

Il template list view è composto da due aree principali:

1. intro della pagina (breadcrumb, titolo, sottotitolo, CTA, alert, ecc.);
2. tabella o lista con filtri (può anche essere suddivisa in tab).

### Visualizzazione degli elementi

La tabella è composta da una riga per ogni elemento della lista, le colonne possono essere personalizzate in base alle informazioni da mostrare per ciascuno di questi.

Generalmente ad ogni elemento della lista corrisponde una pagina specifica, per questo all'hover sull'intera riga della tabella questa viene evidenziata e al click si viene reindirizzati alla pagina di dettaglio.

{% hint style="info" %}
Se la lista contiene più di 16 elementi, apparirà un componente per cambiare pagina.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/List View (13).png" alt=""><figcaption><p>Esempio di list view senza paginazione</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Pagination (4).png" alt=""><figcaption><p>Esempio di list view con paginazione attiva</p></figcaption></figure></div>

### Filtrare e ordinare

Per ordinare gli elementi nella lista, è sufficiente cliccare sulla freccia vicino al nome della colonna. Questo attiverà l'ordinamento in ordine crescente o decrescente, a seconda della direzione della freccia.

I parametri di filtro sono visibili sopra alla tabella. Per attivarli, è necessario interagire con i campi desiderati e confermare premendo il pulsante 'Filtra'. È inoltre possibile eliminare tutti i filtri applicati utilizzando il pulsante 'Rimuovi filtri'.

<div><figure><img src="../../.gitbook/assets/Ordinare (3).png" alt=""><figcaption><p>Esempio di ordinamento degli elementi della tabella</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Filtrare (2).png" alt=""><figcaption><p>Esempio di filtro degli elementi della tabella</p></figcaption></figure></div>

### Azioni contestuali

Non sempre è necessario prevedere una pagina di dettaglio per gli elementi della lista, per questo è stata progettata una variante del template che prevede la possibilità di eseguire delle azioni contestuali sul singolo elemento interagendo direttamente sulla tabella.

In questa versione, l'effetto di hover è disattivato per le righe della tabella, ma attivato esclusivamente per l'icona che mostra le azioni contestuali relative all'elemento.

Premendo sull'icona vengono visualizzate all'interno di un dropdown le azioni che possono essere eseguite sullo specifico elemento.

{% hint style="info" %}
Le azioni distruttive, come _Revoca_, _Elimina_ o _Annulla_, devono essere evidenziate con il colore rosso e possono essere rese ancora più intuitive con l'accostamento di un'icona.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Hover (3).png" alt=""><figcaption><p>Esempio di hover sull'icona delle azioni contestuali</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Dropdown (5).png" alt=""><figcaption><p>Esempio di click sull'icona delle azioni contestuali</p></figcaption></figure></div>

## Differenza tra breakpoint

Il template varia dalla versione desktop (breakpoint LG e XL) a quella mobile e tablet (XS, SM e MD), in particolare per quanto riguarda la visualizzazione della lista di elementi e la gestione dei filtri e dell'ordinamento.

### Visualizzazione degli elementi

Nella versione mobile e tablet gli elementi sono visualizzati sotto forma di lista e per ogni elemento è mostrato un set minimo di informazioni. Premendo gli elementi della lista si viene rimandati alla pagina di dettaglio specifica.

<div><figure><img src="../../.gitbook/assets/List View (2).png" alt=""><figcaption><p>Template list view in versione mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/List View (3).png" alt=""><figcaption><p>Template list view in versione tablet</p></figcaption></figure></div>

### Filtrare e ordinare

Per filtrare e ordinare gli elementi della lista su mobile o tablet è necessario interagire con i due pulsanti specifici, posti in cima alla lista. Le due call to action permettono di visualizzare i parametri di filtro o di ordinamento all'interno di un drawer e di interagire con essi.

<div><figure><img src="../../.gitbook/assets/Viewport (1).png" alt=""><figcaption><p>Esempio di list view su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Order.png" alt=""><figcaption><p>Drawer per l'ordinamento su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Filter (1).png" alt=""><figcaption><p>Drawer per il filtro su mobile</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/Viewport (2).png" alt=""><figcaption><p>Esempio di list view su tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Sort.png" alt=""><figcaption><p>Drawer per l'ordinamento su tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Filter (2).png" alt=""><figcaption><p>Drawer per il filtro su tablet</p></figcaption></figure></div>

### Azioni contestuali

In questa variante del template, non essendo prevista una pagina di dettaglio, nella versione mobile dovranno essere riportate per ogni elemento della lista tutte le informazioni necessarie, e al tap sull'icona verrà aperto il dropdown con le azioni contestuali disponibili.

<div><figure><img src="../../.gitbook/assets/Contextual action (2).png" alt=""><figcaption><p>Esempio di azioni contestuali su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Contextual action (3).png" alt=""><figcaption><p>Esempio di azioni contestuali su tablet</p></figcaption></figure></div>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines relative al template list view alle schermate di alcuni dei back-office di PagoPA già realizzati.

<div><figure><img src="../../.gitbook/assets/Portale esercenti (2).png" alt=""><figcaption><p>Lista iniziative sul Portale Esercenti di ID Pay</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Piattaforma notifiche (4).png" alt=""><figcaption><p>Lista deleghe su SEND</p></figcaption></figure></div>

{% hint style="info" %}
Se il contenuto è troppo lungo per essere visualizzato in tabella, questo può essere troncato con dei puntini di sospensione e all'interazione di hover su di esso viene mostrato un tooltip con la stringa di testo completa.
{% endhint %}

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template list view all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
Prevedere tutta la riga della tabella cliccabile quando è possibile effettuare una sola azione (es. aprire la pagina di dettaglio dell'elemento) e usare invece dei text link quando sulla stessa riga possono essere effettuate più azioni.

<div><figure><img src="../../.gitbook/assets/Portale esercenti SI.png" alt=""><figcaption><p>Esempio in cui tutta la riga è cliccabile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Back-office IO SI.png" alt=""><figcaption><p>Esempio in cui sono previste più azioni sulla stessa riga</p></figcaption></figure></div>
{% endtab %}

{% tab title="👎 Don'ts" %}
Utilizzare i text link quando è prevista una sola azione sulla riga.

<figure><img src="../../.gitbook/assets/Portale esercenti NO.png" alt=""><figcaption><p>Esempio in cui è presente una sola azione ma non tutta la riga è cliccabile</p></figcaption></figure>
{% endtab %}
{% endtabs %}

