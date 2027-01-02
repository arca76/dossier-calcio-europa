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

## Stato: pilota — 2 gennaio 2027

- Partite: 48, del 2-4 gennaio 2027 (26 + 20 + 2)
  - Premier League: 9 gare il 2-3 gen (19ª giornata: 7 il 2 gen,
    2 il 3 gen; Leeds United-Everton 3-1 giocata il 1 gen, Leeds
    4ª 33 pt in 19 gare, Liverpool 5ª 33 pt in 18, Arsenal 1ª
    41 pt, Manchester City 2ª 35 pt)
  - Serie A: 10 gare il 2-3 gen (17ª giornata, classifica ferma alla
    16ª: Lazio 1ª 42 pt, Inter 2ª 37 pt); La Liga: 10 gare il 2-4
    gen (18ª, gare diseguali 17/18, Barcelona 1ª 51 pt in 18 gare,
    Real Madrid 2ª 43 pt in 18 gare, Real Betis-Alavés il 4 gen);
    Ligue 1: 9 gare il 2-3 gen (15ª, classifica ferma alla 14ª:
    PSG 1ª 35 pt, Marseille 2ª con 26 pt ufficiali dopo -1 DNCG
    del 17 dic, 27 sul campo)
  - Primeira Liga: 4 gare (Sporting CP-Santa Clara 17ª il 2 gen;
    Moreirense-Academico de Viseu e Vitoria Guimaraes-Rio Ave
    completamento 16ª il 3 gen; Estoril Praia-Marítimo recupero
    11ª il 4 gen, senza quote OddsPapi); Premiership Scozia: 6
    gare il 2-3 gen (22ª, gare diseguali 20/21, Rangers 1ª 51 pt
    in 20 gare, Celtic 2ª 47 pt in 20 gare)
  - Focus con statistiche, forma, giocatori e probabili formazioni:
    12 partite, 24 squadre (Premier League 4/9, Serie A 3/10,
    La Liga 3/10, Ligue 1 1/9, Primeira 0/4, Premiership 1/6);
    le altre 36 partite hanno calendario completo e quote, tranne
    Estoril Praia-Marítimo (solo calendario, quote `N/D`)
  - Champions League ed Europa League ferme fino al 19-21 gennaio
    2027, Conference League fase campionato chiusa il 17 dic;
    Bundesliga ed Eredivisie riprendono l'8 gen, Super League
    Grecia il 9 gen, Pro League e Süper Lig il 15 gen (vedi
    `COPERTURA`; Galatasaray-Konyaspor del 4 gen è Supercoppa
    turca, fuori ambito)
  - Il dossier del 13 e del 14 dicembre non è stato prodotto per
    esaurimento dei crediti settimanali gratuiti; le rilevazioni di quei
    giorni mancano e non sono recuperabili (vedi `QUALITA_DATI`)
- Copertura complessiva: 61%
- Focus statistiche: 12 partite, 24 squadre (0 complete e verificate,
  24 complete con xG non riverificato, 0 parziali; xG per entrambe le
  squadre in 12 partite su 12 focus).

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 2-4 gennaio 2027, stadio, posizioni e punti
  pre-gara
- `STATISTICHE` — statistiche per le 24 squadre focus, con xG (24/24) e
  colonna `Stato verifica statistiche`
- `FORMA` — 120 partite effettive, ultime 5 ufficiali per ciascuna delle
  24 squadre focus, con xG/xGA da fornitori dichiarati per riga (N/D dove
  non reperito)
- `SINTESI_FORMA` — 24 sintesi di forma separate dalle partite
- `GIOCATORI` — 1259 record di giocatori: stato, infortuni e sostituti, dove
  reperibile (1236 fino al 1 gen + 23 nuovi, 113 esistenti aggiornati
  il 2 gen; discrepanze tra fonti registrate)
- `PROBABILI_FORMAZIONI` — 24 righe (squadre focus 2-4 gen):
  23 probabili formazioni da fonti nominate, 1 `N/D` (Real Betis);
  formazioni ufficiali `N/D`, attese circa 1 ora prima del calcio d'inizio
- `QUOTE` — 1027 righe per 47 partite su 48 (Estoril Praia-Marítimo
  assente dal feed OddsPapi, quote `N/D`). Nella versione completa
  (Telegram/locale): quota Back e Lay, importi disponibili, volume
  abbinato per selezione e spread da OddsPapi, Betfair Exchange
  internazionale (.com), in EUR. Nella versione pubblica di questo
  repository queste colonne sono `N/D` (vedi sotto). Il prezzo corrente
  Arbworld è `N/D` (nessuna lettura Arbworld il 2 gen), così come
  Moneyway. Overround 1X2 100,11-102,02% (nessuna partita sopra 105%).
  Mercati completi per le 47 partite quotate (gol squadra per 19
  partite).
  Il volume abbinato OddsPapi è per singola selezione: non va sommato
  sulle 3 selezioni 1X2
