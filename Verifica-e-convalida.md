All'interno del progetto abbiamo inserito un package apposito per effettuare i test (electronicticketingsystem.model.TestJunit). I test vengono effettuati tramite JUnit 4.

La classe sottoposta a test è la classe Sale; avremo quindi una classe SaleTest con all'interno diversi metodi di testing.

* **getTotalTest()**: Questo metodo vuole testare il corretto calcolo del totale da pagare; Per farlo aggiunge un singolo biglietto alla lista  
                      SaleLineItem, tramite assertTrue andrà a verificare che il metodo getTotal restituisca un valore uguale al prezzo del biglietto, 
                      dichiarato nel catalogo.

* **ticketTypeNotExistingTest()**: Vogliamo verificare che, in caso di inserimento incorretto del tipo del biglietto, il metodo lanci l'apposita 
                                   eccezione creata; per questo motivo viene inserito un tipo inesistente e dichiariamo all'inizio del test che ci 
                                   aspettiamo TicketTypeNotExistingException. 

* **quantityTest()**: Tramite questo metodo controlliamo se la verifica sulla quantità venga effettuata correttamente. Il sistema dovrebbe accettare 
                      quantità maggiori di 0; nel caso vengano inseriti valori non corretti viene lanciata una InvalidQuantityException. Nel 
                      metodo di test forziamo quindi l'inserimento con una quantità al di fuori del range prestabilito.

* **setCompletedTest()**: Questo metodo segue l'intera procedura di acquisto e pagamento; lo scopo del test è verificare che, inserendo input corretti, 
                          la vendita vada a buon fine e non vengano lanciate eccezioni.

* **paymentNotCompletedTest()**: Il metodo verifica che, nel caso in cui venga inserito un ammontare di soldi minori del totale da pagare, il sistema 
                                 lanci un'apposita eccezione,PaymentNotCompletedException, e non mandi a buon fine il pagamento e la conseguente stampa 
                                 dei biglietti.
* **creditCardPaymentTest()**: Il metodo verifica più nel dettaglio il corretto funzionamento del pagamento elettronico. Nel momento in cui vengono 
                               inseriti i dati di una carta il sistema controlla che il numero sia di 16 cifre, la carta non sia scaduta e il CVV sia di 
                               3 cifre; in caso contrario lancia la PaymentNotCompletedException.



Durante la creazione del progetto sono state ideate anche delle eccezioni apposite per verificare il corretto funzionamento del progetto. Le eccezioni sono tutte raggruppate in un apposito package, electronicticketingsystem.model.util.exceptions, e estendono tutte la classe Exception di Java; ogni eccezione è stata creata con uno  specifico messaggio , in modo da poter facilmente verificare dove sia presente un errore.

1. _InvalidAmountException_: viene lanciata nel momento in cui, all'atto del pagamento, il totale da pagare risulti un valore minore o uguale a 0.0; evita 
                             che, in caso di errore, il pagamento vada a buon fine e i biglietti vengano ugualmente venduti.

2. _InvalidQuantityException_: Al momento dell'acquisto viene verificato che la quantità inserita di biglietti rientri nel range prestabilito, ovvero che sia un valore maggiore o uguale a 0.

3. _NotEnoughAccessesException_: Al momento della convalida è necessario verificare che il biglietto sia ancora valido. Ogni tipo di biglietto ha un 
                                numero di utilizzi massimo, di conseguenza non può essere validato più di quel numero.

4. _PaymentNotCompletedException_: Questa eccezione viene lanciata nel caso in cui un pagamento non vada a buon fine: nel caso di pagamento in contanti, viene lanciata se il denaro inserito dall'utente non è sufficiente; nel caso di pagamento con carta di credito, è sollevata se il numero di carta non è lungo 16 cifre, se il CVV non è lungo 3 cifre o se la carta risulta scaduta.

5. _TicketNotFoundException_: Al momento della convalida è necessario verificare che l'ID inserito appartenga ad un biglietto venduto. In caso contrario 
                              viene lanciata questa eccezione.

6. _TicketTypeNotExistingException_: Avendo un catalogo di biglietti a disposizione è necessario verificare che il tipo di biglietto da acquistare 
                                     rientri nella scelta. Nel nostro sistema vengono accettati 3 tipi di biglietti, l'eccezione verifica che il tipo sia 
                                     compreso tra 1 e 3, altrimenti stampa un messaggio di errore. 
