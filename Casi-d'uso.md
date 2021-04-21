**UC1: ELABORA ACQUISTO**

**Portata**: Emettitrice di biglietti (_Electronic Ticketing System_)

**Livello**: Obiettivo utente

**Attore primario**: Viaggiatore (_Traveler_)

**Parti interessate e Interessi**:

* _Traveler_: vuole acquistare uno o più biglietti (_Ticket_). Vuole un rendiconto dei suoi acquisti. Vuole poter visualizzare gli articoli acquistabili e i loro prezzi.

* _Transport Company_: società di trasporto, che vuole registrare le transazioni effettuate.

**Precondizioni**: nel caso di acquisto tramite applicazione, il _Traveler_ deve essere autenticato.

**Garanzia di successo**: il _Traveler_ riceve il proprio acquisto, le informazioni relative alla transazione vengono registrate.

**Scenario principale di successo**: 

 1. Il _Traveler_ si interfaccia all' _Electronic Ticketing System_

 2. Il _Traveler_ seleziona il tipo di _Ticket_ desiderato e la quantità

 3. L' _Electronic Ticketing System_ mostra il totale da pagare

 4. Il _Traveler_ paga e l' _Electronic Ticketing System_ gestisce il pagamento

 5. L'_Electronic Ticketing System_ eroga il _Ticket_ e registra la vendita (_Sale_)

**Estensioni**:

4. a. Il _Traveler_ seleziona il pagamento in contanti, se necessario l' _Electronic Ticketing System_ 
      eroga il resto.

   b. Il _Traveler_ seleziona il pagamento con carta di credito e inserisce le informazioni necessarie. 
      L' _Electronic Ticketing System_ autorizza il pagamento, se le informazioni non sono corrette lo rifiuta.

5. a. L'_Electronic Ticketing System_ verifica la presenza di carta e inchiostro per la stampa. Se vi sono le condizioni 
      per effettuare la stampa, viene stampato il _Ticket_ e l'operazione va a buon fine; in caso contrario, viene
      segnalato l'errore.

   b. L'_App_ genera un biglietto digitale e lo salva nell'area personale del _Traveler_.

**Requisiti speciali**: 

* touch screen

* possibilità di visualizzare il testo in due lingue (italiano e inglese)

* ...

**Elenco delle varianti tecnologiche e dei dati**:

4. b. Le informazioni sulla carta di credito sono inserite tramite touch screen.
5. b. Il biglietto digitale è in formato PDF.

**Frequenza di ripetizione**: Per ogni procedura di acquisto.


***


**UC2: CONVALIDA BIGLIETTO**: Un _Traveler_ accede all' _Electronic Ticketing System_ per convalidare un _Ticket_ precedentemente acquistato. L' _Electronic Ticketing System_ mostra la durata di validità del _Ticket_ e le informazioni sulla convalida. Il _Traveler_ può convalidare una sola volta il biglietto e usarlo entro i limiti di validità.


***

**UC3: CONTROLLO BIGLIETTO**: Il _Ticket Inspector_ richiede il biglietto al _Traveler_. _Ticket Inspector_ accede al sistema di controllo, inserisce i dati del _Ticket_ e ne verifica la validità. Il sistema di controllo memorizza l'avvenuta verifica salvando i dati del _Ticket_ e l'ID del _Ticket Inspector_ tramite database.