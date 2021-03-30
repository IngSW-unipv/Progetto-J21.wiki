**UC1: ELABORA ACQUISTO**

Portata: emettitrice di biglietti

Livello: obiettivo utente

Attore primario: cliente

Parti interessate e interessi:

* cliente: vuole acquistare uno o più biglietti. Vuole un rendiconto dei sui acquisti. Vuole una visualizzazione degli articoli acquistabili e dei loro prezzi.
* compagnia di viaggio: vuole registrare le transazioni effettuate
precondizioni: nel caso dell'applicazione il cliente deve essere autenticato.
garanzia di successo: il viaggiatore riceve il proprio acquisto, le informazioni relative alla transazione vengono registrate.

Scenario principale di successo: 

 1-Il cliente si interfaccia al sistema

 2-Il cliente seleziona la linea che vuole utilizzare

 3-Il cliente seleziona il tipo di biglietto desiderato e il numero

 4-Il sistema mostra il totale da pagare

 5-Il cliente paga e il sistema gestisce il pagamento

 6-Il sistema eroga il biglietto e registra la vendita

Estensioni:

5. a. Il cliente seleziona il pagamento in contanti, se necessario il sistema eroga il 
      resto
   b. Il cliente seleziona il pagamento con carta di credito, inserisce le 
      informazioni. 
      Il sistema verifica e autorizza il pagamento, in caso contrario lo rifiuta
6. a. Il sistema fisico verifica la presenza di carta e inchiostro per la stampa. Se va 
      tutto a buon fine stampa il biglietto fisico.
   b. L'applicazione genera un biglietto digitale e lo salva nell'area personale del 
      cliente.

Requisiti speciali: 

*touch screen

*possibilità di visualizzare il testo in 2 lingue

*...

Elenco delle varianti tecnologiche e dei dati:

5. b. Le informazioni sulla carta di credito sono inserite tramite touch screen
6. b. Il biglietto digitale è in formato PDF 


**UC2: CONVALIDA BIGLIETTO**: Un _cliente_ accede al sistema per convalidare un biglietto precedentemente acquistato. Il sistema mostra la durata di validità del biglietto e le informazioni sulla convalida. Il _cliente_ può convalidare una sola volta il biglietto e usarlo entro i limiti di validità.

**UC3: CONTROLLO BIGLIETTO**: Il _controllore_ richiede il biglietto al _cliente_. _Il controllore_ accede al sistema, inserisce i dati del biglietto e ne verifica la validità. Il sistema memorizza l'avvenuto controllo salvando i dati del biglietto e l'ID del controllore.