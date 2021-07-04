# Modello di dominio per l'_**ElectronicTicketingSystem**_

![](https://github.com/IngSW-unipv/Progetto-J21/blob/main/images/ModelloDominio_2.png)

Astrazione iniziale degli elementi reali del dominio. 

Il diagramma sottolinea le operazioni più importanti richieste al sistema sia dal lato del _Traveler_, ovvero la possibilità di acquistare e convalidare _Travel Documents_, sia dal lato del _Ticket Inspector_, che deve poter effettuare un controllo di validità dei titoli di viaggio. Gran parte degli elementi evidenziati nel diagramma di stato UML sono risultati necessari anche nell'implementazione software del sistema, alcuni come classi (come _Sale_ o _Travel Document_), altri solo come attributi (come _Ticket Description_); al contrario, alcuni elementi strettamente legati al software (come le classi realizzate per la persistenza delle informazioni o per la loro visualizzazione) non sono stati rappresentati in questa fase ma sono risultati necessari in fase di progetto. 