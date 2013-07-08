# Design UI - 3

_Nota: le combinazioni colore sono da definire. La sfumatura blu deve essere eliminata lasciando sfondo bianco. Il font utilizzato è l'Optima.

**Regola di Comunicazione Grafica:** _In generale i riquadri con spigoli curvi sono BOTTONI da premere, mentre i riquadri con spigoli retti sono testi da leggere._ 

**START PAGE (LIVELLO 1)**

**Task C1** - Creazione di una pagina addizionale che viene servita come Start Page di Liquid Feedback. In questa Start Page vi saranno 5 bottoni:

- CORREGGI LA TUA POSIZIONE
- SEGNALA DATO SOSPETTO
- ASSEMBLEA REGIONE LAZIO
- ASSEMBLEA INTERNA MOVIMENTO 5 STELLE 
- GUIDA ALL'ISCRIZIONE

Il bottone con l'ombra dovrà essere realizzato una volta per tutte. Sarà un oggetto dalla forma costante e ovunque nel sistema l'utente vedendolo saprà che è qualcosa da premere. Solo la forma può mutare di proporzioni per adattarsi al testo, mantenendo però dimensioni ampie per le interfacce Touch. Ogni bottone deve essere in pratica una versione deformata opportunamente dello stesso bottone giallo. 

<a href="http://tinypic.com?ref=2ihw7kg" target="_blank"><img src="http://i46.tinypic.com/2ihw7kg.png" border="0" alt="Image and video hosting by TinyPic"></a>

**HOME PAGE (LIVELLO 2)**

**Task C2** - Una volta scelta l'assemblea a cui si vuole partecipare nella Start Page, premendo il bottone viene servita la pagina dell'utente, con visualizzate 4 OPZIONI, un Bottone FILTRI e la Lista delle Proposte divisa in due colonne (proposte votate, e proposte fatte) elencate in ordine cronologico. Scorrendo la pagina nuove proposte vengono caricate automaticamente e aggiunte alla lista.

Al box di ogni proposta votata deve essere aggiunta una label rettangolare dagli angoli smussati ("box voto") con scritto:  HAI VOTATO SI (in verde) o HAI VOTATO NO (in rosso).

In caso di voto con il metodo **Schultz**, verrà visualizzato nel box della proposta il NOME della PROPOSTA CHE HA VINTO. Nel box voto verrà visualizzato SI o NO secondo questo criterio:

* Se la proposta alternativa che ha vinto era stata messa in una qualsiasi delle le posizioni di preferenza dell'utente sopra il neutrale o neutrale, sarà visualizzato nel box voto il SI con icon pollice su.

* Se la proposta alternativa che ha vinto era stata messa in una qualsiasi delle posizioni di preferenza dell'utente sotto il neutrale, ovvero preferenza negativa, sarà visualizzato nel box voto il NO con icona pollice giù.

Nei box delle proposte elencati nella colonna di destra ("Le Tue Proposte") ad ogni box verrà aggiunta una label rettangolare analoga, ma con dentro visualizzata la attuale FASE della proposta, con un colore corrispondente.

nella colonna di destra della home page ("Le Tue Proposte") si dovrebbero vedere solo le Issue (questioni) dove l'utente ha almeno una di queste caratteristiche:
- E' autore della Issue
- E' autore di almeno una Proposta relativa alla Issue
- E' autore o sostenitore di una proposta di emendamento ad almeno una Proposta

Nel suddetto box di ogni Issue (Questione) vanno elencate solo le Proposte:
- Fatte dall'utente (inclusa quella di base associata alla Issue se è l'autore della stessa)
- Verso le quali l'utente propone o sosteniene emendamenti

<a href="http://tinypic.com?ref=29fcdh3" target="_blank"><img src="http://i48.tinypic.com/29fcdh3.png" border="0" alt="Image and video hosting by TinyPic"></a>

**Task C3** - Se si preme il bottone FILTRI, un'area si apre tra il il menu opzioni e la lista proposte, e compare un menu con tre tipi di filtri: 

* filtra le proposte mostrando solo quelle nella fase selezionata
* filtra le proposte a cui partecipo mostrando solo quelle nella categoria selezionata
* mostra solo le seguenti unità

Questi sono i medesimi bottoni filtro di liquid feedback, solo ordinati in modo diverso.
NOTA: devono essere realizzanti in Giallo e con più o meno la stessa forma del bottone base.

<a href="http://tinypic.com?ref=2afeeix" target="_blank"><img src="http://i50.tinypic.com/2afeeix.png" border="0" alt="Image and video hosting by TinyPic"></a>