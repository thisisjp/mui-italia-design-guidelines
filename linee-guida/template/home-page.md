---
description: Template utilizzato per gestire i dati dell’ente e i prodotti PagoPA.
---

# Home page

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14041:93769" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14041-93769&t=fXh0hY5yPU6zh83n-4&type=design" %}

## Cos'è il template home page?

Il template home page è un modello di pagina iniziale che include informazioni sull'ente, nonché collegamenti ai prodotti attivi e ai processi per aderire ai prodotti disponibili.

## Come è fatto il template?

Il template home page è composto da tre aree principali:

1. intro della pagina (titolo, sottotitolo e azione);
2. sezione dedicata ai prodotti attivi;
3. sezione dedicata ai prodotti disponibili.

### Dati dell'ente

I dati dell'ente sono accessibili tramite un'azione in pagina, abilitata da un pulsante posizionato nella parte alta del template, che consente l'apertura di un [drawer](../navigation/navigation-drawer.md). All'interno di questo componente è possibile visualizzare tutti i dati relativi all'ente per il quale si sta navigando e gestire alcuni di questi.

<div><figure><img src="../../.gitbook/assets/Homepage.png" alt=""><figcaption><p>Esempio di home page</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Homepage drawer.png" alt=""><figcaption><p>Esempio di drawer con i dati dell'ente</p></figcaption></figure></div>

### Presentazione dei prodotti

Le sezioni dedicate alla presentazione dei prodotti attivi e di quelli disponibili sono composte da delle card, ognuna dedicata ad uno specifico prodotto, che sono organizzate in una griglia basata sul modello _flexbox_.

<div><figure><img src="../../.gitbook/assets/Home page (4).png" alt="" width="375"><figcaption><p>Home page su breakpoint desktop LG</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=LG Desktop, Drawer=False, Sidenav=Condensed (1).png" alt="" width="375"><figcaption><p>Desktop LG con side nav compressa</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=XL Desktop, Drawer=False, Sidenav=True.png" alt="" width="375"><figcaption><p>Home page su breakpoint desktop XL</p></figcaption></figure></div>

## Differenza tra breakpoint

### Dati dell'ente

Per quanto riguarda la presentazione dei dati dell'ente, il template non subisce particolari variazioni nel passaggio da un breakpoint all'altro. Anche nella versione mobile, il pulsante presente nell'intro della pagina consente l'apertura di un drawer che permette di visualizzare e gestire le informazioni.

<div><figure><img src="../../.gitbook/assets/Homepage mobile viewport.png" alt=""><figcaption><p>Esempio di home page su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Homepage mobile drawer.png" alt=""><figcaption><p>Esempio di drawer con i dati dell'ente su mobile</p></figcaption></figure></div>

### Presentazione dei prodotti

Anche nella versione mobile e tablet del template, le card relative ai prodotti sono organizzate in pagina in una griglia basata sul modello _flexbox_.

<div><figure><img src="../../.gitbook/assets/Homepage mobile.png" alt=""><figcaption><p>Esempio di home page su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Homepage tablet.png" alt=""><figcaption><p>Esempio di home page su tablet</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template home page all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="Do 👍" %}
* Mantenere sempre la disposizioni delle tre aree principali secondo il template.
{% endtab %}

{% tab title="Don'ts" %}
* Non disporre le aree del template in ordine differente da quello stabilito.
{% endtab %}
{% endtabs %}
