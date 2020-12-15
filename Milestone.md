# Architettura
![Architettura](https://raw.githubusercontent.com/UnitnIS2G29/Backend/develop/docs/Architettura.jpeg)

# Sprint

[Project Board Backend](https://github.com/UnitnIS2G29/Backend/projects/2)

[Project Board Frontend](https://github.com/UnitnIS2G29/Frontend/projects/1)

### Demo

[Link Frontend](http://is2-g29-app.herokuapp.com)
Dati Login
Nome: isgroup@unitn.it
Password: 12345678

[Link Backend](http://is2-g29.herokuapp.com)

## Intro
Le informazioni principali sulle tecniche di sviluppo utilizzate si possono trovare in:
- [Home](https://github.com/UnitnIS2G29/Backend/wiki)
- [Workflow](https://github.com/UnitnIS2G29/Backend/wiki/Workflow)

## Sprint #1
### Goal Sprint #1
Setup del progetto e sviluppo di un'applicazione funzionante ma limitata ad alcune funzionalità.

In particolare si dovrebbe poter:
- Fare login
- Timbrare cartellino
- Richiesta e approvazione di ppermessi di malattia/ferie
- Usare un timer per misurare il tempo, a cui è possibile assegnare una categoria
- Assegnare un dipartimento agli utenti

### Sprint Planning (Link allo Sprint#1 Backlog, setup project board)
[Sprint Backlog](https://docs.google.com/spreadsheets/d/1nNzhK6h8f4vEDO8uULztOqYmhNibYZS2_T_iE_-_N_I/edit?usp=sharing)

Per velocizzare la creazione delle board il processo di creazione delle issue è stato automatizzato attraverso uno script in python.
Nelle board le issue sono state aggiunte in Done quando la parte di sviluppo riguardante la User Stories era stata completata. La definizione di Done riguarda tutta la user story.

### Sprint

Problemi emersi durante il daily scrum e risoluzione:
| Problema | Soluzione |
| -------- | --------- |
| Come collaborare nella realizzazione delle api | Scrittura delle api suddividendole in più file ed unirle alla fine dello sprint per il collegamento con Apiary |
| Inizio una settimana in ritardo per problemi di salute di due componenti del gruppo               | Lavorato il doppio |
| User Story Permessi Admin in sprint sbagliato  | Eliminazione della user story dallo sprint backlog corrente, la user story verrà sviluppata nel prossimo sprint|
| Impossibile essere tutti presenti  durante le lezioni | Workshop recuperati e continuati durante la sera |

#### Organizzazione del team
Ogni membro del team ha scelto delle user story da sviluppare e seguendo le pratiche di gitflow ha sviluppato in una feature branch apposita.
Abbiamo effettuato i daily scrum utilizzando zoom e abbiamo utilizzato telegram per discutere in verticale delle attività svolte.

#### Burndown chart
[Burndown Chart](https://docs.google.com/spreadsheets/d/1nNzhK6h8f4vEDO8uULztOqYmhNibYZS2_T_iE_-_N_I/edit?usp=sharing)

#### Testing
Per questo sprint i test sono stati fatti manualmente dai componenti del gruppo su parti di codice sviluppate dagli altri membri.
Il testing automatico verrà implementato nello sprint #2 utilizzando Travis.

### Product backlog refinement (backlog grooming)

[Product Backlog](https://docs.google.com/spreadsheets/d/1rp2jGvnZ9zhth32Yz-IE0PRcynDLJ2uPXr3bTU2lRqs/edit#gid=449934873)

Nel product backlog refinement per questo sprint non abbiamo rimosso molte User Stories in quanto mancano le implementazioni dei test.

Item da aggiungere al prossimo sprint:
- Validazione frontend della creazione di nuove richieste di permesso
- Implementazione Travis
- Modificare schema frontend di dipartimenti per rispecchiare quello del backend

### Sprint Retrospective

Cosa ha funzionato:
- Organizzazione del lavoro tra i membri del gruppo.

Cosa non ha funzionato:
- Problemi con la definizione degli item delle userstory.
- Problemi di adattamento a gitflow.

Commenti generali finali:
Molto tempo è stato dedicato allo studio di come implementare il progetto (il che non è visibile nello sprint backlog).

Di conseguenza nonostante abbiamo raggiunto l'obiettivo che ci eravamo prefissati, la qualità del risultato non è quella che speravamo. Nel prossimo sprint dovremmo essere in grado di dedicare più tempo all'effettiva implementazione grazie alle conoscenze apprese durante il primo.

## Sprint #2

### Goal Sprint #2

Lo scopo di questo sprint è stata l'implementazione dei test per le funzionalità sviluppate durante il primo sprint e implementare delle funzionalità secondarie.

### Sprint planning
[#2 Sprint Backlog](https://docs.google.com/spreadsheets/d/1kshYNgz8xcCVg1Km8UG4giaiS370fYks874JoLj-4qo/edit#gid=942820698)

### Sprint

Problemi emersi durante lo sprint:

| Problema | Soluzione |
| -------- | --------- |
|Ci siamo trovati in difficoltà nel realizzare daily scrum in quanto sono sorti problemi di natura personale per alcuni membri dei gruppo.|L'aggiornamento sullo stato di sviluppo è stato attraverso un canale Telegram. |
|Un membro del team per problemi personali ha potuto lavorare poco| Varie attività pianificate per lo sprint sono state spostate a un ipotetico sprint successivo|

#### Organizzazione del team
Se possibile ogni membro del team ha preso in carico la scrittura dei test legati a delle funzionalità sviluppate nello sprint precedente da altri membri del gruppo.

#### Burndown Chart
[Burndown Chart](https://docs.google.com/spreadsheets/d/1kshYNgz8xcCVg1Km8UG4giaiS370fYks874JoLj-4qo/edit#gid=283822332)

#### Testing
[Test cases](https://docs.google.com/spreadsheets/d/1QHsDrhRgUQULP-7FCchhIWiomKSfcbwChOmsmazrNN0/edit#gid=0)

I test sono stati sviluppati utilizzando una modalità white box e sono stati incentrati maggiormente sulle unità singole. Sono stati integrati anche alcuni test di sistema.

#### Product Backlog

[Product Backlog refinement](https://docs.google.com/spreadsheets/d/1rp2jGvnZ9zhth32Yz-IE0PRcynDLJ2uPXr3bTU2lRqs/edit#gid=0)

I task che non siamo riusciti a completare sono stati aggiunti al backlog per un ipotetico terzo sprint.

#### Sprint Retrospective

Cosa ha funzionato:
- Gli Item per le user stories sono stati definiti meglio
- Organizzazione sprint backlog è stata più veloce ed agile
- L'utilizzo dei tool è stato più fluido del primo sprint
- Il tempo segnato nello Sprint Backlog è stato calcolato meglio, così da avere delle stime più accurate

Cosa non ha funzionato:
- La CI non è stata utilizzata in quanto Travis metteva in coda per ore il testing, quindi i test sono stati eseguiti in locale.
- La gestione del main nella fase di deploy, creando conflitti nella fase di merge.


Commenti generali finali:

In generale l'organizzazione dello sprint è stata migliore della precedente e i membri del gruppo hanno sviluppato feature più velocemente grazie alle conoscenze acquisite nel primo sprint.  
Sono stati scritti test che non erano stati inseriti nel primo sprint per motivi di tempo e dai loro risultati abbiamo apportato miglioramenti alle API.  
Il lato frontend è stato rifinito ulteriormente risolvendo bug legati all'ora legale e aggiungendo limitazioni all'input per l'utente.    
Nonostante i problemi riscontrati durante lo sviluppo pensiamo che il deliverable creato sia un buon miglioramento del precedente.



