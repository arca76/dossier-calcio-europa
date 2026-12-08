# Dossier calcio Europa

Raccolta quotidiana di dati calcistici per i campionati europei e le coppe UEFA.
Il sistema non formula pronostici e non piazza scommesse: prepara un dossier
verificabile per un secondo analista.

## File ufficiale

`DOSSIER_CALCIO_EUROPA.xlsx` è il file ufficiale del dossier. Viene aggiornato
ogni giorno alle 12:00 Europe/Rome e consegnato su Telegram.

Questo repository contiene, oltre all'xlsx, una copia in testo dei dati, in
`csv/`, così le versioni sono confrontabili su GitHub. I CSV sono un'esportazione
fedele dei fogli dell'xlsx; dove un dato manca è indicato `N/D`, mai una stima
presentata come reale.

## Stato: pilota — 8 dicembre 2026

- Partite: 55, dell'8, 9 e 10 dicembre 2026
  - UEFA Champions League: 18
  - UEFA Europa League: 18
  - UEFA Conference League: 18
  - La Liga: 1 recupero
- Copertura complessiva: 33%
  - Champions League: 55%
  - Europa League: 22%
  - Conference League: 11%
- Statistiche per le 20 squadre delle 10 partite principali di Champions
  League: 6 squadre con statistiche complete e verificate, 11 complete ma
  con xG UCL non riverificato, 3 parziali (Viking, Slavia Praga, FC Sabah).
  Solo 2 partite su 10 hanno entrambe le squadre verificate:
  Barcellona-Manchester City e Arsenal-Real Madrid.

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 8-10 dicembre, stadio, posizioni e punti in coppa
- `STATISTICHE` — statistiche per squadra, con xG dove reperibile, e colonna
  `Stato verifica statistiche`: completa e verificata (6 squadre), completa
  ma xG UCL non riverificato (11), parziale (3: Viking, Slavia Praga, FC Sabah)
- `FORMA` — 77 partite effettive, finestra mirata alle ultime 5 per squadra,
  da 2 a 5 partite a squadra; 9 squadre hanno meno di 5 partite registrate
- `SINTESI_FORMA` — 11 sintesi di forma separate dalle partite, con il numero
  di partite effettive registrate per squadra e la nota di sintesi
- `GIOCATORI` — 108 record di giocatori: stato, infortuni e sostituti, dove reperibile
- `PROBABILI_FORMAZIONI` — 20 probabili formazioni, una per squadra, fonte Sports Mole 7 dicembre 2026; le formazioni ufficiali sono N/D, attese circa 1 ora prima del calcio d'inizio
- `QUOTE` — prezzo corrente unico Betfair via Arbworld e volume abbinato; Back, Lay, importi disponibili e spread sono sempre N/D. Il volume abbinato è lo stesso sulle 3 selezioni 1X2 di una partita: non va sommato 3 volte
- `STORICO_QUOTE` — rilevazioni nel tempo dei prezzi correnti Arbworld, con volume abbinato; non sono quote Back o Lay. Copre solo le 10 partite principali di Champions League: 1X2 per tutte e 10, Over/Under 2.5 solo per Aston Villa-PSG, Barcellona-Man City, Viking-Feyenoord e AEK-Galatasaray
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Arbworld non espone quote Back e Lay separate, né importi disponibili, né
spread. Il prezzo Arbworld è un prezzo corrente unico, da non etichettare
come Back. Per Back/Lay serve la lettura diretta di Betfair Exchange.
Nel dossier, Back, Lay e spread sono `N/D` dove non reperibili.
Vedi il foglio `QUALITA_DATI`.

## Correzioni — 8 dicembre 2026

Questa sezione è un registro storico delle correzioni. Lo stato attuale del
dossier è quello descritto nella sezione Fogli sopra, che fa fede in caso di
differenze con le voci storiche qui sotto.

Prima correzione:

- `QUOTE` e `STORICO_QUOTE`: descrizioni allineate al limite noto sulle quote.
  Arbworld fornisce solo prezzo corrente unico e volume abbinato.
- `GIOCATORI`: le 20 probabili formazioni sono state separate dai 106 record
  dei giocatori in un foglio dedicato, `PROBABILI_FORMAZIONI`.
- `FORMA`: la descrizione data in questa prima correzione è stata sostituita
  dalla seconda correzione qui sotto. Non usare i numeri di questa voce per
  lo stato attuale.

Seconda correzione, sempre 8 dicembre 2026, che sostituisce la precedente
per `FORMA` e aggiunge il resto:

- `FORMA`: le 11 righe di riepilogo sono state spostate in un foglio dedicato,
  `SINTESI_FORMA`. `FORMA` contiene ora solo le 77 partite effettive, da 2 a 5
  per squadra. I dati non sono cambiati, solo la struttura.
- `STATISTICHE`: aggiunta la colonna `Stato verifica statistiche`, per
  distinguere complete e verificate, complete ma con xG UCL non riverificato,
  e parziali.
- `COPERTURA`: per la Champions League è ora dichiarato che, delle 10 partite
  con statistiche, solo 2 hanno entrambe le squadre verificate.
- `STORICO_QUOTE`: dichiarato esplicitamente che copre solo le 10 partite
  principali di Champions League, 1X2 per 10 e Over/Under per 4.
- `QUOTE`: aggiunto l'avvertimento a non sommare 3 volte il volume abbinato
  ripetuto sulle selezioni 1X2.

Aggiornamento ore 12:00, sempre 8 dicembre 2026:

- `GIOCATORI`: Raúl Asencio (Real Madrid) da "In dubbio" a "Infortunato",
  OUT per UEFA.com predicted line-ups giornata 6; aggiunti Xavi Espart
  (Barcellona, infortunato, caviglia) e Jonas Urbig (Bayern Monaco, in
  dubbio, commozione cerebrale, con discrepanza tra fonti). Record totali:
  da 106 a 108.
- `QUALITA_DATI`: registrati la correzione Asencio, le due aggiunte,
  l'overround 105,04% di Kairat-Craiova (mercato sottile, prezzi rilevati,
  nessuna correzione) e la nota su Lo Celso/Kean/Milla, fuori dall'ambito
  di `GIOCATORI` (solo le 20 squadre delle 10 partite principali).
- `FONTI`: aggiunta la pagina UEFA.com predicted line-ups giornata 6.

I CSV in `csv/` corrispondono ai fogli dell'xlsx dopo l'ultima correzione.

## Aggiornamento

Ogni giorno alle 12:00 Europe/Rome: aggiornamento dell'xlsx, esportazione
dei CSV e nuovo commit con la data del dossier, e consegna su Telegram.

L'aggiornamento è eseguito da un lavoro programmato esterno al repository,
non da uno script o un workflow GitHub presente in questa repository. Questo
repository è l'archivio dei dati pubblicati, non il sistema di automazione.
