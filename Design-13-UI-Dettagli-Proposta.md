**DESIGN 13 UI - Dettagli Proposta. (Livello 6)**

**Task Q1** - **DETTAGLI PROPOSTA - FASE RICERCA SOSTENITORI** : Se da qualsiasi lista di Proposte si seleziona il bottone "Dettagli" relativo ad una Proposta, viene servita la pagina con i dettagli della proposta (vedi layout). 

A differenza del layout originale di liquid qui:
* Sopra il riquadro della Initiative (Proposta) si trova la BARRA DELLE FASI, con la freccia gialla posizionata sulla prima casella "Ricerca Sostenitori".
* Vi sono i campi della Initiative (Proposta) in più (titolo, data inserimento, autori, parole chiave, cittadini che sostengono la proposta, sostenitori, potenziali sostenitori, sostenitori mancanti).
* Invece di ripetere tutti i campi del riquadro Issue (Questione), vi è un box intitolato "Questa Proposta è in risposta alla questione: ", con al suo interno indicato il Titolo della questione, la Descrizione Breve, il regolamento tempi, la data di sollevamento Issue (Questione), e la data limite per raggiungere il quorum. Un bottone con scritto "Vedi Dettagli" se premuto riporta alla pagina dei Dettagli Questione (vedi Design 12 UI ).
* manca lo spazio con l'elenco dei cittadini sostenitori o votanti, che sono visualizzati a parte premendo il bottone "Mostra La Lista dei Sostenitori" nel paragrafo "cittadini che sostengono questa Proposta".
* Vi è un Grafico 2D dell'andamento del valori del numero dei sostenitori della proposta in funzione del tempo dall'inizio della creazione Proposta.
* le keywords sono bottoni che rimandano alla pagina elenco proposte dell'area in cui ci si trova, con attivato il filtro relativo alle Questioni che contengono la keyword o l'area premuta.
* le operazioni che nel liquid originale si compivano selezionando i link ora sono sostituite da bottoni
* i riquadri di testo sono scrollabili per poter ospitare testi di qualsiasi lunghezza. Un bottone "Visualizza a Tutta Pagina" li accompagna sempre per ingrandire a tutto schermo la pagina del testo per una maggioe leggibilità.
* i testi dei Suggerimenti (qui rinominati "Emendamenti") sono accompagnati da un sottotitolo, che corrisponde alla descrizione breve dell'emendamento.
* Il riquadro Suggerimenti (Emendamenti) se raggiunge un limite (max 20 emendamenti) fa comparire un bottone "carica altre Emendamenti", che se premuto allunga la lista aggiungendo altri 20 elementi.
* Vi è l'opzione di ordinare gli Emendamenti (Proposte) sia per sostenitori che cronologicamente (data di creazione)
* E' possibile condividere la pagina anche sul proprio wall Facebook con un semplice click. L'opzione da usare è la pop-up javascript per lo SHARE on Facebook con commento: https://developers.facebook.com/docs/reference/plugins/share-links/ .
* Sul bottone "Leggi" di ogni initiative (Proposta) vi sono delle icone di notifica. I tipi sono 2. Il primo ha la scritta "Nuova" e appare se l'iniziativa non è mai stata letta dall'utente. La seconda ha la scritta "n Eventi", dove n è il numero di eventi accaduti alla specifica Initiative (Proposta) dall'ultima volta che l'utente ha acceduto a quella specifica pagina della Proposta premendo il bottone LEGGI. 


![design pagina dettagli sub proposta main parte - finale10b](https://f.cloud.github.com/assets/3833084/831823/7cb8b652-f218-11e2-82fe-a157a25a20e2.png)