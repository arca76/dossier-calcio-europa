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

## Stato: pilota — 26 dicembre 2026

- Partite: 29, del 26-28 dicembre 2026 (17 + 9 + 3)
  - Premier League: 7 gare il 26 dic e 3 il 27 dic della 17ª giornata
    (classifica dopo 16 gare; Arsenal 1ª 37 pt, Manchester United 20° 11 pt);
    nessuna il 28 dic, ripresa 29-30 dic
  - Pro League Belgio: 5 gare il 26 dic e 4 il 27 dic della 16ª giornata
    (dopo 15 gare; Anderlecht 3° 31 pt con penalizzazione -1, ricorso CAS
    pendente); nessuna il 28 dic
  - Premiership Scozia: 5 gare il 26 dic e Hearts-Hibernian il 27 dic
    della 20ª giornata (gare diseguali 18/19); nessuna il 28 dic
  - Primeira Liga: Santa Clara-Estrela Amadora il 27 dic e
    Marítimo-Braga, Gil Vicente-Arouca, Porto-Nacional il 28 dic,
    16ª giornata (classifica dopo 15 giornate nominali, Marítimo 14 gare;
    Porto 1° 43 pt)
  - Focus con statistiche, forma, giocatori e probabili formazioni:
    13 partite, 26 squadre (Hull City-Liverpool, Newcastle United-Manchester
    City, Club Brugge-Royal Charleroi, Standard Liegi-Union Saint-Gilloise,
    Celtic-Motherwell, Kilmarnock-Rangers, Coventry City-Chelsea,
    Manchester United-Nottingham Forest, Crystal Palace-Arsenal,
    Hearts-Hibernian, Marítimo-Braga, Gil Vicente-Arouca, Porto-Nacional);
    le altre 16 partite hanno calendario completo e quote. Team news
    preliminari al 26 dic. Posizioni del 27-28 dic rilevate prima delle
    gare dei giorni precedenti
  - Champions League ed Europa League ferme fino al 19-21 gennaio 2027,
    Conference League fase campionato chiusa il 17 dic; altri campionati
    pilota in pausa natalizia (vedi `COPERTURA`)
  - Il dossier del 13 e del 14 dicembre non è stato prodotto per
    esaurimento dei crediti settimanali gratuiti; le rilevazioni di quei
    giorni mancano e non sono recuperabili (vedi `QUALITA_DATI`)
- Copertura complessiva: 72%
- Focus statistiche: 13 partite, 26 squadre (3 complete e verificate,
  23 complete con xG non riverificato, 0 parziali; xG per entrambe le
  squadre in 13 partite su 13 focus).

## Fogli

- `CAMPIONATI` — campionati coperti, divisione, stagione, stato del progetto
- `PARTITE` — calendario 26-28 dicembre,
  stadio, posizioni e punti pre-gara
- `STATISTICHE` — statistiche per le 26 squadre focus, con xG (26/26) e
  colonna `Stato verifica statistiche`
- `FORMA` — 130 partite effettive, ultime 5 ufficiali per ciascuna delle
  26 squadre focus, con xG/xGA da fornitori dichiarati per riga (N/D dove
  non reperito)
- `SINTESI_FORMA` — 26 sintesi di forma separate dalle partite
- `GIOCATORI` — 1039 record di giocatori: stato, infortuni e sostituti, dove
  reperibile (1027 fino al 25 dic + 12 nuovi per le squadre focus del
  28 dic e gli aggiornamenti del 26-27 dic, 42 esistenti aggiornati;
  discrepanze tra fonti registrate)
- `PROBABILI_FORMAZIONI` — 26 righe (squadre focus 26-28 dic): 26 probabili
  formazioni da fonti nominate, con avvertenze dove XI divergenti o con
  dubbi; formazioni ufficiali `N/D`, attese circa 1 ora prima del calcio
  d'inizio
- `QUOTE` — 571 righe per 29 partite. Nella versione completa
  (Telegram/locale): quota Back e Lay, importi disponibili, volume
  abbinato per selezione e spread da OddsPapi, Betfair Exchange
  internazionale (.com), in EUR. Nella versione pubblica di questo
  repository queste colonne sono `N/D` (vedi sotto). Il prezzo corrente
  Arbworld è `N/D` (nessuna lettura Arbworld il 26 dic), così come
  Moneyway. Overround 1X2 100,36-103,11% (nessuna partita sopra 105%).
  Mercati completi per 26 partite su 29 (inclusi gol squadra
  casa/ospite), solo 1X2 per le 3 del 28 dic. Il volume abbinato OddsPapi
  è per singola selezione: non va sommato sulle 3 selezioni 1X2
- `STORICO_QUOTE` — 1451 righe, solo 1X2 delle partite rilevate in due
  giorni consecutivi, non tutte le quote. Il 26 dicembre aggiunte 87
  righe (29 partite del 26-28 dic, rilevazione 1 del 25 dic e rilevazione 2
  del 26 dic ore 12:00). Nella versione pubblica le rilevazioni OddsPapi
  sono `N/D`; le rilevazioni Arbworld dell'8 dic restano
- `FONTI` — fonti usate e periodo di riferimento
- `QUALITA_DATI` — dati mancanti, problemi e correzioni
- `COPERTURA` — copertura per competizione

## Limite noto sulle quote

Le quote Back/Lay, gli importi disponibili e il volume abbinato di questo
dossier vengono da OddsPapi e sono Betfair Exchange internazionale (.com),
NON Betfair Italia (.it) e NON eseguibili su .it. Gli importi sono in EUR.
La commissione Betfair .it di Arca (5% sulla vincita) non è nel dato API.
Il controllo diretto su betfair.it del 25 dic 2026 (~12:00-12:01 CET) è
fallito: verifica Cloudflare in loop sulla home, nessun prezzo letto;
prezzi .it `N/D` e divergenza .it/.com non misurabile il 25 dic (il 23 dic
la lettura era riuscita per Olympiakos-AEK Atene e la divergenza è in
`QUALITA_DATI`).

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
