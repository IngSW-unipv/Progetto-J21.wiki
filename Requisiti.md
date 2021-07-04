# Analisi dei requisiti

## 1. **Requisiti funzionali**
> 1.1 Requisiti utente

Il _Traveler_ deve poter:

* acquistare un titolo di viaggio
* visualizzare il catalogo dei titoli di viaggio acquistabili
* scegliere il tipo di titolo di viaggio desiderato 
* effettuare acquisti multipli
* scegliere il tipo di pagamento tra quelli previsti
* pagare il totale dovuto
* covalidare i titoli di viaggio acquistati

> 1.1 Requisiti di sistema

L' _ElectronicTicketingSystem_ deve consentire:
* l'acquisto multiplo di titoli di viaggio
* di visualizzare il catalogo dei titoli di viaggio acquistabili 
* di selezionare la quantità e il tipo di titolo di viaggio dal catalogo
* di selezionare il tipo di pagamento desiderato e erogare l'eventuale resto
* di visualizzare i dati relativi al titolo di viaggio acquistato
* il salvataggio delle informazioni relative alle singole _Sale_
* la convalida dei titoli di viaggio, mostrandone l'orario di scadenza
* al _TicketInspector_ di verificare la convalida e la validità di un titolo di viaggio


***

## 2. **Requisiti non funzionali**
> 2.1 Requisiti del prodotto

* L' _ElectronicTicketingSystem_ deve garantire la stampa delle informazioni relative ai titoli di viaggio acquistati entro 20 secondi dalla ricezione del pagamento
* L' _ElectronicTicketingSystem_ deve garantire la stampa delle informazioni relative alla convalida di un titolo di viaggio (orario di scadenza) entro 20 secondi dall'immisione dell'identificativo del titolo di viaggio da convalidare
* L' _ElectronicTicketingSystem_ deve garantire che le informazioni relative ai titoli di viaggio acquistati e a quelli convalidati siano memorizzate 
* L' _ElectronicTicketingSystem_ deve garantire che il pagamento sia stato effettuato correttamente prima di stampare le informazioni relative ai titoli di viaggio e memorizzarle
* L' _ElectronicTicketingSystem_ deve garantire che l'identificativo del titolo di viaggio immesso dal viaggiatore sia valido prima di effettuarne la convalida e stampare le informazioni relative
* Le modalità di utilizzo della _Ticket Machine_ e del _City Bus Online Shop_ devono risultare immediatamente comprensibili a viaggiatori e controllori

> 2.2 Requisiti organizzativi

* Sviluppo di un DataBase per garantire la persistenza dei dati relativi ai titoli di viaggio acquistati e convalidati: il DataBase memorizza, per ogni titolo di viaggio, il suo ID e le informazioni relative al tipo; il DataBase memorizza in un'apposita sezione relativa ai titoli di viaggio convalidati, l'ID e l'orario di scadenza. Il DataBase memorizzerà inoltre l'identificativo e la password dei controllori per poterne verificare la validità in fase di login. 
* Le interazioni con il DataBase vanno rese tramite query in linguaggio SQL; il DBMS da utilizzare è MySQL.
* Sviluppo di un sistema distribuito sottoforma di web application che consenta il controllo di emettitrici multiple, garantendo al viaggiatore di poter acquistare e convalidare titoli di viaggio dallo shop online. 
* L'interazione tra client e server deve sfruttare il protocollo HTTP.
* I linguaggi utilizzati in fase di sviluppo sono Java e HTML (integrato con script JavaScript e annotazioni di stile CSS).





***

## 3. **Requisiti di dominio**

* L' _ElectronicTicketingSystem_ permette la vendita di diversi titoli di viaggio:


_Corsa Singola_ : consente un singolo utilizzo; il biglietto è valido fino a un'ora dopo la sua convalida.

_Carnet_ : consente x utilizzi; il singolo biglietto del carnet è valido fino a un'ora dopo la sua convalida.

_Abbonamento_ : consente illimitati utilizzi dalla prima convalida fino al tempo prestabilito dalla sua durata; ha durata minima di 30 giorni.
