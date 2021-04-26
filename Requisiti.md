# Analisi dei requisiti

## 1. **Requisiti funzionali**

Il _Traveler_ deve poter:

* acquistare un titolo di viaggio
* scegliere il tipo biglietto desiderato 
* effettuare acquisti multipli
* pagare il totale dovuto
* covalidare i biglietti acquistati

L' _ElectronicTicketingSystem_ deve consentire:
* l'acquisto multiplo di titoli di viaggio
* di selezionare la quantità e il tipo di biglietto dal catalogo
* di selezionare il tipo di pagamento desiderato e erogare l'eventuale resto
* di visualizzare i dati relativi al biglietto acquistato
* il salvataggio delle informazioni relative alle singole _Sale_
* la convalida dei titoli di viaggio
* al _TicketInspector_ di verificare la convalida e la validità di un titolo di viaggio


***

## 2. **Requisiti non funzionali**
> 2.1 Requisiti del prodotto

* L' _ElectronicTicketingSystem_ deve garantire la stampa delle informazioni relative ai titoli di viaggio acquistati entro 1 minuto dalla ricezione del pagamento
* L' _ElectronicTicketingSystem_ deve garantire che le informazioni relative alla procedura di acquisto siano memorizzate 
* L' _ElectronicTicketingSystem_ deve garantire che il pagamento sia stato effettuato correttamente prima di stampare le informazioni relative ai titioli di viaggio

> 2.2 Requisiti organizzativi

* Sviluppo di un DataBase per garantire la persistenza dei dati relativi ai titoli di viaggio acquistati: il DataBase memorizza, per ogni titolo di viaggio, il timestamp della procedura di acquisto, la quantità, il tipo di biglietto e il relativo ID e la sua eventuale convalida
* Sviluppo di un sistema distribuito che consenta il controllo di emettitrici multiple



***

## 3. **Requisiti di dominio**

* L' _ElectronicTicketingSystem_ permette la vendita di diversi titoli di viaggio:


_Corsa Singola_ : consente un singolo utilizzo; il biglietto è valido fino a un'ora dopo la sua convalida.

_Carnet_ : consente x utilizzi; il singolo biglietto del carnet è valido fino a un'ora dopo la sua convalida.

_Abbonamento_ : consente illimitati utilizzi dalla prima convalida fino al tempo prestabilito dalla sua durata; ha durata minima di 30 giorni.




