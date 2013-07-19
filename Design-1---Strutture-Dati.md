# Design - Pagina 1


Parlamento Elettronico M5S Lazio
# Legenda:

* Branch = Branch di progetto dove viene implementata la feature
* Datatype = Data type sull'RDBMS
* Done = Cosa è stato fatto
* TBD = To be defined - Da definire
* TODO = Da fare

# Strutture Dati

Modifiche da fare:



**Task A1** - DB TABLE "member" :

    1. Campo da aggiungere: "codice_fiscale"
* Branch: test
* Datatype: varchar(16)
* Done: Implementato. Editabile dal pannello admin. Controllo applicativo su lunghezza, forzato uppercase * in fase di salvataggio.
* TODO: Creare constraint sul db per il check del carattere di controllo del CF

    2.  Campo da aggiungere: "rsa_public_key"
* Branch: test
* Datatype: bytea

    3.  Campo da aggiungere: "m5sid"
* Branch: ralzakark/campi_2
* Datatype: text

    4.  Campo da aggiungere: "certification_level" (0 = non certificato, 1 =
        certificato, 2 = pec, 3 = token)
* Branch: test
* Datatype: integer

    5.  Campo da aggiungere: "token_serial"
* Branch: test
* Datatype: text

    6.  Campo da aggiungere: "PEC_public_key"
* Branch: test
* Datatype: bytea

    7.  Campo da aggiungere: "eletto" (yes or no)
* Branch: test
* Datatype: boolean
* Done: Implementato. Editabile dal pannello admin.
* TBD: Stabilire se deve essere implementato solo tramite tabella unit_elected (unit_id, member_id)

    8.  Campo da aggiungere: "unità_incarico" (Id unità divise da virgola, Es.
        Regione Lazio, Comune Roma, etc.)

    9.  Campo da aggiungere: "tipo_commissione" (0 = nessuna, 1 = rapporti, 2 =
        tecnica, 3 = legale, 4 = speciale )

    10. Campo da aggiungere: "ambito_tecnico" (1 = Biologia, 2 = Fisica, 3 =
        statistica, 4 = economia, 5 = ingegneria edile, etc.)

    11. Campo da aggiungere: "indice_competenza" (calcolato usando funzione da
        definire)

    12. Campo da aggiungere: "chiamate_in_commissione"

    13. Campo da aggiungere: "commissione_id" (riferimento ad una commissione
        nella table commissioni).

   

**Task A2** - DB TABLE "issue".

    1.  Campo da aggiungere: "commission_request" (0 = nessuna, 1 = pendente, 2
        = richiesta, 3 = attiva, 4 = chiusa)

    2.  Campo da aggiungere: "commission_time" (intervallo di tempo massimo per
        la commissione)

    3.  Campo da aggiungere: "commission_start_time"

    4.  Campo da aggiungere: "commission_end_time"

    5.  Campo da aggiungere: "commission_id"

    6.  Campo da aggiungere: a "state" il modo "commission_voting"
        (fully_frozen) (si vota per decidere se richiedere commissione tecnica)

    7.  Campo da aggiungere: a "state" il modo "commission_phase" (half_frozen)
        (sotto scrutinio commissione)

    8.  Campo da aggiungere: a "state" il modo "report_phase" (half_frozen)
        (congelamento per esaminare e discutere rapporto commissione)

    9.  Campo da aggiungere: a "state" il modo "report_voting" (fully_frozen)
        (voto per approvare il rapporto della commissione o rigettarlo)

    10. Campo da aggiungere: a "state" il modo "legal_scrutiny_phase"
        (fully_frozen) (sotto scrutinio commissione legale)

    11. Campo da aggiungere: a "state" il modo "legal_scrutiny_vote"
        (fully_frozen) (voto per approvare la versione corretta dalla
        commissione legale)


**Task A3** - Creazione DB TABLE "template".

    1.  Campo "id" -> serial (PRIMARY KEY)
    2.  Campo "name" -> text
    3.  Campo "description" -> text

* Branch: test

**Task A4** - Creazione DB TABLE "template_area".

    1. Campo "id" -> serial (PRIMARY KEY)
    2. Campo "template_id" -> integer
    3. Campo "name" -> text
    4. Campo "description" -> text
    5. Campo "active" -> boolean

* Branch: test

**Task A5** - Creazione DB TABLE "template_area_allowed_policy".

    1. PRIMARY KEY ("template_area_id", "policy_id")
    2. Campo "template_area_id" -> int4
    3. Campo "policy_id" -> int4
    4. Campo "active" -> boolean

* Branch: test

**Task A6** - Creazione DB TABLE "committee".

    1. Campo "id" -> serial (PRIMARY KEY)
    2. Campo "name" -> text
    3. Campo "description" -> text
    4. Campo "text_search_data" -> tsvector

* Branch: ralzakark/committee
* Done: Pannello creazione nomi commissioni

**Task A7** - Creazione DB TABLE "committee_request".

    1. PRIMARY KEY ("committee_id", "member_id", "issue_id")
    2. Campo "committee_id" -> int4
    3. Campo "member_id" -> int4
    4. Campo "issue_id" -> int4

* Branch: ralzakark/committee

**Task A8** - Creazione DB TABLE "member_login".

    1. PRIMARY KEY ("member_id", "login_time")
    2. Campo "member_id" -> int4
    3. Campo "login_time" -> timestamp with time zone
    4. Campo "geolat" -> numeric(10,8)
    5. Campo "geolng" -> numeric(11,8)
    6. Campo "browser" -> text
    7. Campo "os" -> text

* Branch: test
* Done: Registrazione posizione e timestamp del login utente


**Task A9** - DB TABLE "issue"

    1.  Campo "title" (TITOLO QUESTIONE) Datatype: text
    2.  Campo "brief_description" (DESCRIZIONE QUESTIONE ) Datatype: text
    3.  Campo "keywords" (PAROLE CHIAVE QUESTIONE ) Datatype: tsvector **[OBSOLETO, DA RIMUOVERE]**
    4.  Campo "problem_description" (DESCRIZIONE PROBLEMA ) Datatype: text
    5.  Campo "aim_description" (DESCRIZIONE OBIETTIVO ) Datatype: text

* Branch: test

**Task A10** - DB TABLE "initiative"

    1.  Campo "title" (TITOLO PROPOSTA) Datatype: text
    2.  Campo "brief_description" (DESCRIZIONE PROPOSTA ) Datatype: text
    3.  Campo "competence_fields" (AREE DI COMPETENZA TECNICA) Datatype: text
    4.  Campo "author_type" (TIPOLOGIA AUTORE) Datatype: author_type ( ENUM = {'elected', 'other'} )

* Branch: test

**Implemented** - DB TABLE "checked_event"

    1.  PRIMARY KEY ("event_id", "member_id")
    2.  Campo "event_id" Datatype: int4
    2.  Campo "member_id" Datatype: int4

* Branch: test

**Implemented** - DB TABLE "keyword"

    1.  Campo "id" -> serial (PRIMARY KEY)
    2.  Campo "name" Datatype: text
 
* Branch: test

**Implemented** - DB TABLE "issue_keyword"

    1.  PRIMARY KEY ("issue_id", "keyword_id")
    2.  Campo "issue_id" Datatype: int4
    2.  Campo "keyword_id" Datatype: int4

* Branch: test

**Footnotes**
---------