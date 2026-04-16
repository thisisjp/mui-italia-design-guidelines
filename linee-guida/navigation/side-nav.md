---
description: >-
  Framework che permette di accedere in modo rapido alle diverse sezioni della
  piattaforma.
---

# Side nav

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="8972:52748" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=8972:52748&t=kt9Hm34KN02o3I5v-1&type=design" fullWidth="false" %}

## Cos'è la side nav?

La side nav è un componente trasversale a tutte le sezioni della piattaforma che permette di navigare tra le sezioni principali di un prodotto.&#x20;

La side nav è specifica per ogni prodotto: ad esempio, quella del back-office di IO è diversa da quella del portale enti di ID Pay.

Data la sua natura, la side nav viene visualizzata in pagina quando l'utente è in una fase di esplorazione e potrebbe avere la necessità di spostarsi da una sezione all'altra della piattaforma. Non deve essere mostrata, invece, quando l'utente sta svolgendo un task specifico, come l'accesso alla piattaforma o la configurazione di un'istanza tramite un [wizard](../template/wizard.md).

{% tabs %}
{% tab title="Quando visualizzare la side nav?" %}
Esempi di template in cui è prevista la visualizzazione della side nav:

<div><figure><img src="../../.gitbook/assets/Dashboard.png" alt=""><figcaption><p>Dashboard</p></figcaption></figure> <figure><img src="../../.gitbook/assets/List View (6).png" alt=""><figcaption><p>List view</p></figcaption></figure></div>
{% endtab %}

{% tab title="Quando NON visualizzare la side nav?" %}
Esempi di template in cui non è prevista la visualizzazione della side nav:

<div><figure><img src="../../.gitbook/assets/Login (2).png" alt=""><figcaption><p>Login</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Wizard (1).png" alt=""><figcaption><p>Wizard</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}

## Come è fatta la side nav?

La side nav è sempre visibile in pagina, ancorata al lato sinistro della schermata, e ha una larghezza fissa di 300 px.&#x20;

La side nav è composta da due aree:&#x20;

1. il **menu di navigazione principale**, che contiene i link verso le sezioni principali del portale e deve sempre essere presente;
2. il **menu gestionale**, che può essere visualizzato o meno in base alle esigenze dello specifico portale e contiene link esterni verso sezioni specifiche del portale Area riservata.

Il menu di navigazione consente all'utente di spostarsi tra le diverse sezioni del portale. A seconda della struttura del sito, il menu può includere voci di primo e secondo livello. Per evitare complessità e migliorare l'usabilità, è consigliabile gestire i livelli successivi con una navigazione in pagina anziché nel menu principale.

{% hint style="info" %}
Se ci sono voci di secondo livello nel menu, vengono utilizzati degli accordion per ridurre il carico cognitivo dell'utente e garantire una navigazione più agevole.
{% endhint %}

Il menu gestionale contiene dei link esterni verso sezioni specifiche (Utenti e Gruppi) di Area riservata, il portale "genitore" dal quale gli enti accedono ai diversi prodotti. Essendo link esterni, questi devono essere caratterizzati da un'icona sulla destra che ne identifica il comportamento.

### Compressione della side nav

È possibile comprimere la side nav tramite l'icona di menu _hamburger,_ in modo da avere un focus maggiore sul contenuto principale della schermata. Quando la side nav si comprime, la griglia del contenuto principale si allarga di conseguenza.

<div><figure><img src="../../.gitbook/assets/Sidenav=True, Device=LG Desktop.png" alt=""><figcaption><p>Side nav estesa</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Sidenav=Condensed, Device=LG Desktop.png" alt=""><figcaption><p>Side nav compressa</p></figcaption></figure></div>

<div><figure><img src="../../.gitbook/assets/Group 1071 (1).png" alt=""><figcaption><p>Griglia con side nav estesa</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Group 1086 (1).png" alt=""><figcaption><p>Griglia con side nav compressa</p></figcaption></figure></div>

La side nav in versione compressa prevede la visualizzazione delle icone delle sezioni di primo livello del menu di navigazione. Nel caso in cui non fosse possibile identificare una o più sezioni di primo livello con un'icona, è possibile utilizzare una variante di side nav compressa senza icone.

{% hint style="warning" %}
Questa variante deve essere utilizzata solo quando non è possibile utilizzare le icone.
{% endhint %}

<div align="left"><figure><img src="../../.gitbook/assets/Group 11.png" alt=""><figcaption><p>Sid nav compressa - Variante senza icone</p></figcaption></figure></div>

