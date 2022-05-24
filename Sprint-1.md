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
Number | Description | Test case data | preconditions | Dependencies | Expected result | Actual result | Notes
:--- | :---: | :---: | :---: | :---: | :---: | :---: | ---:
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  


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