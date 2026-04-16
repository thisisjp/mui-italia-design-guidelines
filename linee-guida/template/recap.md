---
description: Template utilizzato per mostrare il riepilogo di un set di informazioni.
---

# Recap

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14035:93752" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14035-93752&t=PKXLJyBnaKW2InhO-4&type=design" %}

## Cos'è il template recap?

Il template recap è una schermata di riepilogo per visualizzare informazioni in sola lettura. Le sezioni di cui si compone il template corrispondono agli step con cui vengono caricate le informazioni sul portale, caricamento che avviene attraverso un flusso basato sul template [wizard](wizard.md).

## Come è fatto il template?

Il template recap è composto da due aree principali:

1. intro della pagina (breadcrumbs, titolo, status, sottotitolo, CTA, ecc.);
2. un'area di consultazione, composta da una o più card espandibili contenenti delle informazioni in sola lettura e dai pulsanti per le azioni principali.

### Visualizzazione delle informazioni

Le informazioni sono visualizzate all'interno di card espandibili, che possono essere espanse o compresse in base alla scelta dell'utente tramite l'apposita icona.

{% hint style="info" %}
Indipendentemente dal numero delle card presenti, la prima card è di regola sempre espansa; seguono le altre compresse.&#x20;
{% endhint %}

Le card in pagina si adattano alla larghezza del container e sono posizionate una sotto l'altra. Ogni card è identificata da un numero e da un titolo, che corrispondono allo step del wizard cui fanno riferimento i dati, e, se necessario, è possibile aggiungere una descrizione. I dati riportati all'interno delle card solitamente seguono una stessa struttura a due colonne, nella prima è riportata una label informativa, mentre nella seconda viene visualizzato il dato.&#x20;

Se il wizard con cui sono state caricate le informazioni prevede un solo step di caricamento di dati, allora la card di riepilogo sarà una sola; questa verrà visualizzata aperta e l'icona per espandere la card non sarà presente, così come la numerazione.

<div><figure><img src="../../.gitbook/assets/Device=LG Desktop2.png" alt=""><figcaption><p>Esempio di recap con più card</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=LG Desktop (1).png" alt=""><figcaption><p>Esempio di recap con singola card</p></figcaption></figure></div>

### Azioni in pagina

Nel caso di recap che prevedono più di una card, i pulsanti per le azioni principali vengono riportati, oltre che in fondo al template, anche nella parte alta, in modo da consentire la loro visibilità già all'atterraggio in pagina.

<figure><img src="../../.gitbook/assets/Device=LG Desktop2.png" alt=""><figcaption><p>Esempio di recap con azioni dupicate</p></figcaption></figure>

## Differenza tra breakpoint

Il template non subisce particolari variazioni nel passaggio da un breakpoint all'altro, il contenuto della pagina si adatta alla dimensione dello schermo in maniera responsive.

<div><figure><img src="../../.gitbook/assets/Device=XS Mobile (1).png" alt=""><figcaption><p>Recap su mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=SM Tablet (1).png" alt=""><figcaption><p>Recap su tablet</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Device=LG Desktop2 (1).png" alt=""><figcaption><p>Recap su desktop</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template recap all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
All'atterraggio in pagina, la prima card deve essere già aperta, consentendo la lettura delle informazioni. In caso di un solo step del wizard, si utilizza invece una card fissa.

<div><figure><img src="../../.gitbook/assets/Recap.png" alt=""><figcaption><p>Esempio di recap all'atterraggio in pagina</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Recap (4).png" alt=""><figcaption><p>Esempio di recap con step singolo e card fissa</p></figcaption></figure></div>
{% endtab %}

{% tab title="👎 Don'ts" %}
Organizzare le informazioni in modo verticale all'interno della card nelle versioni tablet e desktop.
{% endtab %}
{% endtabs %}

