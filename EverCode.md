## Partecipanti:
- **Andrea Mangrella** 208932 mangrella.andrea@gmail.com  [KATIVENOG](https://github.com/kativenOG)
- **Davide Frageri** 217523 davide.frageri@studenti.unitn.it [davifrag](https://github.com/daviFrag)
- **Edoardo Cisco** 213906 ciscoedoardo@gmail.com [EdoardoCisco](https://github.com/EdoardoCisco)
- **Mattia Dalla Costa** 209554 mattia.dallacosta@studenti.unitn.it [MattiaDallaCosta](https://github.com/MattiaDallaCosta)

## Links:  
- **[GitHub](https://github.com/ophelo/evercode)** 
- **[Apiary](https://app.apiary.io/evercode/editor)**
- **[Heroku]()**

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
|      ID     | Name        |  User Story   | How To Demo |  Importance  | Estimate |
| :---        |    :----:   |     :---:     |   :----:    |     :---:    |    ---:  |
|   1         | Login | Come utente registrato voglio accedere al mio account |  |  |
|   2         | Ricerca Utenti | Come utente voglio cercare un altro utente |  |  |
|   3         | Visualizzazione Utente | Come utente voglio visualizzare le informazioni relative al profilo scelto |  |  |
|   4         | Ricerca Progetto | Come utente voglio cercare dei progetti, in base a linguaggio, nome o autore |  |  |
|   5         | Visualizzazione Progetto | Come utente voglio visualizzare le informazioni relative al progetto scelto  |  |  |
|   6         | Scrittura Codice | Come utente voglio scrivere codice su un progetto |  |  |
|   7         | Registrazione Utente | come utente voglio creare un account con le mie informazioni per accedere a maggiori funzionalità
 |  |  |
|   8         | Modifica Profilo Utente |  |  |  |
|   9         | Creazione Progetto | | | |
|  10         | Modifica Progetto | | | |
|  11         | Compilazione/Esecuzione | | | |
|  12         | Feed con Preview Progetti| | | |
|  13         | Progetto Collaborativo | | | |
|  14         | Logout | | | |
|  15         | Reaction  Progetti | | | |
|  16         | Commento Progetti | | | |
|  17         | Richiedere Amicizia | | | |
|  18         | Accettare Amicizia | | | |
|  19         | Eliminare Amicizia | | | |
|  20         | Eliminare Progetti | | | |
|  21         | Non Collaborare | | | |
|  22         | Preview Progetti Amici | | | |
|  23         | Salvare Progetto | | | |
|  24         | Copia Progetto | | | |
|  25         | Link Progetto | | | |
|  26         | Stato Amici | | | |
|  27         | Lista Amici  | | | |
|  28         | Lista Progetti | | | |


## Definizione di Done:
Il nostro team ha deciso questi parametri per definire se una feature è considerata pronta:
Il codice è scritto e funzionante;
Il codice è stato commentato ed è comprensibile;
Un altro membro del team ha fatto una review dei commit che riguardano la feature;
La feature è propriamente documentata su Apiary.


