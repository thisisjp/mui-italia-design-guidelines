---
description: >-
  È un breve messaggio di testo con uno stile grafico distintivo, utile per
  avvisare gli utenti di un evento o di un'azione che richiede la loro
  attenzione
---

# Alert

## Quando usarlo

Il componente Alert permette di creare messaggi di avviso per gli utenti. Questi messaggi sono utili per comunicare informazioni importanti o per avvisare gli utenti di situazioni che richiedono la loro attenzione, contestualmente al flusso di navigazione e senza provocare interruzioni.

Il componente Alert è usato per messaggi immediati e temporanei, come:

* **errori** o problemi tecnici;
* **eventi importanti** per cui è richiesta attenzione, come una scadenza imminente o un imprevisto;
* **conferme** di completamento.

Un Alert può apparire:

* All'inizio, dopo l'intestazione della pagina, per avvisi generali per un periodo di tempo lungo o medio-lungo.
* all'interno di un componente specifico, come messaggi di errore in un modulo.

### Anatomia del componente

Il componente è composto da 4 parti principali:

1. **Contenitore** del messaggio di avviso;
2. **Titolo** del messaggio di avviso, deve essere chiaro e breve;
3. **Testo**, il messaggio dell’avviso.
4. **Azione**, un pulsante (opzionale) che può avviare un flusso o rimandare ad una sezione specifica;

### Stati del componente

Il componente Alert può assumere diversi colori per riflettere la gravità o l'importanza del messaggio. Gli stati sono ordinati come segue:

**🔴 Error**: Indica un errore critico o una situazione di urgente attenzione. Si identifica con il colore rosso.

**🟡 Warning**: Usato per avvertire l'utente di potenziali problemi o per richiedere cautela. Si identifica con il colore giallo.

**🔵 Info**: Generalmente impiegato per fornire informazioni di carattere generale o aggiornamenti. Si identifica con il colore blu.

**🟢 Success**: Conferma che un'azione è stata completata con successo o che una situazione è stata risolta positivamente. Si identifica con il colore verde.

### Varianti del componente

La variante _standard_ si adatta meglio quando utilizzata su sfondi di colore chiaro, in particolare il bianco.

La variante _outlined_ è stata progettata specificatamente per l'uso su sfondi colorati, al fine di assicurare un contrasto adeguato tra lo sfondo e l'alert. Questo migliora l'accessibilità dell'interfaccia, facilitando la lettura per tutti gli utenti.

<figure><img src="../../.gitbook/assets/Standard Variant.png" alt="Stati di alert nella variante Standard"><figcaption><p>Stati di alert nella variante Standard</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Outlined Variant.png" alt="Stati di alert nella variante Outlined"><figcaption><p>Stati di alert nella variante Outlined</p></figcaption></figure>

## Do's & Don'ts

In questa sezione sono raccolti alcuni comportamenti da seguire e altri da evitare nella progettazione e nell'applicazione del template home page all'interno dei back-office di PagoPA.

{% tabs %}
{% tab title="Do's" %}
* Personalizza sempre il messaggio di Alert per evitare confusione all'utente e specificare le azioni che può fare.
* Utilizza sempre la variante più appropriata per indicare la natura dell'avviso, senza creare allarmismo.
{% endtab %}

{% tab title="Dont's" %}
* Evita di usare un Alert per avvisi e situazioni non importanti, potresti distrarre gli utenti e causare confusione.
* Evita di scrivere messaggi troppo lunghi
* Per errori molto critici, valuta sempre di integrare l'Alert con altri mezzi/touchpoint per offrire all'utente un'esperienza completa (Es. mail, messaggi in app, ecc)
* Non abusarne: troppi alert nella stessa pagina possono creare un sovraccarico cognitivo, confondendo l'utente.
{% endtab %}
{% endtabs %}

#### Alternative a questo componente

