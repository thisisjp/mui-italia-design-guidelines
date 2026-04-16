---
description: >-
  Componente che permette di visualizzare un elenco di opzioni che l'utente può
  selezionare per spostarsi da una sezione all'altra della piattaforma.
---

# Dropdown menu

{% @figma/embed fileId="pNBaYInnJjgyg1BZ1VeuJq" nodeId="6576:50713" url="https://www.figma.com/file/pNBaYInnJjgyg1BZ1VeuJq/MUI-Italia---Design-System?mode=design&node-id=6576:50713&t=CX5wEp8DdmVdROgQ-1&type=design" %}

## Cos'è il dropdown menu?

Il dropdown è un menu a tendina che può essere aperto dall'utente cliccando sulla relativa voce visualizzata in pagina.&#x20;

Nell'ambito della navigazione, vi sono diverse applicazioni di tale componente, per esempio:

* Menu di prodotto, usato per navigare tra i prodotti attivi;
* Menu personale, usato per navigare alla sezione Profilo o effettuare il log-out.   &#x20;

## Com'è fatto il dropdown menu?

Un dropdown di navigazione è sempre composto da un **elenco di voci** tra cui scegliere, visualizzate una sotto l'altra e in overlay rispetto al resto dei contenuti.

Può presentare delle variazioni a seconda della sua funzione. In particolare, alle voci possono aggiungersi i seguenti elementi:&#x20;

* **Icone**, usate solitamente per identificare le sezioni della piattaforma (es. Profilo, Impostazioni, Log-out etc.);
* **Loghi**, usati in affiancamento al nome dei prodotti al fine di renderli più riconoscibili;
* **Sottotitoli**, usati per fornire informazioni aggiuntive rispetto alla voce principale;
* **Testi secondari**, usati per indicare il tipo di ambiente (es. produzione, collaudo etc).

<div><figure><img src="../../.gitbook/assets/Schermata 2024-01-09 alle 09.53.54.png" alt="" width="364"><figcaption><p>Esempio di dropdown icona+voce</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Schermata 2024-01-09 alle 09.54.26.png" alt="" width="375"><figcaption><p>Esempio di dropdown logo+voce+testo secondario+tag</p></figcaption></figure></div>



### **Stato del menu item**

I menu item che compongono il dropdown possono avere tre stati:

* Default
* Mouseover
* Selected

<figure><img src="../../.gitbook/assets/Schermata 2024-01-09 alle 10.02.45.png" alt="" width="188"><figcaption><p>Rappresentazione dei tre stati del menu item</p></figcaption></figure>

### **Comportamento allo scroll**

L'altezza del dropdown si adatta al numero di voci in esso contenute. A seconda della tipologia, può essere stabilito un numero massimo di voci visualizzabili all'apertura del dropdown ed essere previsto uno scroll all'interno del componente. Questo significa che se l'area di focus del mouse è sul dropdown, questo dovrà scorrere in autonomia e verrà visualizzata la barra di scroll all'interno del componente, mentre il contenuto centrale della pagina rimarrà fisso. Al contrario, se il focus del mouse è sul contenuto centrale della pagina, questo scorrerà a seguito dell'azione dell'utente mentre il dropdown rimarrà fisso.

### Accessibilità e interazione

Gli utenti possono interagire con il dropdown menu anche utilizzando una tastiera:

* premendo _Tab_ o _Shift+Tab_ è possibile mettere in focus i vari item del menu;
* con il comando _Enter_ si seleziona l'item in focus;
* il comando _Escape_ permette di chiudere il dropdown.

## Differenza tra breakpoint

Il componente non presenta particolari differenze di comportamento e dimensioni nei diversi breakpoint.

<div><figure><img src="../../.gitbook/assets/Prodotti (1).jpg" alt=""><figcaption><p>Dropdown menu desktop</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Prodotti (3).jpg" alt=""><figcaption><p>Dropdown menu mobile</p></figcaption></figure></div>

