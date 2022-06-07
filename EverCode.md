## Partecipanti:
- **Andrea Mangrella** 208932 mangrella.andrea@gmail.com  [KATIVENOG](https://github.com/kativenOG) e [andreaMangrella](https://github.com/andreaMangrella)
- **Davide Frageri** 217523 davide.frageri@studenti.unitn.it [davifrag](https://github.com/daviFrag)
- **Edoardo Cisco** 213906 ciscoedoardo@gmail.com [EdoardoCisco](https://github.com/EdoardoCisco)
- **Mattia Dalla Costa** 209554 mattia.dallacosta@studenti.unitn.it [MattiaDallaCosta](https://github.com/MattiaDallaCosta)

## Links:  
- **[GitHub](https://github.com/ophelo/evercode)** 
- **[Apiary](https://app.apiary.io/evercodebackenddoc/editor)**

## Project Idea:
EverCode è un sito per scrivere,compilare e condividere codice tra utenti.

## Organizzazione repository: 
Per questo progetto abbiamo deciso che creare un'organizzazione su github era la scelta migliore per la condivisione del progetto. Abbiamo deciso di creare due repository separate, una per il frontend e una per il backend. Inoltre per unificare il progetto abbiamo creato una terza repository al cui interno sono presenti link alle altre due sopracitate.
Inoltre la wiki con le informazioni sui partecipanti e sugli sprint può essere trovata nella repo principale.

## Strategia di Branching:
Usiamo git-Flow per la gestione del branching. La presenza di solo della branch develop e
branch main ci sembrava la soluzione migliore per evitare di incorrere in numerosi merge conflicts. 
Qualsiasi cosa che raggiunge la branch main deve poter essere deployable, quindi maggior parte dello sviluppo si svolgerà all’interno del develop. Solo quando la feature rispetta i requisiti di done verrà spostata all’interno della main branch.
Inoltre viene fatto utilizzo di branch a evenienza per lo sviluppo di feature specifiche o hotfix.Queste sono un buon modo per isolare lo sviluppo e per testare varie soluzioni anche in parallelo tra utenti. 

## Product Backlog: 
**Total_Velocity = 40**
<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-b61d010c-7fff-98bb-7310-33ae6f7a88c6">

ID | NAME | USER STORY | HOW TO DEMO | IMPORTANCE | ESTIMATE
:--- | :---: | :---: | :---: | :---: | :---: |
1 | Login | Come utente registrato voglio accedere al mio account | Dalla Homepage del sito premendo il pulsante accedi e inserirendo le proprie credenziali (oppure svolgendo l'accesso tramite google ) si potrà accedere alle funzionalità del proprio account | 4 | 8
2 | Ricerca Utenti | come utente voglio cercare un altro utente |  | 11 |  
3 | Visualizzazione utente | Come utente voglio visualizzare le informazioni relative al profilo scelto |   | 13 |  
4 | Ricerca Progetto | Come utente voglio cercare dei progetti, in base a linguaggio, nome o autore |   | 10 |  
5 | Visualizzazione progetto | Come utente voglio visualizzare le informazioni relative al progetto scelto |   | 12 |  
6 | Scrittura codice | Come utente voglio scrivere codice su un progetto | Dopo aver creato o aperto un proprio progetto si verrà spostati all'interno della schermata di modifica progetto, dove si può scrivere codice | 1 |  5
7 | Registrazione utente | Come utente voglio creare un account con le mie informazioni per accedere a maggiori funzionalità | Dopo aver svolto l'accesso con google per la prima volta oppure dopo essersi autenticati tramite Auth0, si può creare un account completando e inviando il form che viene presentato a schermo | 3 | 7
8 | Modifica Profilo utente | come utente registrato voglio modificare le informazioni relative al mio profilo |   | 14 | 
9 | Creazione progetto | Come utente voglio creare un progetto | Tramite il pulsante "+" in cima alla barra laterale si ha la possibilita' di creare un nuovo progetto e accedere alla schermata di scrittura codice  | 5 |  5
10 | Modifica progetto | Come utente registrato voglio modificare le informazioni di un progetto personale | Dopo aver creato almeno un progetto si potrà accedere alla lista progetti e entrare nella finestra di modifica file cliccando sul nome del progetto che si desidera modificare | 7 |  3
11 | Compilazione ed esecuzione del codice | Come utente voglio compilare e veder eseguire il codice presente in un progetto | Dopo aver creato o aperto un progetto premere sul pulsante play in alto a destra di fianco al nome progetto  | 2 | 7
12 | Feed Preview progetti | Come utente registrato voglio avere nella mia homepage una lista di progetti consigliati ottenuta grazie ai miei gusti |   | 24 |  
13 | Progetto collaborativo | Come utente registrato voglio avere accesso ad un progetto di amici e modificare le informazioni in collaborazione con altri utenti |   | 27 |  
14 | Logout | Come utente registrato voglio sloggarmi dall’account ed eliminare le credenziali salvate sul browser | Dalla HomePage del sito, dopo la registrazione, premere sul pulsante logout  | 15 |  
15 | Reaction Progetti | Come utente registrato voglio poter mettere un “UP-VOTE” o ”DOWN-VOTE” ai progetti pubblici che visualizzo |  | 16 | 
16 | Commento Progetti | Come utente registrato voglio poter lasciare un commento ai progetti pubblici che visualizzo |   | 17 |  
17 | Richiedere Amicizia | Come utente registrato voglio poter chiedere l’amicizia ad altri utenti registrati |   | 20 |  
18 | Accettare Amicizia | Come utente registrato voglio poter accettare/rifiutare le richieste di amicizia che mi arrivano |   | 21 |  
19 | Eliminare Amicizia | Come utente registrato voglio eliminare dalla lista amici un utente |   | 22 |  
20 | Eliminare Progetto | Come utente registrato voglio poter eliminare un progetto che ho creato | Nella Pagina di visualizzazione dei propri progetti premendo sul pulsante rosso cestino si potrà rimuovere un proprio progetto | 19 |  4
21 | Non Collaborare | Come utente registrato voglio poter decidere di non partecipare piu’ a un progetto collaborativo |   | 28 |  
22 | Preview Progetti Amici | Come utente registrato voglio avere una sezione in cui visualizzare gli ultimi progetti pubblici dei miei amici |   | 25 |  
23 | Salvare Progetto | Come utente registrato voglio poter salvare il progetto | Dalla pagina di modifica o creazione progetto premere sul pulsante di salvattaggio alla sinistra del  pulsante play | 6 |  5
24 | Copia Progetto | Come utente registrato voglio poter copiare un progetto pubblico che sto visualizzando |   | 18 |  
25 | Link Progetto | Come utente voglio poter avere un link per poter condividere i progetti |   | 23 |  
26 | Stato Amici | Come utente registrato voglio vedere se i miei amici sono online oppure offline |   | 26 |  
27 | Lista Amici | Come utente registrato voglio avere una sezione con una lista dei miei amici |   | 9 |  
28 | Lista Progetti | Come utente registrato voglio avere una lista dei miei progetti | Dopo aver svolto il login premendo sul link "projects" all'interno della barra laterale si visualizzeranno tutti i propri progetti | 8 |  6

</div>


## Definizione di Done:
Il nostro team ha deciso questi parametri per definire se una feature è considerata pronta:
Il codice è scritto e funzionante;
Il codice è stato commentato ed è comprensibile;
Un altro membro del team ha fatto una review dei commit che riguardano la feature;
La feature è propriamente documentata su Apiary.