- `STORICO_QUOTE` — 1892 righe, solo 1X2 delle partite rilevate in due
  giorni consecutivi, non tutte le quote. Il 2 gennaio aggiunte 138
  righe (46 gare 2-3 gen, rilevazione 1 del 1 gen e rilevazione 2
  del 2 gen ore 12:00). Nella versione pubblica le rilevazioni
  OddsPapi sono `N/D`; le rilevazioni Arbworld dell'8 dic restano
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Le quote Back/Lay, gli importi disponibili e il volume abbinato di questo
dossier vengono da OddsPapi e sono Betfair Exchange internazionale (.com),
NON Betfair Italia (.it) e NON eseguibili su .it. Gli importi sono in EUR.
La commissione Betfair .it di Arca (5% sulla vincita) non è nel dato API.
La versione pubblica di questo repository non include le colonne
Back/Lay/volume da OddsPapi (sono `N/D`), per decisione di Arca
dell'8 dicembre 2026 in attesa di chiarimento sui termini OddsPapi;
la versione completa con quei dati va solo ad Arca su Telegram.
Il controllo diretto su betfair.it del 2 gen 2027 (12:01 CET) è
fallito per verifica Cloudflare, senza login né aggiramenti: quote
.it `N/D` e divergenza .it/.com non misurabile quel giorno
(dettaglio in `QUALITA_DATI`; ultima divergenza misurata il 1 gen,
massima 1,00 su Espanyol-Barcellona).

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

## Aggiornamento ore 12:00, 10 dicembre 2026

- Finestra spostata a 10-12 dicembre: 83 partite (18 UEL + 18 UECL del
  10 dic, 7 domestiche dell'11 dic, 40 domestiche del 12 dic). Le 9 gare
  UCL del 9 dic sono giocate e uscite da `PARTITE`; i loro risultati sono
  in `FORMA`. Classifica UCL dopo giornata 6 completa (standingstoday.com
  + 6 fonti concordanti; UEFA.com non leggibile in testo in sessione):
  Real Madrid 1º con 18 pt; AEK Atene 4 punti, 33ª (errore Inter.it: 3 pt).
- `PARTITE`: orari CET verificati contro fonti live (conversione UTC+1
  confermata su tutte le 40 gare del 12 dic). Correzione: "Olympique
  Lione" → "Lione" in `PARTITE`, per coerenza con gli altri fogli.
- `QUOTE`: seconda rilevazione Back/Lay via OddsPapi (Betfair .com, EUR):
  1183 righe per 83 partite; overround 1X2 tra 100,07% e 105,64%
  (3 partite sopra 105%, mercati sottili); 0 exchangeMeta nulli. Volume
  abbinato per selezione; 2 partite con volume zero su tutte le selezioni
  1X2. Solo 1X2 per 18 partite del 12 dic; gol squadra solo per
  Elche-Siviglia e Villarreal-Rayo.
- `STORICO_QUOTE`: 129 nuove righe 1X2 (rilevazione 1 OddsPapi 9 dic,
  rilevazione 2 OddsPapi 10 dic 12:00); totale 218 righe.
- `FORMA`: ora sulle 20 squadre focus del 10 dic (100 righe); le 20 del
  9 dic sono uscite dalla finestra.
- `STATISTICHE`: ora sulle 20 squadre focus del 10 dic (4 complete e
  verificate, 11 complete con xG UCL non riverificato, 5 parziali);
  10 partite con entrambe le squadre verificate.
- `GIOCATORI`: 132 nuovi record per le 20 squadre focus del 10 dic;
  record totali: da 180 a 312. 65 discrepanze di team news registrate;
  UEFA.com predicted line-ups N/D per UEL/UECL.
- `PROBABILI_FORMAZIONI`: 20 probabili formazioni delle gare del 10 dic
  (fonte primaria Sports Mole); le 18 del 9 dic sono uscite dalla finestra.
- `FONTI`: aggiunti standingstoday.com, xgEdge (TheStatsAPI), TNT Sports,
  Soccerway/Global Sports Archive.
- `QUALITA_DATI`: registrati il controllo .it vs .com del 10 dic, gli
  overround sopra 105%, i volumi zero, le discrepanze di team news e
  statistiche, la correzione Lione e i limiti di copertura dei mercati.
- Versione pubblica: colonne Back/Lay/volume OddsPapi a `N/D` in `QUOTE`
  e rilevazioni OddsPapi a `N/D` in `STORICO_QUOTE`, per decisione di Arca
  (8 dic 2026, termini OddsPapi).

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
