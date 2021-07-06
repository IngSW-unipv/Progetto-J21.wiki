# **Fase di progettazione architetturale**
## Stile architetturale
Il progetto è stato realizzato seguendo lo schema architetturale **MVC** _(Model-View-Controller)_ per separare il più possibile l'elaborazione dei dati dalle loro modalità di visualizzazione, in quanto il sistema prevede un'interfaccia testuale per l'interazione da console e un'interfaccia web based per l'acquisto e la convalida dei titoli di viaggio dallo shop online. Questo tipo di architettura permetterebbe di sostituire l'attuale interfaccia testuale con una grafica modificando solo il contenuto del package _View_ (e richiamando nelle classi per la gestione della GUI i metodi definiti nel _Controller_); inoltre, il sistema prevede un'ulteriore separazione tra interfaccia dedicata al viaggiatore e interfaccia dedicata al controllore tramite l'utilizzo di due classi _Controller_ differenti.

Per la parte web del sistema, ovvero il _City Bus Online Shop_, l'architettura è di tipo client-server con tecnologia di comunicazione basata sul protocollo HTTP e sull'uso delle Servlet Java (attraverso la libreria _Jetty_).

## Moduli del sistema
Il sistema presenta due package principali: un package _src/main/java_ che contiene tutta la logica di funzionamento del sistema stesso e un package _src/main/resources_ che contiene tutti i template HTML usati per l'interfaccia web.

Il package _java_ è a sua volta suddiviso in tre sotto package per evidenziare il tipo di architettura scelta:
### Model
Contiene gli elementi della logica applicativa del sistema. A sua volta è diviso in:
* **Database**: contiene la classe che realizza l'interazione con il database tramite jdbc e opportune query in linguaggio SQL
* **testerMain**: contiene le classi contenenti il metodo main per eseguire l'applicazione, una per l'esecuzione dell'interfaccia testuale e una per l'esecuzione dell'interfaccia web
* **TestJunit**: contiene la classe di test realizzata con il supporto della libreria JUnit 4
* **Util**: contiene una serie di sotto package che includono le classi alla base della descrizione logica del dominio in cui il sistema opera:
   * **Exceptions**: tutte le eccezioni utilizzate per il test del funzionamento del sistema e per la gestione di situazioni di errore
   * **Payment**: classi per l'implementazione dei vari metodi di pagamento dei titoli di viaggio
   * **Sale**: classi usate per la definizione di una procedura di vendita e per la persistenza dei relativi dati una volta conclusa (all'atto della ricezione del pagamento)
   * **Ticket**: classi che descrivono i titoli di viaggio offerti dal sistema (compreso il catalogo in cui sono raccolti)
   * **Validation**: classi per l'implementazione delle procedure di convalida (e successivo controllo) di un titolo di viaggio

### View
Contiene gli elementi relativi all'interfaccia utente del sistema.
* **Server**: le classi relative all'interfaccia web e alla sua gestione
* **UI**: le classi relative all'interfaccia utente testuale, una dedicata al viaggiatore e una dedicata al controllore

### Controller
Contiene gli elementi che fanno da interfaccia tra il _Model_ e la _View_ del sistema; essendoci due separate interfacce testuali dedicate alle due categorie di utilizzatori del sistema, sono previsti due diversi controller (**Ticket Inspector** e **Ticket Machine**) che gestiscono separatamente le due UI richiamando gli opportuni elementi della logica applicativa contenuti nel package _Model_.

Inoltre, questo package contiene una **PersistenceFacade** per permettere agli elementi della logica applicativa di interagire con il database senza doverne conoscere i dettagli implementativi; questa classe di tipo Facade è anche un Singleton, per garantire un unico punto di accesso ai metodi che riguardano la tecnologia di persistenza.

## Punti di variazione ed evoluzione
Il sistema potrebbe supportare in una versione successiva un'interfaccia utente grafica, la cui implementazione risulterebbe facilitata dalla separazione tra elaborazione e visualizzazione dei dati offerta dall'architettura scelta.

Analogamente, aggiungere una diversa modalità di pagamento o un nuovo tipo di titolo di viaggio richiederebbe di modificare il contenuto dell'opportuno sotto package del _Model_ e i metodi del _Controller_ che gestiscono l'interazione, con modifiche minime al contenuto del package _View_.