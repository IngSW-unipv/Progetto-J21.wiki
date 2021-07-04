**UC1: ELABORA ACQUISTO**

**Portata**: Emettitrice di biglietti (_Electronic Ticketing System_)

**Livello**: Obiettivo utente

**Attore primario**: Viaggiatore (_Traveler_)

**Parti interessate e Interessi**:

* _Traveler_: vuole acquistare uno o più titoli di viaggio (_Travel Document_). Vuole un rendiconto dei suoi acquisti. Vuole poter visualizzare gli articoli acquistabili e i loro prezzi.

* _Transport Company_: società di trasporto, che vuole registrare le transazioni effettuate.

**Precondizioni**: il _Traveler_ deve selezionare la modalità di utilizzo "Traveler" da interfaccia testuale; in caso di acquisto tramite online shop, il _Traveler_ deve disporre di un'opportuna connessione.

**Garanzia di successo**: il _Traveler_ visualizza l'ID dei titoli di viaggio acquistati, le informazioni relative all'acquisto vengono registrate.

**Scenario principale di successo**: 

 1. Il _Traveler_ si interfaccia all' _Electronic Ticketing System_, selezionando la modalità "Traveler"

 2. Il _Traveler_ seleziona l'opzione "Purchase" per poter procedere all'acquisto

 3. Il _Traveler_ visualizza a schermo i _Travel Documents_ acquistabili

 4. Il _Traveler_ seleziona il tipo di _Travel Document_ desiderato e la quantità

Il _Traveler_ ripete il passo 4 finchè ha selezionato tutti gli articoli che desidera acquistare

 5. Il _Traveler_ indica al sistema di voler procedere al pagamento

 6. L' _Electronic Ticketing System_ mostra il totale da pagare

 7. Il _Traveler_ seleziona la modalità di pagamento desiderata

 8. Il _Traveler_ paga e l' _Electronic Ticketing System_ gestisce il pagamento

 9. L'_Electronic Ticketing System_ stampa gli ID dei _Travel Documents_ acquistati e registra la vendita (_Sale_)

**Estensioni**:

3. a. Il _Traveler_ sta acquistando tramite interfaccia testuale: il catalogo di sistema è stampato a video.

   b. Il _Traveler_ sta acquistando tramite shop online: la schermata permette di selezionare tramite menu a tendina il tipo e la quantità.

4. a. Il _Traveler_ seleziona un tipo di _Travel Document_ non previsto dal sistema o ne richiede una quantità non valida (o entrambe). L'_Electronic Ticketing System_ segnala l'errore e ripropone la visualizzazione dei _Travel Document_ acquistabili.

5. a. Il _Traveler_ sta acquistando tramite interfaccia testuale: seleziona l'opzione "Payment".

   b. Il _Traveler_ sta acquistando tramite shop online: la schermata del carrello presenta una sezione dedicata al pagamento in cui immettere i dati della carta di credito.

6. a. Il totale da pagare risulta uguale a 0.0. L'_Electronic Ticketing System_ segnala l'errore e ripropone la schermata di scelta delle operazioni effettuabili.

7. a. Se il _Traveler_ sta acquistando tramite online shop, l'unica modalità di pagamento accettata è la carta di credito.

8. a. Il _Traveler_ seleziona il pagamento in contanti. Il _Traveler_ immette il denaro e l' _Electronic Ticketing System_ eroga l'eventuale resto.
Se il denaro immesso dal _Traveler_ non è sufficiente, l'_Electronic Ticketing System_ segnala l'errore e ripropone la schermata di scelta delle operazioni effettuabili, annullando la vendita.

   b. Il _Traveler_ seleziona il pagamento con carta di credito e inserisce le informazioni necessarie. L' _Electronic Ticketing System_ autorizza il pagamento, se le informazioni non sono corrette lo rifiuta: segnala l'errore e ripropone la schermata di scelta delle operazioni effettuabili, annullando la vendita. 
Se il _Traveler_ sta acquistando da online shop, viene visualizzata una schermata opportuna a seconda che il pagamento sia accettato o rifiutato; se il pagamento non va a buon fine, il _Traveler_ può ritentare rinserendo i dati della carta di credito.


**Requisiti speciali**: 

* Interfaccia utente web che si adatta alle dimensioni dello schermo

* Risposta relativa alla procedura di pagamento entro 30 secondi per entrambe le modalità

* Visualizzazione dei testi in lingua inglese 

* ...

**Frequenza di ripetizione**: Per ogni procedura di acquisto.


***


**UC2: CONVALIDA BIGLIETTO**: Un _Traveler_ accede all' _Electronic Ticketing System_ per convalidare un _Travel Document_ precedentemente acquistato, immettendone l'ID. L' _Electronic Ticketing System_ mostra l'ID del _Travel Document_ appena convalidato e il suo orario di scadenza. Il _Traveler_ può convalidare una sola volta il biglietto e usarlo entro i limiti di validità. 
Se l'ID inserito dal _Traveler_ non corrisponde a nessun _Travel Document_ acquistato o se corrisponde a un _Travel Document_ che ha esaurito gli accessi a disposizione (_Carnet_ finito, _Bus Pass scaduto o _Single Ride Ticket_ già convalidato) il sistema segnala l'errore e ripropone la schermata di scelta delle operazioni disponibili (o una pagina di errore che consente di acquistare un nuovo _Travel Document_ o riprovare inserendo un ID valido nel caso di shop online).


***

**UC3: CONTROLLO BIGLIETTO**: Il _Ticket Inspector_ richiede il biglietto al _Traveler_. Il _Ticket Inspector_ accede all'_Electronic Ticketing System_ nella modalità _Ticket Inspector_ inserendo identificativo e password. Se il login va a buon fine, il _Ticket Inspector_ immette l'ID del _Travel Document_ di cui verificare la convalida e visualizza il messaggio che indica se il _Travel Document_ è valido o meno. 