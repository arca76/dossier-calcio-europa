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

## Stato: pilota — 9 dicembre 2026

- Partite: 53, del 9, 10 e 11 dicembre 2026
  - UEFA Champions League: 9
  - UEFA Europa League: 18
  - UEFA Conference League: 18
  - La Liga: 2 (recupero Rayo-Athletic 9 dic; Elche-Siviglia 11 dic)
  - Serie A: 1, Bundesliga: 1, Ligue 1: 1, Primeira Liga: 1, Pro League: 1,
    Süper Lig: 1 (tutte 11 dic)
  - Premier League, Eredivisie, Super League greca, Premiership scozzese:
    nessuna partita 9-11 dic, riprendono il 12 dic
- Copertura complessiva: 50%
  - Champions League: 56%
  - Europa League: 50%
  - Conference League: 50%
  - La Liga: 25% (Rayo-Athletic senza quote)
- Statistiche per le 20 squadre delle 10 partite principali di Champions
  League dell'8 dicembre (ora giocate): 6 squadre con statistiche complete
  e verificate, 11 complete ma con xG UCL non riverificato, 3 parziali
  (Viking, Slavia Praga, FC Sabah). Nella finestra 9-11 dicembre solo
  1 partita ha entrambe le squadre in STATISTICHE: Arsenal-Real Madrid
  (entrambe verificate). Le statistiche si riferiscono a dopo 5 turni UCL;
  i risultati della 6ª giornata (8 dic) non sono ancora riflessi perché gli
  xG verificati per turno non sono disponibili.

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 9-11 dicembre, stadio, posizioni e punti in coppa
  (UCL dopo le 9 gare dell'8 dic) o in campionato (gare dell'11 dic)
- `STATISTICHE` — statistiche per squadra, con xG dove reperibile, e colonna
  `Stato verifica statistiche`: completa e verificata (6 squadre), completa
  ma xG UCL non riverificato (11), parziale (3: Viking, Slavia Praga, FC Sabah)
- `FORMA` — 85 partite effettive, finestra mirata alle ultime 5 per squadra
  (20 squadre); i risultati di Champions League dell'8 dicembre sono inclusi
  e la gara più vecchia è uscita dalla finestra
- `SINTESI_FORMA` — 20 sintesi di forma separate dalle partite, con il numero
  di partite effettive registrate per squadra e la nota di sintesi
