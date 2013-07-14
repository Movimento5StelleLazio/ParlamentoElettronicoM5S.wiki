Welcome to the Parlamento Elettronico M5S wiki!

SITO WEB: http://www.parelon.lazio.it/

BLOG: http://parlamentoelettronicom5s.blogspot.it/

PAGINA UFFICIALE FACEBOOK: https://www.facebook.com/ParlamentoElettronicoOnline

GRUPPO DISCUSSIONE: https://www.facebook.com/groups/discussione.parlamento.m5slazio/

DOCUMENTAZIONE: Progetto Parlamento Elettronico Regionale del M5S v0.19
http://www.scribd.com/doc/153119832/Parlamento-Elettronico-Movimento-5-Stelle-Diapositive-Conferenza-Stampa-10-Luglio-2013-by-Emanuele-Sabetta

PROTOCOLLO PER I CERTIFICATORI: https://pdfzen.com/f8c491

This project is a fork of:
http://www.public-software-group.org/liquid_feedback_frontend

Wiki con i task da realizzare:
https://github.com/Movimento5StelleLazio/ParlamentoElettronicoM5S/wiki/_pages

Per i collaboratori:

Procedura per Collaborare (_Fork & Pull Model_):
- Fare un fork
- clonarlo in Locale (sul vostro computer) in un branch master
- fare le modifiche in Locale in un branch sviluppo
- aggiornare la propria Locale facendo un pull dell'ultima versione Master (o Test) del main repository
- fare il merge in locale del branch sviluppo e del branch master aggiornato e risolvere i conflitti
- fare il push nel vostro fork su github della versione fixata che ora avete nel branch master Locale
- fare la pull request del vostro fork github al main repository github
Per ulteriori informazioni: https://help.github.com/articles/using-pull-requests


**Debug SQL**

Quando lavorate in debug con il **DB Postgre SQL** dovete sempre abilitare il LOGGING di tutte le transazioni, così che potere controllare il file log ogni volta che premete un bottone per vedere se la transazione è stata effettuata senza errori.

ECCO LA PROCEDURA PER ABILITARLO:

1) In your data/postgresql.conf file, change the log_statement setting to 'all'.

2) make sure you have turned on the log_destination variable

3) make sure you turn on the logging_collector

4) also make sure that pg_log actually exists relative to your data directory, and that the postgres user can write to it.




**Compatibilità Cross Browser Mobile**

Due guide da seguire per la compatibilità mobile:

Dispositivi APPLE iOS : https://developer.apple.com/library/safari/#technotes/tn2010/tn2262/index.html

Dispositivi ANDROID : http://developer.android.com/guide/webapps/targeting.html