# Emettitrice di biglietti per il trasporto urbano

Questo progetto emula il funzionamento del software di una biglietteria elettronica per il trasporto urbano. Il sistema permette di acquistare titoli di viaggio di diverso tipo da un catalogo predefinito e di effettuarne la convalida. Ogni titolo di viaggio è caratterizzato da un codice univoco e dal suo tipo con il relativo prezzo, durata di validità e accessi consentiti; se il titolo di viaggio viene convalidato sono memorizzate le informazioni relative alla convalida (orario di scadenza).
Il sistema supporta due metodi di pagamento: in contanti, simulando l'erogazione del resto in monete e banconote, e con carta di credito, simulando che la transazione vada a buon fine ogni volta che i dati della carta stessa sono plausibili.

Il progetto implementa anche un'interfaccia per il controllore, con la quale può verificare l'avvenuta convalida e la validità del titolo di viaggio in esame effettuando una ricerca tramite ID, indipendentemente dal funzionamento dell'emettitrice stessa. Solo un controllore, identificato da una procedura di login in cui sono richiesti identificativo e password, può accedere all'interfaccia dedicata al controllo.

Il sistema prevede sia un'interfaccia testuale per l'interazione con viaggiatore e controllore tramite console sia un'applicazione web distribuita per l'acquisto e la convalida di titoli di viaggio.
