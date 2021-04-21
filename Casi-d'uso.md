**UC1: ELABORA ACQUISTO**

**Portata**: Emettitrice di biglietti (_Electronic Ticketing System_)

**Livello**: Obiettivo utente

**Attore primario**: Viaggiatore (_Traveler_)

**Parti interessate e Interessi**:

* _Traveler_: vuole acquistare uno o più biglietti. Vuole un rendiconto dei suoi acquisti. Vuole poter visualizzare gli articoli acquistabili e i loro prezzi.

* _Transport Company_: società di trasporto, che vuole registrare le transazioni effettuate.

**Precondizioni**: nel caso di acquisto tramite applicazione, il _Traveler_ deve essere autenticato.

**Garanzia di successo**: il _Traveler_ riceve il proprio acquisto, le informazioni relative alla transazione vengono registrate.

**Scenario principale di successo**: 

 1. Il _Traveler_ si interfaccia alla _Electronic Ticketing System_

 2- Il viaggiatore seleziona la linea che vuole utilizzare

 3- Il viaggiatore seleziona il tipo di biglietto desiderato e il numero

 4- La biglietteria virtuale mostra il totale da pagare

 5- Il viaggiatore paga e la biglietteria virtuale gestisce il pagamento

 6- La biglietteria virtuale eroga il biglietto e registra la vendita

Estensioni:

5. a. Il viaggiatore seleziona il pagamento in contanti, se necessario l'emettitrice 
      eroga il resto.

   b. Il viaggiatore seleziona il pagamento con carta di credito, inserisce le 
      informazioni. 
      La biglietteria virtuale autorizza il pagamento, in caso contrario lo rifiuta

6. a. L'emettitrice verifica la presenza di carta e inchiostro per la stampa. Se va 
      tutto a buon fine stampa il biglietto fisico, i caso contrario segnala l'errore.

   b. L'applicazione genera un biglietto digitale e lo salva nell'area personale del 
      viaggiatore.

Requisiti speciali: 

*touch screen

*possibilità di visualizzare il testo in 2 lingue

*...

Elenco delle varianti tecnologiche e dei dati:

5. b. Le informazioni sulla carta di credito sono inserite tramite touch screen
6. b. Il biglietto digitale è in formato PDF 

Frequenza di ripetizione:

Per ogni procedura di acquisto



**UC2: CONVALIDA BIGLIETTO**: Un _viaggiatore_ accede alla biglietteria virtuale per convalidare un biglietto precedentemente acquistato. La biglietteria virtuale mostra la durata di validità del biglietto e le informazioni sulla convalida. Il _viaggiatore_ può convalidare una sola volta il biglietto e usarlo entro i limiti di validità.


**UC3: CONTROLLO BIGLIETTO**: Il _controllore_ richiede il biglietto al _viaggiatore_. _Il controllore_ accede al sistema di controllo, inserisce i dati del biglietto e ne verifica la validità. Il sistema di controllo memorizza l'avvenuta verifica salvando i dati del biglietto e l'ID del controllore tramite database.