- `GIOCATORI` — 180 record di giocatori: stato, infortuni e sostituti, dove reperibile
  (108 delle gare dell'8 dic + 72 nuovi per le 18 squadre del 9 dic)
- `PROBABILI_FORMAZIONI` — 18 probabili formazioni (gare 9 dic), fonte
  UEFA.com predicted line-ups giornata 6; le formazioni ufficiali sono N/D,
  attese circa 1 ora prima del calcio d'inizio
- `QUOTE` — 950 righe. Nella versione completa (Telegram/locale): quota Back
  e Lay, importi disponibili, volume abbinato per selezione e spread da
  OddsPapi, Betfair Exchange internazionale (.com), in EUR. Nella versione
  pubblica di questo repository queste colonne sono `N/D` (vedi sotto).
  Il prezzo corrente Arbworld è `N/D` (nessuna lettura Arbworld il 9 dic),
  così come Moneyway. Rayo-Athletic è assente (non nel feed OddsPapi).
  Solo 1X2 per Viseu-Arouca, Çorum-Amedspor e Genk-OH Leuven. Handicap
  asiatico: solo la linea principale. Gol squadra: solo per le 9 gare UCL
  del 9 dic. Il volume abbinato OddsPapi è per singola selezione: non va
  sommato sulle 3 selezioni 1X2
- `STORICO_QUOTE` — 89 righe. 38 storiche (gare 8 dic, rilevazioni Arbworld)
  e 51 nuove: rilevazione 1 = Arbworld 8 dic (prezzo corrente unico, volume
  di mercato in GBP), rilevazione 2 = OddsPapi 9 dic 12:00 (miglior Back,
  volume per selezione in EUR). Le due rilevazioni non sono la stessa
  grandezza. Nella versione pubblica la rilevazione 2 è `N/D`
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Le quote Back/Lay, gli importi disponibili e il volume abbinato di questo
dossier vengono da OddsPapi e sono Betfair Exchange internazionale (.com),
NON Betfair Italia (.it) e NON eseguibili su .it. Gli importi sono in EUR.
La commissione Betfair .it di Arca (5% sulla vincita) non è nel dato API.
Un controllo diretto su betfair.it il 9 dic 2026 (ore 12:10-12:11 CET, senza
login) per Arsenal-Real Madrid e Liverpool-Porto mostra prezzi vicini a .com
ma non identici (es. Porto 2: Back .it 6,20 vs .com 6,60) e liquidità .it
molto inferiore (€24.841 e €8.648 di volume totale contro decine di migliaia
di euro per selezione su .com). Dettagli nel foglio `QUALITA_DATI`.

Arbworld non espone quote Back e Lay separate, né importi disponibili, né
spread. Il prezzo Arbworld è un prezzo corrente unico, da non etichettare
come Back.

**Versione pubblica:** per decisione di Arca (8 dicembre 2026), le colonne
Back/Lay/volume abbinato da OddsPapi NON sono pubblicate in questo repository
pubblico: i termini di OddsPapi vietano la redistribuzione dei dati come
prodotto autonomo e la questione non è ancora chiarita. In `QUOTE` e
`STORICO_QUOTE` di questa versione pubblica quelle colonne sono `N/D`. Il
file completo con i dati OddsPapi viene consegnato solo ad Arca su Telegram
e resta in locale. Vedi il foglio `QUALITA_DATI`.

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

## Aggiornamento ore 12:00, 9 dicembre 2026

- Finestra spostata a 9-11 dicembre: 53 partite (9 UCL del 9 dic, 18 UEL +
  18 UECL del 10 dic, 7 domestiche dell'11 dic). Le 9 gare dell'8 dic sono
  giocate e uscite da `PARTITE`; i loro risultati sono in `FORMA`.
- `PARTITE`: posizioni e punti UCL aggiornati dopo le 9 gare dell'8 dic
  (classifica da Khel Now + fonti concordanti; tabella UEFA.com non leggibile
  in testo in sessione). Nota la discrepanza su Inter.it: AEK 3 punti
  (errato), valore corretto 4 punti, 32ª posizione.
- `QUOTE`: prima rilevazione Back/Lay via OddsPapi (Betfair .com, EUR):
  950 righe per 52 partite; overround 1X2 tra 100,2% e 104,31%; 0
  exchangeMeta nulli. Volume abbinato per selezione. Rayo-Athletic senza
  quote (non nel feed). Çorum-Amedspor con volume abbinato zero.
- `STORICO_QUOTE`: 51 nuove righe 1X2 (rilevazione 1 Arbworld 8 dic,
  rilevazione 2 OddsPapi 9 dic 12:00).
- `FORMA`: aggiunti i risultati dell'8 dic (9 gare UCL); `SINTESI_FORMA`
  ora con 20 sintesi, ricalcolate dalle partite effettive.
- `GIOCATORI`: 72 nuovi record per le 18 squadre del 9 dic (team news
  UEFA.com predicted line-ups MD6); 8 aggiornamenti, tra cui Ødegaard da
  "In dubbio" a "Disponibile". Record totali: da 108 a 180.
- `PROBABILI_FORMAZIONI`: 18 probabili formazioni delle gare del 9 dic
  (fonte UEFA.com); le 20 dell'8 dic sono uscite dalla finestra.
- `FONTI`: aggiunti OddsPapi, Khel Now, Betfair Italia (.it) e le fonti
  per le domestiche dell'11 dic.
- `QUALITA_DATI`: registrati il controllo .it vs .com, le discrepanze di
  team news tra fonti (Mbappé, Konaté, Gakpo, Karetsas, Svensson e altre),
  le 3 discrepanze minori sulle posizioni domestiche (Udinese, Arouca,
  Genk) e i limiti di copertura dei mercati.
- Versione pubblica: colonne Back/Lay/volume OddsPapi a `N/D` in `QUOTE`
  e rilevazione 2 a `N/D` in `STORICO_QUOTE`, per decisione di Arca
  (8 dic 2026, termini OddsPapi).

## Aggiornamento

Ogni giorno alle 12:00 Europe/Rome: aggiornamento dell'xlsx, esportazione
dei CSV e nuovo commit con la data del dossier, e consegna su Telegram.

L'aggiornamento è eseguito da un lavoro programmato esterno al repository,
non da uno script o un workflow GitHub presente in questa repository. Questo
repository è l'archivio dei dati pubblicati, non il sistema di automazione.
