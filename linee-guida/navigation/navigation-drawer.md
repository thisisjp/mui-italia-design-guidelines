---
description: >-
  Framework che permette di accedere in modo rapido a funzionalità come il
  cambio di account.
---

# Navigation drawer

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14047:93971" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14047:93971&t=nTUw6tpcbdJDERvl-1&type=design" %}

## Cos'è il navigation drawer?

Il navigation drawer è un componente trasversale a tutte le sezioni della piattaforma e comune a tutti i prodotti back-office di PagoPA, che permette di accedere in modo rapido alla funzionalità di cambio dell'ente per conto del quale si sta navigando.&#x20;

Il drawer di navigazione è accessibile dall'header della piattaforma e appare sopra la pagina principale. Entra nella viewport lateralmente, da destra verso sinistra, ancorandosi sul lato destro dello schermo.  Quando viene aperto, il resto della pagina viene oscurato temporaneamente, in modo da evidenziarlo e attirare l'attenzione su di esso.

<div><figure><img src="../../.gitbook/assets/Home page.png" alt=""><figcaption><p>Home page della piattaforma</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (7).png" alt=""><figcaption><p>Home page con navigation drawer attivo</p></figcaption></figure></div>

{% hint style="info" %}
Se l'utente è abilitato alla navigazione per un unico ente, l'elemento nell'header sarà statico e il navigation drawer non sarà accessibile.
{% endhint %}

## Come è fatto il navigation drawer?

Il navigation drawer ha una larghezza fissa di 417 px e un'altezza che si adatta allo schermo (_full height_), ed è composto dai seguenti elementi:

* un **titolo**, che descrive lo scopo del componente;
* un **campo di ricerca**, che permette di ricercare l'ente per parola chiave;
* una **lista di elementi**, che consente di selezionare l'ente per conto del quale si vuole navigare;
* un'**icona**, posizionata in alto a destra, che permette di chiudere il componente;

{% hint style="info" %}
Per nascondere il drawer l'utente può utilizzare l'icona di chiusura, oppure cliccare in un punto qualsiasi dello schermo al di fuori del componente stesso.
{% endhint %}

### Ricerca di un ente

Il campo di ricerca presente nel navigation drawer permette all'utente di ricercare velocemente un ente per parola chiave. Se i caratteri digitati nel campo non corrispondono a nessun risultato, viene mostrato un messaggio di errore e l'utente viene invitato a registrare un nuovo ente.

<div><figure><img src="../../.gitbook/assets/Search.png" alt=""><figcaption><p>Esempio di ricerca di un ente nel navigation drawer</p></figcaption></figure> <figure><img src="../../.gitbook/assets/No results.png" alt=""><figcaption><p>Esempio di ricerca senza risultato nel navigation drawer</p></figcaption></figure></div>

### Tooltip informativo

Se il nome di un ente è troppo lungo e occupa più di due righe, viene abbreviato. Sui dispositivi desktop è possibile vedere il nome completo passando il mouse sopra l'elemento della lista corrispondente.

<figure><img src="../../.gitbook/assets/Hover (4).png" alt=""><figcaption><p>Interazione di hover su un list item nel navigation drawer</p></figcaption></figure>

### Interazione di scroll

Se necessario, è possibile far scrollare verticalmente il contenuto del navigation drwer per visualizzare tutti gli elementi della lista.

<figure><img src="../../.gitbook/assets/Scroll.png" alt=""><figcaption><p>Esempio di navigation drawer con interazione di scroll</p></figcaption></figure>

### Accessibilità e interazione

Gli utenti possono interagire con il drawer anche utilizzando una tastiera:

* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari elementi interattivi;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus;
* il comando _Escape_ permette di chiudere il drawer.

## Differenza tra breakpoint

Sui dispositivi mobile (breakpoint XS), a differenza dei breakpoint tablet e desktop, il componente entra nella viewport dal basso verso l'alto e si ancora nella parte bassa dello schermo

Il navigation drawer nella versione mobile ha una larghezza che si adatta allo schermo del dispositivo (full width) e un'altezza variabile che si adatta al contenuto, consentendo anche l'interazione di scroll.

<div><figure><img src="../../.gitbook/assets/Drawer (8).png" alt=""><figcaption><p>Navigation drawer in versione mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (9).png" alt=""><figcaption><p>Navigation drawer in versione tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Drawer (10).png" alt=""><figcaption><p>Navigation drawer in versione desktop</p></figcaption></figure></div>
