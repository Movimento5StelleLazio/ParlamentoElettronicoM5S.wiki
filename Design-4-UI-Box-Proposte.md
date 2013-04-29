# Design UI - 4

_Nota: le combinazioni colore sono da definire. Le icone sono temporanee e andranno sostituite con icone simili ma con lo stesso stile e palette. Il font utilizzato è l'Optima.

**NUOVO BOX BRIEF DELLE PROPOSTE**

**Task D1** - Dopo la scelta delle 4 opzioni nella start page viene servita una pagina con le proposte filtrate in accordo alle 4 scelte (si veda Design UI 5). Al box standard di liquid vanno fatte le seguenti modifiche:

- colori modificati in modo da risultare su sfondo bianco senza sfumature nel box grande, e sfondo nero uniforme nella tab superiore

- rimozione delle sottolineature che indicano i link (ma restano linkabili)

- box reso a spigoli quadrati

- testo su colore contrastato per facilitarne la lettura

- sul box, accanto al tab nero, dovrà essere aggiunta la BARRA DELLE FASI, costituita da una immagine di sfondo SVG con 7 caselle, da 7 icone SVG delle 7 fasi (6 + 1 ripetuta) ad essa sovrapposte, ed una freccia gialla SVG che comparirà nella casella della corrispondente fase. Nella casella dove la freccia c'è, l'icona deve spostarsi in alto di un certo numero di pixel e sovrapporsi alla parte inferiore della freccia. Mentre quando la freccia non c'è, l'icona deve tornare più in basso dentro la casella.

Le fasi sono così mappate:<br>
1 -  RICERCA SOSTENITORI --> Nuova<br>
2 -  EMENDAMENTI -->  Discussione<br>
3 -  CONGELATA -->  Verifica (congelamento)<br>
4 -  VOTAZIONE -->  Votazione<br>
5 -  IN COMMISSIONE --> verifica commissione (congelamenti commissione)<br>
6 -  VOTAZIONE RAPPORTO COMMISSIONE --> Votazione<br>
7 -  FINE  --> Terminata<br>

Il Box proposte è il seguente:

<a href="http://tinypic.com?ref=aywtp5" target="_blank"><img src="http://i42.tinypic.com/aywtp5.png" border="0" alt="Image and video hosting by TinyPic"></a>

NOTA: Il box in basso a destra "IL TUO VOTO E'..." appare solo se la proposta ha raggiunto la fase FINE.
Il SI o il NO dipendono dalla proposta vincente, in questo modo:
- 1) Se l'utente ha ordinato la proposta vincente nell'area verde superiore (zona favorevole) è SI.
- 2) Se l'utente ha ordinato la proposta vincente nell'area grigia centrale (zona neutrale) è SI.
- 3) Se l'utente ha ordinato la proposta vincente nell'area rossa inferiore (zona contraria) è NO.

