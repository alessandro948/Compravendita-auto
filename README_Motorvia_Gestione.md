# MOTORVIA

## Spiegazione della sezione Gestione

*Documento di supporto per la presentazione del progetto*

## 1. A cosa serve la sezione Gestione

La sezione **Gestione** di Motorvia è l'area riservata
all'amministrazione degli annunci e delle attività del sito. Permette di
controllare gli annunci inseriti dagli utenti, approvare quelli da
pubblicare, consultare le richieste degli interessati e tenere sotto
controllo le vendite e gli incassi.

La pagina è inizialmente nascosta grazie all'attributo HTML `hidden`.
Quando l'utente seleziona **Gestione** dal menu, la funzione di
navigazione rende visibile la pagina corrispondente.

## 2. Le tre schede principali

La sezione è divisa in tre schede: **Annunci**, **Richieste** e
**Vendite**. I pulsanti richiamano la funzione `cambiaScheda()`,
passando il nome della scheda selezionata.

### 2.1 Funzione `cambiaScheda()`

La funzione scorre i nomi delle tre sezioni con `forEach()`. Per ogni
sezione controlla se corrisponde a quella selezionata: se non
corrisponde la nasconde impostando `hidden` a `true`; se corrisponde la
mostra impostando `hidden` a `false`.

`classList.toggle()` aggiunge o rimuove la classe CSS che evidenzia il
pulsante attivo.

## 3. Funzione `aggiornaGestione()`

È la funzione centrale della sezione. Per prima cosa richiama
`caricaAnnunci()` e `caricaRichieste()`, che recuperano dal
`localStorage` del browser gli annunci e le richieste salvati. In
seguito aggiorna il riepilogo numerico, la tabella degli annunci,
l'elenco delle richieste, le statistiche e il grafico delle vendite.

### 3.1 Riepilogo numerico

La parte superiore mostra quattro valori: numero di auto in vendita,
annunci in revisione, richieste nuove e incassi totali.

I conteggi vengono ottenuti con `filter()` e `length`. `filter()`
seleziona gli elementi che rispettano una condizione, mentre `length`
conta quanti elementi sono stati selezionati.

Per calcolare gli incassi, il codice prima seleziona gli annunci con
stato `"venduto"` e poi usa `reduce()` per sommare il campo
`prezzoVendita`. `reduce()` trasforma gli elementi di un array in un
singolo risultato, in questo caso una somma.

## 4. Scheda Annunci

La scheda **Annunci** contiene una tabella con riferimento, automobile,
venditore, prezzo, stato e azioni. Sono disponibili due filtri: uno per
lo stato dell'annuncio e uno per cercare marca, modello o nome del
venditore.

Il metodo `filter()` crea l'elenco filtrato. Il controllo sullo stato
permette di mostrare tutti gli annunci se non è stato scelto uno stato
specifico, oppure solo quelli che corrispondono alla scelta.

`includes()` verifica se il testo cercato è contenuto nelle informazioni
dell'annuncio; `toLowerCase()` rende la ricerca indipendente da
maiuscole e minuscole.

### 4.1 Azioni sugli annunci

-   **Approva:** richiama `cambiaStato(id, 'pubblicato')` e trasforma un
    annuncio da `"revisione"` a `"pubblicato"`, rendendolo disponibile
    nel catalogo.
-   **Segna venduta:** richiama `segnaVenduta(id)`. La funzione imposta
    lo stato a `"venduto"`, registra il prezzo di vendita, inserisce un
    acquirente predefinito (`"Cliente in sede"`) e salva la data della
    vendita.
-   **Elimina:** richiama `eliminaAnnuncio(id)`, che crea un nuovo
    elenco senza l'annuncio selezionato e lo salva.

## 5. Scheda Richieste

Questa scheda raccoglie i messaggi inviati da chi è interessato a
un'automobile. Per ogni richiesta vengono mostrati il nome del contatto,
l'auto collegata, il messaggio, il recapito e lo stato.

Le richieste possono essere `"nuova"` oppure `"gestita"`. Il pulsante
**Cambia stato** richiama `toggleRichiesta(id)`: la funzione usa
`find()` per individuare la richiesta tramite il suo ID e l'operatore
ternario per passare da `"nuova"` a `"gestita"` o viceversa.

Infine salva l'elenco aggiornato e richiama `aggiornaGestione()`.

