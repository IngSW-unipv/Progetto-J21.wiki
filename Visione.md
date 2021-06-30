# Emettitrice di biglietti per il trasporto urbano

Questo progetto emula il funzionamento del software di una biglietteria elettronica per il trasporto urbano. Il sistema permette di acquistare biglietti di diverso tipo da un catalogo predefinito e di effettuarne la convalida. Ogni biglietto è caratterizzato da un codice univoco e dal suo tipo con il relativo prezzo e durata di validità; se il biglietto viene convalidato sono memorizzate le informazioni relative alla convalida.
Il sistema supporta due metodi di pagamento: in contanti, simulando l'erogazione del resto in monete e banconote, e con carta di credito.

Il progetto implementa anche un'interfaccia per il controllore, con la quale può verificare l'avvenuta convalida e la validità del biglietto in esame, indipendentemente dal funzionamento dell'emettitrice stessa.

Il sistema prevede sia un'interfaccia testuale per l'interazione con cliente e controllore tramite console sia un'applicazione web distribuita per gli stessi scopi.
