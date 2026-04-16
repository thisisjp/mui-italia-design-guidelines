---
description: Mostra le informazioni principali, a colpo d'occhio.
---

# Dashboard

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="14040:93763" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=14040:93763&t=CX5wEp8DdmVdROgQ-1&type=design" %}

## Cos'è il template dashboard?

Il template dashboard viene utilizzato per mostrare una serie di informazioni principali, utili per rappresentare lo stato di un processo, monitorarlo e guidare l’utente verso la prossima azione necessaria.

## Come è fatto il template?

Il template dashboard è composto da due aree principali:

1. intro della pagina (titolo, sottotitolo, CTA, alert, ecc.);
2. composizione modulare di box informativi.

I moduli informativi in questa sezione possono essere utilizzati per fornire una vista complessiva, come ad esempio:

* il riassunto delle attività in corso;
* lo stato delle attività/iniziative;
* i dati di registrazione dell'ente proprietario della pagina;
* suggerimenti di azioni da eseguire;
* ecc.

### Next Best Action

Per aiutare l'utente a orientarsi all'interno del portale, bisogna prevedere una sezione chiamata "Next Best Action", che contiene le azioni consigliate ancora da completare.

Se le azioni consigliate (o necessarie) sono terminate, è bene utilizzare un messaggio informativo per rassicurare l'utente: "Non ci sono altre attività da completare”.

È bene che la sezione contenga sempre una CTA che rimandi alla sezione interessata, senza innescare un nuovo flusso.&#x20;

Nell'esempio qui sotto, il pulsante 'Genera API Key' porta alla sezione specifica dove sarà possibile successivamente iniziare il flusso di generazione dell'API Key, senza innescarlo in modo diretto.

<figure><img src="../../.gitbook/assets/Screenshot 2023-12-01 alle 19.08.35.png" alt="Esempio sezione &#x22;Next Best Action&#x22;"><figcaption><p>Esempio di sezione "Next Best Action" nel template dashboard</p></figcaption></figure>

## Differenza tra breakpoint

Nella versione mobile e tablet del template, tutti gli elementi presenti in pagina vengono ridisposti seguendo lo schema a colonna unica.  Per garantire una buona leggibilità, su mobile anche i dati contenuti nei box informativi vengono disposti su una singola colonna.

{% hint style="info" %}
Nella versione mobile del template i pulsanti sono sempre a "tutta larghezza", cioè occupano tutto lo spazio della colonna.
{% endhint %}

<div align="left"><figure><img src="../../.gitbook/assets/Dashboard-MobileXS.jpg" alt="Dashboard versione mobile"><figcaption><p>Dashboard in versione mobile</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Dashboard.jpg" alt=""><figcaption><p>Dashboard in versione tablet</p></figcaption></figure></div>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template dashboard all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="👍 Do's" %}
* Utilizzare una sola CTA per ogni box informativo.
* Se necessario una seconda azione, diversificare i due livelli di interazione utilizzando una CTA di terzo livello oppure un text link.
{% endtab %}

{% tab title="👎 Don'ts" %}
* Non utilizzare più di 4 box informativi all'interno della dashboard, per mantenere un basso carico cognitivo e una lettura rapida dei contenuti.
{% endtab %}
{% endtabs %}
