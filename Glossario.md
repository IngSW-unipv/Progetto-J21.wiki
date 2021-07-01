**Electronic Ticketing System:** E' il sistema generale che stiamo sviluppando; si compone di una parte fisica simulata e di una parte virtuale sotto forma di applicazione web.

**Ticket Machine:** E' l'interfaccia fisica simulata, che permette al viaggiatore di acquistare biglietti cartacei e di pagare secondo i metodi di pagamento previsti e al controllore di controllare la validità dei biglietti.

**Web Application:** E' l'interfaccia virtuale, permette al viaggiatore di acquistare i biglietti tramite pagamento simulato con carta di credito; prevede anche un'area riservata accessibile al controllore tramite login per il controllo di validità dei titoli di viaggio.

**Traveler:** E' il cliente che vuole acquistare il titolo di viaggio e/o convalidare il proprio biglietto.

**Ticket Inspector:** E' il membro del personale che verifica la convalida dei titoli di viaggio.

**Sale:** E' la singola procedura di vendita elaborata dalla biglietteria, composta da più Sale Line Item.

**Sale Line Item:** E' la singola componente di una procedura di vendita, caratterizzata da un tipo, un ID univoco e altre informazioni specifiche del titolo di viaggio di cui fa riferimento.

**Sold Register:** E' il registro del sistema che contiene un elenco di tutti i titoli di viaggio venduti sia tramite la Ticket Machine sia tramite la Web Application.

**Payment:** E' una procedura di pagamento. Il sistema prevede la simulazione di due metodi di pagamento:
* **_Cash Payment:_** pagamento in contanti, che prevede la simulazione dell'erogazione del resto in vari tagli di banconote e monete
* **_Credit Card Payment:_** pagamento con carta di credito, che va a buon fine ogni volta che i dati inseriti risultano potenzialmente validi

**Ticket Catalog:** E' il catalogo degli articoli venduti dal sistema, ovvero un elenco dei titoli di viaggio che è possibile acquistare.

**Travel Document:** E' un titolo di viaggio, ovvero l'articolo che il viaggiatore vuole acquistare. La versione attuale del sistema prevede tre diversi tipi di titoli di viaggio:
* **_Single Ride Ticket:_** biglietto corsa singola
* **_Carnet:_** carnet di biglietti
* **_Bus Pass:_** abbonamento mensile

**Validation:** Un titolo di viaggio di cui è stata effettuata la convalida; oltre all'ID del titolo di viaggio a cui si riferisce, riporta il suo orario di scadenza (**_Expiration Time_**).

**Validation Register:** E' il registro del sistema che contiene un elenco di tutti i titoli di viaggio convalidati, che viene consultato dal controllore per verificare la validità dei titoli di viaggio in esame.





