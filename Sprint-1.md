## Goal:
L'obbiettivo è quello di completare in ordine di importanza circa il 30% del product backlog. <br/>
Queste feature costituiscono lo scheletro delle funzioni principali della web app e il risultato sarebbe un prodotto già shippabile.<br/>
## Sprint Planning:
- Abbiamo deciso che ci concentremo sulle prime sette task in ordine di importanza  del product backlog, che costituiscono uno scheletro delle principali funzionalità del sito.
- C'è stato un consenso completo sul product backlog proposto e sulla stack di tecnologie che verranno utilizzate.
- Tra le principali problematiche che abbiamo rilevato c'è l'utilizzo di nuove tecnologie con cui dovremmo prendere familiarità. Inoltre abbiamo timore di non rimanere fedeli alla strategia di commit e branching per il primo sprint a causa di un basso livello di teamwork e poca familiarità con gli strumenti.
- Il tempo stimato per ogni task è segnato nel  [[ Product Backlog | EverCode ]].
- Le capacità del Team sono di diversi livelli, Davide ha già esperienza mentre Mattia e Edoardo non hanno mai usato Node. Nemmeno Andrea ha mai utilizzato node ma aveva conoscenze di base di React per il frontend.

![image](https://user-images.githubusercontent.com/65454084/169908326-06af98e2-9566-4c14-8190-6a6fe2c1e1eb.png)
<br/>
## Test Cases:
<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

Number | Description | Test case data | preconditions | Dependencies | Expected result | Actual result | Notes
-- | -- | -- | -- | -- | -- | -- | --
1.0 | log in con utente non registrato | vai a <URL_LOGIN> e inserisci come utente <mail> e successivamente <password> |   |   | viene mostrato un messaggio di “Wrong password or email” |   |  
1.1 | log in senza password | vai a <URL_LOGIN> e inserisci come utente <mail> non inserire la password |   |   | viene mostrato un messaggio di “Wrong password or email” |   |  
1.2 | log in con password errata | vai a <URL_LOGIN> e inserisci come utente <mail> e successivamente <WRONG_passwd> |   |   | viene mostrato un messaggio di “Wrong password or email” |   |  
1.3 | log in con utente registrato | vai a <URL_LOGIN> e inserisci come utente <mail> e successivamente <password> |   |   | si viene reindirizzati alla homepage |   |  
2.0 | scrittura codice da utente non registrato | vai a <URL_SCRITTURA> e scrivi nel posto in cui e’ possibile scrivere codice |   |   | e’ possibile scrivere ed editare cio che vedi (progetto vuoto oppure progetto esistente) con relativo highlight e autocomplition (dove implementato) |   |  
2.1 | cambiare linguaggio su un progetto esistente | vai a <URL_SCRITTURA> e scrivi nel posto in cui e’ possibile scrivere codice |   |   | l’highlight del codice non e’ piu’ coerente con quello che e’ scritto |   |  
3.0 | creazione progetto utente non registrato | vai a <URL_CREAZIONE> |   |   | viene mostrato un messaggio forbidden |   |  
3.1 | creazione progetto utente registrato | vai a <URL_CREAZIONE> |   |   | va a buon fine non succede nulla |   |  
3.2 | creazione progetto senza nome | vai a <URL_SCRITTURA> cancella il nome del progetto in alto a destra successivamente vai a <URL_CREAZIONE> |   |   | la richiesta fallisce e ritorna un messaggio di titolo mancante |   |  
4.0 | registrazione utente con successo | vai a <URL_REG> inserisci come utente <mail> <password> successivamente completa il form che ti viene mandato |   |   | verra’ tornato un messaggio “ok”, si verra’ reindirizzati alla home page |   |  
4.1 | registrazione utente con mail inesistente | vai a <URL_REG> inserisci come utente <mail> <password> |   |   | verrà mostrato un errore di mail inesistente per validazione |   |  
4.2 | registrazione utente con mail gia’ registrata | vai a vai a <URL_REG> inserisci come utente <EXISTING_mail> <password> |   |   | verra’ ritornato un errore di mail gia’ esistente nel sistema |   |  
5.0 | modifica con successo | vai a <URL_MOD_PRJ> e inserisci come utente <description> <shared> |   |   | la modifica va a buon fine, non succede nulla |   |  
5.1 | modifica fallita campo mancante | vai a <URL_MOD_PRJ> e inserisci come utente <description> <shared> <isCollaborative_TRUE> |   |   | la modifica fallisce, ritorna un messaggio di collaborators mancanti |   |  
5.2 | modifica fallita campo errato | vai a <URL_MOD_PRJ> e inserisci come utente <description> <shared>, la description deve avere più di 250 caratteri |   |   | la modifica fallisce, ritorna un messaggio di campo errato |   |  
6.0 | compilazione a buon fine | vai a <URL_COMPILE> |   |   | la compilazione va a buon fine, lo stream out funziona |   |  
6.1 | compilazione codice errato | vai a <URL_SCRITTURA> scivi del codice che sai non compilare vai a <URL_COMPILE> |   |   | la compilazione non va a buon fine, nello stream out avrai errori di compilazione |   |  
6.2 | compilazione danger code | vai a <URL_SCRITTURA> scivi del codice che sai “pericoloso” vai a <URL_COMPILE> |   |   | la compilazione va a buon fine viene eseguito il codice, la stream out si rompe |   |  
6.3 | compilazione file vuoto | vai a <URL_SCRITTURA> non scrivere codice vai a <URL_COMPILE> |   |   | la compilazione non va a buon fine, la stream out restituisce errore di file vuoto |   |  
7.0 | logout a buon fine | vai a <URL_LOGOUT> come utente loggato |   |   | verrai sloggato correttamente |   |  
7.1 | logout errato | vai a <URL_LOGOUT> come utente non registrato/loggato |   |   | non succede nulla, operazione fallita |   |  
8.0 | salvataggio a buon fine | vai a <URL_SAVE> |   |   | non succede nulla, l’operazione va a buon fine |   |  
8.1 | salvataggio fallito | vai a <URL_SAVE> elimina campo titolo |   |   | messaggio di fallito salvataggio, errore titolo mancante |   |  
8.2 | salvataggio guest | vai a <URL_SAVE> |   |   | messaggio di fallito salvataggio, errore forbidden |   |  
9.0 | lista a buon fine | vai a <URL_LIST> del tuo profilo |   |   | la richiesta va a buon fine, ritorna tutti i tuoi file |   |  
9.1 | lista vuota | vai a <URL_LIST> del tuo profilo, appena creato |   |   | la richiesta va a buon fine, non ritorna nulla |   |  
9.2 | lista altri utenti | vai a <URL_LIST> di un profilo |   |   | la richiesta va a buon fine, ritorna tutti i file shared true |   |  
9.3 | lista per guest | vai a <URL_LIST> di un profilo |   |   | la richiesta va a buon fine, ritorna tutti i file shared true |   |  

  


## Sprint Review:
Dopo questa prima fase di sviluppo siamo molto contenti della interfaccia grafica. nel secondo deliverable verrra modificata drasticamente.
Inoltre il docker compose per la compilazione può essere ottimizzato ulteriolmente per velocizzare l'esperienza dello user e rendendola più scalabile.
Siamo stati contenti della nostra scelta t usare Monaco-editor: qeusto aiuta fortemente il sito con dal punto di vista delle prestazioni, occupandosi del sintax highlighting e autocompletion.


## Product Backlog Refinement:
Durante lo sviluppo ci siamo accorti di alcune user stories che potrebbero migliorare l'esperienza dell'end user:
- Come user voglio aggiungere flag di compilazione al mio progetto. 
- Come user voglio poter creare multipli file all'interno di un progetto. 
- Come user voglio poter modificare più file di uno stesso progetto.
Abbiamo anche deciso di invertire la priorità di Lista Progetti (ID: 28) e Modifica Progetti (ID: 10) per la necessità della lista per poter accedere a un progetto già creato in presenza.
Inoltre abbiamo implementato anche la eliminazione di un progetto (ID: 20) anche se inizialmente nel product backlog era di priorità molto minore.

## Sprint Retrospective:
Durante l'incontro ci siamo concentrati su quali aspetti del processo di produzione sono stati positivi o negativi:
- Abbiamo fortemente sottostimato la velocità e complessita della integrazione di auth0 all'interno del progetto. 
- Il frontend non è stato svillupato seguendo gli sviluppi del back, le standup non hanno garantito abbastanza comunicazione tra i due team e lo shippable ne ha risentito.
- Abbiamo sottostimato la complessita nel abituarsi a scrivere in un nuovo linguaggio e con framework e pacchetti completamente nuovi.
- Una maggiore comunicazione nello sviluppo e organizzazione del progetto porterebbe a un tempo di implementazione minore.
- Il processo di autenticazione è veloce e sicuro.