Per rendere più intuitivo il comportamento di compressione/espansione della side nav, quando si passa il mouse sull'icona di menu _hamburger_ appare un tooltip con una label testuale descrittiva dell'azione.

<div><figure><img src="../../.gitbook/assets/Group 14 (1).png" alt=""><figcaption><p>Tooltip con indicazione del comportamento di compressione</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Group 15.png" alt=""><figcaption><p>Tooltip con indicazione del comportamento di espansione</p></figcaption></figure></div>

### **Comportamento allo scroll**

La side nav ha un'altezza che si adatta a quella dello schermo e il suo scroll, quando previsto, è indipendente dal contenuto centrale della pagina. Questo significa che se l'area di focus del mouse è sulla side nav, questa dovrà scorrere in autonomia e verrà visualizzata la barra di scroll all'interno del componente, mentre il contenuto centrale della pagina rimarrà fisso. Al contrario, se il focus del mouse è sul contenuto centrale della pagina, questo scorrerà a seguito dell'azione dell'utente mentre la side nav rimarrà fissa.

{% hint style="info" %}
La side nav deve mostrare sempre l'elemento attivo _above the scroll:_

* se l'utente seleziona una voce di menu dopo aver fatto scorrere la side nav, al caricamento della pagina la side nav deve mantiene lo scroll;
* se l'utente accede ad una sezione utilizzando un link in pagina, al caricamento la side nav deve scrollare fino a visualizzare l'elemento attivo.
{% endhint %}

Per permettere in ogni momento l'interazione di compressione/espansione, la porzione di side nav che contiene l'icon button deve rimanere fissa in caso di scroll, ancorata nella parte bassa dello schermo.&#x20;

<figure><img src="../../.gitbook/assets/Frame 16.png" alt=""><figcaption><p>Comportamento della side nav allo scroll</p></figcaption></figure>

### Accessibilità e interazione

Gli utenti possono interagire con la side nav anche utilizzando una tastiera:

* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari elementi interattivi;
* con il comando _Enter_ si interagisce con gli elementi interattivi in focus;
* le _Frecce_ permettono di scrollare la side nav su e giù.

## **Differenza tra breakpoint**

La visualizzazione e il comportamento della side nav varia dalla versione desktop (breakpoint LG e XL) a quella mobile e tablet (XS, SM e MD).

Sui dispositivi mobile e tablet la side nav viene visualizzata in sovrapposizione alla schermata, al tap sull'icona di menu _hamburger_. Sui dispositivi mobile (breakpoint XS) il componente occupa tutta la larghezza dello schermo, mentre su dispositivi tablet (SM e MD) ha una larghezza fissa di 320 px.

<div align="left"><figure><img src="../../.gitbook/assets/Group 8.png" alt=""><figcaption><p>Side nav su mobile (chiusa)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Group 1 (3).png" alt=""><figcaption><p>Side nav su mobile (aperta)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Group 9.png" alt=""><figcaption><p>Side nav su tablet (chiusa)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Group 2 (1).png" alt=""><figcaption><p>Side nav su tablet (aperta)</p></figcaption></figure></div>

## Esempi di applicazione

In questa sezione sono raccolti alcuni esempi di applicazione delle UX Guidelines alle side nav di alcuni dei back-office di PagoPA già realizzati.

<div data-full-width="false"><figure><img src="../../.gitbook/assets/Icon=True.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Service=Back Office IO, Scroll=False.png" alt=""><figcaption><p>Side nav del Back-office di IO</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Icon=Icon3.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Service=PN-Destinatario+Deleghe, Scroll=False.png" alt=""><figcaption><p>Side nav di SEND</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Icon=False.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Service=Default, Scroll=True.png" alt=""><figcaption><p>Side nav del portale esercenti di ID Pay</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del componente side nav all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
Non visualizzare la side nav all'interno di flussi che prevedono un qualsiasi processo composto da uno o più step (accesso, iscrizione, generazione, configurazione, ecc.).

<div><figure><img src="../../.gitbook/assets/Wizard SI.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Thank you page SI.png" alt=""><figcaption></figcaption></figure></div>
{% endtab %}

{% tab title="👎 Don'ts" %}
Mostrare la side nav all'interno di flussi che prevedono un qualsiasi processo composto da uno o più step (accesso, iscrizione, generazione, configurazione, ecc.).

<div><figure><img src="../../.gitbook/assets/Wizard NO.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Thank you page NO.png" alt=""><figcaption></figcaption></figure></div>
{% endtab %}
{% endtabs %}
