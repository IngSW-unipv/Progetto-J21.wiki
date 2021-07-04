All'interno del progetto abbiamo inserito un package apposito per effettuare i test(electronicticketingsystem.model.TestJunit;). I test vengono effettuati tramite JUnit 5.

La classe sottoposta a test è la classe Sale; avremo quindi una classe SaleTest con all'interno diversi metodi di testing.

* **getTotalTest()**: Questo metodo vuole testare il corretto calcolo del totale da pagare; Per farlo aggiunge un singolo biglietto alla lista  
                      SaleLineItem, tramite assertTrue andrà a verificare che il metodo getTotal restituisca un valore uguale al prezzo del biglietto, 
                      dichiarato nel catalogo.

* **ticketTypeNotExistingTest()**: Vogliamo verificare che, in caso di inserimento incorretto del tipo del biglietto, il metodo lanci l'apposita 
                                   eccezione creata; per questo motivo viene inserito un tipo inesistente e dichiariamo all'inizio del test che ci 
                                   aspettiamo TicketTypeNotExistingException. 

* **quantityTest()**: Tramite questo metodo controlliamo se la verifica sulla quantità venga effettuata correttamente. Il sistema dovrebbe accettare 
                      valori compresi in nel range [0,10]; nel caso vengano inseriti valori non corretti viene lanciata una InvalidQuantityException. Nel 
                      metodo di test forziamo quindi l'inserimento con una quantità al di fuori del range prestabilito.

* **setCompletedTest()**: Questo metodo segue l'intera procedura di acquisto e pagamento; lo scopo del test è verificare che, inserendo input corretti, 
                          la vendita vada a buon fine e non vengano lanciate eccezioni.

* **paymentNotCompletedTest()**: Il metodo verifica che, nel caso in cui venga inserito un ammontare di soldi minori del totale da pagare, il sistema 
                                 lanci un'apposita eccezione,PaymentNotCompletedException, e non mandi a buon fine il pagamento e la conseguente stampa 
                                 dei biglietti.



Durante la creazione del progetto sono state ideate anche delle eccezioni apposite per verificare il corretto funzionamento del progetto.L'eccezioni sono tutte raggruppate in un apposito package,electronicticketingsystem.model.util.exceptions, e estendo tutte la classe Exception di Java; ogni eccezione è stata creata con un  specifico messaggio , in modo da poter facilmente verificare dove sia presente un errore.

1. _InvalidAmountException_: viene lanciata nel momento in cui, all'atto del pagamento, vengano inseriti meno soldi rispetto al totale da pagare; evita 
                             che, in caso di errore, il pagamento vada a buon fine e i biglietti vengano ugualmente venduti.

2. _InvalidQuantityException_: Al momento dell'acquisto viene verificato che la quantità inserita di biglietti rientri nel range prestabilito; nel nostro 
                               caso impostato tra 0 e 10.

3. _NotEnoughAccessesException_: Al momento della convalida è necessario verificare che il biglietto sia ancora valido. Ogni tipo di biglietto ha un 
                                numero di utilizzi massimo, di conseguenza non può essere validato più di quel numero.

4. _PaymentNotCompletedException_: Questa eccezione viene lanciata nel caso in cui un pagamento non vada a buon fine; Principalmente viene lanciata se, 
                                   al momento di pagamento elettronico, la carta inserita non è valida.

5. _TicketNotFoundException_: Al momento della convalida è necessario verificare che l'ID inserito appartenga ad un biglietto venduto. In caso contrario 
                              viene lanciata questa eccezione.

6. _TicketTypeNotExistingException_: Avendo un catalogo di biglietti a disposizione è necessario verificare che il tipo di biglietto da acquistare 
                                     rientri nella scelta. Nel nostro sistema vengono accettati 3 tipi di biglietti, l'eccezione verifica che il tipo sia 
                                     compreso tra 0 e 2, altrimenti stampa un messaggio di errore. 