`find()` restituisce il primo elemento che soddisfa una condizione.
L'operatore ternario ha la forma:

``` javascript
condizione ? valore_se_vera : valore_se_falsa
```

## 6. Scheda Vendite

La scheda **Vendite** mostra il numero di auto vendute, l'incasso totale
e il prezzo medio di vendita.

La media viene calcolata dividendo gli incassi per il numero di auto
vendute; se non ci sono vendite, viene mostrato zero per evitare una
divisione per zero.

### 6.1 Grafico degli ultimi sei mesi

Il codice crea un elenco dei sei mesi, partendo dal mese attuale e
andando indietro. Per ogni mese seleziona le auto la cui data di vendita
ricade in quel mese e somma i rispettivi prezzi di vendita.

Il valore massimo tra gli incassi mensili viene usato come riferimento
per calcolare l'altezza delle barre. In questo modo la barra più alta
rappresenta il mese con l'incasso maggiore e le altre sono
proporzionate.

`map()` crea il codice HTML di ogni barra e `join("")` unisce i
risultati in un'unica stringa.

Sotto il grafico viene generata una tabella con data, automobile,
acquirente, prezzo richiesto, prezzo di vendita e differenza tra i due
prezzi.

## 7. Altre funzioni di supporto

-   `cambiaStato()` modifica lo stato di un annuncio e salva l'elenco
    aggiornato.
-   `segnaVenduta()` registra la vendita, il prezzo, l'acquirente e la
    data.
-   `eliminaAnnuncio()` rimuove un annuncio dall'elenco salvato.
-   `toggleRichiesta()` alterna lo stato di una richiesta tra nuova e
    gestita.
-   `ripristinaDati()` cancella i dati presenti nel `localStorage`; al
    successivo caricamento vengono reinseriti i dati iniziali.

## 8. Concetti JavaScript da ricordare

  -----------------------------------------------------------------------
  Metodo o proprietà                  Significato
  ----------------------------------- -----------------------------------
  `localStorage`                      Memoria del browser usata per
                                      conservare i dati anche dopo la
                                      chiusura della pagina.

  `getElementById()`                  Seleziona un elemento HTML tramite
                                      il suo attributo `id`.

  `innerHTML`                         Inserisce o sostituisce il
                                      contenuto HTML di un elemento.

  `filter()`                          Seleziona gli elementi di un array
                                      che rispettano una condizione.

  `find()`                            Cerca e restituisce il primo
                                      elemento che rispetta una
                                      condizione.

  `reduce()`                          Elabora gli elementi di un array
                                      per ottenere un unico risultato, ad
                                      esempio una somma.

  `forEach()`                         Esegue una funzione per ogni
                                      elemento di un array.

  `map()`                             Crea un nuovo array trasformando
                                      ogni elemento.

  `length`                            Restituisce il numero di elementi
                                      di un array o la lunghezza di una
                                      stringa.

  `classList.toggle()`                Aggiunge una classe CSS se manca
                                      oppure la rimuove se è già
                                      presente.
  -----------------------------------------------------------------------

## 9. Riassunto per l'esposizione orale

> La sezione Gestione serve ad amministrare il funzionamento del sito
> Motorvia. È divisa in tre schede: Annunci, Richieste e Vendite. Nella
> scheda Annunci posso controllare gli annunci, filtrarli, approvarli,
> segnarli come venduti oppure eliminarli. Nella scheda Richieste posso
> leggere i messaggi degli utenti e cambiare il loro stato da nuova a
> gestita. Nella scheda Vendite posso vedere il numero di auto vendute,
> gli incassi, il prezzo medio e un grafico degli ultimi sei mesi. La
> funzione più importante è `aggiornaGestione()`, perché recupera i dati
> dal `localStorage` e aggiorna tutte le parti della pagina. Per
> elaborare i dati il programma usa metodi JavaScript come `filter()`,
> `find()`, `reduce()` e `map()`.

## 10. Nota tecnica sul progetto

Nel codice attuale, `ripristinaDati()` usa `localStorage.clear()`,
quindi cancella tutte le chiavi salvate nel browser per quel sito, non
soltanto quelle di Motorvia.

Inoltre, il grafico raggruppa le vendite confrontando il numero del mese
ma non anche l'anno: per un'applicazione reale sarebbe opportuno
confrontare entrambi.

La gestione è quindi una simulazione lato browser e non un pannello
collegato a un database o a un sistema di autenticazione.
