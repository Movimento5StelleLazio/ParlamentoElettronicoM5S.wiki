# Design UI - 1

**CREAZIONE ED USO DEI TEMPLATE DELLE AREE**

**Task B1** - Creazione in admin/units di un bottone per copiare le aree da un altra unità e per incollarle da un template. 

<a href="http://tinypic.com?ref=4g979" target="_blank"><img src="http://i45.tinypic.com/4g979.png" border="0" alt="Image and video hosting by TinyPic"></a>

**Task B2** - Creazione di template per la suddivisione in aree delle unità. Se si sceglie <nuovo> si da un nuovo nome al template, altrimenti se si sceglie il nome di un template esistente si visualizza il testo del nome di questo e lo si può modificare, ma se si salva con lo stesso nome di un template esistente, viene automaticamente aggiunta una desinenza alla stringa del nome con _1, _2, etc. I template esistenti non possono essere sovrascritti o cancellati. Nella creazione delle nuove aree copiate da quelle dell'unità (che sono dei cloni senza parent-unit che fungono da template) viene duplicato tutto di ogni area, anche le regole, cambia solo l'area id (ne viene generato uno nuovo). Il campo parent-unit delle aree duplicate che costituiscono il template invece è lasciato vuoto, e diverrà quello dell'unità in cui si incolla il template, dopo una nuova duplicazione.

<a href="http://tinypic.com?ref=2m43b0p" target="_blank"><img src="http://i48.tinypic.com/2m43b0p.png" border="0" alt="Image and video hosting by TinyPic"></a>

**Task B3** - Possibilità di selezionare un template di aree e aggiungerlo ad una unità. Checkbox con due opzioni:

* Non selezionato (default) : le aree già esistenti non vengono disattivate prima di incollare il template. In caso di conflitto di nomi, si aggiunge l'estensione _1, _2, _3, etc.

* Selezionato : le are già esistenti vengono disattivate prima di incollare il template

<a href="http://tinypic.com?ref=n6dyx3" target="_blank"><img src="http://i50.tinypic.com/n6dyx3.png" border="0" alt="Image and video hosting by TinyPic"></a>
